# Hướng dẫn cài đặt SuperCAN trên WSL2 Ubuntu 24.04

## Tổng quan

Hướng dẫn này mô tả cách cài đặt driver SuperCAN USB CAN adapter trên WSL2 (Windows Subsystem for Linux 2) chạy Ubuntu 24.04.

## Yêu cầu hệ thống

- Windows 10 version 2004 trở lên (Build 19041+)
- WSL2 đã được cài đặt
- Ubuntu 24.04 LTS
- SuperCAN USB device (Feather M4 CE SuperCAN)

---

## Phần 1: Cài đặt WSL2 và Ubuntu 24.04

### 1.1. Cài đặt WSL2

Mở PowerShell với quyền Administrator:

```powershell
wsl --install
```

Khởi động lại máy tính sau khi cài đặt.

### 1.2. Cài đặt Ubuntu 24.04

```powershell
wsl --install -d Ubuntu-24.04
```

Tạo username và password khi được yêu cầu.

### 1.3. Kiểm tra phiên bản

```bash
lsb_release -a
uname -r
```

---

## Phần 2: Cài đặt usbipd-win để forward USB

### 2.1. Cài đặt usbipd-win trên Windows

Trong PowerShell (Administrator):

```powershell
winget install --interactive --exact dorssel.usbipd-win
```

Hoặc tải từ: https://github.com/dorssel/usbipd-win/releases/latest

**Khởi động lại PowerShell** sau khi cài đặt.

### 2.2. Cài đặt USB tools trên Ubuntu

```bash
sudo apt update
sudo apt install -y linux-tools-virtual hwdata
sudo update-alternatives --install /usr/local/bin/usbip usbip `ls /usr/lib/linux-tools/*/usbip | tail -n1` 20
```

### 2.3. Kiểm tra USB devices

Trong PowerShell (Administrator):

```powershell
usbipd list
```

Bạn sẽ thấy SuperCAN device:
```
3-1    1d50:5035  Feather M4 CE SuperCAN (bce3375b) CAN ch0     Not shared
```

---

## Phần 3: Cài đặt dependencies và tools

### 3.1. Cài đặt build tools

```bash
sudo apt update
sudo apt install -y build-essential flex bison libssl-dev libelf-dev \
    bc git dwarves libncurses-dev pahole cpio kmod dkms can-utils
```

### 3.2. Cài đặt Git

```bash
sudo apt install -y git

# Cấu hình Git
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

---

## Phần 4: Clone WSL2 Kernel Source

### 4.1. Clone kernel source

```bash
cd ~
git clone https://github.com/microsoft/WSL2-Linux-Kernel.git
cd WSL2-Linux-Kernel
```

### 4.2. Checkout đúng version kernel

```bash
# Kiểm tra kernel version hiện tại
uname -r

# Checkout branch phù hợp (ví dụ: 6.6.87.2)
git checkout linux-msft-wsl-6.6.87.2

# Hoặc checkout branch 6.6.y
# git checkout linux-msft-wsl-6.6.y
```

### 4.3. Verify

```bash
git branch -a
```

---

## Phần 5: Clone SuperCAN Source

### 5.1. Clone SuperCAN repository

```bash
cd ~
git clone https://github.com/jgressmann/supercan-linux.git
cd supercan-linux
```

### 5.2. Kiểm tra version

```bash
ls Linux/
```

Bạn sẽ thấy thư mục `supercan_usb-x.x.x` (ví dụ: `supercan_usb-0.2.11`)

---

## Phần 6: Build WSL2 Kernel và tạo symlink

**Đây là bước QUAN TRỌNG NHẤT!**

### 6.1. Tạo symlink kernel headers

```bash
# Tạo thư mục modules
sudo mkdir -p /lib/modules/$(uname -r)

# Tạo symlink build
sudo ln -sf ~/WSL2-Linux-Kernel /lib/modules/$(uname -r)/build

# Tạo symlink source
sudo ln -sf ~/WSL2-Linux-Kernel /lib/modules/$(uname -r)/source
```

### 6.2. Kiểm tra symlink

```bash
ls -la /lib/modules/$(uname -r)/
```

Phải thấy:
```
build -> /home/mali/WSL2-Linux-Kernel
source -> /home/mali/WSL2-Linux-Kernel
```

### 6.3. Build kernel đầy đủ

**Lưu ý quan trọng**: Phải build kernel đầy đủ trước khi có thể dùng DKMS!

```bash
cd ~/WSL2-Linux-Kernel

# Copy config hiện tại
zcat /proc/config.gz > .config

# Apply default config cho các options mới
make olddefconfig
```

**Nếu gặp lỗi `/tmp/` read-only:**

```bash
mkdir -p ~/tmp
export TMPDIR=~/tmp
echo 'export TMPDIR=~/tmp' >> ~/.bashrc
```

**Build kernel** (mất khoảng 20-40 phút):

```bash
# Build kernel với TMPDIR
export TMPDIR=~/tmp
make -j$(nproc)
```

**Build modules:**

```bash
make modules -j$(nproc)
```

**Install modules:**

```bash
sudo make modules_install
```

Sau khi build xong, kernel headers sẽ có đầy đủ và DKMS có thể dùng được.

---

## Phần 7: Build và cài đặt SuperCAN module với DKMS

### 7.1. Add module vào DKMS

```bash
cd ~/supercan-linux/Linux

# Chạy script init (nếu có nhiều version, xóa thư mục thừa trước)
./dkms-init.sh

# Hoặc add thủ công
sudo dkms add ~/supercan-linux/Linux/supercan_usb-0.2.11
```

### 7.2. Build module

```bash
sudo dkms build supercan_usb/0.2.11
```

Hoặc nếu dùng version khác:

```bash
sudo dkms build supercan_usb/0.2.9
```

### 7.3. Install module

```bash
sudo dkms install supercan_usb/0.2.11
```

### 7.4. Load modules

```bash
# Load CAN support
sudo modprobe can
sudo modprobe can-dev

# Load SuperCAN module
sudo modprobe supercan_usb
```

### 7.5. Verify module loaded

```bash
lsmod | grep supercan
```

Kết quả:
```
supercan_usb           40960  0
usbcore               290816  1 supercan_usb
can_dev                36864  1 supercan_usb
```

---

## Phần 8: Attach USB device và test

### 8.1. Bind và attach USB trên Windows

Trong PowerShell (Administrator):

```powershell
# Bind device (chỉ cần làm 1 lần)
usbipd bind --busid 3-1

# Attach vào WSL
usbipd attach --wsl --busid 3-1
```

### 8.2. Kiểm tra device trên Ubuntu

```bash
# Xem USB device
lsusb

# Xem kernel log
dmesg | tail -30

# Kiểm tra CAN interface
ip link show
```

Bạn sẽ thấy interface `can0`!

### 8.3. Cấu hình CAN interface

```bash
# Setup CAN với bitrate 500kbps
sudo ip link set can0 type can bitrate 500000

# Bật interface
sudo ip link set can0 up

# Kiểm tra chi tiết
ip -details link show can0
```

### 8.4. Test CAN communication

**Terminal 1 - Listen:**

```bash
candump can0
```

**Terminal 2 - Send:**

```bash
# Gửi test message
cansend can0 123#DEADBEEF

# Gửi message với DLC khác
cansend can0 456#1122334455667788
```

---

## Phần 9: Cấu hình tự động load modules

### 9.1. Auto-load modules khi boot

```bash
# Thêm modules vào autoload
echo "can" | sudo tee -a /etc/modules
echo "can-dev" | sudo tee -a /etc/modules
echo "supercan_usb" | sudo tee -a /etc/modules
```

### 9.2. Tạo script khởi động CAN interface

Tạo file `/usr/local/bin/setup-can.sh`:

```bash
sudo nano /usr/local/bin/setup-can.sh
```

Thêm nội dung:

```bash
#!/bin/bash
# Setup CAN interface

# Wait for interface
sleep 2

# Configure CAN0
if ip link show can0 &> /dev/null; then
    sudo ip link set can0 type can bitrate 500000
    sudo ip link set can0 up
    echo "CAN0 is up with bitrate 500kbps"
else
    echo "CAN0 not found"
fi
```

Chmod executable:

```bash
sudo chmod +x /usr/local/bin/setup-can.sh
```

---

## Phần 10: Troubleshooting

### 10.1. Module không load được

```bash
# Kiểm tra module tồn tại
find /lib/modules/$(uname -r) -name "supercan*"

# Xem lỗi chi tiết
sudo modprobe supercan_usb -v
dmesg | tail -30
```

### 10.2. USB device không nhận

```bash
# Detach và attach lại
```

PowerShell:
```powershell
usbipd detach --busid 3-1
usbipd attach --wsl --busid 3-1
```

Ubuntu:
```bash
dmesg | grep -i "usb\|can"
```

### 10.3. Interface CAN không xuất hiện

```bash
# Reload modules
sudo modprobe -r supercan_usb
sudo modprobe supercan_usb

# Kiểm tra dmesg
dmesg | tail -50
```

### 10.4. Lỗi /tmp read-only khi build

```bash
mkdir -p ~/tmp
export TMPDIR=~/tmp
echo 'export TMPDIR=~/tmp' >> ~/.bashrc
```

### 10.5. WSL I/O error

PowerShell (Administrator):
```powershell
wsl --shutdown
```

Đợi 10 giây, rồi mở lại Ubuntu.

---

## Phần 11: Các lệnh hữu ích

### 11.1. CAN utilities

```bash
# Dump tất cả CAN messages
candump can0

# Dump với timestamp
candump -t a can0

# Filter theo ID
candump can0,123:7FF

# Generate random traffic
cangen can0 -g 100

# Send message
cansend can0 123#DEADBEEF

# CAN statistics
canbusload can0@500000
```

### 11.2. Interface management

```bash
# Xem thông tin interface
ip -details link show can0

# Down interface
sudo ip link set can0 down

# Up interface
sudo ip link set can0 up

# Đổi bitrate (phải down trước)
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 1000000
sudo ip link set can0 up
```

### 11.3. DKMS management

```bash
# Liệt kê modules
dkms status

# Rebuild module
sudo dkms build supercan_usb/0.2.11
sudo dkms install supercan_usb/0.2.11

# Remove module
sudo dkms remove supercan_usb/0.2.11 --all

# Uninstall
sudo dkms uninstall supercan_usb/0.2.11
```

### 11.4. WSL management

PowerShell:
```powershell
# List distros
wsl --list --verbose

# Shutdown WSL
wsl --shutdown

# Terminate specific distro
wsl --terminate Ubuntu-24.04

# Update WSL
wsl --update
```

---

## Phần 12: Bitrate reference

| Speed     | Bitrate | slcand flag |
|-----------|---------|-------------|
| 10 Kbps   | 10000   | -s0         |
| 20 Kbps   | 20000   | -s1         |
| 50 Kbps   | 50000   | -s2         |
| 100 Kbps  | 100000  | -s3         |
| 125 Kbps  | 125000  | -s4         |
| 250 Kbps  | 250000  | -s5         |
| 500 Kbps  | 500000  | -s6         |
| 800 Kbps  | 800000  | -s7         |
| 1 Mbps    | 1000000 | -s8         |

---

## Tài liệu tham khảo

- **SuperCAN GitHub**: https://github.com/jgressmann/supercan-linux
- **WSL2 Kernel**: https://github.com/microsoft/WSL2-Linux-Kernel
- **usbipd-win**: https://github.com/dorssel/usbipd-win
- **Linux SocketCAN**: https://www.kernel.org/doc/html/latest/networking/can.html
- **can-utils**: https://github.com/linux-can/can-utils

---

## Kết luận

Với hướng dẫn này, bạn đã:

✅ Cài đặt WSL2 và Ubuntu 24.04
✅ Cài đặt usbipd-win để forward USB
✅ Clone và setup WSL2 kernel source
✅ Tạo symlink kernel headers cho DKMS
✅ Build và install SuperCAN driver
✅ Test thành công CAN communication

**Bước quan trọng nhất**: 
1. **Tạo symlink** từ `/lib/modules/$(uname -r)/build` đến kernel source 
2. **Build kernel đầy đủ** (`make -j$(nproc)` và `make modules -j$(nproc)`)
3. **Install modules** (`sudo make modules_install`)

Chỉ sau khi build kernel xong, DKMS mới có thể build modules mà không cần build custom kernel riêng cho SuperCAN.

---

**Tác giả**: Mali
**Ngày**: 09/01/2026
**Version**: 1.0