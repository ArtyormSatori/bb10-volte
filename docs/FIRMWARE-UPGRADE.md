# Nâng cấp hệ thống điện thoại và khớp mẫu máy

**Tiếng Việt** | [简体中文](FIRMWARE-UPGRADE.zh.md) | [English](FIRMWARE-UPGRADE.en.md) · [Lần đầu sử dụng](FIRST-RUN.md) · [Khôi phục kết nối](RECOVER-CONNECTION.md)

`0.5.0-r13` cung cấp quy trình nâng cấp hệ thống gốc, tích hợp việc chuẩn bị image Root cá nhân cho Q10, Classic / Q20, Passport / Q30. Mục tiêu hiện tại là **OS 10.3.3.3216**, không phải số phiên bản phát hành phần mềm, cũng không phải "ít nhất phiên bản này". Chương trình so sánh OS bằng số, chấp nhận cách viết `10.3.03.3216` trong tên file firmware.

Đây là lần flash lại firmware đầy đủ cần chủ máy xác nhận, sẽ xóa dữ liệu điện thoại, Root và ủy quyền hiện có. Việc chuẩn bị tài liệu có thể tự động hoàn thành; cắm điện thoại vào sẽ không tự bắt đầu flash. Kiểm thử phần mềm, kiểm chứng firmware offline và kiểm chứng đóng gói không có nghĩa việc nâng cấp hệ thống cũ trên máy thật đã đạt. Giao diện candidate vẫn giữ nhắc chưa nghiệm thu cho mục này.

## Cách xử lý phiên bản

| Kết quả phát hiện | Hành vi |
| --- | --- |
| Thấp hơn 10.3.3.3216 | Trang kết nối chuyển sang nâng cấp hệ thống, khớp firmware gốc; cấm flash Root trực tiếp |
| Bằng 10.3.3.3216 | Không nâng cấp lại; tiếp tục theo trạng thái Root / kết nối thực tế |
| Cao hơn 10.3.3.3216 | Dừng xử lý tự động, không tự hạ cấp |
| Thiếu phiên bản, định dạng không đầy đủ hoặc nhiều thiết bị | Cấm flash hệ thống và Root, yêu cầu phát hiện lại |

Thông tin đọc được là thông tin thiết bị ẩn danh của kết nối USB trực tiếp. Không được chỉ dựa vào ảnh chụp terminal, tên Root helper hay lỗi "không đủ quyền" để suy ra phiên bản OS.

## Chuẩn bị và thực hiện

1. Chỉ kết nối một điện thoại, mở khóa và thiết lập mạng USB. Chọn "Trợ giúp kết nối → Xem nâng cấp hệ thống cho mẫu máy tương ứng"; cũng có thể chọn "Nâng cấp hệ thống / Tiếp tục bản ghi nâng cấp" từ hướng dẫn lần đầu sử dụng.
2. Đối chiếu mẫu máy chính xác. Q10 dùng firmware tương ứng SQN100-1～5; Q20 dùng SQC100-1～5; Passport dùng SQW100-1～4. Kết quả phát hiện được ưu tiên, lựa chọn thủ công không được ghi đè kết quả phát hiện. Trạng thái nghiệm thu VoLTE trên máy thật của từng mẫu lấy [ma trận tương thích](../materials/compatibility-matrix.json) làm chuẩn.
3. Nhấn "Chuẩn bị tài liệu nâng cấp và Root". Để trống ít nhất **24 GB** dung lượng trống. Ứng dụng lấy và kiểm chứng nguồn cố định, tạo khóa cá nhân và image Root của lần này, đồng thời chuẩn bị hệ thống gốc. Cũng có thể nhập file gốc trước từ cổng tải và nhập firmware, rồi quay lại trang nâng cấp để chuẩn bị. Việc chọn mẫu thủ công offline chỉ cho phép chuẩn bị phía máy tính.
4. Sao lưu xong, tích xác nhận xóa dữ liệu, rồi xác nhận mẫu máy và OS cũ → OS đích đang hiển thị. Trước khi flash sẽ đọc lại thiết bị, nếu trạng thái thay đổi thì dừng. Windows chạy EXE gốc của mẫu đó; Mac dùng công cụ gốc đã kiểm chứng, ghi OS gốc đã ký trước, rồi ghi radio tương ứng. Mật khẩu chỉ nhập trong cửa sổ công cụ.
5. Sau khi ghi xong, chờ khởi động, hoàn thành cài đặt điện thoại cần thiết, mở khóa và khôi phục mạng USB, rồi nhấn "Điện thoại đã bật, kiểm chứng phiên bản hệ thống". Công cụ thoát thành công chỉ có nghĩa giai đoạn ghi đã xong; chỉ sau khi đọc lại đúng OS đích mới được tiếp tục Root.
6. Nhấn "Hệ thống đã kiểm chứng, tiếp tục Root", đối chiếu và xác nhận lại thao tác xóa. Ứng dụng dùng lại image cá nhân của cùng lần chuẩn bị, sau khi Root xong sẽ kiểm chứng riêng danh tính điện thoại và UID 0 hợp lệ, rồi quay lại kiểm tra VoLTE.

Quy trình này không cung cấp OTA không mất dữ liệu, không tự chấp nhận cài đặt lần đầu hay nhắc mật khẩu trên điện thoại. Điện thoại đã có Root bình thường và đạt baseline thì không cần flash lại, nên dùng khôi phục kết nối.

## Gián đoạn và tiếp tục

Bản ghi đã chuẩn bị xong, đang chờ bật máy, đã kiểm chứng OS đều lưu trong thư mục cá nhân trên máy tính. Đóng rồi khôi phục qua "Tiếp tục bản ghi chuẩn bị đã chọn"; bản ghi khôi phục sẽ không tự bắt đầu flash, cũng không dùng lại xác nhận xóa dữ liệu trước đó.

Mọi lỗi công cụ, thoát khác không, thiếu kết quả, quá thời gian hay gián đoạn đều giữ nhật ký và khóa flash chung, cấm khởi động lại lần flash hệ thống gốc hay Root (Windows vẫn cho phép nhấn trực tiếp **Cài driver Windows…** từ cửa sổ hiện tại). Đóng cửa sổ không hoàn tác dữ liệu đã ghi. Đừng xóa khóa thủ công hay thử lại mù; hãy nhấn **Xem nhật ký flash và gỡ tạm dừng…** ở đầu trang, đối chiếu xem công cụ đã vào giai đoạn ghi chưa và trạng thái điện thoại rồi mới quyết định có gỡ tạm dừng và chuẩn bị lại không.

Nâng cấp hệ thống gốc phải thành công hoàn toàn, **không áp dụng ngoại lệ thoát 73 đặc thù của AutoRoot trên Windows**. Mac cũng phải có bằng chứng ghi gốc đầy đủ.

## Ranh giới kiểm chứng

EXE gốc ràng buộc nguồn SHA-256, OS / radio đã ký tách ra trên Mac còn ràng buộc SHA-256 và kích thước cố định độc lập. Trường và ràng buộc xem [stock-upgrade.json](../materials/stock-upgrade.json). Điều này chứng minh khớp với tài liệu đã cố định, không có nghĩa đã được nhà sản xuất chứng thực chữ ký riêng. Image Root dùng khóa độc lập mỗi lần, kiểm chứng theo biên nhận build cùng lần, mẫu máy, nền tảng và hàm băm file.

Việc tải xuống luôn kiểm chứng chứng chỉ và tên host HTTPS. Ứng dụng Mac kèm Python nếu không có CA mặc định sẽ dùng chứng chỉ hệ thống do macOS quản lý; CA đã có hoặc cấu hình chứng chỉ tường minh vẫn được ưu tiên, người dùng không cần cài thêm chứng chỉ Python.

Ba firmware gốc thật của Q10, Q20, Passport đã được tách lại offline và đối chiếu. Phiên bản, mẫu máy, file hỏng, hủy, gián đoạn, chạy lặp và đọc lại OS đều có kiểm thử chèn lỗi. Vòng kín thiết bị thật OS cũ → hệ thống gốc → bật máy → Root → kết nối hợp lệ vẫn phải nghiệm thu riêng, không được thay bằng chín mục nghiệm thu chức năng VoLTE hiện có.
