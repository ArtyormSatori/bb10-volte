# bb10-volte Windows EXE

<!-- unified-current:start -->
**Bản thử nghiệm hiện tại 0.5.0-r8** dùng cổng "tự động tương thích ba mạng" thống nhất. Mẫu máy, phạm vi nhà mạng, hiển thị số và kết quả nghiệm thu hiện tại xem [Quy trình thống nhất](AUTO-CARRIERS.md); Root lần đầu và đổi thẻ hằng ngày là hai bước độc lập.
<!-- unified-current:end -->


**Tiếng Việt** | [简体中文](WINDOWS-EXE.zh.md) | [English](WINDOWS-EXE.en.md) · [Thao tác GUI](GUI.md) · [macOS / DMG](MACOS.md)

Dùng gói candidate của lần này `bb10-volte-0.5.0-r8-windows-x64.exe`, nhấn đúp là chạy. Python, Tcl/Tk, SSH/SCP, template nhà mạng, tải trọng cố định phía điện thoại, hướng dẫn thao tác và giấy phép bên thứ ba đều tích hợp sẵn. Không cần cài Python, OpenSSH, Git hay Codex trên máy người thử. EXE là bản portable một file, khi chạy sẽ giải nén vào thư mục tạm của hệ thống, thoát bình thường sẽ dọn sạch; khởi động và dùng bình thường không cần quyền quản trị; lần đầu cài driver sẽ xin riêng UAC của Windows.

Mục tiêu là Windows 10 / 11 x64, việc đóng gói và xác minh khởi động thực tế hoàn thành trên Windows 11 x64. EXE hiện tại chưa ký Windows Authenticode; trang phát hành đồng thời cung cấp SHA-256. Chứng chỉ nhà phát triển Apple không dùng để ký EXE Windows được.

## Gửi cho người thử

1. Bản thử nghiệm lần này giao cùng file `.exe.sha256` tương ứng; [Releases](https://github.com/Octo-o-o-o/bb10-volte/releases) công khai lưu các phiên bản đã phát hành.
2. Điện thoại đã Root dùng kết nối tin cậy của riêng mình; chuẩn bị lần đầu có thể vào "Lần đầu sử dụng", tự lấy công cụ, driver và tài liệu Root Q10 / Q20 / Q30 theo mẫu máy; nhập xong tiếp tục chuẩn bị image, rồi xác nhận flash. Xem [Lần đầu sử dụng](FIRST-RUN.md).
3. Mở EXE, nhấn "Kiểm tra thiết bị" để tự tìm cấu hình cá nhân đã có; cũng có thể nhập chủ động. Mặc định hỗ trợ cả `bb10-root` và `q10-root` cũ, alias không ràng buộc mẫu máy.
4. Với ba mẫu máy chính xác được hỗ trợ lần này, vào "Tự động tương thích ba mạng", đối chiếu SIM hiện tại, rồi chọn "Sao lưu và cài đặt tự động tương thích". Cổng template từng nhà mạng cũ giữ lại giới hạn thử nghiệm của riêng nó.
5. Sau khi cài đặt và đọc lại đạt, dùng menu trên điện thoại khởi động lại bình thường và mở khóa, chờ tự đăng ký, rồi rút USB để xác minh gọi đến, gọi đi và âm thanh bằng trình quay số hệ thống. Sau này tắt máy bình thường để đổi thẻ thì điện thoại tự cấu hình; khi Passport thay đổi chính sách vào mạng Telecom có thể cần khởi động lại thêm một lần.

HĐH vẫn yêu cầu **10.3.3.3216**, kiểm tra hàm băm file gốc, ARM32, loại SIM, APN và cấu hình gốc không nới lỏng. Ba biến thể chính xác hiện tại và nghiệm thu theo từng nhà mạng xem [Tự động tương thích ba mạng](AUTO-CARRIERS.md); mã nguồn hiện tại đã nối quy trình Root tự động cho Q20 / Passport của mẫu máy tương ứng, nghiệm thu flash đầu trên máy thật vẫn chờ hoàn thành.

## Ranh giới offline

**Máy tính không cần internet vẫn chạy được EXE và quy trình dịch vụ điện thoại đã chuẩn bị; trình hướng dẫn Root / driver lần đầu chỉ lấy tài liệu còn thiếu khi người dùng chủ động vào và xác nhận.** Điện thoại đăng ký IMS và gọi thật cần mạng nhà mạng.

| Giai đoạn / Tài liệu | Có sẵn trong EXE | Khi nào cần lấy |
| --- | --- | --- |
| Python 3.14.9, Tcl/Tk 9.0.4, SSH/SCP, crypto DLL | Có | Khởi động không tải xuống, không dựa vào Python / SSH của hệ thống |
| Script cố định phía điện thoại, module phụ trợ, template JSON, hướng dẫn | Có | Khi chạy không tải xuống; file firmware gốc được kiểm chứng trên điện thoại |
| Driver USB Windows của BlackBerry | Không | Trình hướng dẫn tự tải xuống, giải nén và kiểm chứng, sau khi xác nhận sẽ cài qua UAC; cũng có thể lưu cache trước |
| AutoRoot v4, firmware mẫu máy tương ứng, thư viện và công cụ cần cho Root lần đầu | Không | Trình hướng dẫn Windows Q10 tự lấy và chuẩn bị; lần tải đầu cần internet, cache đầy đủ xong có thể chuẩn bị offline |
| Khóa riêng, cấu hình SSH, bản ghi tin cậy host của từng điện thoại | Không | Tạo và xác minh riêng cho từng thiết bị; không tải khóa dùng chung từ mạng |
| SIM đã mở VoLTE / mạng LTE / IMS | Không áp dụng | Đăng ký và gọi cần dịch vụ nhà mạng, không nghiệm thu được ở chế độ máy bay |
| Tài khoản, kích hoạt online, kiểm tra trả phí, telemetry, tự cập nhật, AI API | Không có | Không có các phụ thuộc chạy này |

Hoạt động nghiệp vụ bình thường dùng SSH/SCP tới điện thoại đã chọn, và có thể đọc thông tin phát hiện mẫu máy ẩn danh của địa chỉ USB trực tiếp. Lần chuẩn bị đầu tải tài liệu HTTPS theo danh sách cố định. `ssh_config` tùy chỉnh có thể tự chỉ định host mạng, proxy hoặc jump host, điều này làm thay đổi đường kết nối; các bước chuẩn bị chỉ chạy công cụ cố định đã kiểm chứng và script của dự án này. Chứng chỉ, diệt virus hay truy vấn uy tín của chính hệ điều hành không thuộc logic của chương trình này, vì vậy không cam kết toàn bộ máy Windows không có lưu lượng mạng.

Nguồn tải cố định và hàm băm của lần chuẩn bị đầu xem [sources.json](../materials/sources.json), [usb-drivers.json](../materials/usb-drivers.json). `0.3.3-r8` lấy firmware gốc Q10, Classic (Q20) hoặc Passport (Q30) theo đúng mẫu phần cứng, việc tải tự động, liên kết trình duyệt và kiểm chứng nhập dùng cùng một ánh xạ. Công cụ công cộng gồm AutoRoot v4, libusb, LZO, 7-Zip, file Git for Windows / OpenSSL cố định và driver USB; `0.5.0-r14` đã nối phần chuẩn bị Root tự động và flash theo giai đoạn cho Q10, Classic (Q20), Passport (Q30). Hãy chọn firmware tương ứng theo đúng mẫu phần cứng; lần flash đầu sẽ xóa dữ liệu. Việc build và kiểm chứng offline cho firmware Windows của ba mẫu đã đạt. r14 đã hoàn thành Root lần đầu, UID 0 khóa mới, cài đặt lần đầu và tự khởi động sau khi khởi động lại từ menu bình thường trên Windows / Passport SQW100-4 và Mac Apple Silicon / Q20 SQC100-2; giai đoạn gốc chạy qua cổng nghiệm thu, nghiệm thu đầy đủ lần đầu dùng GUI, lần flash đầu Q10 và flash USB trên Intel vẫn chưa xong. **Không có tài liệu nào bắt buộc phải tải lại online mỗi lần chạy**; có thể lấy trước, kiểm chứng rồi chuyển offline.

## Vị trí lưu và nâng cấp

Nhật ký riêng và yêu cầu tạm của EXE dùng `%LOCALAPPDATA%\bb10-volte\private`, không ghi vào thư mục giải nén tạm hay thư mục chứa EXE. Cấu hình JSON do người dùng nhập/xuất dùng vị trí do chính người dùng chọn. Khi nâng cấp, thoát chương trình cũ rồi thay EXE mới, file SSH cá nhân và bản ghi trong thư mục người dùng được giữ lại. Khi chạy từ mã nguồn vẫn dùng `private/` trong dự án.

"Phiên bản & giấy phép nguồn mở" hiển thị phiên bản đóng gói và giấy phép đầy đủ của bên thứ ba; "Hướng dẫn sử dụng & khôi phục" đọc tài liệu trong gói. Chương trình không kiểm tra cập nhật, người bảo trì giao phiên bản bằng file mới.

## Đóng gói và kiểm tra

Người bảo trì cài Python **3.14.9** (kèm Tcl/Tk **9.0.4**) trên Windows x64, rồi chạy trong thư mục mã nguồn:

```powershell
python -m venv .venv
.\\.venv\\Scripts\\python.exe -m pip install -r tools/windows-freeze-requirements.txt
.\\.venv\\Scripts\\python.exe tools/build_windows.py
```

Công cụ build lần đầu lấy ZIP OpenSSH chính thức và giấy phép Tcl/Tk từ [danh sách runtime Windows cố định](../materials/windows-runtime.json); kiểm tra SHA-256, khi build online sẽ xác minh thêm chữ ký Microsoft. Chỉ lấy client và crypto DLL, không cài dịch vụ SSH. Tên phiên bản upstream cố định hiện tại có chứa `Preview`, đừng tuyên bố đó là bản ổn định. Kết nối Q10 thực tế dùng AES-CTR đã kiểm chứng; GCM mà SSH QNX cũ khai báo sẽ làm client mới ngắt handshake. Thuật toán RSA cũ chỉ giới hạn cho kết nối điện thoại này, việc kiểm chứng host nghiêm ngặt đã biết vẫn được giữ.

Khi tài liệu và phụ thuộc build đều đã cache, có thể chạy `tools/build_windows.py --offline`; cache thiếu hoặc hàm băm không khớp sẽ dừng ngay, không tự thay thế. Có thể dùng chẩn đoán offline sau để xác minh file phát hành:

```powershell
$app = Start-Process .\\dist\\bb10-volte-0.5.0-r8-windows-x64.exe -ArgumentList '--self-test selftest.json' -Wait -PassThru
Get-Content .\\selftest.json
```

Tự kiểm tra không kết nối điện thoại, kiểm tra trình thông dịch, giao diện Tk, vòng lặp trình soạn thảo, SSH/SCP, hàm băm tải trọng và thư mục bền. Script build còn đọc lại archive bên trong EXE để kiểm chứng từng tài nguyên, từ chối khóa riêng, cấu hình cá nhân, firmware và image cá nhân lẫn vào. `--preflight-report report.json --ssh-config <cấu hình cá nhân>` có thể chạy kiểm tra trước tương thích chỉ đọc; nó sẽ tải lên rồi dọn script kiểm tra trên điện thoại, không sửa cấu hình cuộc gọi.

Phạm vi thực nghiệm và các mục chưa bao phủ xem [Nghiệm thu đóng gói desktop](../materials/desktop-package-acceptance.json). Lần thực nghiệm PATH cô lập không phải máy ảo hoàn toàn mới chưa từng cài Python; Windows 10 vẫn chờ kiểm chứng; nghiệm thu nhà mạng hiện tại của ba biến thể chính xác xem [Quy trình thống nhất](AUTO-CARRIERS.md).
