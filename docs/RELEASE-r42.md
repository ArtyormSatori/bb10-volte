# r42 / mobile 0.1.0.43

Bản này tích hợp mã local và phản hồi từ máy thu kể từ r21. Tất cả mẫu máy trong danh mục — Q10, Classic/Q20, Passport, P’9983 — đều được mở cho Mobile 460-00/07, Unicom 460-01, Telecom 460-11. Hiển thị theo đầy đủ hậu tố: đã thực nghiệm dùng được, đã thực nghiệm có vấn đề, đã thực nghiệm không qua và chưa thực nghiệm; việc mở lối vào không thay thế thực nghiệm. Kết quả ba mạng mới nhất trên SQC100-1 và SQK100-1 là do chủ máy báo cáo đã qua.

## Thay đổi

- Ghép nối máy tính trong ứng dụng chính, giữ nguyên ủy quyền cũ. Điện thoại đã Root dùng độc lập hằng ngày không cần ghép nối máy tính.
- Khôi phục tác vụ, nâng cấp dịch vụ cũ và xử lý đổi SIM ổn thỏa hơn; nhắc trạng thái sau khi khởi động và các thông báo cần xử lý.
- Khi kết nối ổn định, giảm kiểm tra và ghi lặp lại, dùng chờ sự kiện có giới hạn; không đo phần trăm cải thiện hao pin toàn máy, không tuyên bố hoàn toàn không tốn tài nguyên.
- Giữ lại bản sửa proxy CTNET của Telecom, liên kết ACK SMS và khôi phục một phần trạng thái SMS bận sau khởi động lạnh. Các kịch bản lỗi đã biết đã được sửa, không thể tuyên bố SMS trùng lặp đã biến mất trên mọi mẫu máy và mạng.
- Khi người dùng chủ động cài đặt/bật và xác nhận mạng di động đang tắt, sẽ bật mạng di động, đối chiếu biên nhận và kiểm tra lại SIM; quá trình quan sát nền không tự động bật/tắt mạng.

## Vấn đề còn tồn tại

Một số SMS của Telecom sau khi thực tế đã gửi đi vẫn hiển thị đang gửi, các tin sau có thể bị xếp hàng. SQW100-1 vẫn còn phản hồi nhận trùng tin; bản sửa trình duyệt Telecom trên Q10 chưa được kiểm thử lại trên mẫu máy đó; SQC100-4 lịch sử không qua nhập mạng Mobile/Unicom. Tất cả các trạng thái này vẫn cho phép dùng thử, chi tiết xem [Bảng tương thích](COMPATIBILITY.md). Root, file native khớp, danh tính SIM hiện tại và bản sao lưu khôi phục đầy đủ thuộc về điều kiện vận hành, không được bỏ qua chỉ vì đã mở mẫu máy.

## Phiên bản và kiểm tra

Kết quả thực nghiệm lịch sử được giữ theo phiên bản gốc. Kết quả kiểm thử ngoại tuyến, tự kiểm tra trong gói, chữ ký và băm tải xuống của bản này xem tại materials/open-model-release-validation-2026-11-08.json (được tạo khi hoàn tất phát hành); không coi kiểm thử ngoại tuyến là nghiệm thu phần cứng nguyên gói cho phiên bản mới. Windows không dùng Authenticode; BAR là gói native ở chế độ development. Giữ lại toàn bộ vân tay nâng cấp tải trọng cũ đã biết và cơ chế sao lưu khôi phục.
