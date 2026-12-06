# Toàn bộ mẫu máy và tiến độ thực nghiệm

Desktop r42 / mobile 0.1.0.43 mở cổng ba mạng cho toàn bộ mẫu máy trong danh mục. Desktop r44 / mobile 0.1.0.44 sửa bước kiểm tra máy mới cho mẫu máy đã mở khi không còn dịch vụ cũ; desktop r45 / mobile 0.1.0.45 thống nhất cấu hình tương thích tín hiệu SIP/SDP gọi đến ba mạng; desktop r46 / mobile 0.1.0.46 sửa lỗi tin nhắn gửi đi của China Telecom kẹt ở "Đang gửi" trên máy và tự thắp sáng biểu tượng BlackBerry ở góc trên bên phải trên thanh trạng thái sau khi đăng ký LTE VoLTE thành công (đã thực nghiệm trên thẻ Telecom SQC100-2); desktop r47 / mobile 0.1.0.47 bổ sung đầy đủ dải số Mobile (`460-00/02/04/07/08`), Unicom (`460-01/06/09`), Telecom (`460-03/05/11/12`) và dự phòng `0.xml` gốc, đồng thời sửa lỗi hồi quy gọi đến Telecom trên Passport không có tiếng sau khi nối máy (khôi phục `Omit200OkSdp=1`, giữ `EarlySdp=0`); desktop r48 / mobile 0.1.0.48 gia cố hậu tố 3GPP OI và hướng dẫn APN bearer mặc định của trạm gốc, mở rộng dự phòng tên nhà mạng ba mạng 12 dải số và bảo vệ ngoại lệ/thời gian chờ của QNX Python 3.2, đồng thời hoàn thiện nhắc lý do từ chối lần đầu và kiểm chứng tài sản BAR phía điện thoại. Trạng thái thực nghiệm không phải ngưỡng bật; vẫn phải thỏa điều kiện Root, file gốc, SIM, sao lưu và khôi phục. Bản ghi lịch sử trong bảng dưới lấy từ phiên bản và máy mẫu khác nhau, không có nghĩa toàn bộ mẫu máy đã được kiểm tra lại từng mục trên bản mới.

| Mẫu máy | Mobile | Unicom | Telecom |
| --- | --- | --- | --- |
| SQN100-1 | Về lý thuyết dùng thử được / chưa thực nghiệm | Về lý thuyết dùng thử được / chưa thực nghiệm | Về lý thuyết dùng thử được / chưa thực nghiệm |
| SQN100-2 | Về lý thuyết dùng thử được / chưa thực nghiệm | Về lý thuyết dùng thử được / chưa thực nghiệm | Về lý thuyết dùng thử được / chưa thực nghiệm |
| SQN100-3 | Thực nghiệm dùng được | Thực nghiệm dùng được | Thực nghiệm có vấn đề |
| SQN100-4 | Về lý thuyết dùng thử được / chưa thực nghiệm | Về lý thuyết dùng thử được / chưa thực nghiệm | Về lý thuyết dùng thử được / chưa thực nghiệm |
| SQN100-5 | Về lý thuyết dùng thử được / chưa thực nghiệm | Về lý thuyết dùng thử được / chưa thực nghiệm | Về lý thuyết dùng thử được / chưa thực nghiệm |
| SQC100-1 | Thực nghiệm dùng được | Thực nghiệm dùng được | Thực nghiệm dùng được |
| SQC100-2 | Thực nghiệm dùng được | Thực nghiệm dùng được | Thực nghiệm dùng được |
| SQC100-3 | Thực nghiệm dùng được | Thực nghiệm dùng được | Thực nghiệm dùng được |
| SQC100-4 | Thực nghiệm không đạt | Thực nghiệm không đạt | Thực nghiệm có vấn đề |
| SQC100-5 | Về lý thuyết dùng thử được / chưa thực nghiệm | Về lý thuyết dùng thử được / chưa thực nghiệm | Về lý thuyết dùng thử được / chưa thực nghiệm |
| SQW100-1 | Thực nghiệm dùng được | Thực nghiệm dùng được | Thực nghiệm có vấn đề |
| SQW100-2 | Về lý thuyết dùng thử được / chưa thực nghiệm | Về lý thuyết dùng thử được / chưa thực nghiệm | Về lý thuyết dùng thử được / chưa thực nghiệm |
| SQW100-3 | Về lý thuyết dùng thử được / chưa thực nghiệm | Về lý thuyết dùng thử được / chưa thực nghiệm | Về lý thuyết dùng thử được / chưa thực nghiệm |
| SQW100-4 | Thực nghiệm dùng được | Thực nghiệm dùng được | Thực nghiệm có vấn đề |
| SQK100-1 | Thực nghiệm dùng được | Thực nghiệm dùng được | Thực nghiệm dùng được |
| SQK100-2 | Về lý thuyết dùng thử được / chưa thực nghiệm | Về lý thuyết dùng thử được / chưa thực nghiệm | Về lý thuyết dùng thử được / chưa thực nghiệm |

Phạm vi dự án, vấn đề đã biết và nguồn của từng mẫu máy xem [bảng tương thích chung](../materials/compatibility-matrix.json), bản ghi khử trùng thủ công của từng máy xem [tiến độ thủ công](INTAKE-MANUAL-PROGRESS.md). SQW100-2 chưa có danh tính sản xuất đã kiểm chứng; SQK100-2 là mẫu máy chứng nhận chính thức, trong nước chưa có máy thật và công thức flash đầu đã kiểm chứng.

Ngày 2026-11-10 bổ sung một máy SQN100-3 / R085 / 10.3.3.3216: Telecom 460-11, mobile 0.1.0.43 / desktop engine r43 hoàn thành cài đặt và khởi động lại sau khi sửa đèn xanh, IMS đã đăng ký; chủ máy xác nhận gọi đến/gọi đi, âm thanh hai chiều, gửi/nhận SMS cơ bản và duyệt web bằng dữ liệu di động trong lúc gọi đều bình thường. Vấn đề Telecom lịch sử và các mục SMS chi tiết giữ nguyên giới hạn cũ, các mục HTTP/HTTPS và đếm SMS chưa xác nhận riêng; xem [tiến độ thủ công của máy này](INTAKE-MANUAL-PROGRESS.md).
