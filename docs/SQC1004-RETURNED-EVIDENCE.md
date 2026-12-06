# SQC100-4 Đối chiếu tài liệu gửi về của China Telecom · 2026-11-01

Lần này chỉ đọc offline `Desktop.rar`, không chạy script khởi động, trình quản lý hay driver trong gói, không kết nối hay sửa điện thoại của người phản hồi. Tài liệu gốc giữ trong thư mục pháp chứng riêng tư, bài này chỉ ghi sự thật kỹ thuật. SHA-256 của bản lưu trữ: `b7419c58456087825b6556d9f1a8267cf034ecd690913b9d0a58e327aff104ae`.

## Các sự thật về tập tin đã xác nhận

Nén chứa hướng dẫn, hồ sơ thu thập, 3 tập tin XML nhà mạng và 5 tập tin init. So với `volte.zip` tải từ [trang phát hành upstream](https://bb10.root.sx/blog/volte) ngày 2026-11-01, **8 tập tin cấu hình/khởi động đều giống từng byte với mục tương ứng trong gói phát hành**, gồm cả `ims_manager` và driver. Không phát hiện sửa tùy chỉnh trong các tập tin gửi về này; điều đó không chứng minh điện thoại chưa từng có sửa đổi khác, cũng không xác định được các tập tin này đến từ thư mục hiện tại của điện thoại hay từ gói phát hành trong máy tính.

SHA-256 của gói trên trang web: `7af0b51d3af48a0bebfff82b8d8d245f8a43f168fcde39ed0bd01c1fce9831b5`. Hash từng tập tin xem [hồ sơ đối chiếu đọc được bằng máy](../materials/sqc1004-returned-evidence-2026-11-01.json). Bản lưu trữ không có cấu hình 446, ảnh chụp trạng thái thành công của bản cũ, hồ sơ lệnh thực tế của AI hay dòng thời gian thao tác đầy đủ.

| Tập tin | APN internet thông thường | APN IMS | CarrierID trong XML |
| --- | --- | --- | --- |
| carrier-339-volte.xml | internet | ims | 255, khác số trong tên tập tin |
| carrier-36-volte.xml | 3gnet / 3gwap | ims | 36 |
| carrier-404-volte.xml | cmnet / cmwap | ims | 404 |

Ba tập tin đều chứa cấu hình IMS IPv4v6, lấy P-CSCF qua PCO, yêu cầu signalling bearer, DisableDAD, ProtectRouting, AlwaysOn của IMS đều là false. 339 còn có thêm cấu hình codec, SIP timer và EPDG Ukraine. APN lên mạng thông thường khác nhau, không thể vì kết quả thuật lại về cuộc gọi IMS giống nhau mà coi các APN này đều phù hợp để China Telecom lên mạng.

## Cập nhật nội dung phản hồi

Giải thích mới nhất sửa lại cách hiểu trước đây về "tự viết 446 để khôi phục": người phản hồi nói bất kỳ XML còn lại nào trong gói trên trang web cũng từng làm VoLTE China Telecom dùng được, APN lên mạng thông thường thay đổi theo XML đã chọn; SMS thông thường gửi/nhận bất thường, SMS nghiệp vụ có thể trùng, trễ; sau khi rút và cắm lại SIM thì về trạng thái khẩn cấp, khởi động lại không khôi phục, cần "flash lại gói VoLTE". Đây là quan sát và suy luận của người phản hồi, còn thiếu ảnh chụp thành công/thất bại có hiệu lực và hồ sơ thao tác cụ thể.

Vì vậy, không tiếp tục lấy "446 tùy chỉnh là nguyên nhân thành công" làm tiền đề, cũng không ghi "đã nhận được mã xác minh" thành SMS nghiệm thu đạt. "Flash gói" rốt cuộc là cài lại addon, khởi động thủ công hay flash lại hệ thống, vẫn cần làm rõ.

## Hướng điều tra mà mã nguồn hỗ trợ

Đối chiếu với commit cố định upstream `8ac271b5b1170ae98c60dd248dc5c4485edf95f3`, đường dẫn và chuỗi cấu hình trong nhị phân gửi về khớp với các cơ chế dưới đây. Không build lại nhị phân đó, đối chiếu mã nguồn không đồng nghĩa với việc chứng minh từng nhánh đã chạy trên máy này.

- [Chọn XML](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/src/ims_manager.c#L300) lấy tập tin đầu tiên trong thư mục có tên bắt đầu bằng `carrier-` và chứa `.xml`, không khớp theo carrier ID của SIM hiện tại; `.xml.disabled` vẫn thỏa điều kiện. Chỉ còn một tập tin sẽ ảnh hưởng lựa chọn, nhưng không chứng minh tập tin đó toàn bộ cấu hình đều đúng.
- [Bật lần đầu](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/src/ims_manager.c#L830) đồng thời bật crypto provider, ghi cấu hình DCA/IR92/IMS, sửa provisioning, chọn CDSC XML, ghi engineering voice domain và khởi động lại IMS. Cấu hình IMS chung và toàn bộ chuỗi khởi tạo này đều là nguyên nhân ứng viên, không thể dùng so sánh một XML để loại trừ chúng.
- [Kết nối lại](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/src/ims_manager.c#L520) chủ yếu dừng IMS, viết lại provisioning và khởi động lại IMS, không làm lại toàn bộ bước của lần bật đầu; sau khi thử lại cạn thì chờ thay đổi trạng thái hệ thống. Cần dùng tiến trình, đường dẫn cấu hình và nhật ký kết nối lại thực tế để xác định điểm lỗi sau khi rút SIM, hiện chưa thể khẳng định chính là nhánh này có vấn đề.
- [Cấu hình IMS](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/src/ims_manager.c#L457) chỉ khai báo dịch vụ voice và đặt SMS_Format=3GPP. Đây là điểm khác biệt trong điều tra SMS, không đủ để chứng minh chỉ cần bổ sung một trường sms là giải quyết được trễ, trùng hay gửi thất bại.

## Thu thập thất bại là vấn đề độc lập

`01-current-state.txt.txt` chủ yếu là tiếng vọng lệnh và lỗi, chưa lấy được kết quả dùng được về mạng, APN, DCA, IMS:

1. `printf`, `id` báo không thể thực thi/tập tin không tồn tại. Không thể từ đó kết luận quyền Root không đủ.
2. `awk` đọc trực tiếp PPS báo `Message too long`. PPS của QNX yêu cầu một lần đọc có bộ đệm chứa được toàn bộ đối tượng, bộ đệm quá nhỏ sẽ thất bại; [giải thích chính thức](https://www.qnx.com/developers/docs/6.5.0SP1.update/com.qnx.doc.neutrino_pps/subscribe.html) và [hồ sơ sửa EMSGSIZE](https://www.qnx.com/developers/docs/6.5.0SP1/momentics/release_notes/rel_6.5.0_SP1.html) hỗ trợ cách giải thích này. Sổ tay bản trước coi việc kiểm tra awk trên tập tin văn bản thông thường là đủ cho kiểm tra tương thích, đó là khiếm khuyết của phương án thu thập.
3. Trong tiếng vọng xuất hiện mất escape, thêm thẻ kết thúc HTML và ngắt dòng bất thường. Tạm thời chưa xác định được các thay đổi này xảy ra trước khi thực thi hay khi sắp xếp/chuyển tiếp nhật ký; không thể từ đó khôi phục từng ký tự thực tế đã chạy.
4. Kết quả ls của nhiều thư mục addon/dự án là không tồn tại, nhưng bản lưu trữ lại kèm tập tin init. Nguồn tập tin, thời điểm thu thập và môi trường terminal phải đối chiếu trước, không thể tuyên bố thẳng vị trí cài đặt hay cấu hình hiện tại đã bị xóa.

Lệnh dài bản cũ đã rút xuống, đổi sang [danh sách bổ sung thống nhất vòng hai](SQC1004-FOLLOWUP-R2.md): kiểm tra công cụ đọc trước, rồi dùng lần đọc khối lớn có giới hạn để đưa PPS vào pipeline lọc; không dùng printf/id, không chạy lối vào gói cài đặt, không yêu cầu tái hiện lỗi rút SIM. Vẫn cần kiểm chứng trên máy phản hồi, giữ lại lỗi, không tính là đạt.

## Trả lời cho "phải có APN đúng và 4G trước mới cài được"

Đây không phải tiền đề kỹ thuật của mọi cách ghi cấu hình. Lối vào cài đặt chung hiện tại yêu cầu mạng dữ liệu khả dụng, đó là điều kiện cho phép của quy trình đó; lối vào bật của upstream kiểm tra loại LTE, SIM sẵn sàng, cài đặt dữ liệu ON và cuộc gọi nhàn rỗi, không yêu cầu APN internet thông thường đã khớp hay dữ liệu đã kết nối. Hai điều không thể lẫn thành điều kiện tất yếu của công nghệ mạng.

Nếu một máy cần khởi tạo chính sách IMS/voice mới khôi phục được dịch vụ, cần thiết kế riêng quy trình khôi phục đã kiểm chứng, có sao lưu và rollback; không thể yêu cầu nó thỏa trước trạng thái thành công sau khi khôi phục. Nhưng điều đó cũng không đồng nghĩa với việc hiển thị trạng thái thất bại hiện tại thành bình thường, mở mọi model, hay chuyển trực tiếp XML đầy đủ của nhà mạng khác. Điều kiện cho phép cài đặt/khôi phục và nghiệm thu lên mạng, gọi đến/đi, SMS, khởi động lại và thay SIM sau khôi phục phải được định nghĩa riêng.

Vòng này đã xác định danh tính gói upstream và cấu hình chung, sửa phương pháp lấy chứng cứ; **chưa xác định thay đổi tối thiểu cần cho khôi phục tại hiện trường, cũng chưa hoàn tất sửa hay nghiệm thu trên máy thật SQC100-4**. Không yêu cầu gửi lại 8 tập tin trong gói đã khớp nhất quán, nội dung cần bổ sung tập trung vào nguồn, thao tác thực tế, trạng thái có hiệu lực và nhật ký.
