# Danh sách vật liệu tập trung

Phiên bản, nguồn gốc và SHA-256 mà máy có thể đọc nằm tại [sources.json](sources.json). Hàm băm từng file của payload cài đặt nằm tại [payload-manifest.json](payload-manifest.json).

Firmware gốc cung cấp lối vào tải thủ công qua ZSpace và Baidu Netdisk. Link chia sẻ dự phòng Baidu và mã trích xuất được ghi trong `backup_manual_download_url`, `backup_manual_download_code` của từng mục firmware; trang chia sẻ không đi vào node tải tự động. Sau khi người dùng tải về vẫn phải kiểm tra SHA-256 đầy đủ theo mẫu máy rồi mới nhập.

## Thiết bị BB10 đã có Root khớp

Cần khóa SSH Root BB10 đã xác minh, cấu hình SSH và mạng USB. EXE Windows đã tích hợp Python và SSH; chạy từ mã nguồn thì tự chuẩn bị. Trên điện thoại dùng Python 3.2 đi kèm BB10. Trình cài sẽ đọc và kiểm tra file gốc trên điện thoại, rồi tạo bản sao IMS và file APN.

`driver/devnp-volte_swcrypto_probe.so` là module 5.264 byte do dự án này build từ mã nguồn C. SHA-256:

`504a6f5bdfb55f03aaf64b1a73f423e1a802e4786433f2621cd701c993224254`

## Bắt đầu từ hệ thống Q10 gốc (mẫu máy khác cần firmware và Root tương ứng)

| Vật liệu | Phiên bản cố định / công dụng |
| --- | --- |
| [AutoRoot v4](https://bb10.root.sx/blog/autoroot-v4) | Gói phát hành ngày 2026-10-22; giữ cổng kích hoạt AppWorld |
| [Lưu trữ firmware Classic / Q20](https://archive.org/details/black-berry-classic-sqc-100) | `Q20_10.3.03.3216_STA100-1-2-3-4-5-6.exe`, file hệ thống gốc đầy đủ; không tự chạy |
| [Lưu trữ firmware Passport / Q30](https://archive.org/details/blackberry-passport-apps-software) | `Passport_10.3.03.3216.7z`, chứa gói gốc SQW100-1/2/3/4; không tự flash |
| [Lưu trữ firmware Q10](https://archive.org/details/black-berry-q20) | `Q10_10.3.03.3216_SQN100-1-2-3-4-5.7z`, giải ra file EXE cùng tên |
| [libusb](https://github.com/libusb/libusb/releases/tag/v1.0.30) | 1.0.30; chọn `VS2022/MS64/dll/libusb-1.0.dll` |
| [MSYS2 LZO](https://mirror.msys2.org/mingw/mingw64/mingw-w64-x86_64-lzo2-2.10-3-any.pkg.tar.zst) | 2.10-3; đặt `liblzo2-2.dll` làm `lzo2.dll` vào thư mục builder |
| [Git for Windows](https://gitforwindows.org/) | Lần này dùng 2.55.0.windows.5 kèm OpenSSL 3.5.7; hai DLL khớp từng byte với bản làm việc |
| [7-Zip](https://www.7-zip.org/) | Giải nén firmware 7z và libusb |
| [Python](https://www.python.org/) | Lần này máy tính dùng Python 3.14; bước chuẩn bị vật liệu dùng hỗ trợ tar Zstandard của nó |
| [Driver USB BlackBerry cho Windows](../docs/WINDOWS-USB.md) | 5.0.0.2 x64; bảy nguồn chia nhỏ, chữ ký EXE và CAT, tính toàn vẹn MSI đều có bước kiểm tra |

Hai file OpenSSL là `libcrypto-3-x64.dll`, `libssl-3-x64.dll`. Script chuẩn bị xác định vị trí từ `git --exec-path` rồi kiểm tra hàm băm từng file, không lấy file từ trang tải DLL tùy ý.

Bộ làm việc cục bộ cho build Root đầy đủ nên dự trữ 15 GB. Đặt vật liệu đã tải vào `downloads/`; image Root, khóa cá nhân và cấu hình SSH do script chuẩn bị đặt vào `private/`. Điện thoại đã có Root khớp thì không cần chuẩn bị lại firmware lớn.

Hàm băm tải về và kiểm tra giải nén của lưu trữ firmware đã đạt; điều đó không có nghĩa dự án này đã xác minh chữ ký của nhà sản xuất. Khi phát hành mã, firmware bên thứ ba và image Root cá nhân được giữ lại trong thư mục vật liệu cục bộ.
