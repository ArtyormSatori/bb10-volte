# Nghiên cứu cộng đồng và tiến độ thích ứng (0.3.3)

**Tiếng Việt** | [简体中文](COMMUNITY-RESEARCH.zh.md) | [English](COMMUNITY-RESEARCH.en.md)

> **Ghi chú hồ sơ lịch sử**: bài này ghi lại quá trình tích hợp nghiên cứu cộng đồng của engine đơn SIM phiên bản cũ ở giai đoạn 0.3.3 cùng chiến lược tạm hoãn Passport ban đầu. Từ r42 trở đi, engine thống nhất (mục "Ba nhà mạng tự động thích ứng" ở đầu trang và App trên điện thoại) đã áp dụng vòng đời "giữ lại provider mã hóa phần mềm khi khởi động lại" và mở toàn bộ 16 mẫu trong danh mục của Q10, Q20, Passport (gồm SQW100-1/3/4) và P'9983; người dùng Passport hãy dùng trực tiếp "Ba nhà mạng tự động thích ứng" hoặc ứng dụng trên điện thoại, chứ không dùng lối vào kiểm tra trước đơn SIM phiên bản cũ.

Lần tích hợp này lấy từ [imqinyu/BB10DeviceVoLTEResearch](https://github.com/imqinyu/BB10DeviceVoLTEResearch), do [issue #1](https://github.com/Octo-o-o-o/bb10-volte/issues/1) cung cấp. Trích dẫn được cố định tại commit [376f492](https://github.com/imqinyu/BB10DeviceVoLTEResearch/tree/376f492ade10efad371dca64d49fe39549820844), ngày 2026-10-28. Nguồn, mức độ bằng chứng, giới hạn và các mục chờ xác minh ở dạng máy đọc được xem tại [community-research.json](../materials/community-research.json).

Bản bb10root VoLTE Addon phát hành ngày 2026-10-29 đã được [đối chiếu mã nguồn và phương án](UPSTREAM-ADDON-COMPARISON.md) riêng. Bản ghi đó thuộc về quan sát mã nguồn, không được đưa vào các trường hợp thành công phần cứng ở đây, cũng không làm thay đổi khả năng tương thích hay ngưỡng khôi phục.

## Phiên bản này đã tích hợp

- Trong phần kiểm tra trước trên desktop, CLI và báo cáo xuất ra, đính kèm bản ghi cộng đồng khớp chính xác. Việc khớp yêu cầu Board_Type công khai (hoặc mẫu Z30), phiên bản hệ thống và MCC/MNC của SIM thực tế phải đồng thời trùng nhau, không dùng mẫu đã chọn để thay cho danh tính mạng thực tế. Khi không có khớp chính xác thì không suy luận là được hỗ trợ.
- Đọc Board_Type trong danh sách cho phép để bổ sung thông tin mẫu máy. Nó không thay thế được mẫu máy, ABI, phiên bản hệ thống và hash file gốc; nếu xung đột với danh tính mẫu máy sẵn có thì từ chối cài đặt.
- Chỉ thu thập ở chế độ chỉ đọc, với danh sách liệt kê hữu hạn: trạng thái đăng ký IMS, loại mạng sau khi chuẩn hóa chữ hoa/thường của LTE, VoLTE provisioning, miền thoại kỹ thuật, miền thoại DCA và IR92 preconditions. Trường không xác định ghi là null; không xuất nội dung PPS tùy ý, danh tính SIM hay văn bản gốc của lỗi.
- Việc phán đoán đăng ký trên desktop tương thích với cả hai cách viết LTE/lte đã quan sát được, vẫn yêu cầu trình quản lý của dự án này và IMS gốc còn sống, 200 OK và LTE hiện tại.
- Tạm dừng việc tự động cài đặt, cập nhật, khởi động Passport cùng thao tác khôi phục có thể kích hoạt việc hủy đăng ký provider; vẫn cho phép kiểm tra trước, xem trạng thái và xuất báo cáo. GUI, CLI, lối vào cài đặt trên điện thoại và lối vào khởi động thực thi cùng một giới hạn.
- Giữ nguyên bản vá Q10 hiện có, chính sách thoại, triển khai provider và quy trình khôi phục. Lần này không sao chép chương trình, nhị phân, ZIP phát hành hay XML nhà mạng gốc của upstream.

Các bản ghi cộng đồng này sẽ không đặt `hardware_validation` của dự án này thành đã nghiệm thu, không làm thay đổi danh sách cho phép hash gốc, cũng không tự động quay số hay sửa cấu hình điện thoại. Phiên bản mới chưa thực hiện kiểm tra lại trên thực máy; nghiệm thu cuộc gọi Q10 hiện có thuộc về phiên bản 0.3.2 trở về trước.

## Cách diễn giải bằng chứng

| Tổ hợp chính xác (OS đều là 10.3.3.3216) | Mức nguồn | Kết quả đã báo cáo | Kết luận không thể suy ra |
| --- | --- | --- | --- |
| Classic AT&T / CLASSICATT / di động 460-00 | Thí nghiệm tại chỗ của tác giả upstream | Bản ghi phiên gồm đăng ký, cuộc gọi đi thủ công và RTP hai chiều | Cuộc gọi đến thành công, tự khôi phục sau khởi động lại, công cụ này cài đặt thành công |
| Classic Verizon / CLASSICVZW / Unicom 460-01 | Báo cáo của cộng tác viên upstream + tác giả bổ sung trong issue | Hồ sơ gốc ghi đã đăng ký, tác giả sau đó xác nhận gọi đi gọi đến đều thành công | Dự án này nghiệm thu độc lập; chưa cung cấp bằng chứng cuộc gọi gốc mới |
| Passport / WINDERMERE4ROW / Unicom 460-01 | Báo cáo cộng tác viên do upstream thu thập | Cuộc gọi đi và cuộc gọi đến từ điện thoại thường do máy chủ gọi đều thành công | Mọi Passport đều dùng được, quan hệ nhân quả của từng tham số, công cụ này khôi phục an toàn |
| Z30 STA100-3 / di động 460-00 | Bản ghi thất bại tại chỗ của tác giả upstream | Mạng địa phương không bám LTE, khả năng báo cáo là B4/B13 | Mọi Z30 đều không hỗ trợ VoLTE, hoặc đổi cấu hình IMS có thể giải quyết vấn đề băng tần |

Ảnh chụp nhanh Q20 mới ngày 28 tháng 10 ở trạng thái LTE đã bám, IMS idle, không thể tính là cuộc gọi thành công lần nữa trong ngày hôm đó. Phản hồi cuộc gọi đến Q20 thất bại thiếu chẩn đoán đầy đủ theo từng biến thể. Cụm "tại chỗ của tác giả upstream" trong bảng không phải là thực đo độc lập của người duy trì dự án này; chi tiết nguồn xem [bản ghi xác minh](https://github.com/imqinyu/BB10DeviceVoLTEResearch/blob/376f492ade10efad371dca64d49fe39549820844/docs/05-validation-and-evidence.md) trong commit cố định.

## Vì sao Passport tạm hoãn thao tác tự động

Bản ghi đóng góp Passport của upstream mô tả việc sau khi hủy đăng ký provider mã hóa phần mềm thì io-pkt khởi động lại, kết nối USB bị ngắt, và chọn cách để provider giữ lại tới khi khởi động lại. Quy trình Q10 của chúng ta hủy đăng ký provider sau khi dừng IMS tự có, dọn VPN tự có và kiểm tra không còn VPN đang hoạt động; các kiểm tra này chưa đủ để chứng minh Passport sẽ không tái hiện vấn đề đó.

Hiện tại tạm dừng một cách thận trọng theo họ Passport, chứ không tuyên bố mọi Passport đều chắc chắn thất bại. Trước khi hoàn tất chiến lược khôi phục và xác minh trên thiết bị thật, tùy chọn dùng thử nghiệm không thể vượt qua. Dịch vụ phiên bản cũ đã có cũng sẽ không bị công cụ desktop mới tự động dừng, ghi đè hay di chuyển; hãy giữ nguyên hiện trường, xem trạng thái và cung cấp báo cáo đã khử nhạy cảm, để người duy trì căn cứ vào trạng thái Root/addon thực tế, việc dọn IMS/SA và trạng thái tải module mà đưa ra bước khôi phục. Chỉ đổi chương trình phía máy tính không thể sửa code phía điện thoại của phiên bản cũ; đừng hiểu giới hạn mới là phiên bản cũ tự động được sửa.

Để mở lại, ít nhất cần điều kiện tái hiện việc hủy đăng ký rõ ràng, trạng thái sau khi dọn, tính khả dụng của mạng/USB, việc bật lại nhiều lần, khởi động lại bình thường và kết quả cuộc gọi hai chiều thật. Một hướng khác là để provider giữ lại tới khi khởi động lại, nhưng hướng này cần mô hình trạng thái riêng, không thể vẫn báo là "đã khôi phục hoàn toàn".

## Chẩn đoán cuộc gọi đến và xác minh tiếp theo

`incoming_diagnostics` đã báo cáo chỉ mô tả ảnh chụp nhanh cấu hình; `call_acceptance` luôn là `not_assessed`. Provisioning=1 hay UsePreconditions=0 không tương đương với việc nghe được điện thoại.

1. Dùng điện thoại thật gọi đến trước, phán đoán xem INVITE có tới được BB10 hay không.
2. Sau khi tới, phân biệt thiết bị từ chối, đổ chuông, máy chủ CANCEL, nghe máy/ACK và vấn đề âm thanh.
3. Đối chiếu cấu hình người dùng của chính nhà mạng đó, kiểm tra từng mục provisioning, miền thoại kỹ thuật, tham số IR92; mỗi lần chỉ đổi một biến và giữ nguyên trạng thái gốc.
4. Hoàn tất việc xác minh âm thanh hai bên, LTE suốt cuộc gọi, rút USB, khởi động lại bình thường và cuộc gọi dài hơn.

Liệt kê kỹ thuật của upstream `override=5` và DCA `voice_domain_preference_EUTRAN=3` thuộc về hai giao diện khác nhau, không thể thay thế cho nhau. File carrier 36 của Unicom không thể sao chép sang carrier 404 của di động. Cuộc gọi đến thành công cuối cùng của upstream vẫn xuất hiện 183/PRACK, nên không có bằng chứng quy việc tắt preconditions là cách sửa duy nhất; phiên bản này không ghi các tham số ứng cử viên đó.

Phương án dùng dấu chấm nhỏ của BlackBerry làm chỉ báo đăng ký đã được ghi là ứng cử viên tính năng tùy chọn; phiên bản này không cài đặt trình giám sát hay ghi vào Navigator. Thiết kế biểu tượng đại diện cho trạng thái đăng ký cũng phải phân biệt với nghiệm thu cuộc gọi, đồng thời xác minh chữ hoa/thường, trạng thái hết hạn, việc dừng khôi phục và chuyển đổi chế độ máy bay.

## Nguồn và giấy phép

NOTICE của upstream nêu rõ chưa chọn giấy phép cấp dự án, và đã thu thập tài liệu của các cộng tác viên khác. Tác giả đã [trả lời trong issue](https://github.com/Octo-o-o-o/bb10-volte/issues/1#issuecomment-6472554806) cho phép rõ ràng việc tái sử dụng tài liệu của mình; giấy phép cấp dự án vẫn chưa được cập nhật, phạm vi ủy quyền riêng của tài liệu các cộng tác viên khác chưa được xác minh. Chúng ta đã ghi vấn đề giấy phép và ủy quyền đóng góp của bên thứ ba trong [issue xác nhận](https://github.com/Octo-o-o-o/bb10-volte/issues/1#issuecomment-6472384217).

Code mới thêm lần này do chính dự án này viết, bảng tài liệu là bản tóm tắt sự thật và liên kết do chúng ta tự sắp xếp; không tuyên bố lại nội dung upstream theo giấy phép của dự án này hay phân phối lại. Về sau nếu sao chép code hay sản phẩm build, phải giữ lại ghi công, thông báo và nguồn theo giấy phép đã xác nhận. Phần cuối README tiếng Trung và tiếng Anh vẫn giữ lời cảm ơn.

## Bổ sung của tác giả và giới hạn tự khởi động

Tác giả [trả lời trong issue](https://github.com/Octo-o-o-o/bb10-volte/issues/1#issuecomment-6472554806) xác nhận: thiết bị dùng thẻ di động (gọi là sqc-2) chỉ thực hiện được cuộc gọi đi, hai máy còn lại đã thực hiện được cả gọi đi và gọi đến. Chỗ này giữ nguyên lời tác giả, không nâng lên thành thực đo độc lập của công cụ này, cũng không dựa vào tên gọi tắt để thêm ánh xạ mẫu máy mới.

Tác giả sau đó [xác nhận](https://github.com/Octo-o-o-o/bb10-volte/issues/1#issuecomment-6472916859): máy bị kẹt ở hoạt ảnh khởi động là chiếc Classic dùng thẻ di động của anh ấy (gọi là sqc-2), dùng addon để khởi động; anh ấy nghi ngờ cách cấu hình có vấn đề, nguyên nhân vẫn chưa làm rõ, không khuyến nghị tái hiện mạo hiểm. Đây không phải là bằng chứng cho thấy mọi mẫu máy đều sẽ thất bại. Vì vậy, mọi tổ hợp mẫu máy／nhà mạng chưa nghiệm thu chỉ cho phép khởi động thủ công, phải đặt cấu hình `runtime.autostart` thành false; ba mẫu dùng thử đã mặc định tắt tự khởi động. Khi Q20 dùng cấu hình Unicom mặc định, cũng cần tắt tự khởi động trong "Tùy chỉnh → Tùy chọn chạy" rồi kiểm tra lại. Lệnh enable của CLI và lối vào trên điện thoại cũng không thể vượt qua giới hạn này. Tổ hợp đã nghiệm thu Q10 SQN100-3 + tham số Unicom mặc định giữ nguyên tự khởi động như cũ. Passport còn chịu giới hạn vòng đời provider độc lập, việc tắt tự khởi động không làm cho thao tác tự động của nó được phép.

Việc cài đặt phiên bản cũ sẽ không tự đổi cấu hình chỉ vì cập nhật chương trình máy tính; hãy xử lý cấu hình cũ theo quy trình khôi phục hiện có trước, rồi cập nhật theo yêu cầu đã tắt tự khởi động. Cài đặt cũ trên Passport tiếp tục giữ nguyên hiện trường, để người duy trì xác nhận phương án khôi phục. Thiết bị bị ảnh hưởng và lối vào addon đã nhận được bổ sung của tác giả; sự cố hủy đăng ký provider và quy trình khôi phục đầy đủ vẫn cần bằng chứng đã khử nhạy cảm sẵn có, không yêu cầu kích hoạt lại sự cố.
