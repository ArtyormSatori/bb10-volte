# Phản hồi vấn đề

Cuối mỗi bước chính đều có **Gặp vấn đề / Phản hồi** và **Xem hướng dẫn bằng hình ảnh của bước này**. Có thể mở phản hồi khi kết nối, cài driver, Root lần đầu, nâng cấp hệ thống, cài ứng dụng trên điện thoại, cài đặt ba mạng, kiểm tra sau khởi động lại, nghiệm thu cuộc gọi và khôi phục; cũng có thể dùng trong khi thao tác đang chạy.

1. Nhấn phản hồi, bổ sung vị trí bị kẹt và kết quả vốn mong thấy.
2. Xem trước bản đã khử nhạy cảm, rồi nhấn **Lưu gói phản hồi**. Cũng có thể sao chép bản tóm tắt ngắn.
3. Kiểm tra file ZIP rồi gửi cho nhà phát triển qua kênh liên hệ ban đầu hoặc `octoooo@octoooo.com`. Ứng dụng không tự động tải lên hay gửi.

Gói phản hồi gồm `feedback.json`, `timeline.txt`, `README.txt`: bước hiện tại, phiên bản desktop và nền tảng, thứ tự thao tác gần đây, mã lỗi, kết quả kiểm tra được phép xuất, ràng buộc mẫu máy candidate và tóm tắt kiểm chứng của sáu file gốc, văn bản trạng thái hiện tại, cùng trích đoạn đã khử nhạy cảm khi Root build hoặc flash/driver thất bại nếu có. Lần thử lại thành công không ghi đè lỗi trước đó. Nhật ký được lưu khi sự kiện xảy ra; sau khi khởi động lại ứng dụng vẫn có thể mang theo phiên trước.

Lịch sử chỉ bao gồm 5 phiên ứng dụng gần nhất có bản ghi kể từ khi cài tính năng này, mỗi phiên tối đa 400 mục, vượt quá sẽ đánh dấu `truncated`. Đây không phải kho lưu trữ toàn bộ nhật ký, không thể truy vết lỗi của phiên bản cũ chưa được ghi. Khi đĩa không ghi được sẽ hiện thông báo và cho phép xuất bản ghi trong bộ nhớ của lần này.

Bản ghi được lọc theo danh sách trắng trường và khử nhạy cảm trước, rồi mới ghi vào `feedback/` trong thư mục riêng của ứng dụng. Quá trình xuất không duyệt toàn bộ thư mục riêng, không bao gồm cấu hình SSH, khóa riêng, mật khẩu, số điện thoại, bản sao lưu điện thoại, SIP gốc hay nhật ký liên lạc của điện thoại. Việc định vị lỗi bất thường chỉ ghi loại và tên file/mã dòng, không ghi biến cục bộ. Root build chỉ trích các dòng lỗi ở cuối `root-build.log` của lần này rồi khử nhạy cảm. Phần mô tả tự nhập vẫn cần tự kiểm tra; đừng điền mật khẩu hay số điện thoại.

Phiên bản này ưu tiên gói phản hồi lưu được offline: không cần tài khoản hay máy chủ phản hồi, khi lỗi không phụ thuộc mạng, và để người dùng tự quyết định chia sẻ nội dung nào. Sau này nếu thêm hộp thư đám mây, nên đặt thao tác gửi rõ ràng riêng sau bước xem trước, đồng thời nêu rõ vị trí nhận và kết quả.

r15 đã có cổng phản hồi, hướng dẫn bằng hình ảnh và video trên trang web chính thức tương ứng với thao tác. Khi bản cũ r14 chưa có cổng phản hồi mới, dùng **Thêm → Xuất báo cáo kiểm tra** và bổ sung bước bị lỗi; báo cáo cũ chủ yếu là ảnh chụp kiểm tra tại thời điểm đó.

Cách triển khai và kiểm chứng xem [feedback.py](../tools/feedback.py), [feedback_gui.py](../tools/feedback_gui.py) và [test_feedback.py](../tests/test_feedback.py). Video và phương pháp quay lại xem [Hướng dẫn ghi hình lần đầu sử dụng](recordings/FIRST-USE-RECORDING.md).
