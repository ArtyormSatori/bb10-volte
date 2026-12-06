# Độ tin cậy kích hoạt, khôi phục foreground và chờ nền

2026-11-08: candidate local desktop r36 / mobile 0.1.0.37, preview `idle1108`. Thứ tự ưu tiên: giữ dịch vụ gọi, khi cần xử lý thì hướng dẫn người dùng rõ ràng, giảm công việc nền vô nghĩa. Chưa cài lên điện thoại, chưa phát hành; không thể coi nghiệm thu cuộc gọi phiên bản cũ hay kiểm thử host là kết quả tiêu thụ điện và cuộc gọi trên máy thật của candidate này.

## Sử dụng bình thường

Giao diện điện thoại, nhiệm vụ cấu hình ngắn hạn, dịch vụ gọi thường trú là các tiến trình khác nhau. Giao diện điện thoại vào nền hay khóa màn hình thì dừng thăm dò; mỗi lần vào foreground yêu cầu sáng màn hình tối đa mười phút. Nhiệm vụ cấu hình thoát sau khi lưu kết quả. Tiến trình gốc thực sự cung cấp đăng ký IMS và cuộc gọi qua trình quay số hệ thống tiếp tục chạy; đóng giao diện điện thoại, thoát bản máy tính hay ngắt USB không yêu cầu nó thoát.

Trình quản lý giữ quyền sở hữu, khôi phục và phán đoán đổi thẻ của lần khởi động hiện tại. Thoát trực tiếp trình quản lý vừa mất các khả năng này, vừa khiến kiểm chứng sống còn hiện có của hai đầu không pass. Candidate này giữ trình quản lý, nhưng giảm khối lượng công việc khi ổn định:

| Tình huống | Hành vi của trình quản lý |
| --- | --- |
| Bắt đầu đăng ký | Giữ quan sát mỗi 3 giây, sau khi xác nhận liên tục 60 giây IMS, 200 OK, LTE và radio ON thì kết thúc quan sát nhanh |
| Kết nối ổn định | Dùng đăng ký PPS chỉ đọc để chờ thay đổi trạng thái liên quan; trong lúc chờ cứ mỗi 30 giây đối chiếu điều kiện dừng, tiến trình thoát và bảo vệ SIM, có thay đổi thì đánh thức sớm; mỗi 5 phút làm một lần kiểm tra đầy đủ và thu thập nhật ký/tài nguyên thuộc về |
| Đã kết nối rồi tạm mất mạng | Giao cho IMS gốc tự xử lý; trình quản lý chỉ quan sát ngắn hạn 60 giây, sau đó quay lại chờ; không cấu hình lại hay kéo IMS lên nữa |
| Chờ đăng ký lâu, radio tắt hay trạng thái không rõ | Quan sát nhanh ban đầu tối đa 120 giây, sau đó cũng giảm tần suất tương tự; không quét nhật ký mỗi 3 giây mãi |
| Đăng ký sự kiện không hỗ trợ, hỏng, EOF hay báo lặp cùng giá trị | Đóng nhóm mô tả quan sát này, quay về quan sát mỗi 30 giây; không khởi động lại hay khôi phục IMS |
| Dừng sau khi dừng thủ công hay xác định đổi thẻ | Vẫn đi theo quy trình khôi phục đã được bảo vệ hiện có; trạng thái chờ quan sát điều kiện dừng mỗi 30 giây một lần, vẫn trong ngân sách khôi phục 180 giây gốc |

Lọc sự kiện chỉ quan tâm các trường liên quan IMS, radio và SIM. Cách mở chỉ đọc, không tạo hay phát hành đối tượng PPS; khi đóng trình quản lý thì giải phóng mô tả. Dùng full mode để tránh tích lũy hàng đợi delta cho mỗi sự kiện. Cơ chế dựa theo [Mô tả kiến trúc QNX PPS 6.5](https://qnx.com/developers/docs/6.5.0SP1.update/com.qnx.doc.neutrino_sys_arch/pps.html) và [Mô tả chờ mô tả file QNX](https://get.qnx.com/developers/docs/7.0.0/com.qnx.doc.pps.developer/topic/subscribe_notification_filedescriptor.html). Hành vi lọc/thông báo thực tế trên BB10 vẫn cần xác nhận trên máy thật, đường quay lại giữ nguyên.

File trạng thái chỉ ghi khi trạng thái thay đổi hay file thiếu, không còn ghi đè định kỳ cùng heartbeat. Kết quả hiển thị phụ cũng chỉ lưu khi nội dung thay đổi. "Đã kết nối" của hai đầu tiếp tục đọc lần khởi động hiện tại, tiến trình quản lý/gốc, SIM và trạng thái hệ thống thời gian thực, không coi timestamp của file trạng thái cũ là bằng chứng sống còn.

## Không coi trạng thái chưa biết là căn cứ dừng

Phiên bản cũ có thể dừng dịch vụ sau khi thông tin SIM thiếu liên tục 30 giây; bất thường khi giám sát, nhật ký hay lưu trạng thái cũng có thể vào nhánh khôi phục cấu hình. Candidate này loại bỏ hai đường phán đoán sai này:

- SIM tạm chưa sẵn sàng, bị khóa, trường danh tính xung đột hay đọc lỗi, đều giữ IMS đang chạy. Chờ bao lâu cũng không vì vậy mà suy ra đổi thẻ.
- Chỉ khi digest thẻ cũ hợp lệ, danh tính READY của thẻ mới hợp lệ và khác, đọc lại nhất quán, hai lần xác nhận cuộc gọi đang rảnh, mới xem xét xử lý đổi thẻ. Sau khi gửi nhắc vẫn đối chiếu lại thẻ và cuộc gọi rảnh, tránh tiếp tục dừng sau khi cuộc gọi bắt đầu trong lúc thông báo.
- Giám sát đọc, thu thập nhật ký, hiển thị phụ hay lưu file trạng thái lỗi, không dừng, khởi động lại hay cấu hình lại IMS gốc đang chạy.
- Lần cấu hình đầu lỗi vẫn giữ logic khôi phục hiện có; dừng tường minh, đổi thẻ thật, tắt máy bình thường và IMS gốc tự thoát vẫn xử lý riêng. Điều này không cam kết nhà mạng hay radio không bao giờ rớt mạng.

## Nhắc nhở và tiếp tục thủ công

Nhắc đổi thẻ đã xác định trong cùng lần khởi động hướng dẫn khởi động lại bình thường; sau khi khởi động lại do đổi thẻ thì nhắc mở ứng dụng xem trạng thái hiện tại. Điện thoại và desktop đều cung cấp bước đổi thẻ rõ ràng: khởi động lại bình thường và mở khóa → kiểm tra trạng thái thủ công → tiếp tục theo kết quả kiểm tra lần này. Chúng không biến "kiểm tra trạng thái" thành cài lại, bật lặp hay khởi động lại tự động.

Ngưỡng thông báo kiềm chế hiện có giữ nguyên: chỉ cấu hình lỗi đã biết và đã khôi phục, khôi phục chưa hoàn tất rõ ràng, rõ ràng cần khởi động lại và kết quả nhiệm vụ đã xác định mới có thể thông báo; tạm không có tín hiệu, đọc lỗi, SMS bận, phản hồi đăng ký không phải 200 đơn lẻ, việc thoát có thuộc tắt máy hay không chưa rõ vẫn giữ im lặng. Chưa biết không được hiển thị thành đã kích hoạt. Thông báo không ép giao diện lên foreground, không gửi lặp vì biên nhận không rõ.

Giá trị mặc định LTE-only, lối vào khôi phục đúng chế độ mạng gốc sau khi dừng, việc chấp nhận thiết bị hiện có và giới hạn một lần khởi động gốc mỗi lần khởi động giữ nguyên hành vi candidate gốc. Lần khởi động bình thường sau khi đổi thẻ sẽ thực hiện khởi tạo cần thiết theo thẻ hiện tại; khi cần khởi động lại thêm thì trạng thái rõ ràng sẽ hướng dẫn.

## Khởi động lại bình thường và gỡ cài đặt

Cùng SIM khởi động lại bình thường vẫn phải chạy các bước khởi động cần thiết: triển khai hiện tại dựa vào tiến trình gốc tạm được tái tạo sau khi khởi động, cấu hình đang chạy và nhà cung cấp mã hóa phần mềm. Bỏ qua các bước này không đảm bảo gọi được. Không cần mở giao diện vì việc này, sau khi xong thì vào chờ tần suất thấp.

Chỉ xóa biểu tượng ứng dụng / BAR trên điện thoại qua hệ thống, không bằng "dừng hoàn toàn và gỡ cài đặt" bên trong ứng dụng. Dịch vụ và lối vào lúc khởi động cài ngoài sandbox ứng dụng; theo bố cục code hiện có, xóa giao diện không chủ động gỡ chúng. Nhưng lần này chưa làm nghiệm thu trên máy thật "xóa BAR → khởi động lại bình thường → gọi điện", không coi suy luận này là bảo đảm đã kiểm chứng. Giữ giao diện để tiện kiểm tra, chẩn đoán và khôi phục sau khi nhận; nếu chỉ muốn giảm chi phí nền, đóng giao diện là đủ. Gỡ cài đặt đầy đủ bên trong ứng dụng sẽ khôi phục cấu hình, gỡ dịch vụ và lối vào, không thể giữ kích hoạt mà phương án này cung cấp.

## Ranh giới kiểm chứng

Kiểm thử host bao phủ: trạng thái ổn định/mất mạng/chưa biết, chờ lâu, đánh thức sự kiện PPS và timeout, EOF/đăng ký lỗi/bão giá trị giống nhau, đồng hồ quay ngược, lỗi ghi nhật ký và đĩa, đổi thẻ rõ ràng và không rõ ràng, hoãn dừng trong lúc gọi, hướng dẫn thủ công hai đầu, thông báo gốc và cổng nâng cấp. Kiểm thử dùng đồng hồ ảo, pipe POSIX thật hay fixture cô lập, không đọc ghi điện thoại.

Biên dịch QNX, kiểm chứng gói chữ ký, tự kiểm tra offline Windows và so sánh từng file nền của sản phẩm thật hai đầu ghi riêng. Còn chờ kiểm tra trên máy thật: chờ sự kiện có hiệu lực không, khóa màn hình rồi gọi đến gọi đi liên tục và âm thanh, chờ qua thay đổi mạng, đổi thẻ và khôi phục, khởi động bình thường, SMS/dữ liệu LTE-only, thông báo thật và đối chiếu điện lượng/CPU/bộ nhớ cùng điều kiện. Số liệu tiêu thụ điện và "hoàn toàn không chiếm tài nguyên" đều không có bằng chứng.

Bằng chứng local ở `research/mobile-idle-notices-20261108-followup/`; tóm tắt kiểm chứng công khai xem `materials/mobile-lifecycle-validation-2026-11-08.json`. Bản ghi kiểm chứng của r35/mobile36 cũ giữ nguyên, không ghi đè thành kết quả phiên bản mới.
