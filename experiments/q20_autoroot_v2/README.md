# Thích ứng máy thật Q20 SQC100-2

Thư mục này lưu công cụ thích ứng độc lập ngày 2026-10-30 cho Q20. Nó dùng thành phần gốc đã kiểm tra hàm băm trong dự án, quản lý file và tiến trình của riêng nó dưới `/var/q20_volte` trên điện thoại. Phạm vi của thư mục này do bản ghi nghiệm thu máy thật quyết định; quản lý dịch vụ hiện có của App sau này và phạm vi chuyển thủ công sang Q10 xem tại [thuyết minh thích ứng Telecom](../../docs/TELECOM-PORT.md).

Bản ghi hiện tại xem tại `../../materials/q20-device-validation-2026-10-30.json`. Unicom đã hoàn tất nghiệm thu đăng ký IMS thủ công, gọi đi, gọi đến, âm thanh hai chiều và LTE; sau khi khởi động lại bình thường bằng menu thì tự khôi phục, rút USB ra rồi lại hoàn tất nghiệm thu âm thanh hai chiều và LTE. Cuộc gọi kiểm tra thực tế là cuộc gọi ngắn khoảng 5–10 giây, chưa hoàn tất nghiệm thu gọi liên tục 20 giây. Telecom ban đầu trên cả hai SIM 460-11 đều gặp dịch vụ khẩn cấp; trên SIM thứ hai, sau khi tìm được tổ hợp ưu tiên dữ liệu gốc UE và ưu tiên IMS, đã hoàn tất kết nối dữ liệu ctnet, đăng ký IMS độc lập và nghiệm thu gọi thoại hai chiều ngắn/âm thanh/LTE, tự khôi phục sau khởi động lại bình thường và gọi thoại hai chiều sau khi rút USB cũng đã đạt. SIM Telecom đầu tiên chưa kiểm tra lại bằng tham số thành công. SIM Mobile vẫn đang trong Passport của một phiên khác, chờ chủ máy cung cấp rồi mới kiểm tra.

## Tổ hợp đã xác nhận

- BlackBerry Classic / SQC100-2 / CLASSICATT / BB10 10.3.3.3216.
- Đã Root sẵn v2, điện thoại có Root SSH dùng được; không flash hệ thống hay xóa dữ liệu.
- China Unicom 460-01, USIM without ISIM, APN dữ liệu `3gnet`.
- APN IMS `ims`, IPv4v6, miền gốc `ims.mnc001.mcc460.3gppnetwork.org`; danh tính do SIM hiện tại phái sinh trên điện thoại.
- `ims_rrm`, `io-pkt-v6-hc`, `libradiocontrol.so.0.1` và `36.xml` gốc của Unicom khớp hoàn toàn với hàm băm cố định của dự án.
- Chính sách thoại chuyển từ giá trị gốc `0` sang ưu tiên IMS `3` qua API RadioControl gốc.
- Dùng bản sao IMS tạm và provider mã hóa phần mềm có hàm băm cố định; không ghi đè chương trình IMS gốc.

`/tmp/root.done` không tồn tại trong bộ Root cũ này. Bộ thích ứng này dùng mã định danh ngẫu nhiên trong `/dev/shmem/q20-volte-boot.json` để phân biệt chu kỳ bật máy, kiểm tra quyền root thật, mẫu máy, ABI và hàm băm file gốc. Truy vấn trạng thái không tạo mã định danh bật máy.

## Kết nối và bảo vệ tại chỗ

Khi máy tính đồng thời kết nối Passport, hai máy BlackBerry có thể cùng báo `169.254.0.1`. Lần kết nối này dùng socket riêng trên interface USB Windows đã chỉ định, không gắn `169.254.0.2` trùng lặp làm địa chỉ nguồn tường minh. Mỗi lệnh từ xa kiểm tra trước `modelnumber::SQC100-2`; đường ghi trên điện thoại kiểm tra lại SQC100-2, CLASSICATT và hàm băm gốc. SSH tiếp tục kiểm tra cố định host key hiện có.

Thư mục phiên riêng gồm `ssh_config`, `known_hosts`, proxy stdio USB và `session.json`; trường `interface` trong `session.json` là số hiệu interface Q20 đã xác nhận trên máy này. Không được dùng lại cấu hình khóa của Passport hay chỉnh định tuyến toàn cục để chọn điện thoại.

SIP đầy đủ, cấu hình phái sinh từ SIM và đối tượng điện thoại chỉ lưu trong thư mục trạng thái mode-700 trên điện thoại và thư mục riêng trên máy tính. Bản ghi công khai chỉ chứa tham số nhà mạng, hàm băm file, thời gian, phương thức SIP và kết luận nghiệm thu, không chứa số, IMSI, ICCID, IMEI, dữ liệu xác thực hay khóa riêng SSH.

## Cổng bảo trì trên máy này

Chạy tại gốc kho, dùng thư mục kết nối riêng của Q20 đã chuẩn bị:

```powershell
$env:BB10_Q20_SESSION = '<đường dẫn tuyệt đối của thư mục phiên riêng Q20>'
$env:BB10_Q20_REPORTS = '<đường dẫn tuyệt đối của thư mục báo cáo cục bộ Q20>'
python experiments/q20_autoroot_v2/q20_volte_control.py refresh
python experiments/q20_autoroot_v2/q20_volte_control.py status
```

`refresh` chỉ truy vấn địa chỉ hiện có trên interface USB đã chỉ định và đọc discovery của thiết bị, sau khi xác nhận SQC100-2 thì cập nhật mục tiêu kết nối của phiên này. Nó giữ lại bản ghi tin cậy host key SSH. `status` chỉ đọc chu kỳ bật máy hiện tại và trạng thái tiến trình; `200 OK` cũ không thể thay thế bằng chứng kết hợp của trình quản lý hiện tại, tiến trình gốc, connected và LTE.

Bước chuẩn bị tại chỗ lần đầu do `snapshot` sao chép và kiểm tra payload hiện tại của dự án ngoại tuyến, rồi `stage`, `probe`, `stage-service`, `precheck` hoàn tất theo thứ tự. `launch` là thao tác khởi động thủ công rõ ràng. Các bước từ chối ghi đè thư mục hiện có chưa biết; sau khi gián đoạn hãy kiểm tra trạng thái trước. Chúng là công cụ bảo trì của lần này. App ứng viên đã nối vào bộ truy vấn, khởi động thủ công và dừng khôi phục của dịch vụ Telecom Q20 hiện có này; cài đặt một cú nhấp cho điện thoại mới chưa được cung cấp.

`q20_profile_switch_phone.py` sau khi kết thúc cấu hình cũ, tắt máy bình thường và đổi SIM, sẽ chọn một cấu hình nhà mạng theo MCC/MNC của SIM hiện tại, đồng thời cố định số hiệu và hàm băm của XML gốc. Nhà mạng mới phải qua nghiệm thu gọi thoại thủ công và SIP trước rồi mới dùng `enable-current` để bật lại cổng bật máy hiện có. Cấu hình Telecom hiện tại là 460-11, XML gốc 446, APN dữ liệu ứng viên `ctnet`/`ctlte`, APN IMS `ims`, IPv4v6, miền `ims.mnc011.mcc460.3gppnetwork.org`; nó đã hoàn tất đăng ký thủ công và gọi thoại hai chiều ngắn trên SIM Telecom hiện tại, tự khởi động đã bật, tự khôi phục sau khởi động lại bình thường và gọi thoại sau khởi động lại đã đạt.

`q20_nas_snapshot_phone.py` chỉ đọc trạng thái dịch vụ NAS, tùy chọn chọn mạng và thông tin hệ thống. `q20_telecom_selection_trial_phone.py` kiểm tra có thời hạn tùy chọn LTE-only và data-centric, dùng thời hạn until-power-cycle, sau khi kết thúc sẽ khôi phục từng mục độc lập và đọc lại; ngoài ra còn có watchdog kết thúc. Kiểm tra này không đưa ra kết luận nghiệm thu cuộc gọi, cũng không ghi APN, cài đặt chọn mạng vĩnh viễn hay NV thoại. Một lần quét LTE thấy được mạng thuộc 460-11, đánh dấu khả dụng và không bị cấm; yêu cầu chọn tay 460-11 LTE có thời hạn đã được chấp nhận, trong thời gian quan sát vẫn chưa đăng ký, sau đó chọn mạng tự động đã đọc lại và khôi phục. Lần thử tùy chọn thoại trước gặp lỗi QMI khi đọc lại cuối cùng; sau khi đổi SIM và khởi động lại bình thường đã xác nhận riêng việc khôi phục về giá trị gốc 0, giữ lại bản ghi lỗi đó.

Lần này tiếp tục kiểm tra riêng chính sách ưu tiên IMS gốc (NV 0→3), `voice_domain_preference_EUTRAN=3` của DCA, miền dịch vụ PS-only của NAS, và tổ hợp PS-only/LTE/data-centric, đều chưa có kết nối dữ liệu LTE hiệu quả. Sau mỗi mục đều đọc lại để khôi phục về giá trị gốc. Chuyển đổi chính sách thoại gốc sẽ khởi động lại phiên modem/SIM; script đầu tiên thoát sớm vì NOT_READY thoáng qua, script cuối đổi thành ghi lại quá trình chuyển đổi đó, rồi sau khi SIM khôi phục READY thì kiểm tra lại vân tay của cùng SIM. Lỗi và bản sửa sau đó được ghi riêng.

Hiện tại log `qct_rrm` trên Q20 ghi lại mạng từ chối với domain 1, cause `0x12` (thập phân 18), mã định danh hệ thống gần đó là 460-11. Nguyên nhân này trong [bảng liệt kê libqmi 1.34.0](https://www.freedesktop.org/software/libqmi/libqmi-glib/1.34.0/libqmi-glib-NAS-enumerations-and-flags.html) và [3GPP TS 24.301](https://www.etsi.org/deliver/etsi_ts/124300_124399/124301/18.07.00_60/ts_124301v180700p.pdf) tương ứng với “CS domain not available”. Điều này cung cấp manh mối điều tra tính tương thích miền thoại; chưa thể dựa vào đó mà khẳng định SIM Telecom có lỗi, máy này vĩnh viễn không dùng được Telecom, hay chỉ sửa trường đó là xong.

Sau đó đã tìm được tổ hợp vào mạng có thể tái hiện: đặt `ue_usage_setting::data_centric` qua nguồn DCA gốc, xác nhận giá trị EFS của baseband là 1, rồi đặt ưu tiên IMS qua API gốc đã xác minh (mask 2, giá trị gốc 1, tương ứng voice EFS 3) và tải lại modem. Chỉ sửa tùy chọn NAS tạm, hoặc chỉ ghi giá trị UE gốc mà không tải lại, trong lần này đều chưa khôi phục được vào mạng; với tổ hợp thành công đã xác nhận đăng ký LTE 460-11, dữ liệu ctnet, IMS REGISTER 200. Xem chi tiết tại `../../materials/q20-telecom-research-2026-10-30.json`.

`q20_telecom_carrier.py` lấy bước này làm quy trình tiền kiểm trên điện thoại cho 460-11 hiện tại, giữ nguyên engine cốt lõi kiểm tra LTE/dữ liệu trước khi cấu hình IMS. Bốn file DCA gốc được sao chép lên máy tính trước và kiểm tra hàm băm từng file, khi ghi giữ nguyên inode, quyền, chủ sở hữu và nội dung khác, khi dừng khôi phục rõ ràng UE0/voice0 và trạng thái trường thiếu ban đầu. Nhà mạng, file gốc, cấu hình hiện có hay biên nhận sao lưu lạ không khớp thì từ chối áp dụng. Khi tái lập journal giữa các nhà mạng, chỉ tiếp nhận file runtime cũ theo đúng hàm băm trong bản ghi vòng cũ đã hoàn tất; file lạ được giữ nguyên và từ chối ghi đè.

Bản ghi SIP của cuộc gọi thủ công Telecom hiện tại là gọi đi 6,154 giây và gọi đến 5,943 giây sau khi bắt máy, 67 mẫu đều là LTE, âm thanh hai bên do chủ máy xác nhận. Cuộc gọi đi bị hủy ở vòng trước vẫn giữ lại như lần thử chưa kết nối. Nhóm tham số này đã bật cổng bật máy, sau khi khởi động lại bình thường bằng menu, trình quản lý mới do cổng bật máy root-v2 khởi động, đăng ký trực tuyến sau khoảng 73,333 giây; thời gian này tính từ lúc trình quản lý khởi động, không phải tổng thời gian bật máy. Trong thời gian đó số lần máy tính khởi động dịch vụ bằng 0. Sau khi rút USB, gọi đi/gọi đến lại thành công, âm thanh hai bên và 4G suốt cuộc gọi do chủ máy xác nhận; bản ghi tín hiệu sau khi bắt máy lần lượt là 4,185/4,645 giây, 43 mẫu đều là LTE.

## Cổng tự khôi phục và nghiệm thu

Cổng Root cũ nằm tại `native/system/xbin/btool` của Android Runtime. Trình cài lưu script gốc, đối chiếu hàm băm văn bản gốc cố định, chèn cổng nền độc lập trước dòng `. /base/scripts/sudtools.sh`. Thứ tự byte, inode, quyền và ACL của script gốc được giữ nguyên. Vị trí này tránh bước chờ không có timeout trong quá trình cài Term49 cũ; đặt cổng ở cuối toàn bộ script đã được kiểm tra khởi động lần này chứng minh là không đáng tin.

`start.sh` hoàn tất kiểm tra thiết bị và PathTrust theo phạm vi rồi khởi động wrapper Q20. Tự khởi động cần biên nhận bằng chứng gọi thoại hai chiều, âm thanh, LTE và SIP thủ công khớp với profile hiện tại. Dịch vụ giữ nguyên trạng thái chờ bị động của IMS gốc hiện có, không chấm dứt tiến trình gốc chưa chứng minh là rỗi.

Bộ thích ứng này khi dừng hoặc khôi phục lỗi sẽ khôi phục cấu hình thuộc sở hữu của mình, đồng thời giữ provider mã hóa phần mềm tới khi khởi động lại bình thường; không gỡ provider. Chuyển cấu hình sẽ kết thúc nhà mạng cũ trước, tắt máy bình thường để đổi SIM, rồi xác minh SIM mới, tránh mang danh tính SIM cũ sang SIM mới.

Nghiệm thu dùng cách khởi động lại bình thường bằng menu nguồn của điện thoại. Sau khi bật máy chỉ truy vấn chỉ đọc, xác minh mã định danh bật máy ngẫu nhiên mới, nguồn `root-v2-boot-hook` trong `last-launch.json`, trình quản lý và tiến trình IMS gốc mới, kết nối IMS độc lập và REGISTER 200/LTE. Sau đó kiểm tra lại thực tế gọi đi, gọi đến, âm thanh hai bên và 4G suốt cuộc gọi. Tín hiệu mỗi vòng do `q20_call_evidence.py` phân tích độc lập; INVITE đã hủy hoặc chưa kết nối ở lại trong `attempts`, không tính là cuộc gọi đã bắt máy.

Trình quản lý Unicom lần này mất khoảng 304,653 giây từ lúc khởi động tới đăng ký trực tuyến, chủ yếu chờ IMS gốc kết thúc; không đo tổng thời gian bật máy của điện thoại. Đừng dựa vào đó mà hứa hẹn khôi phục cố định trong năm phút sau khi bật máy.

## Số của chính máy trên giao diện quay số

Cuộc gọi trên SIM Unicom và hiển thị cuộc gọi đến từ đối tác đều bình thường, nhưng giao diện điện thoại của máy này thiếu số của chính nó. Cách sửa thủ công lấy số điện thoại duy nhất trong `P-Associated-URI` từ phản hồi REGISTER 200 của IMS gốc hiện tại, điền vào bộ nhớ đệm hiển thị PPS của giao diện điện thoại trên máy, chủ máy đã xác nhận hiển thị đúng; không viết lại SIM hay cài đặt hiển thị cuộc gọi đến. Trước khi đổi SIM đã khôi phục bộ nhớ đệm đó, tránh để lại số cũ.

`q20_own_number_auto.py` bản mới gắn thao tác điền bộ nhớ đệm hiển thị đó với vân tay SIM lúc cấu hình, chu kỳ bật máy hiện tại và tiến trình IMS thuộc sở hữu. Chỉ chấp nhận REGISTER 200 hiện tại, không chuyển IMSI thành số, không chấp nhận dữ liệu từ cuộc gọi khác hay tiến trình khác; sau khi SIM thay đổi sẽ từ chối ghi. Mã tự điền đã triển khai, đã chạy trong lúc đăng ký Telecom và khởi động lại, nhưng không nhận ra ứng viên số khả dụng nào, cũng chưa ghi vào bộ nhớ đệm hiển thị; việc số Telecom trên máy này hiển thị đúng do chủ máy xác nhận, không thể quy cho chương trình hỗ trợ đó. Hiệu quả tự điền vẫn cần kiểm tra thực tế riêng.

## Kiểm tra tại chỗ

```powershell
python -m unittest discover -s experiments/q20_autoroot_v2 -p test_q20_volte_adapter.py -v
```

23 bài kiểm tra tại chỗ bao quát việc từ chối Passport, thuộc quyền và thay đổi khởi động lạnh của mã định danh bật máy, từ chối biên nhận boolean giả, hướng SIP và quy trình bắt máy đầy đủ, cổng phải nằm trước bước chờ cài đặt cũ, nguồn số của chính máy và bảo vệ khi đổi SIM, từ chối ghi modem vĩnh viễn/không liên quan, một tùy chọn đọc lại lỗi vẫn khôi phục độc lập tùy chọn còn lại, và khi lần đọc đầu chính sách thoại lỗi vẫn gửi yêu cầu khôi phục rồi kiểm tra lại giá trị gốc. Cuộc gọi phần cứng, âm thanh và khởi động lại bình thường vẫn lấy bằng chứng máy thật tương ứng làm chuẩn.
