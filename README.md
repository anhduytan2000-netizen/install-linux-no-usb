# Chuẩn bị Dual-Boot Linux không cần USB (Grub2Win & phân vùng EXT4)

Script PowerShell giúp tự động kiểm tra phần cứng, tắt Fast Startup, tạo thư mục chứa file ISO Linux và tải sẵn bộ cài **Grub2Win** để bạn thiết lập **Dual-Boot Linux** (Lubuntu, Kubuntu, Linux Mint...) trực tiếp trên ổ cứng mà **không cần USB**.

## Cách sử dụng nhanh

Mở **PowerShell (Run as Administrator)** và chạy lệnh sau:

```powershell
irm "https://raw.githubusercontent.com/anhduytan2000-netizen/install-linux-no-usb/main/code" | iex
