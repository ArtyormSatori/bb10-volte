# Kết nối máy tính trong ứng dụng trên điện thoại

Bản candidate nội bộ desktop r32 / mobile 0.1.0.33 cung cấp cổng ủy quyền máy tính tùy chọn. Chỉ dùng VoLTE trên điện thoại thì không cần ghép nối; chỉ cần khi lần đầu dùng bản desktop, đổi máy tính hoặc ủy quyền cũ bị mất. Điện thoại phải đã có Root khả dụng; ứng dụng không lấy Root thay cho hệ thống gốc. Trạng thái cài đặt và nghiệm thu trên máy thật xem tại [SQW100-4 lần kiểm tra lại này](SQW100-4-RETEST-2026-11-07.md).

1. Tạo tài liệu ghép nối trên trang khôi phục kết nối của bản desktop, xuất `bb10-pair-…-request.json`, sao chép vào bộ nhớ trong Downloads của điện thoại. Khóa riêng vẫn ở trên máy tính.
2. Mở **BB10 VoLTE → Quản lý & khôi phục → Kết nối máy tính** trên điện thoại, nhấn **Đọc yêu cầu trong Downloads**; nếu có nhiều yêu cầu, dùng nút chọn để chọn đúng file lần này. Đối chiếu dấu vân tay máy tính trên trang với bản desktop, rồi nhấn **Ủy quyền máy tính này**.
3. Sao chép `bb10-pair-…-result.json` mà điện thoại báo lại về máy tính, rồi nhập vào bản desktop. Bản desktop đối chiếu yêu cầu, khóa công khai của máy tính và khóa công khai host của điện thoại, rồi xác minh SSH và Root; nếu đạt thì tiếp tục nhiệm vụ ban đầu.

File yêu cầu chỉ chứa khóa công khai và số hiệu yêu cầu, không chứa mật khẩu hay khóa riêng. Điện thoại dùng chương trình cố định tích hợp sẵn trong ứng dụng để xử lý yêu cầu, giữ lại ủy quyền cũ và sao lưu. Khi SSH chưa chạy, chỉ tạm khởi động dịch vụ USB trong trường hợp cấu hình hiện có cho phép; không sửa đổi công tắc khởi động. Nếu trang báo ủy quyền đã lưu nhưng dịch vụ chưa khởi động, dùng công cụ Root hiện có để bật USB SSH, rồi để bản desktop xác minh.

Chỉ dùng được cổng này sau khi đã cài ứng dụng chính. Khi chưa cài ứng dụng chính, có thể dùng trình cài đặt BAR gốc hiện có, hoặc các bước dự phòng bằng terminal mà bản desktop vẫn giữ. Ứng dụng "ghép nối máy tính" độc lập bản cũ là công cụ hỗ trợ cho trường hợp riêng, không phải thành phần bắt buộc cho mọi người dùng. Không nhập yêu cầu máy tính từ nguồn không rõ.
