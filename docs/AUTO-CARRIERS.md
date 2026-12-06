# Ba nhà mạng tự động thích ứng

**Tiếng Việt** | [简体中文](AUTO-CARRIERS.zh.md) | [English](AUTO-CARRIERS.en.md) · [Windows](WINDOWS-EXE.md) · [macOS](MACOS.md)

> **Ghi chú cập nhật từ r42 trở đi**: hiện đã mở toàn bộ **16 mẫu trong danh mục** của Q10, Q20 Classic, Passport, P'9983 cùng 12 dải số mạng gốc của ba nhà mạng di động／Unicom／Telecom (bao gồm dải `0.xml` fallback của nhà sản xuất gốc và phương án giữ lại provider sau khi khởi động lại), xem [ma trận mẫu máy và nhà mạng](../materials/compatibility-matrix.json). **Từ r59/r60 trở đi** còn cung cấp thêm thư viện tham khảo ngoại tuyến cho các nhà mạng ngoài `460` ở nước ngoài dựa trên AOSP công khai (Apache-2.0 Schema 2, 297 mục) cùng lối vào thử nghiệm tùy chỉnh (trang desktop, trang gốc trên điện thoại, `tools/overseas_carrier.py` và `tools/ai_skill.py overseas`); mọi mục nước ngoài đều được ghi chú trung thực là `untested`, và SIM `460-*` tại Trung Quốc đại lục giữ nguyên không hồi quy, byte không đổi. **Trong lúc gọi điện, không vào hoặc chuyển đổi "Cài đặt → Mạng và kết nối → Mạng di động"**, để tránh hệ thống cấu hình lại trạng thái vô tuyến gây rớt cuộc gọi. Phần dưới giữ lại giải thích về đường cơ sở lịch sử r14.

Đường cơ sở lịch sử (**0.5.0-r14**): Windows và Mac dùng chung một quy trình cài đặt và cùng một payload trên điện thoại; cấu hình được tạo theo SIM hiện tại khi điện thoại khởi động bình thường, sau đó tắt máy đổi SIM không cần máy tính hay flash lại. Các mô tả nghiệm thu cũ hơn dưới đây nên đọc kết hợp với ma trận mới nhất và hồ sơ thực máy của từng mẫu.

## Phạm vi và nghiệm thu hiện tại

Phạm vi là **SQN100-3, SQC100-2, SQW100-4, OS 10.3.3.3216**, tuyến USIM không ISIM của di động **460-00**, Unicom **460-01**, Telecom **460-11**. Cần mẫu máy tương ứng đã Root, SSH đáng tin và dịch vụ nhà mạng khả dụng. Lối vào tự động thích ứng không thực hiện lần flash Root đầu tiên.

Hiện **9/9** tổ hợp đã qua nghiệm thu chức năng:

Bảng dưới là bản ghi thoại, đổi SIM và hiển thị của r7/r8, không bao gồm nghiệm thu SMS. Cấu hình PS SMS của r14 và [khắc phục liên kết ACK gốc của MT](SMS-ACK-NATIVE.md) đã hoàn tất kiểm tra SMS ngắn, SMS dài, SMS độc lập cùng nội dung và quan sát phần đuôi trên SQC100-2/Unicom, SQW100-4/di động; xem [bản ghi SMS của hai tổ hợp](../materials/sms-device-validation-2026-11-01.json). Bảy tổ hợp còn lại vẫn chờ xác minh hành vi SMS, không thể suy từ điểm gọi chung ra kết luận tất cả đều qua.

| Mẫu máy | Di động | Unicom | Telecom |
| --- | --- | --- | --- |
| Q10 SQN100-3 | Qua (r7) | Qua (r7) | Qua (r8) |
| Q20 SQC100-2 | Qua (r7) | Qua (r8) | Qua (r7) |
| Passport SQW100-4 | Qua (r8) | Qua (r7) | Qua (r7) |

[Bản ghi nghiệm thu có cấu trúc](../materials/unified-carrier-acceptance.json) ghi rõ phiên bản payload thực tế, trạng thái khởi động bình thường, rút USB, đổi SIM và bằng chứng cuộc gọi của từng mục. Cuộc gọi của SIM hiện tại sau khi cài đặt và việc đổi SIM không cần máy tính được ghi riêng. Việc kiểm tra đổi SIM do chủ máy kiểm tra thời gian bắt máy, âm thanh hai chiều, cuộc gọi đi đầu tiên và LTE suốt cuộc gọi; sau khi gắn lại thì đối chiếu SIM, cấu hình và tiến trình gốc của lần khởi động hiện tại. Nhật ký vòng tròn trên điện thoại có thể chỉ còn đoạn tín hiệu cuối; bản ghi SIP hai chiều đầy đủ và cuộc gọi đã được chủ máy xác nhận được ghi riêng. Ảnh chụp nhanh LTE một lần sau cuộc gọi không đại diện cho việc lấy mẫu liên tục suốt cuộc gọi.

r14 đã bổ sung lần Root đầu tiên trên Mac chip Apple/SQC100-2 và bản ghi kết nối sau đó, xem [bản ghi lần Root đầu tiên](../materials/root-workflow-validation-2026-11-01.json). Quy trình GUI lần đầu đầy đủ, thực máy Intel, các biến thể phần cứng khác, hệ thống, MNC, loại SIM, khu vực, roaming và độ ổn định dài hạn vẫn chờ xác minh; tự kiểm phần mềm, chữ ký hay công chứng không thay thế được các nghiệm thu thực máy này.

## Cài đặt lần đầu và đổi SIM sau này

1. Kết nối bằng USB và mở khóa một điện thoại mục tiêu đã Root, chọn cấu hình kết nối đáng tin của nó, vào "Ba nhà mạng tự động thích ứng", đối chiếu đúng mẫu máy và SIM hiện tại.
2. Nhấn "Sao lưu và cài đặt tự động thích ứng". Chương trình lưu và tải xuống để kiểm tra cấu hình vào mạng gốc và lối vào khởi động cũ, rồi di chuyển trình quản lý cũ. Bản sao lưu gốc và payload cũ được giữ lại.
3. Khởi động lại bình thường bằng menu nguồn của điện thoại, mở khóa rồi chờ khoảng 3–5 phút, nhấn "Đã khởi động lại, kiểm tra lại". Chương trình xác nhận nhà mạng, đăng ký IMS và LTE của lần khởi động này rồi hiển thị "Đăng ký lần khởi động này thành công, vui lòng nghiệm thu cuộc gọi", sau đó rút USB để kiểm tra cuộc gọi đến, cuộc gọi đi và âm thanh hai chiều bằng trình quay số hệ thống.
4. Về sau, tắt máy bình thường trước, rồi thay SIM và khởi động bình thường. Cấu hình do điện thoại tự chọn; cắm nóng SIM không thuộc quy trình đã nghiệm thu.
5. Passport sau khi đổi chiến lược vào mạng giữa di động／Telecom Trung Quốc và Unicom Trung Quốc thì chờ khoảng 5 phút trước, rồi khởi động lại bình thường một lần, để baseband áp dụng chiến lược đã lưu khi khởi động. Chế độ máy bay không thay thế được việc khởi động lại bình thường.

Cửa sổ chính trên Windows và Mac cùng cửa sổ "Ba nhà mạng tự động thích ứng" sẽ hiển thị giai đoạn này là "Cần khởi động lại bình thường thêm một lần, quá trình thích ứng chưa hoàn tất", giải thích lý do và giữ nút "Đã khởi động lại, kiểm tra lại". Khi còn đang tự khởi động thì hiển thị trạng thái chờ, không yêu cầu khởi động lại liên tục; chỉ khi đăng ký và LTE của lần khởi động này đều được xác nhận mới hiển thị thành công. Khi khởi động lại làm ngắt kết nối dữ liệu USB, có thể nhấn "Kiểm tra lại kết nối"; mở lại chương trình cũng sẽ tiếp tục quy trình theo trạng thái hiện tại của điện thoại, không cần cài đặt lại. Sau khi cập nhật file, nếu tự khởi động vẫn tắt, chương trình sẽ nhắc trước "Bật tự động thích ứng".

## Hiển thị số máy

r8 mở rộng phần hiển thị số máy vốn đã dùng trên Q20 sang Q10 và Passport. Số chỉ lấy từ kết quả xác thực IMS REGISTER 200 của lần khởi động hiện tại, tiến trình gốc hiện tại, SIM hiện tại, rồi ghi vào bộ nhớ đệm hiển thị số của trình quay số; bản ghi SIM, danh tính cuộc gọi và cài đặt vô tuyến không bị chức năng này ghi đè.

Khi không có số xác thực duy nhất thì giữ nguyên trạng thái hiển thị hiện tại. Giá trị số độc lập đã có sẽ được giữ; số SIM cũ do dịch vụ tự điền sẽ không bị coi là giá trị khôi phục gốc của SIM mới sau khi đổi SIM. Nếu quá trình ghi bị gián đoạn thì giữ nguyên giá trị gốc, và tiếp tục hoặc khôi phục trên cùng SIM trong cùng lần khởi động. Số thật chỉ lưu trong trạng thái riêng tư trên điện thoại, phần kiểm tra trên desktop chỉ báo có khớp hay không và có trống hay không. Số đúng, tên nhà mạng hay biểu tượng 4G đều cần nghiệm thu riêng với kết quả cuộc gọi thực tế.

## Nâng cấp và dừng dùng

Điện thoại đã cài payload cũ đã nhận diện có thể kiểm tra cập nhật. Sau khi dừng trình quản lý cũ và khôi phục cài đặt, khởi động lại bình thường trước để xóa thành phần chạy cũ, rồi cài đặt, kiểm tra và bật bản mới; sau đó khởi động lại bình thường để chạy bản mới. Chương trình sao lưu file Python cũ và tải xuống để kiểm tra, cuối cùng mới nộp danh sách payload mới. IMS gốc mỗi lần khởi động bình thường chỉ chạy một lần, provider mã hóa phần mềm được giữ lại tới khi khởi động lại bình thường.

Sau khi dừng tự động thích ứng, có thể bật lại trong cùng cửa sổ, chờ khôi phục xong rồi khởi động lại bình thường. Giao diện chính ưu tiên nhận diện dịch vụ thống nhất, tránh kích hoạt lại quá trình thích ứng độc lập trước khi di chuyển. Cuộc gọi đang diễn ra, file gốc không xác định, không có biên nhận sao lưu hợp lệ hay thay đổi cấu hình độc lập sẽ chặn các thao tác ghi liên quan.

Bản sửa Q10 di động giữ mạng liên tục của r7 được dùng tiếp sang r8; thay đổi code trên điện thoại của r8 chỉ giới hạn ở hiển thị số, khôi phục và hỗ trợ cập nhật, chiến lược vào mạng và engine IMS giữ nguyên nội dung của r7. Cuộc gọi ngắn và quan sát giữ mạng khoảng 20 phút đã có không đại diện cho nghiệm thu độ ổn định dài hạn.
