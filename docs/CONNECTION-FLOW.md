# Kết nối điện thoại: kịch bản sử dụng và phương án triển khai

Phương án này áp dụng cho giao diện desktop dùng chung của Windows và Mac. Người dùng thông thường bắt đầu từ "Kết nối điện thoại"; đường dẫn cấu hình SSH và alias nằm ở "Thêm → Cài đặt kết nối nâng cao". Giao thức, quyền và kiểm chứng danh tính phía điện thoại giữ nguyên ràng buộc cũ.

## Căn cứ đánh giá

Ứng dụng xử lý riêng lịch sử và trạng thái điện thoại. Lần đầu mở ứng dụng không có nghĩa điện thoại chưa Root; đóng rồi mở lại không có nghĩa điện thoại vẫn online. Việc nhận diện USB, khả năng tới mạng, danh tính điện thoại, ủy quyền đăng nhập, Root hợp lệ, cài đặt VoLTE và đăng ký được lấy chứng cứ riêng. Trạng thái chưa kiểm chứng hiển thị "Chờ xác nhận", không suy ra "chưa Root" từ lỗi kết nối.

Chỉ khi kiểm tra Root hợp lệ thực tế đạt, mới lưu kết nối thành công. Khi mở ứng dụng, chỉ kiểm tra lại một lần đối với lần kết nối thành công trước; không tự cài đặt, bật/tắt dịch vụ, tải xuống, ủy quyền hay flash; nếu thất bại thì giữ bản ghi, để người dùng thử lại hoặc khôi phục.

## Kịch bản và bước tiếp theo

| Kịch bản | Ứng dụng thể hiện | Bước tiếp theo của người dùng |
| --- | --- | --- |
| Lần đầu sử dụng, chưa rõ đã Root chưa | Trang chính hiện kết nối điện thoại; mở kiểm tra kết nối thống nhất | Cắm dây, mở khóa, nhấn kết nối |
| Lần đầu sử dụng, đã có tài liệu kết nối trên máy | Tìm trong thư mục cá nhân của ứng dụng và vị trí đã biết trước, kiểm chứng rồi chọn dùng | Kiểm chứng xong thì tiếp tục kiểm tra VoLTE |
| Đóng rồi mở lại, từng kết nối thành công | Tự kiểm tra lại một lần; kết quả trước đó không mở khóa trước nút cài đặt | Đã kết nối thì tiếp tục, chưa kết nối thì xử lý nguyên nhân cụ thể |
| Mở lại khi điện thoại chưa cắm hoặc vẫn đang khởi động | Giữ kết nối hiện có, nhắc thử lại và trợ giúp kết nối | Cắm điện thoại hoặc chờ khởi động xong rồi thử lại |
| Cấu hình gốc bị di chuyển hoặc xóa | Giữ tham chiếu gốc, báo rõ tài liệu không dùng được | Chọn thư mục gốc, hoặc ủy quyền lại từ điện thoại |
| Đã Root, chỉ còn thư mục flash trước đây | Nhận diện khóa riêng đăng nhập thường gặp và bản ghi danh tính điện thoại | Xác nhận nguồn tài liệu rồi kiểm chứng |
| Chuyển tài liệu Windows sang Mac, hoặc ngược lại | Dựng lại đường dẫn máy hiện tại theo khóa và bản ghi danh tính có được | Chọn thư mục tài liệu, không cần sửa đường dẫn cũ |
| Tìm thấy nhiều bộ tài liệu khác nhau | Không đoán chọn theo thời gian sửa hay thứ tự thư mục | Chọn thư mục con tương ứng với điện thoại hiện tại |
| Chỉ có khóa riêng, thiếu danh tính điện thoại tin cậy | Hiện rõ mục còn thiếu | Bổ sung bản ghi tin cậy gốc, hoặc ủy quyền lại từ điện thoại |
| Đã Root, không còn tài liệu cũ nào | Giải thích trước điều kiện ủy quyền phía điện thoại | Khi có terminal Root hợp lệ thì vào ủy quyền ba bước |
| Không có tài liệu, cũng không có terminal Root hợp lệ | Nói rõ không thể thiết lập ủy quyền trực tiếp | Lấy lại tài liệu gốc hoặc khôi phục quyền truy cập bằng công cụ Root gốc |
| Đóng ứng dụng giữa chừng khi điện thoại đang ủy quyền | Giữ khóa riêng trên máy, số hiệu yêu cầu và bước đã xác nhận | Tiếp tục yêu cầu gốc; nhiều yêu cầu thì chọn theo số hiệu |
| Điện thoại đã tạo kết quả, nhưng ứng dụng trên máy đã mở lại | Có thể nhập trực tiếp kết quả cùng số hiệu, đối chiếu khóa riêng trên máy | Xác nhận nguồn rồi kiểm chứng kết nối |
| Người dùng xác nhận điện thoại chưa Root | Mở riêng phần chuẩn bị lần đầu; việc flash thực tế vẫn cần xác nhận đầy đủ | Đối chiếu mẫu máy được hỗ trợ và sao lưu, rồi chuẩn bị theo hướng dẫn |
| Image Root đã chuẩn bị, ứng dụng đóng rồi mở lại | Liệt kê bản ghi chuẩn bị; chọn xong kiểm chứng lại image | Xác nhận lại sao lưu và các điều kiện; không tự flash |
| Flash xong, chờ khởi động lần đầu | Khôi phục bản ghi chuẩn bị rồi chuyển sang kiểm tra kết nối | Hoàn tất cài đặt điện thoại, khởi động Root, rồi kiểm chứng |
| Flash bị gián đoạn hoặc kết quả không chắc chắn | Giữ nhật ký và khóa, không tự flash lại | Đối chiếu hiện trường và bản ghi flash trước |
| Khóa bị điện thoại từ chối | Nói rõ ủy quyền của máy hiện tại không được chấp nhận | Nhập tài liệu gốc hoặc ủy quyền lại từ điện thoại |
| Danh tính điện thoại khác với bản ghi | Giữ bản ghi danh tính gốc, yêu cầu đối chiếu rõ ràng | Xác nhận đổi máy/flash lại, cung cấp nguồn tin cậy mới |
| Đổi điện thoại hoặc máy này có nhiều kết nối cũ | Có thể chọn rõ tìm lại kết nối trên máy | Chỉ kết nối điện thoại mục tiêu, rồi kiểm chứng tài liệu khớp |
| Cắm cùng lúc nhiều điện thoại BlackBerry | Cổng kiểm tra thống nhất dừng trước bước xác thực | Chỉ giữ lại điện thoại hiện tại |
| Đã kết nối nhưng Root hợp lệ không dùng được | Hiện Root chờ xác nhận, không kết luận là chưa Root | Khôi phục Root hợp lệ bằng công cụ gốc rồi thử lại |
| VoLTE đã cài hoặc đang khởi động | Tiếp tục dùng logic kiểm tra trước và trạng thái dịch vụ ban đầu | Xem trạng thái, chờ đăng ký hoặc thực hiện thao tác đã cho phép |
| Rút dây cắm lại, hoặc đổi thẻ | Màn hình chính hiện ảnh chụp kiểm tra gần nhất, không cam kết đang online theo thời gian thực | Kiểm tra lại, thao tác trên thiết bị vẫn chịu ràng buộc kiểm tra trước và xác nhận ban đầu |

## Nhận diện thư mục và lưu trên máy

Quá trình quét chỉ giới hạn trong thư mục do người dùng chủ động chọn, kiểm tra tối đa 2.000 mục thư mục, 6 cấp thư mục con. Bỏ qua symbolic link, directory junction, kho phiên bản và thư mục phụ thuộc, không thực thi cấu hình SSH tìm thấy, không quét toàn ổ. Đường dẫn tuyệt đối Windows/Mac trong thư mục gốc không được dùng lại trực tiếp.

Hỗ trợ tên khóa đăng nhập RSA thường gặp, ứng viên định dạng PEM/key, cùng khóa công khai host RSA của điện thoại hoặc known_hosts có bản ghi địa chỉ USB trực tiếp. Chỉ khi tìm thấy đúng một bộ tài liệu mới đề xuất xác nhận và kiểm chứng; bản sao lưu cùng nội dung có thể khử trùng, còn nhiều bộ, thiếu mục, không đọc được hay vượt phạm vi đều yêu cầu xử lý rồi mới tiếp tục. Khóa riêng host của điện thoại không được dùng làm khóa riêng đăng nhập của máy tính.

Sau khi xác nhận nguồn, sao chép tài liệu đăng nhập vào thư mục cá nhân được bảo vệ của ứng dụng theo cơ chế khôi phục ban đầu, tạo cấu hình trên máy, rồi kiểm chứng nghiêm ngặt danh tính điện thoại và Root hợp lệ. Chỉ khi thành công mới ghi nhớ kết nối. File gốc không di chuyển, không ghi đè. Cấu hình SSH thủ công nâng cao giữ nguyên vị trí và hành vi tùy chỉnh, không tự di dời file phụ thuộc.

Thư mục flash thật có thể vừa chứa khóa vừa chứa nhiều file build. Khi gặp giới hạn quét, nhiều bộ tài liệu hay thư mục con không đọc được, người dùng có thể chọn rõ "Chỉ kiểm tra thư mục hiện tại" để quét lại chỉ file của thư mục đó, giao diện hiển thị phạm vi kiểm tra. Không tự lấy kết quả quét một phần làm tài liệu đầy đủ; tầng này vẫn phải thỏa khóa đăng nhập duy nhất, danh tính điện thoại tin cậy duy nhất và giới hạn số lượng. Người dùng không cần di dời tài liệu gốc.

## Tiến độ ủy quyền và khôi phục

Ba bước lần lượt là "Đưa file ủy quyền lên điện thoại", "Cho phép máy tính này kết nối trên điện thoại", "Lấy lại kết quả ủy quyền từ điện thoại". Tiến độ bước chỉ thể hiện thao tác người dùng đã làm, không tương đương xác minh quyền hay kết nối thành công. Đóng ứng dụng không xóa khóa đang chờ ghép nối; mở lại dùng số hiệu và khóa gốc, không tự tạo yêu cầu thay thế. Nhiều yêu cầu chưa xong phải chọn theo số hiệu file trên điện thoại. Sau khi kiểm chứng thành công sẽ đánh dấu yêu cầu này hoàn thành.

Khóa riêng của máy tính ở lại máy tính. Script trên điện thoại kiểm chứng Root hợp lệ và bố cục ủy quyền được hỗ trợ, chỉ khi nhập PAIR mới thêm ủy quyền; START vẫn là lựa chọn riêng. Kết quả phải khớp yêu cầu gốc của máy tính, nếu danh tính điện thoại hiện có khác thì từ chối ghi đè. Script điện thoại hiện có chưa được kiểm chứng trên máy thật với mọi gói Root một chạm của bên thứ ba, việc giao diện đơn giản hóa không mở rộng cam kết tương thích.

`/etc/ssh` và `/var/etc/ssh` của QNX có thể được filesystem ánh xạ thành cùng một đối tượng; script trên điện thoại kiểm chứng file trong cấu hình theo device number và inode thực tế, file có nội dung giống nhau nhưng thực tế khác nhau không thể thay thế nhau. Sau khi nâng cấp ứng dụng, quay lại bước đầu ủy quyền để lưu lại sẽ dùng script hiện tại, giữ nguyên số hiệu yêu cầu, khóa trên máy và tiến độ.

## Phạm vi kiểm chứng

Việc triển khai dùng giao diện Tk và logic Python dùng chung. Kiểm thử hồi quy kịch bản bao phủ lần đầu/mở lại, mất cấu hình, tài liệu mơ hồ, quét một phần, quyền chưa kiểm chứng, khôi phục ủy quyền, chặn nhiều thiết bị, trạng thái flash không chắc chắn và bố cục cửa sổ tối thiểu. Kiểm thử mô phỏng phản hồi thiết bị; đạt kiểm thử không có nghĩa lần này đã hoàn thành ủy quyền lại trên điện thoại hay nghiệm thu trên máy Mac thật. Root lần đầu vẫn lấy hướng dẫn theo nền tảng gốc và bảo vệ flash làm chuẩn.
