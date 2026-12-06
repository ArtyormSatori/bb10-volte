# r50 / bản điện thoại 0.1.0.50

- Khi bàn giao lúc khởi động gặp hết thời gian chờ thăm dò gốc tạm thời, sẽ lấy lại bằng chứng. Nếu dịch vụ nền chưa khởi động trong lần khởi động này, có thể thử kết nối lại sau khi kiểm tra.
- Tác vụ cài đặt trên điện thoại bị gián đoạn có thể kiểm tra biên nhận rồi tiếp tục. Bản mới có thể lưu trữ các giao dịch chuẩn bị cũ đã kiểm tra mà không sửa cấu hình hệ thống; giao dịch đã bắt đầu ghi sẽ tiếp tục đối chiếu tải trọng gốc và sao lưu gốc.
- Trước khi ghi cấu hình nhà mạng DCA, lưu bản ghi giao dịch theo từng tệp. Có thể khôi phục phần ghi từng phần đã có bản ghi, đồng thời giữ lại hiện trường xung đột không xác định được chủ sở hữu.

## Nâng cấp và kiểm tra

Cập nhật Windows và bản điện thoại. macOS đóng băng ở v0.5.0-r43. Dịch vụ nền hiện có sẽ tạm dừng và cập nhật theo kết quả kiểm tra hai đầu, giữ nguyên sao lưu gốc. Khởi động lại bình thường vẫn dùng để giải phóng tài nguyên gốc đã tải trong lần khởi động này, và dùng cho việc chuyển đổi chính sách vào mạng được chỉ định trên Passport.

Nếu bản điện thoại cũ bị kẹt ở trạng thái "kết quả thao tác lần trước chưa rõ" và không mở được cập nhật trong ứng dụng, có thể dùng trình cài đặt Windows r50 để cập nhật BAR điện thoại trước, rồi mở lại tác vụ cũ và chọn "Kiểm tra và tiếp tục".

Bản cũ ghi từng phần có thể không đủ bản ghi theo từng tệp. Khi gặp xung đột cấu hình, giữ lại bản gốc và báo cáo. Tiêm lỗi ngoại tuyến bao phủ thăm dò lúc khởi động, ghi từng phần và giao dịch cài đặt; nguyên nhân cụ thể trên thiết bị người dùng và kết quả máy thật của phiên bản mới vẫn chờ kiểm tra.
