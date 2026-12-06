# SQW100-1 Các thay đổi thực tế của lần tương thích này

Đối tượng: SQW100-1／WINDERMEREEMEA／10.3.3.3216. Ứng viên cuối cùng là Windows r29, bản di động 0.1.0.30. Nghiệm thu cuối cùng của China Mobile 460-00 đã hoàn tất; China Mobile 460-07, China Unicom 460-01 giữ phiên bản đã nghiệm thu của riêng mình; China Telecom 460-11 đã tương thích thoại và dữ liệu, vấn đề trạng thái gửi SMS và nhận trùng tiếp tục liệt kê riêng.

| Hạng mục | Trước khi tương thích | Phương án cuối cùng |
| --- | --- | --- |
| Phạm vi model chính xác | Sản phẩm chưa tiếp nhận hậu tố Passport này | Gắn SQW100-1, WINDERMEREEMEA, hệ thống và fingerprint tập tin gốc; tiếp nhận riêng 460-00／01／07／11 đã thử thực tế |
| Ưu tiên voice domain | Đọc lại là 0 | Đọc lại là 3, tức chính sách ưu tiên IMS hiện có của dự án; đối chiếu PS_ONLY=1 của SIM cũ không giữ trong phương án cuối cùng |
| Chính sách sử dụng UE | Đọc lại là 0 | Đọc lại là 1; thêm `ue_usage_setting::data_centric` vào bốn đối tượng DCA đã sao lưu `ims`, `ims_defaults`, `omadm`, `test` |
| Trường hệ thống IMS | Cấu hình chưa bật thoại/SMS LTE của dự án này | IR92, LTE, voice/sms, SMS-over-IP, tên miền IMS của nhà mạng hiện tại; tên miền IMS của China Mobile 460-00 hiện tại là `ims.mnc000.mcc460.3gppnetwork.org` |
| Kết nối dữ liệu chuyên dụng IMS | Không có cấu hình bao phủ của dự án này | Tạo bản sao cấu hình dịch vụ IMS từ mẫu gốc thực tế, APN là `ims`, giữ mẫu gốc và các cấu hình nghiệp vụ khác |
| Cách chạy IMS | Đường dẫn và logic của hệ thống gốc | Tái dùng bản sao IMS tạm thời đã có của dự án, lối vào cấu hình công khai, xử lý thoại thông thường, EarlySdp của China Mobile và xử lý liên kết báo cáo SMS; hash tập tin gốc vẫn khớp |
| Mã hóa và khởi động | Module của dự án này chưa nạp, chưa tự khởi động | Dùng software crypto provider đã có và dịch vụ khởi động được quản lý; sau khi dừng vẫn giữ module đến khi khởi động lại bình thường để giải phóng |
| Nâng cấp và khôi phục | Chưa xác minh hậu tố này | Thêm điều kiện cho phép chính xác và nhận dạng nâng cấp payload cũ; sao lưu, nâng cấp, khôi phục khi dừng và khởi động bình thường đã ghi theo phiên bản |

Nhật ký khôi phục hiện tại của China Mobile 460-00 liệt kê **3 đối tượng PPS, 7 trường**. Giá trị trước/sau từng trường xem [đối chiếu đọc được bằng máy](../materials/sqw100-1-configuration-delta-2026-11-07.json). Ngoài ra còn bốn tập tin DCA, cấu hình danh tính IMS riêng tư và tập tin chạy tạm thời; vì vậy "7 trường" không phải tổng số thay đổi của toàn bộ lần cài đặt. Nội dung danh tính SIM chỉ lưu trong bằng chứng riêng tư của máy này.

| Mạng đã thử thực tế | Mẫu gốc | APN dữ liệu thông thường | MNC trong tên miền IMS |
| --- | --- | --- | --- |
| China Mobile 460-00 | 404.xml | cmnet | 000 |
| China Mobile 460-07 (SIM chuyển mạng giữ số) | 404.xml | cmnet | 007 |
| China Unicom 460-01 | 36.xml | 3gnet | 001 |
| China Telecom 460-11 | 446.xml | ctnet／ctlte | 011 |

China Telecom còn tái dùng bản sửa proxy 446.xml đã có: khi đường dẫn, home network và hash tập tin gốc đều khớp, chỉ gỡ `10.0.0.200:80` khỏi mục lên mạng `ctnet` của bản sao đã tạo, giữ cấu hình gốc và MMS. Bằng chứng 174—179 của máy này đọc lại xác nhận proxy cũ đã gỡ khỏi cấu hình đã tạo và ba đối tượng hệ thống. Thay đổi này không áp cho mẫu của China Mobile, China Unicom hay bất kỳ nhà mạng không rõ nào.

Không flash lại hệ thống, không thay radio firmware, cũng không lấy PS_ONLY trong phản hồi bên ngoài hay việc tắt tiền điều kiện IR92 làm thiết lập thống nhất cho toàn bộ model. Bản sao tạm thời chuyên dụng hiện tại của China Mobile đúng là có điều chỉnh EarlySdp; đây là thao tác khác với việc sửa `UsePreconditions`.

Từ ứng viên riêng tư đã qua thử nghiệm chức năng China Mobile 460-00 đến bản cuối 0.1.0.30, trong 18 tập tin backend chỉ có 5 tập tin thay đổi: `carrier_policy.py`, `compatibility.py`, `profiles.py`, `unified_install.py`, `unified_migrate.py`. Các tập tin này dùng cho việc cho phép, tương thích và nâng cấp, đồng thời giữ giới hạn của một máy SQC100-4 khác; không sửa lại engine thoại hay SMS của ứng viên đó. Nhu cầu mới của China Mobile 00 chủ yếu là đăng ký chính xác và tích hợp sản phẩm, không thể từ đó giả định mọi hậu tố mới chỉ cần thêm vào danh sách.

Bằng chứng chính: mẫu của 044／164／308; chính sách gốc và sáu tập tin gốc của 410; khôi phục và giải phóng module của 453／458; sao lưu nâng cấp và chênh lệch năm tập tin của 461; lần khởi động hiện tại của 466／467; 57 tập tin chạy đã ký và 18 tập tin backend của 472; nghiệm thu cuối cùng của 475; chênh lệch cấu hình của 476. SMS dài, SMS cùng nội dung và HTTP/HTTPS dựa trên thử thực tế ứng viên riêng tư của 436, bản cuối đã làm thêm kiểm tra lại cuộc gọi, dữ liệu, SMS ngắn và trang.

Quy trình tăng tốc tiếp theo xem [quy trình nhận máy hàng loạt](INTAKE-FAST-PATH.md): trước tiên thử các nhà mạng trong kế hoạch trên một ứng viên đã đóng băng, tập trung xác nhận và tự động đăng ký bằng chứng, rồi mới tích hợp và xuất gói thống nhất.
