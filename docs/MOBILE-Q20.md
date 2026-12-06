# Tương thích Q20 với China Mobile

Ngày 2026-10-31, lần này chỉ thao tác trên Classic SQC100-2 / CLASSICATT / BB10 10.3.3.3216. Passport được bảo trì trong một phiên khác, Q10 chưa kết nối. Bản ghi này không thay thế nghiệm thu cho mẫu máy khác, thẻ Mobile khác hay MCC/MNC khác.

## Thông số hiện tại

| Thông số | Giá trị đọc trên máy / lựa chọn |
| --- | --- |
| Mạng nhà | China Mobile 460-00 |
| Đường dẫn SIM | USIM without ISIM, loại 2 |
| Template nhà mạng gốc | 404.xml |
| SHA-256 template gốc | `01093873ac626da82ec30c45a2db18925af12f5f9dec1fdca63c7ef3c70f0598` |
| Dữ liệu thông thường | `cmnet` |
| IMS | `ims`, IPv4v6 |
| Miền nhà của IMS | `ims.mnc000.mcc460.3gppnetwork.org` |
| Cấu hình cài đặt | `q20-sqc100-2-mobile-46000` |
| SHA-256 cấu hình | `d35ba3d9e68e5b05bc55d8a9e33ca2a8275ba24c75a8795731a64f53779c7cb9` |
| Root / điểm vào khi khởi động | Giữ Root v2 hiện có và điểm vào btool đã kiểm chứng |

Cấu hình tái hiện xem [Yêu cầu Mobile](../experiments/q20_autoroot_v2/configurations/mobile-46000-request.json), trạng thái tại chỗ và nghiệm thu tiếp theo lấy [bản ghi máy thật Mobile](../materials/q20-mobile-validation-2026-10-31.json) làm chuẩn. Hiện IMS độc lập đã đăng ký, nghiệm thu cuộc gọi thủ công và khôi phục tự động vẫn đang tiến hành.

## Chuyển từ cấu hình China Telecom

Thẻ cũ đã được chủ máy đổi sang Mobile, nhưng trình quản lý Telecom cũ và IMS gốc đã thoát, vẫn còn cấu hình cũ và IMS VPN. Trước tiên đóng băng bản sao lưu riêng gồm 203 file, 9.919.546 byte, rồi kiểm chứng từng hàm băm trên máy tính; tắt tự khởi động cũ, khôi phục PPS, file định danh, nguồn DCA và giá trị gốc của UE/giọng nói, xóa IMS VPN thuộc sở hữu của mình. Giữ lại software crypto provider cho tới khi chủ máy khởi động lại bình thường từ menu nguồn.

Sau khi khởi động lại bình thường, kiểm tra provider=-1, voice=0, VPN trống và cấu hình nhà mạng sạch, xác nhận SIM 460-00 hiện tại, dữ liệu cmnet và LTE, rồi gọi bộ chọn cấu hình và cố định hàm băm nội dung của 404.xml gốc trên điện thoại. Lần khởi động Mobile không gọi quy trình tiền xử lý UE1/data_centric của Telecom.

Khi khởi động lần đầu, tiến trình IMS gốc vẫn đang chờ profiles chưa cấu hình. Công cụ đã đối chiếu tiến trình duy nhất, đường dẫn thực thi và tham số gốc, cấu hình trống, không VPN, không REGISTER/INVITE và điện thoại đang rảnh, rồi gửi một SIGTERM qua hàm bàn giao có hàm băm cố định. Chỉ sau khi tiến trình cũ thoát và vượt qua kiểm tra baseline sạch trở lại thì IMS độc lập mới khởi động. Không kết thúc hàng loạt theo tên tiến trình, cũng không cưỡng chế kết thúc tiến trình chưa biết.

## Phạm vi ứng dụng

Ứng dụng đối chiếu SIM và XML thực tế đang tải theo cấu hình nhà mạng đã cài; lần khởi động Mobile dùng bước kiểm tra trước bình thường, lần khởi động Telecom tiếp tục yêu cầu bản sao lưu DCA của riêng nó. Manifest trên điện thoại phải khớp hàm băm cụ thể đã kiểm chứng trong chương trình; phiên bản chưa biết sẽ bị từ chối thao tác trước khi tải probe quản lý và cấp PathTrust. Ứng dụng quản lý chiếc Q20 đã cài bản tương thích độc lập này, không cung cấp cài đặt một chạm cho máy mới hay tự động chuyển khi đổi thẻ.

Toàn bộ SIP, số điện thoại, định danh suy ra từ SIM và tài liệu SSH chỉ lưu trong thư mục riêng; bản ghi công khai cung cấp cấu hình, hàm băm, quy trình và kết luận nghiệm thu đã khử nhạy cảm. Tin nhắn SMS/MMS, các MNC Mobile khác và độ ổn định lâu dài chưa được nghiệm thu.
