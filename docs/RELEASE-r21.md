# Bản phát hành thử nghiệm r21 / mobile 0.1.0.19

Desktop r21 và mobile 0.1.0.19 giữ cả quản lý desktop lẫn điện thoại. Quy trình tự động nhắm tới Q10 SQN100-3, Q20 SQC100-2 và Passport SQW100-4 đã Root trên BB10 10.3.3.3216. Các kiểm tra về đúng mẫu máy, hệ thống, SIM, file gốc và khôi phục vẫn áp dụng. Các biến thể khác vẫn là thử nghiệm bị chặn, không phải thiết bị mới được chấp nhận.

Ứng dụng mobile mở ra với trạng thái đã kiểm tra gần nhất thay vì lặp lại việc bắt đầu một lần kiểm tra đầy đủ. Một tác vụ đang chờ được nhận diện và quan sát mà không lặp lại thao tác ghi. Ứng dụng phân biệt việc quan sát tác vụ không khả dụng, dịch vụ bận và mạng di động đã xác nhận bị tắt. Nó không thay đổi công tắc mạng. Bản phát hành bao gồm bản sửa proxy CTNET của Telecom, giới hạn chặt trong nhà mạng khớp và cấu hình gốc đã biết chính xác; nó giữ nguyên các mục APN và MMS không liên quan.

## Bằng chứng trên thiết bị và giới hạn

- Q20/Unicom và Passport/Mobile đã hoàn thành các chu kỳ khôi phục, gỡ cài đặt, cài đặt lại, cuộc gọi và SMS đã ghi với mobile v12 và service r18. Các kiểm tra đổi SIM Q20/Mobile và Passport/Unicom cũng đã được ghi lại.
- Sau khi flash lại, một Q10 SQN100-3 dùng Telecom đã qua cài đặt mobile v18 có hỗ trợ desktop, kích hoạt, ba cuộc gọi do chủ máy báo cáo với âm thanh hai chiều và LTE, các kiểm tra cuộc gọi đã lưu, cùng SMS hai chiều gồm tin ngắn, tin dài và tin trùng lặp. Trình duyệt 4G của nó vẫn lỗi; proxy CTNET được tạo ra khớp với cấu hình gốc lỗi đã biết.
- Cùng payload service r21 đó, bản sửa proxy Telecom đã được cài trên một Passport dùng Telecom. Sau khi khởi động lại bình thường, proxy đã biến mất, và chủ máy xác nhận duyệt HTTP và HTTPS, một cuộc gọi và SMS. Điều này không xác lập kết quả trên Q10 hay bất kỳ SIM nào khác.
- Chủ máy đã đồng ý phát hành mà không kiểm thử lại trên thiết bị vật lý lần nữa. Do đó gói mobile v19 / service r21 đã tích hợp **chưa** hoàn thành nghiệm thu thiết bị Q10 mới, bao gồm cả bản sửa dữ liệu di động của nó, và chiếc Q10 hiện có sẽ không nhận được bản sửa cho tới khi cập nhật. Build và kiểm thử tự động không thay thế bằng chứng trên thiết bị.
- Một chuỗi flash first-Root native trên Q10 đã được quan sát trên Mac mini Apple Silicon, nhưng GUI lần dùng đầu đầy đủ và các tổ hợp Mac/điện thoại khác chưa được xác lập bởi quan sát đó. Một lần treo flash được báo cáo riêng vẫn chưa được giải quyết. Một lần khởi động lại khi đánh thức trên Passport trước đây đã được chủ máy chấp nhận; nguyên nhân của nó không được tuyên bố là đã sửa. Tính ổn định dài hạn vẫn là vấn đề riêng.

## Cài đặt và cập nhật

Đối với điện thoại đã Root, các gói desktop Windows và macOS chứa BAR khớp chính xác trong **More → Install phone app**. Điện thoại đã có trình cài đặt BAR local tương thích có thể cài trực tiếp cùng BAR đó. ZIP bootstrap tùy chọn dành cho terminal local AutoRoot v4 đã hoạt động và trình cài đặt đã xác minh của nó. Chỉ Root thôi không xác lập trình cài đặt local đang hoạt động, và first Root chỉ bằng điện thoại không được cung cấp. Xem [Hướng dẫn cài đặt tiếng Trung](MOBILE-INSTALL.md) và [Hướng dẫn cài đặt tiếng Anh](MOBILE-INSTALL.en.md).

BAR cập nhật ứng dụng native; ZIP cập nhật đã ký cập nhật các thành phần quản lý điện thoại và dịch vụ, và không thay thế giao diện native. Làm theo hướng dẫn về tác vụ hiện có và khởi động lại bình thường trong ứng dụng. Giữ lại bản sao lưu gốc và không gửi lại thao tác mà kết quả chưa rõ. Kiểm tra checksum của bản phát hành và chỉ dùng artifact khớp phiên bản. BAR được đóng gói ở chế độ phát triển BB10, không được ký bởi dịch vụ ký nền tảng của BlackBerry; việc cài đặt phụ thuộc vào lộ trình cài đặt tương thích hiện có.

Tệp thực thi Windows không được ký Authenticode. Kết quả ký, công chứng và xác thực của gói macOS được ghi cùng artifact tương ứng của nó, không suy ra từ mã nguồn. Không mã nguồn hay artifact nào chứa khóa Root của người dùng, nhật ký điện thoại riêng, định danh SIM hay bản sao lưu gốc.

Chi tiết lịch sử và kiểm tra theo phiên bản được giữ trong [kiểm tra mobile](MOBILE-VALIDATION.md), [bản sửa internet Telecom](TELECOM-INTERNET-PROXY.md) và các bản ghi có cấu trúc trong `materials/`. Artifact và tag r20 trước đó vẫn không thay đổi.
