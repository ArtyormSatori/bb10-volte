# Windows r63 và bản điện thoại 0.2.5.0

- Trình thu thập gói phản hồi không còn đọc văn bản biểu ngữ đang ở trạng thái ẩn (ví dụ gợi ý "tạm dừng ghi firmware" khi chưa kích hoạt), `SetupWizard` và `FirmwareDialog` khi chưa khóa sẽ đồng bộ xóa sạch văn bản của nhãn đó, tránh gây hiểu lầm khi khắc phục sự cố.
- Khi cài đặt trình điều khiển Windows dừng vì tiến trình xung đột (ví dụ `nginx`, `RimDeviceManager`, `PeerManager`, `tunmgr`), thanh trạng thái hiển thị trực tiếp tên tiến trình xung đột cụ thể, đồng thời trang "Trình điều khiển Windows" bổ sung gợi ý đóng chương trình xung đột trước khi cài đặt.
- Khi USB đã kết nối nhưng chưa nhận diện được mẫu máy, bản ghi dò USB cục bộ ghi lại mã lý do đã ẩn thông tin nhạy cảm (`discovery_reason`, ví dụ `no_link_local_30`, `http_401`, `http_403`, `timeout`, `connection_refused`, `multiple_usb_links`), nêu rõ hướng xử lý trong kiểm tra kết nối và gói phản hồi, đồng thời giải thích có thể rút cáp rồi chọn mẫu máy thủ công để tải firmware ngoại tuyến trước.

Bản điện thoại vẫn là 0.2.5.0, không có tải trọng điện thoại mới. Tải xuống macOS tiếp tục cố định ở bản đóng băng r43. Bản này không có nghiệm thu mới về gọi, nhắn tin hay dữ liệu.
