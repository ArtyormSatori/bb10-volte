# Bản ghi chẩn đoán mạng Telecom trên Q20

Phản hồi cộng đồng ngày 2026-10-29: Classic SQC100-4 / OS 10.3.3.3216, SIM Telecom. Dưới đây chỉ gồm các trường liên quan tới sự cố, không chứa định danh thiết bị hay người dùng.

## 2026-11-01 · Phản hồi tiếp theo sau 0.5.0-r8

**Cập nhật dữ liệu trả về trong ngày:** đã nhận `Desktop.rar`, trong đó 8 file cấu hình/khởi động khớp hoàn toàn với mục tương ứng trong gói web của upstream. Người phản hồi giải thích lại: file 446 tự viết không có tác dụng, gói web từng khôi phục cuộc gọi, nhưng SMS và việc khôi phục sau khi rút SIM bất thường. Bản ghi thu thập lần này chủ yếu là lỗi tương thích lệnh, chưa lấy được ảnh chụp mạng hiệu quả. Xem [kết luận đối chiếu dữ liệu trả về](SQC1004-RETURNED-EVIDENCE.md); câu hỏi bổ sung và lệnh chỉ đọc đã gộp thành [danh sách vòng hai](SQC1004-FOLLOWUP-R2.md). Dưới đây giữ nguyên bằng chứng và suy luận của các giai đoạn trước, không còn coi việc quy nguyên nhân ban đầu cho 446 là sự thật đã xác nhận.

Ảnh chụp mới của cùng mẫu phần cứng vẫn chưa vào mạng bình thường: `network_service=1` chứa cờ dịch vụ khẩn cấp mà không có bit dữ liệu LTE, `data_service_mode=ON`, `data_services_status=OFF`, `data_connected=false`, APN không xác định. Các giá trị enabled/connectable/active của internet là true không thể bù cho các điều kiện thất bại này. Mọi kiểm tra bao phủ cấu hình đều qua; `ims_count=1` là một mục chờ khác, số lượng tiến trình không đủ để xác định nó đến từ hệ thống hay công cụ khác.

Ba mục chặn trong báo cáo gốc là hợp lệ; khiếm khuyết desktop phát hiện được là kết luận chính hiển thị số lượng IMS lên trước, văn bản ON/OFF mơ hồ, và gợi ý trong danh sách dài bị cắt. Bản sửa chưa phát hành ưu tiên hiển thị trực tiếp lỗi vào mạng, phân biệt rõ cài đặt ON với thực tế OFF; sau khi chọn mục trong danh sách, hiển thị đầy đủ cách xử lý xuống dòng bên dưới. Việc sao chép tóm tắt và giao diện dùng cùng một cách diễn giải, không coi giá trị chưa biết là tắt hay bằng 0.

Báo cáo dùng mẫu dùng thử `china-telecom` chung, không có sửa vào mạng `lte_attach`. Điều kiện vào của ba nhà mạng tự động thích ứng cho Q20 là **SQC100-2 / CLASSICATT**, báo cáo **SQC100-4** này nằm ngoài phạm vi đó; việc tích vào dùng thử nghiệm sẽ không mở rộng điều kiện vào mẫu máy của quy trình ba nhà mạng. Giao diện và tóm tắt mới thêm giải thích sự khác biệt này, vẫn theo quy tắc payload phía điện thoại, điều kiện vào, sao lưu và khôi phục. Dù sau đó tiến trình IMS tự thoát, trở ngại mạng hiện tại vẫn tồn tại.

Vòng này chỉ có ảnh chụp do người dùng cung cấp, không kết nối điện thoại của người phản hồi, **chưa sửa hay nghiệm thu việc vào mạng và cuộc gọi thật của điện thoại đó**. Dữ liệu hiện có thiếu nguyên nhân từ chối đăng ký, nguồn gốc tiến trình IMS và việc kiểm chứng chính sách của phiên bản phần cứng này, không thể kết luận công tắc dữ liệu, APN hay băng tần là nguyên nhân duy nhất. Về sau nên đối chiếu các thông tin này và dữ liệu di động thực tế trên máy gốc; không thể dùng việc xóa cấu hình, kết thúc IMS chưa rõ hay áp tham số SQC100-2 để thay cho việc xác định vị trí. Bản ghi thuật lại thành công độc lập của SQC100-4 xem trong `materials/q20-peer-telecom-comparison-2026-10-31.json`, nó thiếu đường dẫn tải cuối cùng và số đọc chính sách gốc, vẫn chưa cấu thành nghiệm thu thực máy của công cụ này.

Bổ sung SSH sau đó: người dùng xác nhận trong tình trạng "không làm gì" thì không lên được 4G. Hai lần đọc `/pps/services/ims/status_public` đều là `default_ran::lte`, `status::disconnected`, `sys_list={"cellular":"disconnected"}`, `profiles=[]`; `/pps/services/ims/status_persistent` chỉ có đầu đối tượng. Loại truy cập IMS mặc định ở đây không chứng minh mạng vô tuyến đã đăng ký bình thường; profiles trống và đối tượng trạng thái bền trống cũng không thể một mình chứng minh cấu hình hỏng hay cần viết bổ sung thủ công.

Chỉ riêng đầu ra PPS nêu trên không cung cấp bằng chứng vào mạng ở tầng vô tuyến bình thường hay dữ liệu thực tế thành công, không làm thay đổi trở ngại cài đặt của ảnh chụp đó. Số đọc `ue_usage_setting` và miền thoại ở tầng cấu hình cũng không thay thế được việc đọc lại thực tế đã có hiệu lực của baseband. Sau đó người dùng bổ sung manh mối thành công trong lịch sử như sau.

### Manh mối thành công trong lịch sử của cùng máy cùng SIM

Lần lấy chứng cứ từ xa này dùng [danh sách chỉ đọc và dữ liệu trả về của SQC100-4](SQC1004-READONLY-COLLECTION.md): trạng thái hiện tại và file đã lưu lúc thành công được trả về riêng, giữ lại gói cũ, lệnh thực tế của AI và dòng thời gian thay đổi, không yêu cầu cài đặt lại để tái tạo hiện trường.

Người dùng giải thích thêm: cùng một chiếc SQC100-4, cùng một SIM Telecom, từng dùng phiên bản cũ của dự án này phối hợp thao tác hỗ trợ bằng AI để lên mạng, gọi điện thành công. Trước đó còn trích dẫn [trang bb10root VoLTE Addon](https://bb10.root.sx/blog/volte). Chưa lấy được phiên bản dự án lúc đó, thao tác cuối cùng của AI, payload và cấu hình lúc thành công, cùng quá trình thay đổi từ thành công tới thất bại; không thể chỉ dựa vào liên kết trang web mà khẳng định thực tế dùng plugin gốc của upstream. Việc công cụ hiện tại chưa đưa phiên bản phần cứng này vào tự động thích ứng không tương đương với việc phần cứng hay SIM đã được chứng minh là không dùng được.

Trọng tâm điều tra vì vậy chuyển sang tái tạo trạng thái thành công trong lịch sử: xác nhận có thiếu cấu hình vào mạng, đường dẫn tải hay bước khởi động mà AI đã thêm hay không, đồng thời kiểm tra quá trình dừng, flash lại, di chuyển hay cập nhật; bằng chứng hiện có chưa đủ để lựa chọn giữa các nguyên nhân này. Không được coi "khôi phục lên mạng trước" là tiền đề vòng tròn khi chưa có phương án thích ứng vào mạng, cũng không thể chỉ gỡ kiểm tra mạng hiện tại để thay cho việc thích ứng.

Phát lại ngoại tuyến cùng một nhóm sự thật công khai: bản kiểm tra trước phiên bản cũ `c643c2b`, `deae82e` phán loại LTE là qua, nhưng vẫn từ chối cài đặt do trạng thái APN chưa biết và đường cơ sở IMS; `0d03ddc`, `e942ced`, `9850415` còn báo rõ dịch vụ khẩn cấp. Cả năm phiên bản đều có `can_install` và `can_start` là false. Việc phát lại dùng định nghĩa profile/native chung hiện tại, chỉ so sánh hàm kiểm tra trước, không phải chạy năm gói cài đặt lịch sử, càng không đại diện cho việc tái hiện thao tác của AI lúc đó. Do đó chưa có căn cứ để quy thất bại cho việc phiên bản mới siết riêng kiểm tra bitmap LTE.

Bản ghi thuật lại Telecom SQC100-4 tại chỗ ngày 2026-10-31 còn có manh mối khác: từng xuất hiện carrier ID là 446, nhưng đường dẫn CDSC thực tế lại trỏ tới `carrier-339-volte.xml`, sau đó nói đã điều chỉnh file và khởi động lại thì khôi phục. Chưa xác nhận bản ghi đó chính là hiện trường thành công của người phản hồi lần này. Commit cố định công khai của upstream `8ac271b` có [find_carrier_xml](https://github.com/bb10root/bb10-volte/blob/8ac271b5b1170ae98c60dd248dc5c4485edf95f3/src/ims_manager.c#L300) trả về mục đầu tiên trong thư mục có tên file bắt đầu bằng `carrier-` và chứa `.xml`, không đối chiếu carrier ID của SIM; việc thêm `.disabled` vẫn thỏa điều kiện tên file này. Vì vậy không thể lặp lại trực tiếp thao tác đổi tên trong bản ghi thuật lại, vẫn cần lấy đường dẫn tải thực tế và cấu hình 446 đã thành công. Trang web upstream và thư mục mã nguồn hiện tại không tự mang mẫu Telecom 446, điều này cũng yêu cầu đối chiếu xem AI có bổ sung cấu hình hay không, chứ không giả định tải bản gốc là tái hiện được.

## Các sự thật đã quan sát

- `cnice/status` có `internet`; `enabled=true`, `connectable=false`, `active=false`, không có trường `apn` hay `connected`; `data_services_status=OFF`.
- `radioctrl/status_public` báo `power_status=ON`, `network_technology=["lte"]`, `network_service=1`, LTE `active_bands=16`, `band_capability=16846939`.
- `446.json` do người dùng cung cấp trước đó chỉ bao phủ APN internet là ctlte, không có đoạn IMS. File gốc `/etc/carrier/config/446.xml` được báo cáo có SHA-256 là `d94f9b7eaa664a9ac496475e706bb837c364635400dd1af9a79608337d57f407`, giống mẫu gốc tại chỗ; APN internet trong mẫu là ctnet.

Trạng thái dịch vụ dữ liệu OFF là trạng thái thực tế, không chứng minh người dùng đã tắt cài đặt. r6 chỉ thu thập ở chế độ chỉ đọc `data_service_mode` của `cnice/status_persistent`, không đọc được thì đánh dấu chưa biết, không ghi vào đối tượng đó. Cũng không đọc hay xuất nội dung khác của nó.

## Căn cứ liệt kê dịch vụ mạng

SHA-256 của mẫu cellular-control gốc tại chỗ: `1fb9b34d9e4b401ce2e7add1dff20f1c8c08dc926d6f25b0ae6b586f122470ec`.

Kiểm tra ngoại tuyến Thumb `service_to_str` của nó (địa chỉ `0x5aff0`): `0x5b000` so sánh tham số 1, `0x5b002` nhảy tới `0x5b118`, `0x5b11a` trả về chuỗi EMERGENCY. Ngoài ra còn có nhánh 0→NONE, 0x100→DATA, 0x200000→DATA_LTE. Đây là bằng chứng mẫu gốc của BB10, không mượn định nghĩa giá trị của Android hay BlackBerry Java cũ.

r6 chỉ so sánh số nguyên có bằng 1 hay không, sau đó chứng minh là sai: các giá trị này là cờ bit có thể kết hợp. r7 đọc theo bit 0x1 (EMERGENCY) và 0x200000 (DATA_LTE), khi cờ khẩn cấp tồn tại mà bit dữ liệu LTE thiếu, hoặc bitmap thiếu/loại không hợp lệ thì đều không cho kiểm tra mạng qua. Mẫu gốc này chưa được xuất lại từ thiết bị của người phản hồi; việc liệt kê không thêm thao tác ghi hay vượt qua kiểm tra file hệ thống/gốc hiện có.

## Phản hồi sau r6 và sửa r7

Báo cáo cùng ngày lúc 21:35 xuất hiện `data_service_mode=ON`, `data_services_status=ON`, internet active/connectable/connected đều true, APN lúc chạy là ctnet, nhưng người dùng xác nhận giao diện điện thoại vẫn là ctlte, thực tế không lên được mạng và chỉ gọi khẩn cấp.

`network_service` của báo cáo đó là `33555457`, tức `0x02000401`, bao gồm:

- `0x1`: EMERGENCY.
- `0x400`: CONCURRENT_VOICE_AND_DATA.
- `0x02000000`: IMS_VOICE_SUPPORTED.

Nó không chứa `0x00200000` (DATA_LTE). Cờ khả năng không thể bù cho trạng thái khẩn cấp, cũng không thay thế được dịch vụ dữ liệu LTE bình thường. Hiển thị "chỉ còn trạng thái trước khi cài đặt" của r6 đã bỏ sót mâu thuẫn này, không thể dựa vào đó phán mạng đã khôi phục; r7 sửa kiểm tra bitmap kết hợp, dù giả định các điều kiện trước khi cài đặt khác đều qua, vẫn chặn cài đặt, cập nhật và khởi động.

Mẫu qct_rrm tại chỗ (SHA-256 `71835f701affcb9254eadb4ee299e8f7d07547543b3e0f61519456b8241dcb3b`) có `ss_determineNetworkServiceLte` đặt bit dữ liệu LTE tại `0x7e852`; `0x7e8c4..0x7e8de` dựa vào trường IMS voice support để đặt riêng `0x02000400` (hằng số nằm tại `0x7e90c`). Hai đường độc lập, hỗ trợ sự phân biệt giữa khả năng và dịch vụ thực tế nêu trên. Bitmap mẫu LTE Q10 sẵn có tại chỗ là 2098186, tức `0x0020040a`, chứa bit dữ liệu LTE mà không có bit khẩn cấp; không lấy nó làm nghiệm thu thực máy Q20.

Chưa thể xác định số đọc không nhất quán giữa các tầng đến từ độ trễ trạng thái, cấu hình chưa có hiệu lực, kết nối mất hiệu lực hay nguyên nhân khác. r7 giữ nguyên quan sát chỉ đọc gốc và diễn giải từng bit, không dùng một tầng để ghi đè tầng khác, cũng chưa nới giới hạn thư mục bao phủ APN.

## Giới hạn diễn giải băng tần

Diễn giải bitmap khả năng 16846939 theo quy tắc bit thứ N−1 ứng với Band N, được B1/2/4/5/7/13/17/25, khớp với trang giới thiệu hệ thống của đối tác; theo cùng cách diễn giải, bitmap hoạt động 16 ứng với B5. Việc đối chiếu chéo này hỗ trợ manh mối B5, nhưng không chứng minh nó là cell Telecom, không chứng minh đã đăng ký thành công, cũng không chứng minh nguyên nhân từ chối. Sản phẩm giữ nguyên giá trị gốc, không hiển thị bitmap 16 thành B16.

## Phạm vi sửa và mục chờ kiểm chứng

r7 giữ nguyên quan sát của r6 về dịch vụ internet và cài đặt, đồng thời sửa việc bỏ sót phán đoán cờ khẩn cấp kết hợp. Việc APN thật khớp, boolean connected=true, bit dịch vụ dữ liệu LTE ở tầng vô tuyến và không có cờ khẩn cấp vẫn chưa đủ để chứng minh lên mạng hay gọi điện thật, chỉ là điều kiện cần của kiểm tra trước. Cấu hình chưa biết, thư mục bao phủ APN và các điều kiện trước khi cài đặt khác tiếp tục xử lý theo quy tắc gốc.

Chưa xác nhận cài đặt dịch vụ dữ liệu, nhà mạng đang trú lúc đó, nguyên nhân từ chối đăng ký, hay việc dùng ctnet/tự chọn mạng sau đó có vào mạng được hay không. Không thể dựa vào đó tuyên bố B3 không hỗ trợ là nguyên nhân duy nhất, cũng không thể hứa đổi APN, xóa file bao phủ, Root hay cài VoLTE là sửa được. Bằng chứng hiện có không hỗ trợ việc tự sửa baseband hay cấu hình nhà mạng.

## Nhận diện PLMN và phạm vi thích ứng VoLTE

Cập nhật ngày 2026-11-23.

PLMN gồm MCC ba chữ số và MNC hai hoặc ba chữ số, số 0 ở đầu của MNC có ý nghĩa. `sim_plmn` lấy từ mạng gốc của SIM (HPLMN), là căn cứ chọn mẫu VoLTE. `serving_plmn` lấy từ mạng phục vụ hiện tại ở tầng vô tuyến, khi roaming có thể khác mạng gốc, khi chưa lấy được mạng phục vụ hợp lệ thì để trống. Kết quả tìm sóng, tên hiển thị của nhà mạng hay số điện thoại của SIM đều không thay thế được mạng gốc. [3GPP TS 23.003](https://www.etsi.org/deliver/etsi_ts/123000_123099/123003/17.10.00_60/ts_123003v171000p.pdf)

### Trung Quốc đại lục

| Nhà mạng hoặc mục đích | PLMN | Trạng thái dự án |
| --- | --- | --- |
| China Mobile | 460-00, 02, 04, 07, 08 | Lối vào cấu hình tự động hiện có, thực đo theo mẫu máy, SIM thật và phiên bản |
| China Unicom | 460-01, 06, 09 | Lối vào cấu hình tự động hiện có, thực đo theo mẫu máy, SIM thật và phiên bản |
| China Telecom | 460-03, 05, 11, 12 | Lối vào cấu hình tự động hiện có, thực đo theo mẫu máy, SIM thật và phiên bản |
| China Mobile | 460-13 | Cho phép dùng mẫu ứng cử viên China Mobile để thử tự động, giao diện ghi chú chưa thực đo |
| China Broadcasting Network | 460-15 | Cho phép dùng tuyến cấu hình gốc để thử tự động, băng tần LTE thực tế và IMS chờ kiểm chứng |
| China Tietong | 460-20 | Cho phép dùng tuyến cấu hình gốc để thử tự động, 2G/GSM-R không thỏa điều kiện LTE |

Ba dòng đầu mô tả điều kiện vào hiện có của dự án. China Mobile trong bản cáo bạch niêm yết việc cấp mã 460-13 và thời hạn hiệu lực. Bảng mã do China Unicom Americas phát hành liệt kê 460-20 là China Tietong, Cục Đường sắt Quốc gia định nghĩa GSM-R là mạng chuyên dụng cho điều độ và an toàn vận hành đường sắt. Việc chỉ thấy 460-20 không đủ để xác định nguồn của trường trên màn hình điện thoại hay mạng truy cập thực tế. [Bản cáo bạch của China Mobile](https://static.cninfo.com.cn/finalpage/2021-12-21/1211972455.PDF) · [Bảng mã China Unicom Americas](https://unicomam.com/zh/tools/mcc-mnc/cn/) · [Văn bản GSM-R của Cục Đường sắt Quốc gia](https://www.nra.gov.cn/jglz/sbjg/fgsb/202204/t20220405_292249.shtml)

### Ứng cử viên thử đo ở thị trường khác

Bảng dưới liệt kê ví dụ PLMN có thể thử tự động theo tuyến cấu hình gốc. Tuyến này áp dụng cho các mã mạng gốc hợp lệ khác, giao diện ghi chú chưa thực đo. Việc phân bổ căn cứ vào công báo hay tài liệu của cơ quan chủ quản được trích dẫn.

| Khu vực | Ví dụ PLMN |
| --- | --- |
| Hồng Kông | 454-00 HKT, 454-03 Hutchison, 454-06 SmarTone, 454-12 China Mobile Hồng Kông |
| Ma Cao | 455-01 CTM, 455-03 Hutchison, 455-07 China Telecom Ma Cao |
| Đài Loan | 466-92 Chunghwa Telecom, 466-97 Taiwan Mobile, 466-01 Far EasTone |
| Nhật Bản | 440-10 NTT DOCOMO, 440-11 Rakuten Mobile |
| Hàn Quốc | 450-05 SK Telecom, 450-06 LG U+, 450-08 KT |
| Anh, Đức | 234-15 Vodafone UK, 262-01 Telekom Deutschland |
| Mỹ | 310-260 T-Mobile USA, 310-410 AT&T Mobility |

[Phụ lục công báo ITU E.212](https://www.itu.int/dms_pub/itu-t/opb/sp/T-SP-E.212B-2023-PDF-E.pdf) · [Tài liệu cấp mã nhận diện mạng di động của NCC Đài Loan](https://www.ncc.gov.tw/chinese/show_file.aspx?file_sn=40977&table_name=news)

Khi thử tự động, chương trình đối chiếu USIM hiện tại, HPLMN thực tế, cấu hình nhà mạng gốc và bản sao lưu khôi phục. Nhà mạng khác dùng XML gốc tương ứng với SIM này để tạo ứng cử viên, suy ra APN dữ liệu và tham số IMS có thể nhận diện theo cấu hình gốc. Khi cấu hình gốc thiếu, OTA ghi đè, đường dẫn SIM không khớp hay điều kiện LTE không được thỏa mãn, chương trình sẽ hiển thị nguyên nhân chặn cụ thể. Bản ghi thực đo vẫn cần bao phủ dữ liệu LTE, đăng ký IMS, cuộc gọi hai chiều và âm thanh, SMS, khởi động lại và khôi phục.

Ứng cử viên dịch vụ thống nhất chỉ chấp nhận bao phủ v3 trống đã thu thập và đối chiếu trên SQW100-1 là `36.json` / `404.json`. File phải là file thường và khớp từng byte với danh sách dịch vụ trống, tên file khác, symlink, nội dung không trống hay đã sửa vẫn sẽ chặn. File hiện có được giữ nguyên tại chỗ. Sau khi cài đặt thực máy đó sửa nền bằng cấu hình trống, lần khởi động bình thường đọc được LTE và IMS 200 OK. Chủ máy báo cáo lần thực đo này bình thường. Kết quả từng mục về cuộc gọi, âm thanh, SMS, dữ liệu và khôi phục được giữ theo phạm vi bản ghi thực máy gốc.


### KT M Mobile Hàn Quốc 450-08

[Issue #10](https://github.com/Octo-o-o-o/bb10-volte/issues/10) báo cáo Classic Verizon SQC100-5 hiển thị hệ thống `MM#6`, không có LTE, và ứng dụng nhắc đã phát hiện ISIM. Nếu tin nhắn gốc xác nhận đây là nguyên nhân từ chối EMM/MM 3GPP số 6, diễn giải theo tiêu chuẩn là *Illegal ME*. Chỉ dựa vào hiển thị của thiết bị không thể xác định lý do từ chối cụ thể của mạng. KT M Mobile cung cấp đăng ký mẫu máy cho một số thiết bị mua ngoài, hãy nhờ nhà mạng xác nhận mẫu máy chính xác và tư cách dịch vụ. ISIM thuộc về đường xác thực IMS độc lập, hiện vẫn cần SIM thật và quy trình xác thực gốc để kiểm chứng. [3GPP TS 24.301](https://www.etsi.org/deliver/etsi_ts/124300_124399/124301/18.07.00_60/ts_124301v180700p.pdf) · [Giải thích chính thức của KT M Mobile](https://www.ktmmobile.com/cs/faqList.do?ctgVal=05&pageNo=2&sbstCtg=05)

Giữ nguyên cài đặt mạng hệ thống và cấu hình gốc, trên máy tính chạy `python tools/ai_skill.py --lang en volte probe`, hoặc kiểm tra trạng thái trên bản điện thoại rồi xuất chẩn đoán. Có thể báo cáo `sim_plmn`, `serving_plmn`, `sim_has_isim`, `radio_lte`, `lte_data_connected`, `lte_bands_disabled` (từ r60 trở đi chỉ nhắc khi vô tuyến đã bật, chưa trú LTE và bitmap khả năng LTE bằng 0, sẽ không báo nhầm trong lúc 3G/2G/tìm mạng), phiên bản ứng dụng và giao diện hệ thống có hiển thị nguyên nhân từ chối hay không. Trước hết xác nhận cùng SIM trên thiết bị tương thích đã biết có truy cập được LTE hay không, và Classic ở trạng thái gốc có truy cập được hay không. Phản hồi chỉ cần các trường này và kết quả quan sát. SIM ngoài `460` ở nước ngoài (gồm trường hợp tích `allow_isim` để giữ thông tin xác thực ISIM gốc hay fallback `0.xml` gốc) có thể thử đo qua trang cấu hình nước ngoài trên desktop/bản điện thoại hoặc `tools/overseas_carrier.py` / `tools/ai_skill.py overseas`; kết quả thực tế về LTE, IMS, cuộc gọi và SMS vẫn chờ kiểm chứng trên thực máy.
