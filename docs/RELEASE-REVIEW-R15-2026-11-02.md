# Đánh giá phát hành r15 · 2026-11-02

r15 tích hợp kiểm tra tiền điều kiện theo hậu tố đầy đủ, thử lại Root, thử nghiệm ứng cử có ràng buộc, hướng dẫn lần dùng đầu và phản hồi local. Đây là bản thử nghiệm; ứng cử mới chưa có nghiệm thu trên máy thật, không thể dùng kiểm thử ngoại tuyến thay cho kiểm thử cuộc gọi, SMS và khôi phục.

## Ứng cử và đầu vào

- Baseline công khai: r14, `6ca9147732575617dfeb2019ae4fdd680f014734`.
- Kiểm tra mẫu máy và thử nghiệm: `7788443`, `32857bd`, `955e460`. Đối chiếu khác biệt và kiểm thử thực tế, không chỉ lấy tóm tắt lần trước.
- Hướng dẫn: 21 file đã theo dõi được sửa và 238 đầu vào công khai mới do một phiên khác hoàn thành; lưu ảnh chụp băm từng file trước, rồi tích hợp trong worktree phát hành độc lập. Gồm hướng dẫn hình ảnh 9 bước song ngữ Trung/Anh, video 219,339 giây giọng nữ Xiaoxiao của Edge kèm phụ đề, kịch bản ghi hình và vật liệu duyệt phim đã khử nhạy cảm.
- Worktree, nhánh và giao dịch phát triển của bản mobile không tham gia lần hợp nhất này, cũng không ghi ngược lại nó từ worktree phát hành. Việc hợp nhất file chung trong tương lai cần giữ bảo vệ giao dịch và sao lưu của bản mobile, xem [Phương án bao phủ](ALL-VARIANTS-COVERAGE-PLAN.md).

## Kết quả đánh giá và bản sửa

1. Trang Root hỗ trợ phát hiện lại. Metadata thiếu, mất kết nối hay nhiều thiết bị không còn vứt thẳng image đã chuẩn bị; khi xác nhận là mẫu máy khác thì vẫn hủy bản chuẩn bị cũ. Mẫu máy duy nhất thực tế, hệ thống và xác nhận xóa vẫn là điều kiện flash.
2. Việc tải, nhập, Root, nâng cấp và tự cài đặt đều tuân thủ ranh giới hỗ trợ theo mô tả mẫu máy đầy đủ. SQC100-3 ở hình 3 và các hậu tố Passport khác ở hình 4 không thể chỉ dựa vào firmware cùng dòng mà vượt qua. Mục đích khôi phục hệ thống độc lập/Root phải được chọn tường minh, không đồng nghĩa với hỗ trợ VoLTE mới.
3. Cấu hình ứng cử thủ công gắn với hậu tố và nhà mạng chính xác, phía thiết bị kiểm tra lại sáu file native, OS, Root, SIM, LTE và trạng thái sạch có thể khôi phục. Sau khi cài không tự khởi động, tự khởi động cố định tắt; SQW100-1/-3 vẫn bị giới hạn dừng/khôi phục native chặn.
4. Tự động thích ứng chỉ giữ SQN100-3, SQC100-2, SQW100-4, binary native và bản vá thoại/SMS không đổi. Vân tay tải trọng chính xác r14 và tập file cập nhật cố định được giữ, tải trọng chưa biết không được chấp nhận nâng cấp ghi đè.
5. Lúc tích hợp phát hiện phép chiếu phản hồi thiếu `variant_trial`, sẽ làm mất mục tiêu kiểm thử và tóm tắt sáu file; đã thêm trường cố định, kiểm tra định dạng đường dẫn và SHA-256, vẫn từ chối đường dẫn tùy ý và tài liệu gốc. Phản hồi đọc lại được chiếu lại, xuất lần hai không mất các trường này.
6. Lúc tích hợp phát hiện `block`, `adapt`, mẫu máy không hỗ trợ và SIM không hỗ trợ có thể bị ghi là hoàn tất bình thường; đã thống nhất ghi là cần xử lý, và bao phủ bằng hồi quy. Ngoại lệ chưa biết thật chỉ lưu loại và vị trí mã, phản hồi thất bại không chặn sự kiện thiết bị.
7. Hướng dẫn và README trước đây ghi "phản hồi đang chờ phát hành", "chỉ preview", đã đổi thành lối vào thực tế của r15. Baseline ghi hình hướng dẫn được giữ đúng là r14 cộng phản hồi, nhắc rằng r15 bổ sung kiểm tra mẫu máy. Website tiếng Trung và tiếng Anh đều cung cấp phạm vi ứng cử và giới hạn chỉ đọc.
8. Ảnh chụp màn hình hẹp/desktop thực tế phát hiện phần thân hướng dẫn thừa hưởng font monospace 10 px từ nhãn chương của trang chủ; đã khôi phục font thân 16 px và giãn chữ bình thường cho phần thân hướng dẫn, kiểm chứng trong kiểm thử trình duyệt, tránh người dùng khó đọc bước và giới hạn.

Hình 1 chỉ có "kẹt ở bước kết nối", không xác định được nguyên nhân gốc; trình cài đặt cũ `/var/addons/volte` ở hình 2 không phải trình cài đặt `/var/addons/bb10-unified-volte` của dự án này, không thể coi bản sửa vòng này là đã giải quyết trình cài đặt đó. Các câu hỏi riêng cho bốn hình xem tại [Phương án đầy đủ](ALL-VARIANTS-COVERAGE-PLAN.md).

## Kiểm chứng và ranh giới phát hành

Hồi quy bao phủ phân loại mẫu máy/nhà mạng, file native chưa biết hoặc sai, đồng ý ứng cử và tách cài đặt/khởi động, kết nối lại Root và sai mẫu máy, di chuyển r14 và bảo vệ sao lưu, thử lại phản hồi/xuyên phiên/khử nhạy cảm, GUI, tải trọng và danh sách vật liệu công khai. Kiểm chứng phát hành còn đối chiếu ZIP mã nguồn, module đóng băng Windows, ký/công chứng Mac và tự kiểm tra gói đã mount, trang màn hình hẹp tiếng Trung/tiếng Anh, phát/nhảy video, cùng byte tải đầy đủ từ GitHub và R2.

Số lượng kiểm thử cuối cùng, SHA-256 artifact, commit mã nguồn đóng băng, ký/công chứng và biên nhận tải xuống lấy theo file đính kèm Release `bb10-volte-0.5.0-r15-release-validation.json` và `SHA256SUMS.txt`. Trước khi phát hành website cần hoàn tất kiểm chứng ở cả hai file đính kèm; website, README, phiên bản ứng dụng và gói mã nguồn giữ nhất quán r15.

Vòng này là đánh giá lại của phiên triển khai, không tuyên bố nghiệm thu độc lập của bên thứ ba. Vòng này không kết nối hay sửa đổi điện thoại; mẫu máy mới, chạy thực trên Intel/USB flash, phiên bản OS desktop tối thiểu và tính ổn định dài hạn vẫn chưa được nghiệm thu. Bản ghi thoại lịch sử chín tổ hợp hiện có và bản ghi SMS hai tổ hợp của r14 giữ nguyên ngày và phạm vi.
