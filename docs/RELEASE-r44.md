# Desktop r44 / mobile 0.1.0.44: Kiểm tra máy mới cho các mẫu máy đã mở

2026-11-10. macOS vẫn dừng ở **v0.5.0-r43**, lần này không có gói cài Mac mới.

- Các mẫu máy đã mở nhưng không có đường di chuyển dịch vụ cũ chuyên dụng, chỉ khi toàn bộ thư mục dịch vụ cũ đã biết đều không tồn tại mới kiểm tra và cài đặt theo quy trình máy mới. Mẫu máy chưa biết, cùng bất kỳ tàn dư dịch vụ cũ đã biết nào, vẫn bị chặn. Không mượn thư mục khôi phục của mẫu máy khác.
- Dịch vụ nền r42/r43 đã phát hành vẫn nâng cấp theo kiểm tra gốc, giữ nguyên cơ chế sao lưu và khôi phục.
- Phiên bản mobile đồng bộ thành **0.1.0.44**. Trên SQC100-5, bước kiểm tra lúc chạy có chữ ký từng trả về "sẵn sàng bật VoLTE", chủ máy đã xác nhận giao diện đó. Điều này chỉ nói về trang kiểm tra, không phải nghiệm thu cuộc gọi, âm thanh, SMS hay dữ liệu.
- Gói cài Windows tiếp tục chứa bản sửa vẽ giao diện r43 và tái sử dụng bộ nhớ đệm chuẩn bị. Điện thoại đã dùng được không cần flash lại hay làm lại Root vì lần cập nhật này. Khi gặp lỗi kiểm tra máy mới, hãy cài 0.1.0.44.

Kết quả thực nghiệm lịch sử, chưa kiểm tra và vấn đề đã biết vẫn được giữ theo phiên bản gốc, đúng máy mẫu gốc. Build ngoại tuyến và kiểm tra tải xuống không phải nghiệm thu tính năng mới trên máy thật. EXE Windows vẫn chưa có chữ ký nhà phát hành Authenticode.
