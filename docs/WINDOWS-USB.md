# Driver USB và kết nối trên Windows

Lần này dùng thành phần x64 của BlackBerry USB Drivers **5.0.0.2**. Lưu ý: **ngay cả khi Windows đã tự có mạng USB RNDIS trong lúc điện thoại đang bật, khi Root lần đầu hoặc nâng cấp hệ thống gốc vào giai đoạn Bootrom vẫn bắt buộc phải cài driver `RimUsb` gốc của BlackBerry và `BlackBerry Device Manager`**; chỉ khi đã xác nhận cả driver Bootrom và mạng USB đều sẵn sàng thì mới không cần cài lại.

## Tài liệu và kiểm chứng offline

Driver lấy từ [kho lưu trữ bộ cài](https://github.com/anpho/BlackBerryInstallers), bảy volume cụ thể, kích thước file, SHA-256 và hàm băm sau giải nén được cố định trong [usb-drivers.json](../materials/usb-drivers.json). Nhà phát hành Authenticode của EXE gốc đo thực tế là **BlackBerry Limited**, chữ ký CAT của driver là **Microsoft Windows Hardware Compatibility Publisher**, cả hai đều được xác minh là `Valid`. SYS riêng lẻ không có chữ ký nhúng không có nghĩa toàn bộ gói driver thiếu chữ ký thư mục.

```powershell
python tools/fetch_materials.py --with-usb-drivers
python tools/prepare_usb_drivers.py --seven-zip "C:\\Program Files\\7-Zip\\7z.exe"
```

Script chuẩn bị chỉ giải nén và kiểm chứng, tạo ra `private/windows-usb/`: trước tiên đối chiếu bảy volume và EXE đầy đủ, rồi đối chiếu CAB và MSI x64 từ danh sách trong gói đã ký, cuối cùng kiểm tra từng file driver USB và chữ ký CAT. Nó không cài driver.

## Cài đặt lần đầu

Việc cài đặt cần quyền quản trị Windows. Lưu lại công việc đang làm trên máy tính, rồi chạy trong PowerShell quản trị tại thư mục gốc của dự án:

```powershell
.\\tools\\install_usb_drivers.ps1
```

Script cài INF USB RIM đã kiểm chứng và MSI Device Manager x64 cùng gói, ghi nhật ký cài đặt và cấm trình cài tự khởi động lại. Mã thoát `3010` nghĩa là Windows yêu cầu khởi động lại sau.

MSI của nhà cung cấp bản cũ có custom action bắt buộc dừng một số tiến trình; khi script phát hiện `nginx`, `PeerManager`, `tunmgr`, `RimDeviceManager`... đang chạy sẽ dừng cài đặt trước. Hãy xử lý theo mục đích của từng tiến trình rồi tiếp tục, không được kết thúc tiến trình một cách vô tội vạ.

Công thức này dùng lại đường dẫn cài đặt đã thành công trên máy này. Script công khai đã qua kiểm tra cú pháp và tài liệu, trong lần sắp xếp này không chạy lại bước cài đặt hệ thống.

## Kiểm chứng và khắc phục sự cố

1. Bật và mở khóa điện thoại, kết nối bằng cáp dữ liệu. Device Manager sẽ hiện thiết bị BlackBerry; trong network adapter sẽ hiện mạng USB.
2. Địa chỉ USB phía máy tính đo thực tế là `169.254.0.2`, phía Q10 là `169.254.0.1`. Chia sẻ mạng và mạng dữ liệu USB thông thường là hai giao diện khác nhau.
3. Sau khi Root sẵn sàng, kết nối bằng cấu hình SSH với khóa riêng tương ứng. Sau khi flash lại một bộ khóa host riêng khác, cần đối chiếu khóa công khai của image đó, không được tắt kiểm tra host một cách đơn giản.
4. Sau khi khởi động lại, USB, desktop, 4G, Root/SSH và dịch vụ IMS có thể sẵn sàng lần lượt. Một lần kết nối bị từ chối không có nghĩa điện thoại khởi động thất bại; hãy xác minh giai đoạn hiện tại trước.
5. Khi máy tính hoàn toàn không liệt kê được thiết bị USB, hãy kiểm tra cáp dữ liệu, kết nối và trạng thái mở khóa của điện thoại trước. Đừng nhầm việc kết nối vật lý biến mất thành lỗi xác thực IMS.

Không cần tắt kiểm tra chữ ký driver Windows hay thay đổi UAC. Nhật ký cài đặt và kết nối nằm trong thư mục tài liệu riêng.
