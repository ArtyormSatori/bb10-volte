# Nhà mạng và cấu hình vận hành

**Tiếng Việt** | [简体中文](PROFILES.zh.md) | [English](PROFILES.en.md)

Tùy chọn thử nghiệm của 0.3.3 không thể lách giới hạn chính sách khôi phục của Passport. Tham số gọi đến từ upstream chỉ là manh mối chẩn đoán, không phải cấu hình vận hành có thể nhập, và cũng không tự ghi vào. Xem [Nghiên cứu cộng đồng](COMMUNITY-RESEARCH.md).

GUI có thể chọn tham số thực nghiệm của Q10 Unicom, hoặc template tài liệu công khai của Unicom nhiều MNC, Mobile, Telecom. "Sửa / Nhập cấu hình" cung cấp ba nhóm trường, hỗ trợ nhập, xuất JSON và áp dụng. Các trường sẽ tham gia kiểm tra trước trên điện thoại, đọc lại sau cài đặt và vận hành.

| Cấu hình | Hành vi |
|---|---|
| ID / tên hồ sơ | Người dùng đặt tên được; tên không biến tham số chưa kiểm chứng thành đã thực nghiệm |
| Danh sách MCC / MNC | Khớp SIM thực tế; MNC giữ số 0 ở đầu, ví dụ `00, 02, 07` |
| Danh sách APN dữ liệu | Kiểm tra kết nối dữ liệu hiện tại và APN internet trong cấu hình gốc; không sửa cài đặt APN dữ liệu của người dùng |
| ID cấu hình gốc / SHA-256 | `auto` dùng `true_home_carrier.preloadedConfigFile` của SIM hiện tại; có thể chỉ định ID số và hàm băm tùy chọn; chỉ cho phép file trong thư mục gốc |
| IMS APN / loại IP | Tạo dịch vụ IMS độc lập; hỗ trợ `IPv4`, `IPv6`, `IPv4v6` |
| Miền IMS | `auto` suy ra từ SIM thực tế, MNC hai chữ số bù thành ba chữ số; cũng có thể điền miền hợp lệ |
| Khả năng SMS | Khai báo dịch vụ SMS và đặt tường minh chính sách SMS over IP gốc; [bản sửa candidate chưa nghiệm thu trên máy thật](SMS-DIAGNOSTICS.md) |
| SIM, IMS APN, chờ IMS cũ thoát | Khoảng chờ có giới hạn mà dịch vụ trên điện thoại dùng; IMS APN dùng giá trị này mỗi vòng, tối đa ba vòng |
| Chờ kiểm chứng đăng ký / khoảng kiểm tra | Thời gian desktop quan sát đăng ký, và khoảng kiểm tra khi vận hành |
| Tự khởi động | Đặt khởi động cùng máy khi cài đặt; tắt rồi vẫn có thể khởi động thủ công lần kiểm chứng này |

Template tương ứng [ảnh chụp dữ liệu công khai](../materials/carrier-data-sources.json). Mobile, Telecom và các MNC Unicom khác cần tích thử nghiệm; việc này chỉ cho phép cài đặt sau khi toàn bộ kiểm tra kỹ thuật đạt, không đảm bảo vào mạng hay gọi được. JSON tầng cao nhất chỉ cho phép `schema`, `id`, `label`, `carrier`, `ims`, `runtime`; định dạng, kiểu và phạm vi đều được kiểm chứng lại phía điện thoại, trường chưa biết sẽ bị từ chối.

```powershell
python tools/bb10.py preflight --ssh-config private/root-kit/ssh_config --profile profiles/china-mobile.json --allow-experimental
python tools/bb10.py setup --ssh-config private/root-kit/ssh_config --profile profiles/china-mobile.json --allow-experimental

# Q20 dùng thử với tham số mặc định của China Unicom 460-01; Passport chỉ kiểm tra trước được
python tools/bb10.py preflight --ssh-config private/root-kit/ssh_config --allow-experimental
```

`setup`, `update`, `start`, `enable`... của CLI cần truyền cùng cấu hình và tùy chọn thử nghiệm. Alias SSH có thể tùy chỉnh bằng `--host`. GUI dùng lựa chọn hiện tại. Quan sát đăng ký mặc định 180 giây, có thể đổi thành 30–900 giây; quá hạn chỉ có nghĩa là pending.

**Cập nhật tham số: cúp máy → dừng và khôi phục → áp dụng cấu hình mới và kiểm tra trước → cập nhật và kiểm chứng → nghiệm thu gọi hai chiều.** Đổi tham số không được khởi động thẳng bản cài cũ; vân tay của cấu hình và tùy chọn thử nghiệm phải khớp biên nhận cài đặt. Sau khi đóng GUI, cấu hình tùy chỉnh không tự lưu, hãy xuất JSON để lần sau nhập lại.

Điện thoại lưu `carrier-profile.json`, biên nhận cài đặt ràng buộc với hàm băm của nó; XML gốc chỉ thay đoạn dịch vụ IMS, giữ đoạn dữ liệu và các đoạn gốc khác. Nhật ký khôi phục lưu giá trị PPS thực tế đã ghi, sau khi đổi nhà mạng vẫn khôi phục được giá trị cũ. Bản cài v0.1/v0.2 đầy đủ có thể dừng khôi phục rồi cập nhật; thao tác bị gián đoạn và thay đổi từ bên ngoài sẽ chặn ghi đè.

P-CSCF do PCO của mạng cung cấp (từ r59/r60, trong engine thống nhất, Root daemon đồng bộ tuyến host P-CSCF theo giao diện di động thời gian thực và dọn khi dừng hoặc tiến trình thoát); IMSI/IMPI/IMPU lấy và suy ra ngay trên điện thoại, không tải định danh của người khác. Nhà mạng ngoài `460` ở nước ngoài có thể bật tham số Schema 2 trong cấu hình nước ngoài của engine thống nhất ba mạng (gồm `allow_isim` giữ thông tin xác thực ISIM gốc, `allow_stock_default_xml`, `ue_usage`, `IR.92` giá trị boolean `UsePreconditions` và PPS trong danh sách trắng `SilentRedial` / `SIP_Timer_CSFB` theo giây / `IPsec` / `SIP_transport` / `RegExpiration`, ghi đầy đủ giá trị gốc để hoàn nguyên), không cung cấp offset patch có thể sửa, cách lách hàm băm gốc hay phương án thay thế xác thực. Khi cần tương thích, hãy đính kèm báo cáo đã khử nhạy cảm rồi gửi Issue / PR.

Ba template thử nghiệm mặc định tắt tự khởi động. Khi Q20 dùng tham số Unicom mặc định, cũng hãy tắt tự khởi động ở "Tùy chỉnh → Tùy chọn vận hành"; runtime.autostart=false là điều kiện bắt buộc cho tổ hợp chưa nghiệm thu, enable không thể lách qua. Passport vẫn chịu giới hạn tương thích độc lập.
