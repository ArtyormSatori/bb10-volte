# Chi phí nền, chế độ mạng và thông báo tiết chế trên bản mobile

Phương án ưu tiên độ tin cậy sau này cho r36/mobile37 xem [Độ tin cậy kích hoạt và chờ nền](MOBILE-LIFECYCLE-2026-11-08.md). Dưới đây giữ hành vi lịch sử của r35/mobile36; việc quan sát đầy đủ 30 giây, ghi đĩa lặp lại 60 giây và quét nhật ký đã được candidate sau điều chỉnh.

Candidate nội bộ 2026-11-07: mobile 0.1.0.36 / Windows r35-preview-idle1107. Dựa trên mã nguồn tương thích đã lưu của r34/mobile35; lần này không kết nối, flash, khởi động lại hay thay máy kiểm tra nền, cũng không phát hành. Phạm vi mẫu máy, hệ thống và nhà mạng hiện có giữ nguyên ranh giới bằng chứng. Nghiệm thu trên máy thật của candidate này vẫn chưa biết.

## Hành vi người dùng thấy được

- Mở hoặc quay lại foreground, giao diện giữ sáng màn hình tối đa 10 phút, rồi thả yêu cầu giữ sáng của ứng dụng, việc tắt màn hình thực tế do hệ thống tiếp quản. Không sửa thời gian tắt màn hình toàn cục. Làm mới tự động, phản hồi mạng và nhiệm vụ nền không gia hạn; khóa màn hình thủ công hoặc chuyển sang nền sẽ thả ngay. Mở khóa quay lại foreground sẽ bắt đầu một cửa sổ 10 phút mới.
- Chuyển sang nền hoặc khóa màn hình thì dừng thăm dò giao diện. Lần truy vấn nhiệm vụ khởi động lạnh, truy vấn thủ công và nhiệm vụ cấu hình cần hoàn thành ban đầu vẫn giữ. Giao diện không cần mở liên tục, IMS gốc của hệ thống tiếp tục xử lý đăng ký, cuộc gọi và thay đổi mạng.
- Lần kích hoạt đầu và khi chưa xác nhận ổn định thì giữ kiểm tra mỗi 3 giây. Sau khi liên tục 60 giây xác nhận IMS connected, REGISTER 200 OK, LTE và radio ON, trình quản lý quan sát mỗi 30 giây một lần; khi quan sát thấy mất kết nối hoặc thiếu thông tin thì quay lại 3 giây. Không thoát IMS để tiết kiệm pin, cũng không chủ động chuyển radio hay khởi động lại dịch vụ nhiều lần.
- Khi trạng thái không đổi, tối đa mỗi 60 giây cập nhật trạng thái bền một lần, thay đổi thì lưu ngay; kiểm tra trạng thái thủ công vẫn đọc trực tiếp trạng thái hệ thống hiện tại. Sau khi ổn định, việc thu thập bằng chứng nhật ký/tài nguyên giảm từ khoảng mỗi 30 giây xuống mỗi 60 giây, giữ lại vài lần đầu khi khởi động và lúc thoát.
- Khi bật nền mới, mặc định chỉ LTE. Chỉ đặt khi đã đạt điều kiện chờ, vân tay gốc, tài nguyên và khôi phục, đồng thời đối chiếu phản hồi giao diện và đọc lại hai lần. Mục "Khôi phục chế độ mạng gốc (tắt VoLTE)" trên trang quản lý vẫn dùng quy trình tắt/khôi phục cũ: ban đầu là tự động chọn thì khôi phục tự động chọn; ban đầu không phải chế độ tự động thì khôi phục đúng giá trị gốc thật của nó, không bịa ra một giá trị "tự động". Bật lại sẽ lại dùng chỉ LTE. Khi không có phủ sóng LTE thì không rơi về 2G/3G, không được tuyên bố cài đặt này đảm bảo gọi được trên mọi mạng.

## Chỉ thông báo kết quả đã biết

Ngưỡng "VoLTE đã kết nối" ban đầu không đổi. Thông báo mới dùng lại Hub và toast nhẹ không modal tự thu sau khoảng 1,5 giây, không đổ chuông, không gửi tin nhắn, không sửa cài đặt thông báo.

Nền chỉ cân nhắc kết quả đã kết thúc và cần người dùng thao tác khi lần khởi động này, SIM hiện tại, dịch vụ được bật, trình quản lý còn sống, radio ON, rõ ràng chưa kết nối và tiến trình gốc không chạy đều đã xác nhận: cấu hình đã xong nhưng cần khởi động lại bình thường, lỗi cấu hình đã biết và đã khôi phục xong, hoặc khôi phục rõ ràng chưa xong. Lỗi chưa biết, đang chờ SIM/LTE/IMS, đăng ký quá hạn, tin nhắn bận, SIP riêng lẻ không phải 200, tiến trình gốc thoát/tắt máy và đọc bằng chứng thất bại thì không suy ra kích hoạt thất bại.

Nền trong cùng một lần khởi động tối đa thử một thông báo cần xử lý; khi đã thông báo kết nối thành công thì chặn các nhắc nhở cần xử lý sau đó. Lần thử được lưu bền trước, biên nhận gửi không rõ cũng không thử lại. Thông báo thất bại sẽ không đi vào đường khôi phục hay khởi động lại của dịch vụ gọi.

Nhiệm vụ cấu hình độc lập trên điện thoại sau khi lưu "Đã xong bước này, cần khởi động lại" cũng có thể nhắc người dùng xem ứng dụng, bao phủ trường hợp giao diện đã đóng sau lần cài đầu. Chỉ lỗi xuất/đọc lại sao lưu rõ ràng mới được nhắc nhiệm vụ chưa xong; thao tác bị gián đoạn, kết quả gửi không rõ, nhiệm vụ khởi động cũ và nhiệm vụ chưa xong vẫn giữ im lặng. Cùng một nhiệm vụ trong cùng một lần khởi động tối đa thử một lần, việc thăm dò và mở lại ứng dụng sẽ không bật thêm. Nhắc này chỉ nói kết quả bước cấu hình, không tuyên bố kích hoạt hay nghiệm thu cuộc gọi đã đạt.

Bổ sung nhắc đổi thẻ ngày 2026-11-08: dùng kiểm tra đổi thẻ và quy trình lựa chọn khởi động đã có, không thêm watcher thường trú. Chỉ khi tóm tắt thẻ cũ đã lưu khác với định danh hợp lệ của hai trạng thái READY liên tiếp thì mới nhắc đổi thẻ. Trong cùng một lần khởi động, nhắc đổi thẻ sẽ khởi động lại bình thường; sau khi đổi thẻ đã khởi động lại bình thường thì nhắc mở ứng dụng xem trạng thái hiện tại, không tự kết luận còn cần khởi động lại nữa không. Nhà mạng không được hỗ trợ cũng có thể nhắc "xem trạng thái", nhưng không vì thế mà mở kích hoạt. Lần cài đầu chưa có bản ghi thẻ cũ, khởi động lại bình thường cùng thẻ, tạm thời không đọc được thẻ, xung đột định danh và đang gọi thì không bật. Mỗi lần khởi động chỉ thử một nhắc đổi thẻ, không lặp lại do nối lại hay biên nhận thông báo không rõ; nội dung thông báo và biên nhận không chứa định danh SIM.

## Kết quả và giới hạn

Mã nguồn và đồng hồ mô phỏng có thể chứng thực số lần kiểm tra, tần suất ghi và yêu cầu giữ sáng đã giảm, nhưng không thể từ đó đưa ra tỷ lệ tiết kiệm pin hay đảm bảo "tuyệt đối không giật". Chi phí hệ thống IMS, đăng ký mạng và cuộc gọi mà VoLTE bình thường cần vẫn còn. Việc dừng tường minh tăng thêm tối đa khoảng 30 giây chờ, vẫn trong ngân sách quan sát khôi phục 180 giây ban đầu.

Kiểm tra tự động và bản ghi biên dịch xem `research/mobile-idle-notices-20261107/` (trong workspace phát triển, không chứa định danh thiết bị). Bản ghi kiểm chứng cuối cùng sẽ liệt kê riêng kiểm thử host, biên dịch QNX, kiểm chứng gói và các mục máy thật chưa làm.

Sau đó, trong phiên tương thích hiện tại chọn một nhóm candidate đóng băng để làm một lần rà soát tập trung: kích hoạt lần đầu, gọi đến/gọi đi và âm thanh gốc, tin nhắn, dữ liệu, khởi động bình thường sau khi đóng giao diện, chỉ LTE và dừng khôi phục, thông báo thực tế — trên cùng một tổ hợp đầy đủ mẫu máy/bản mạch/hệ thống/PLMN. Đối chiếu chờ nên giữ cùng thẻ, tín hiệu gần nhau, điều kiện Wi-Fi/đồng bộ/màn hình giống nhau, ghi thời gian, pin và mức chiếm dụng tiến trình; mục chưa đo giữ nguyên chưa biết. Cài BAR chỉ cập nhật giao diện, nền phải cập nhật theo quy trình "cập nhật dịch vụ điện thoại" hiện có thì mới chạy chính sách mới.
