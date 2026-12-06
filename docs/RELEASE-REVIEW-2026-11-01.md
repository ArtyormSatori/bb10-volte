# Đánh giá tích hợp và phát hành r13

Phạm vi: lấy `v0.5.0-r10`/`0091630` công khai làm baseline, đối chiếu phiên làm việc, nhánh, nội dung chưa commit hiện tại cùng ứng cử r11/r12 để tạo `0.5.0-r13`. Các vấn đề phát hiện trong đợt đánh giá đã được sửa trong vòng này; đây là đánh giá mã và kiểm chứng cho bản phát hành này, không phải đợt nghiệm thu phần cứng điện thoại mới.

## Đầu vào đã tích hợp

| Đầu vào | Xử lý và phạm vi bao phủ |
| --- | --- |
| `77419a3` firmware và ghép nối | Bao gồm triển khai Root ba mẫu máy, nâng cấp gốc, đọc lại phiên bản, chặn ghi lặp, hướng dẫn ủy quyền điện thoại và sửa CA trên Mac của `031e746`; kiểm tra lại theo nội dung hợp nhất cuối cùng |
| `36a5a92` SMS | Hợp nhất chính sách miền gửi, khôi phục giá trị gốc, nâng cấp sao lưu tải trọng, chẩn đoán ngoại tuyến, ứng cử ACK C/ARM và kiểm thử mã máy; bổ sung bảo vệ phát hành tắt mặc định ứng cử native |
| `f0c14db` SQC100-4 | Hợp nhất khác biệt ON/OFF, giải thích nguồn tiến trình và ranh giới mẫu máy chính xác; không mở rộng quyền truy cập tự động thích ứng |
| `9850415`/`b797744` và giải thích chỉ đọc trả về sau đó | Bổ sung manh mối thành công lịch sử cùng máy cùng thẻ mới xuất hiện trong thời gian phát hành, đối chiếu kiểm tra trước cũ và danh sách trả về phân tầng; lệnh chỉ đọc, trường thiếu/không nhận diện không được xử lý như đã qua, không tuyên bố điện thoại phản hồi đã được sửa |
| `0091630` yêu cầu desktop | Giữ giải thích về Windows 10/11 x64, Apple Silicon macOS 11+, Intel macOS 10.15+ và Mac first Root macOS 14+ |
| Thư mục chính cũ, phân luồng firmware và bản sao tải dự phòng Baidu | So sánh từng file với ảnh chụp tích hợp trước, lịch sử công khai và triển khai hiện tại; chức năng đã tích hợp, giải thích cũ được bản mới thay thế; ảnh chụp màn hình nhận tiền gốc giữ ở local, bản phát hành dùng ảnh trưng bày đã xử lý |
| Danh sách chưa commit của bản thích ứng Q20 Mobile cũ | Đối chiếu tải trọng thực lịch sử và nhật ký cuộc gọi sau khởi động lại, bổ sung danh sách `a517c79c…` cuối cùng, không bao phủ giá trị nhận diện cũ |
| Nhánh nhà mạng sớm Q10/Q20/Passport | Triển khai thống nhất hiện tại và bằng chứng từng mục đã được r8/r10 tích hợp; giữ nguồn lịch sử, không ghi đè số phiên bản thử nghiệm cũ lên phiên bản mới |

## Phát hiện, bản sửa và bằng chứng

1. **Ứng cử SMS native sẽ thay thế mặc định toàn bộ image IMS của mọi mẫu máy đã hỗ trợ.** `device/ims_image.py` khi khởi động thường sẽ vô điều kiện đi vào `sms_ack_binary`, nhưng chính ứng cử ghi nhận QNX loader và cổng vẫn chưa được kiểm chứng. r13 đổi thành chỉ bật khi `sms_ack=True` tường minh, dịch vụ hằng ngày giữ image thoại gốc; mã nguồn, trình tạo, mô phỏng và kiểm chứng ngoại tuyến vẫn được giữ đầy đủ. `tools/verify_sms_ack.py` dùng file gốc có băm cố định trên máy này, kiểm chứng hai image thoại mặc định trùng băm đã biết, rồi thực hiện kiểm chứng 27 điểm gọi trên chín tổ hợp, ba địa chỉ nền tải đối với ứng cử tường minh. Kiểm thử hồi quy đường mặc định còn kiểm chứng không gọi shim.
2. **Tải trọng cũ đã nghiệm thu cuối cùng của Q20 Mobile chưa vào danh sách nhận diện phát hành.** `tools/q20_managed.py` sẽ từ chối danh sách `a517c79c…` còn thiếu trước bộ kiểm tra tải lên. Đã đối chiếu SHA-256 với file đọc lại từ thiết bị lịch sử, bổ sung giá trị đó vào `materials/q20-managed-adapter.json`, giữ các phiên bản trước. Kiểm thử hồi quy dùng danh sách file đã khử nhạy cảm thật, xác nhận phiên bản đã biết đi vào bước kiểm tra, danh sách sau thay đổi bị từ chối trước khi tải lên. Ranh giới nghiệm thu lịch sử xem tại `materials/q20-mobile-autostart-validation.json`.
3. **Thông báo lỗi nhập firmware gọi mọi mẫu máy đều là `.7z`.** Đầu vào gốc thực tế của Q20 là EXE; đã đổi thông báo tiếng Trung và tiếng Anh thành giữ nguyên định dạng firmware gốc đã chọn, việc tải, băm và kiểm tra mẫu máy không đổi.
4. **Kiểm thử lựa chọn chẩn đoán mới không mô phỏng trạng thái cửa sổ thực trên Mac.** Tk trên Mac không phát sự kiện chọn native tới control chưa map; đã tái hiện riêng hành vi của cửa sổ ẩn và cửa sổ đã map. Kiểm thử giờ map cửa sổ trong suốt trước rồi xử lý sự kiện, sau đó kiểm chứng lựa chọn, xuống dòng và xóa khi làm mới; triển khai giao diện không cần sửa.
5. **CI Linux không có máy chủ hiển thị, kiểm thử hồi quy GUI firmware mới không tạo được cửa sổ.** Đã chuyển sang chạy toàn bộ bộ kiểm thử Linux bằng Xvfb để logic giao diện thực sự tham gia CI; Windows tiếp tục dùng môi trường kiểm thử desktop.

## Phạm vi kiểm tra

- Root/nâng cấp: ràng buộc mẫu máy và vật liệu Q10, Q20, Passport; OS cũ/hiện tại/chưa biết/mới hơn; xác nhận xóa độc lập; khóa ghi chung, token giai đoạn và chống thực thi lặp; trạng thái gián đoạn và đọc lại OS sau nâng cấp; quy trình native Windows và Mac.
- Kết nối: kiểm tra Root và danh tính hiện có, đường ghép nối điện thoại và quyền, bản ghi khôi phục và nhắc người dùng. Không tắt kiểm tra máy chủ SSH hay xác thực chứng chỉ TLS.
- SMS: lưu/khôi phục trường PPS, nâng cấp cài đặt cũ, từ chối ghi đè cấu hình đồng thời; build tái lập được của shim native, quy ước gọi ARM/Thumb, xung đột/hết hiệu lực bộ nhớ đệm và cấu trúc ELF; ranh giới riêng tư của báo cáo chẩn đoán.
- Desktop: ranh giới thích ứng SQC100-4, giấy phép cài đặt, trang hoàn tất, tiếng Trung/tiếng Anh, trạng thái nút Root và tài nguyên đóng gói.
- Phát hành: danh sách trắng file công khai, băm tải trọng, kiểm chứng qua lại ZIP mã nguồn, tự kiểm tra gói thực trên hai nền tảng, ký Developer ID và công chứng Apple trên Mac, kiểm tra tải đầy đủ R2/GitHub, hồi quy tĩnh và trình duyệt của website tiếng Trung/tiếng Anh. Kết quả cuối cùng và băm artifact chính xác đi kèm `release-validation.json` của Release.

## Chưa nghiệm thu rõ ràng

Không flash, khởi động lại, ghi đè IMS hay gửi SMS trên điện thoại dùng hằng ngày. Vòng khép kín thực nghiệm đầy đủ OS cũ → nâng cấp gốc → Root → kết nối, first Root, tải QNX và cổng chấp nhận của ứng cử SMS native, loại bỏ SMS trùng lặp thật, thực thi trên Intel Mac, tải đầy đủ firmware lớn từ ZSpace và tính ổn định dài hạn vẫn chưa được nghiệm thu. Bản ghi chín tổ hợp thoại/đổi thẻ/hiển thị của r7/r8 không thay thế các mục này. Chính sách gửi SMS cũng chưa có nghiệm thu trên máy thật, không thể gọi kết quả hồi quy phần mềm là đã sửa SMS thật thành công.

Nghiệm thu lịch sử kết nối/tháo cắm USB trên Mac+Q20 của r10 và kiểm chứng cấp gói của r13 được ghi riêng. EXE Windows không có chữ ký Authenticode; Mac dùng Developer ID, công chứng và vé đính kèm hiện có. Giới hạn dưới hỗ trợ nền tảng và phạm vi máy kiểm thử thực tế được nói rõ riêng.
