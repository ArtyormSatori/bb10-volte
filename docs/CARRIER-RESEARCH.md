# Nghiên cứu tài liệu nhà mạng (2026-10-27)

**Tiếng Việt** | [简体中文](CARRIER-RESEARCH.zh.md) | [English](CARRIER-RESEARCH.en.md)

Lần này không tìm được thư viện cấu hình thực đo đầy đủ bao phủ mọi tỉnh, nhà mạng, mẫu BB10 và loại SIM. Có thể tìm được mẫu APN có thể truy vết và tiêu chuẩn IMS, nhưng chúng không thay thế được việc kiểm tra SIM thật, dịch vụ mạng đã mở và khả năng tương thích điện thoại của người dùng.

| Nhà mạng | MCC / MNC (ảnh chụp lần này) | APN dữ liệu | APN IMS / IP |
|---|---|---|---|
| Unicom | 460 / 01, 09 | 3gnet | ims / IPv4v6 |
| Di động | 460 / 00, 02, 07 | cmnet | ims / IPv4v6 |
| Telecom | 460 / 03, 11 | ctnet, ctlte | ims / IPv4v6 |

Bổ sung ngày 2026-10-29: mẫu dùng thử của Telecom thêm `ctlte`. Nguồn là [commit cấu hình mạng GNOME](https://mail.gnome.org/archives/commits-list/2020-April/msg03250.html), mục 460-11 của nó liệt kê cả `ctnet` và `ctlte`. Việc này chỉ mở rộng phạm vi nhận diện APN, không chứng minh BB10 lên được mạng hay gọi được, cũng không tự động sửa APN trên điện thoại; SIM thực tế, cấu hình gốc và kiểm tra dữ liệu trực tuyến vẫn được giữ. Phần giải thích nguồn AOSP dưới đây tương ứng với mẫu gốc.

Các sự thật này lấy từ [commit cố định cấu hình APN AOSP](https://android.googlesource.com/device/sample/+/73f904fbeb872f5675cb5f18cd9dfb15856425a6/etc/apns-full-conf.xml). Dự án nguồn định vị file này là [ví dụ APN](https://android.googlesource.com/device/sample/+/main/etc/README), không phải chứng nhận thích ứng BB10. Lần truy vấn này, 460-06 không có mục tương ứng, nên không tự động thêm vào mẫu. Danh sách không phải là danh mục đầy đủ của mọi MNC đang dùng. Commit cố định, hash XML gốc và dữ liệu đã sắp xếp xem [bản ghi nguồn](../materials/carrier-data-sources.json); gói phát hành không chứa toàn bộ XML gốc.

[ETSI TS 23.003, §13.2–13.3](https://www.etsi.org/deliver/etsi_ts/123000_123099/123003/16.11.01_60/ts_123003v161101p.pdf) đưa ra quy tắc suy ra danh tính và tên miền IMS từ SIM thực tế khi không có ISIM, tên miền dùng MNC ba chữ số. Code theo đó giữ số 0 ở đầu, và dùng dữ liệu của thẻ đã cắm thực tế, chứ không dùng MNC đầu tiên trong mẫu.

[ETSI TS 31.103](https://www.etsi.org/deliver/etsi_ts/131100_131199/131103/14.04.00_60/ts_131103v140400p.pdf) định nghĩa các file IMPI, tên miền, IMPU và P-CSCF trong ISIM. Từ đó không thể suy ra thẻ có ISIM có thể áp dụng trực tiếp tuyến USIM hiện tại; phần này cần triển khai riêng. Danh tính người dùng, thông tin xác thực, P-CSCF thực tế, trạng thái thuê bao và chính sách thiết bị không phải là dữ liệu mà một bảng APN chung có thể cung cấp.

Trang chính thức của nhà mạng còn yêu cầu thiết bị và dịch vụ phải đủ điều kiện VoLTE: [Unicom](https://img.client.10010.com/stprototype/volte/volte.html), [Telecom](https://www.189.cn/volte/). Tài liệu công khai không cung cấp đầy đủ tham số IMS để bất kỳ thiết bị BB10 nào cũng gọi được. Đừng đồng nhất việc mẫu tồn tại, kiểm tra trước qua hay đăng ký thành công với việc gọi điện được.

Việc thích ứng thực tế lấy cấu hình nhà mạng gốc mà điện thoại hiện nhận diện làm cơ sở, chỉ thay đoạn IMS. Chương trình kiểm tra APN dữ liệu của nó, tránh áp trực tiếp cấu hình gốc của Unicom lên thẻ di động hay Telecom. P-CSCF lấy từ PCO của mạng. Tỉnh gốc, tỉnh sử dụng, tình trạng chuyển mạng giữ số/roaming và nghiệm thu cuộc gọi thực tế do người kiểm tra bổ sung. Các mẫu thành công hay thất bại mới được hoan nghênh tích lũy qua báo cáo đã khử nhạy cảm và PR, tạo thành hồ sơ tương thích có thể truy vết theo từng máy.
