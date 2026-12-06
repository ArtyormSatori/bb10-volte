# Bản ghi đối chiếu BB10 VoLTE Addon (2026-10-29)

**Tiếng Việt** | [简体中文](UPSTREAM-ADDON-COMPARISON.zh.md) | [English](UPSTREAM-ADDON-COMPARISON.en.md)

Bản ghi này so sánh [bài đăng phát hành](https://bb10.root.sx/blog/volte) và commit [8ac271b](https://github.com/bb10root/bb10-volte/tree/8ac271b5b1170ae98c60dd248dc5c4485edf95f3) của `bb10root/bb10-volte`, với đường cơ sở so sánh của dự án này là `08224a8`. Kết luận rút ra từ việc kiểm tra mã nguồn, chưa cài đặt hay chạy addon đó trên điện thoại. Tóm tắt đọc được bằng máy xem tại [upstream-addon-research.json](../materials/upstream-addon-research.json).

## Lợi ích đã thực hiện trong đợt này

Mục "kiểm tra chi tiết" trên desktop và bản tóm tắt chẩn đoán có thể sao chép, xuất được giải thích sáu giá trị đọc trong danh sách trắng của `incoming_diagnostics` hiện có: trạng thái IMS, mạng mang, VoLTE provisioning, miền voice kỹ thuật, miền voice DCA và IR92 preconditions. Giá trị thiếu hoặc không hợp lệ vẫn giữ là "không rõ", giá trị quan sát được không đánh dấu đạt hay không đạt; miền voice kỹ thuật và miền voice DCA giữ nguyên là hai enum khác nhau. Ảnh chụp đăng ký và tham số không thay thế nghiệm thu thực tế như nhận cuộc gọi đến, âm thanh hai chiều. 

Lần này chỉ bổ sung phần hiển thị trên desktop và tài liệu ngoại tuyến. Probe trên điện thoại, payload phía điện thoại, bản vá, tham số nhà mạng, ngưỡng cài đặt/khôi phục và phạm vi hỗ trợ giữ nguyên, không thêm lần đọc hay ghi cấu hình nào trên điện thoại. Tài liệu này không đi vào bản ghi thành công cuộc gọi của model chính xác, không thay đổi `hardware_validation` hay `call_acceptance`. Bằng chứng thực máy và giới hạn hiện có xem tại [nghiên cứu cộng đồng](COMMUNITY-RESEARCH.md) và [bản ghi nghiệm thu](VALIDATION.md).

## Có thể nghiên cứu tiếp, chưa áp dụng

| Hướng | Sự thật phía upstream | Quyết định và yêu cầu kiểm chứng của dự án này |
| --- | --- | --- |
| Khởi động IMS gốc | [Trình quản lý](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/src/ims_manager.c#L391) khởi động trực tiếp `ims_rrm` gốc, đồng thời sửa DCA, provisioning và miền voice kỹ thuật. | Có thể khám phá để giảm phụ thuộc vào bản vá nhị phân; điều này không chứng minh dự án này đã nghiệm thu việc Q10 có thể bỏ bản vá VoPS. Cần thí nghiệm độc lập và đối chiếu cuộc gọi đến/đi thực tế cùng khả năng khôi phục. |
| Tham số nhà mạng | Có cấu hình Unicom 36, Mobile 404, Vodafone Ukraine 339, xem bảng dưới. | Dùng làm mẫu về khác biệt tham số; không nhập toàn bộ XML, không thêm tổ hợp đã hỗ trợ. Chỉ sửa từng mục mới có thể phân biệt được hiệu quả. |
| Biểu tượng BlackBerry trên thanh trạng thái | [Trình giám sát](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/src/berry_monitor.c#L34) đọc PPS của IMS rồi ghi vào Navigator, đường thoát thử khôi phục theo trạng thái BBM/RCP. | Có lợi ích về khả năng quan sát, nhưng cần ghi UI trên điện thoại, kiểm chứng trạng thái cũ/viết hoa/thoát/chế độ máy bay/xung đột. Hiện giữ làm ứng viên, không diễn giải biểu tượng thành cuộc gọi thành công. |
| Thống kê sự kiện và khôi phục | [Giám sát PPS](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/src/ims_manager.c#L572) ghi lại tình trạng rớt mạng và kết nối lại. | Có thể dùng để thiết kế quan sát và nghiệm thu tiếp theo; hiện không thêm giám sát thường trú, không áp dụng chính sách ép khởi động lại IMS của họ. |
| Tham số software provider | [Module phụ trợ](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/src/devnp-volte-swcrypto.c#L13) gọi `swcryptoattach(0)`, dự án này gọi với tham số `1`. | Khác biệt mã nguồn không chứng minh được ngữ nghĩa BB10 của nó hay hiệu quả khôi phục trên Passport. Không sửa tham số, cũng không vòng qua các giới hạn hiện có về quyền sở hữu, VPN và model. |

Phần so sánh dưới đây chỉ giới hạn ở **đoạn dịch vụ IMS** của ba file XML upstream và [bộ tạo đoạn IMS](../device/profiles.py) của dự án này, không phải kết luận về xác thực mạng. Trường bị lược không đồng nghĩa với `false`, ngữ nghĩa mặc định thực tế chưa được đợt kiểm chứng này xác minh.

| Trường | Ba mẫu upstream | Dự án này |
| --- | --- | --- |
| `AlwaysOn` | `false` | `true` |
| `DisableDAD` | `true` | Không đặt tường minh |
| `RequestSignallingBearerViaPCO` | `true` | Không đặt tường minh |
| `RequestPCSCFViaPCO` | `true` | `true` |
| Loại IP | `IPv4v6` | Mặc định `IPv4v6`, cấu hình tùy chọn |

Nguồn: [Unicom](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/pkg/data/carrier-36-volte.xml#L88), [Mobile](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/pkg/data/carrier-404-volte.xml#L88), [Vodafone Ukraine](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/pkg/data/carrier-339-volte.xml#L75).

Việc triển khai biểu tượng còn một số chi tiết cụ thể cần kiểm chứng: [phán đoán kết nối](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/src/berry_monitor.c#L34) chỉ nhìn PPS công khai, so sánh theo chữ hoa `LTE`, chưa đối chiếu tiến trình của chính nó còn sống hay REGISTER 200 của vòng này; [tắt biểu tượng](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/src/berry_monitor.c#L89) dùng độ dài chuỗi bật ngắn hơn, ghi thiếu ký tự xuống dòng ở cuối. Lần này chưa kiểm chứng PPS có chấp nhận lần ghi đó hay không, không thể dựa vào đó khẳng định biểu tượng chắc chắn sẽ lỗi. Kết luận đăng ký của dự án này tiếp tục dùng bằng chứng kết hợp gồm trình quản lý, IMS gốc còn sống và trạng thái đăng ký hiện tại.

## Hành vi không áp dụng và ưu điểm của giải pháp hiện có

| Điều kiện kích hoạt và sự thật mã nguồn | Tác động | Hành vi giữ lại của dự án này |
| --- | --- | --- |
| Khi thư mục dữ liệu có nhiều file carrier XML, [find_carrier_xml](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/src/ims_manager.c#L300) trả về file khớp đầu tiên; nó không so sánh carrierID của SIM, đường dự phòng còn dùng MNC. Chỗ khác trong provisioning có phân tích carrierID nhưng không dùng cho lựa chọn này. | Có thể chọn cấu hình của nhà mạng khác cho CDSC; thứ tự thư mục không đảm bảo khớp. | Kiểm chứng cấu hình gốc và APN dữ liệu theo SIM hiện tại, chỉ thay đoạn IMS của cấu hình đó. |
| [incoming_ready_pps](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/src/ims_manager.c#L250) chỉ kiểm tra provisioning và preconditions. | `INCOMING_READY` không chứng minh cuộc gọi đến thực tế đã tới, đổ chuông, được nhận hay có âm thanh hai chiều. | Tách riêng quan sát cấu hình với nghiệm thu cuộc gọi thực tế, `call_acceptance=not_assessed`. |
| [Quy trình bật](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/src/ims_manager.c#L457) ghi đè cấu hình miền voice của bốn nguồn DCA, và sửa XML provisioning. [Đường kết thúc](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/src/ims_manager.c#L688) không có khôi phục cấu hình, dọn IMS/VPN hay hủy đăng ký provider. | Việc tiến trình thoát không có nghĩa đã khôi phục về trạng thái trước khi cài; việc dọn dẹp triển khai ngoài các đường này chưa được kiểm chứng. | Tự khôi phục trạng thái của mình qua sổ cái, bằng chứng quyền sở hữu, kiểm tra thay đổi đồng thời và đọc lại sau khôi phục. Việc khôi phục provider trên Passport vẫn bị giới hạn. |
| [Giám sát mạng](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/src/ims_manager.c#L627) mất LTE/SIM/Data là dừng IMS; [đường kết nối lại](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/src/ims_manager.c#L520) cũng không kiểm tra lại cuộc gọi có đang rỗi không. Công cụ dừng khớp theo [chuỗi con dòng lệnh](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/src/sys_utils.c#L319), có thể leo từ TERM lên KILL. | Có thể ảnh hưởng cuộc gọi/phiên vẫn còn sống hoặc IMS không thuộc về trình quản lý đó; kiểm tra mã nguồn không có nghĩa mọi thiết bị đều sẽ gặp lỗi. | Biến động LTE ngắn trong lúc chạy giao cho IMS gốc xử lý; bàn giao khởi động tiếp tục yêu cầu tổ hợp đã nghiệm thu cụ thể, tiến trình chính xác và bằng chứng rỗi. |

Phạm vi bản vá, sổ cái khôi phục và bàn giao khởi động hiện tại của Q10 xem tại [mô tả thiết kế](DESIGN.md). Lần này không có thêm bằng chứng thực máy nào về khởi động lại, cuộc gọi dài, chờ dài hạn, chế độ máy bay hay vòng đời provider. Tổ hợp chưa nghiệm thu vẫn chỉ cho phép khởi động thủ công, thao tác tự động trên Passport tiếp tục tạm hoãn.

## Nguồn và giấy phép

[README](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/README.md) và [LICENSE](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/LICENSE) của upstream tuyên bố GPL-3.0. Dự án này lần này chỉ lưu trữ các sự thật do chính dự án tự tổng hợp và liên kết nguồn, không nhập mã nguồn, XML, nhị phân hay ZIP phát hành của upstream, cũng không tuyên bố lại tài liệu upstream thành giấy phép của dự án này. Về sau nếu cần tái sử dụng hay phân phối mã, phải đối chiếu riêng giấy phép và nguồn tài liệu bên thứ ba.
