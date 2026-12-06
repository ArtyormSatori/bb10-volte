# Lựa chọn miền SMS và điều tra nhận trùng trên BB10

**Phạm vi phát hành r14:** dịch vụ bật sửa liên kết ACK gốc của MT. SMS ngắn gốc, SMS dài hai đoạn, hai tin nhắn độc lập cùng nội dung, không quan sát thấy trùng lặp và cuộc gọi ngắn hai chiều trên Q20／Unicom và Passport／di động đã qua. Phạm vi đầy đủ xem [nghiệm thu thực máy](SMS-ROOT-ACCEPTANCE-2026-11-01.md). Trình kiểm tra ngoại tuyến vẫn chỉ chứng minh điều kiện lệnh và ELF, trình tạo mặc định giữ chế độ thoại để so sánh một cách tường minh.

[English](SMS-DIAGNOSTICS.en.md)

Ngày 2026-11-01: đã thêm ứng cử viên sửa cấu hình phía gửi và công cụ chẩn đoán ngoại tuyến; sau đó đã xác định vị trí và triển khai [ứng cử viên sửa liên kết ACK gốc của MT](SMS-ACK-NATIVE.md). Lần điều tra ngoại tuyến đầu tiên không kết nối, ghi đè điện thoại hay gửi SMS; hai lần thực đo sau đó xem phạm vi r14 ở trên. Trước đây phạm vi nghiệm thu của chín tổ hợp là thoại, đổi SIM và hiển thị, không thể coi là nghiệm thu SMS.

Phản hồi là Q20, 10.3.3.3216, AutoRoot v4, Unicom 460-01: MT gửi lại khoảng mỗi 30 giây, tổng cộng bốn lần và số tham chiếu RP thay đổi; MO thử CS trước, sau đó xuất hiện `no retry default`. Chỉ có tóm tắt phản hồi, không có nhật ký gốc của thiết bị đó, dưới đây phân biệt phân tích tĩnh, nhật ký lịch sử và suy luận vẫn chờ kiểm chứng.

## Phía gửi: khai báo cấu hình và lựa chọn miền thực tế là hai bước

Trong `ims_rrm` gốc của phiên bản cố định, lựa chọn miền SMS của LTE nằm tại `0x63378`. Khi đã đăng ký và trạng thái `smsIP` nội bộ là đúng thì trả về PS (2); nếu không thì trả về CS (1). Việc này tách biệt với lựa chọn miền thoại, bản vá thoại hiện có sẽ không tự bật SMS PS. Ở đây chỉ bàn đường LTE mà dự án này hỗ trợ, không mở rộng sang firmware khác hay WFC.

Việc khai báo `sms` trong `IMS_services` chỉ khai báo năng lực. Kho này trước đây chưa áp dụng tường minh chính sách SMS gốc dưới đây:

```text
Đối tượng PPS: /pps/services/carrier_config/ims/ims
Trường: SMS_Over_IP_Network_Indication:b:true
```

Chuỗi bằng chứng là từ điển IMS carrier ID `0x45` → `0x105692` gọi setter cấu hình `0x93cda` → ID cấu hình `0x66` qua `0x9091c` ghi byte `+9` của đối tượng lựa chọn miền (`0x9097e`). SHA-256 của nhị phân gốc và bản ghi xác định vị trí xem [bằng chứng đã khử nhạy cảm](../materials/sms-investigation-2026-11-01.json).

Một đầu vào khác là `sms_over_ip_indication:b:true` của `/pps/services/carrier_config/radio_common/cellular_protocol_configuration`, đường áp dụng gốc của nó cũng đi vào setter nêu trên. Ứng cử viên sửa chọn trường của đối tượng IMS, không ghi thêm radio_common. Nó sửa quyết định miền SMS của IMS gốc; dịch vụ di động lớp ngoài có còn thử CS trước hay không cần kiểm chứng trong nhật ký MO thực máy.

[service.py](../device/service.py) hiện để `ims.sms=true` vừa khai báo dịch vụ SMS vừa ghi giá trị boolean này; khi tắt SMS thì ghi `b:false`. Trước lần áp dụng đầu tiên, lưu giá trị gốc của trường, khi dừng thì khôi phục giá trị gốc hoặc trạng thái thiếu ban đầu, gặp xung đột cấu hình đồng thời thì từ chối ghi đè. Cài đặt cũ phải khôi phục trước rồi mới mở rộng nhật ký cấu hình; trình nâng cấp thống nhất hỗ trợ sao lưu và cập nhật file dịch vụ này.

Đây không phải ép PS vô điều kiện: vẫn yêu cầu IMS đã đăng ký và trạng thái mạng gốc cho phép SMS. Nhật ký giá trị mặc định `SmsConfig: smsOverIp[0]=1` cũng không chứng minh setter đã chạy: trong nhật ký lịch sử, nó xuất hiện cùng lúc với `domain 1`. Việc sửa `routingPreference`, thấy `allowVoLteProvisioning=0` hay tự tạo `imsconfig` đều không đủ để chứng minh miền SMS đã đổi.

`no retry default` của `ImsApiSmsSend` xuất hiện trong constructor `0x7cfa8`: khi CS đã thử thì đặt chính sách thử lại mặc định thành 0. Bản thân nó không phải là "công tắc tổng cấm lần gửi IMS đầu tiên". `process` (`0x7c0de`) còn kiểm tra lựa chọn miền, trạng thái vô hiệu do lỗi mạng và số lần thử IMS trước đó. Nên xác nhận trước một lần MO có vào `domain 2`, `sendSms=1` hay không; nếu vẫn thất bại thì xác định vị trí nguyên nhân từ chối thực tế của lần đó. Lần này không sửa số lần thử lại gốc, cũng không thêm tự gửi lại SMS.

## Phía nhận: số tham chiếu RP đúng vẫn chưa đủ để hoàn tất liên kết

Theo [ETSI TS 124 341 V12.6.0 §5.3.2.4](https://www.etsi.org/deliver/etsi_ts/124300_124399/124341/12.06.00_60/ts_124341v120600p.pdf), RP-ACK/RP-ERROR của MT được báo cáo qua một SIP MESSAGE khác: `In-Reply-To` ứng với `Call-ID` của MESSAGE chiều xuống, Request-URI và To dùng IP-SM-GW mà `P-Asserted-Identity` chiều xuống chỉ ra. Việc ACK dùng Call-ID mới của chính nó không thể một mình phán là lỗi.

Cần đối chiếu số tham chiếu RP, header liên kết, mục tiêu gateway và phản hồi SIP thực tế trong cùng một giao dịch. Văn bản nhật ký "delivered over SIP" không thay thế được các kiểm tra này. Nếu gateway không liên kết được, việc gửi lại là nghi ngờ hợp lý; nhưng bằng chứng hiện tại không thể định tính bốn lần gửi lại lần này là khiếm khuyết đã biết của IP-SM-GW Unicom, cũng không thể kết luận mọi SIP 400 đều cùng nguyên nhân.

Không thể chỉ khử trùng lặp theo số tham chiếu RP: các lần gửi lại trong phản hồi mỗi lần đều đổi số tham chiếu. Khử trùng lặp theo nội dung lại có thể nuốt mất SMS cùng nội dung mà người dùng thực sự nhận được. Lần này không thêm lớp khử trùng lặp che triệu chứng cho Hub.

## Thiết bị và nhà mạng khác

Đã kiểm tra ngoại tuyến 19 nhật ký lịch sử có SHA-256 khác nhau, bao phủ ba máy ba mạng, trong đó chỉ hai nhật ký bắt được giao dịch SMS. Chúng lấy từ lần nghiệm thu thoại trước đây, cửa sổ lấy mẫu có hạn.

| Thiết bị | Di động 460-00 | Unicom 460-01 | Telecom 460-11 |
| --- | --- | --- | --- |
| Q10 SQN100-3 | Trong cửa sổ không có giao dịch SMS | Trong cửa sổ không có giao dịch SMS | Trong cửa sổ không có giao dịch SMS |
| Q20 SQC100-2 | RP-ACK nhận SIP 400 | Phản hồi của người dùng lần này; cửa sổ lịch sử không có giao dịch SMS | Trong cửa sổ không có giao dịch SMS |
| Passport SQW100-4 | Trong cửa sổ không có giao dịch SMS | Trong cửa sổ không có giao dịch SMS | RP-ACK nhận `400 Cannot find In-Reply-To` |

Người dùng không cho biết biến thể phần cứng của Q20, không thể dùng phản hồi để xác nhận SQC100-2 đã tái hiện. Bằng chứng di động của Q20 là `capture-19` (chiều xuống dòng 4300, ACK dòng 4347); Telecom của Passport là `capture-01` (chiều xuống dòng 797, ACK dòng 844, từ chối rõ ràng dòng 868). Hash nhật ký, nguồn siêu dữ liệu và kết quả phân tích đã khử nhạy cảm xem [file bằng chứng](../materials/sms-investigation-2026-11-01.json). Cả hai đều hiển thị mặc định `smsOverIp[0]=1`, SMS thực tế dùng `domain 1`, sau đó gửi ACK qua đường ngoại lệ "MT đến từ IMS".

Ba máy dùng cùng nhị phân IMS gốc đã kiểm tra và đường cấu hình chung, nên việc bỏ sót phía gửi có thể xuất hiện xuyên mẫu máy, xuyên nhà mạng. Phân tích tĩnh sau đó cũng xác nhận chín tổ hợp dùng chung đường ACK 3GPP raw thiếu cấu trúc header liên kết, xem [xác định vị trí gốc và ứng cử viên](SMS-ACK-NATIVE.md). Việc từ chối ACK đã quan sát được trải qua hai nhà mạng và hai thiết bị; `Decode SIP message Fail` của di động không thể chỉ dựa vào mã trạng thái mà quy nguyên nhân, các tổ hợp còn lại là chưa biết, không được tính là SMS đã qua.

## Xem SIP và In-Reply-To

Trước hết, trong shell Root đáng tin đã có, chỉ thu thập ở chế độ chỉ đọc `/bin/slog2info -b ims_rrm`, giữ lại PID IMS hiện tại, dấu thời gian và toàn bộ khối `<<<<<< IN` / `>>>>>> OUT`. Tránh chỉ cắt vài dòng có chứa `ACK`, việc liên kết giao dịch còn cần Call-ID chiều xuống, CSeq, Via branch và phản hồi.

`SipLogger` gốc (`0x132e50`) sẽ thay giá trị `In-Reply-To` thành `PII` trước khi xuất ra slog2 (`0x133060` → `0x1330a8`). PII không phải giá trị thực tế đã gửi; việc nhật ký thiếu trường cũng không thể chỉ dựa vào điểm này để chứng minh bản tin trên đường thiếu trường.

Phía gốc còn nhận diện các cài đặt nhật ký file dưới đây, nằm trong `/pps/services/ims/status_persistent`:

| Trường | Loại / Mục đích |
| --- | --- |
| `logSipToFile` | Giá trị boolean; yêu cầu ghi SIP gốc ra file |
| `logSipBody` | Giá trị boolean; có ghi phần thân hay không, chỉ cần khi đối chiếu RPDU |
| `logSipMaxFileSize`, `logSipMaxNumFiles` | Số nguyên; điều khiển luân chuyển gốc, lần này chưa kiểm chứng đơn vị và giá trị phù hợp |

Phần đầu file được thêm trước khi khử nhạy cảm (`0x133024..0x13304e`), thư mục nhật ký là `/var/ims/log/`. Khi lấy chứng cứ có kiểm soát, lưu giá trị gốc của các trường này trước, dùng cập nhật trường PPS để đặt `logSipToFile:b:true`; chỉ khi cần RPDU mới đặt `logSipBody:b:true`. Sau khi thu thập ngắn hạn, khôi phục từng trường về giá trị gốc, trường vốn không tồn tại thì xóa, gặp sửa đổi khác thì giữ lại xung đột, đừng phát lại ghi đè toàn bộ đối tượng PPS.

Công tắc còn bị giới hạn bởi quip role. Phải đồng thời kiểm tra file có thực sự được tạo hay không, cùng các nhật ký như `sipLogToFile failed`, `logToFile / fd / quipRole`; không được coi việc ghi thành công là thu thập thành công. Lần này không kiểm chứng thực máy công tắc này, cũng không sửa vai trò thiết bị. File gốc có thể chứa số, thông tin xác thực và nội dung SMS, chỉ lưu trữ tại chỗ.

Chạy công cụ chỉ đọc mới thêm trên máy tính:

```powershell
python tools/sms_diagnostics.py private/owned-ims.log --output private/sms-report.json
```

Công cụ hỗ trợ khối SIP của slog2 và file SIP gốc có dấu hướng nêu trên; nếu phần thân là RPDU hex cách nhau bằng khoảng trắng, nó sẽ trích loại và số tham chiếu. Nó liên kết phản hồi theo tiến trình, Call-ID, CSeq và Via branch, không xuất số, địa chỉ, Call-ID, nội dung hay tên file nguồn. Giá trị thiếu hay đã khử nhạy cảm giữ nguyên là chưa biết, so sánh URI chỉ là so sánh văn bản, báo cáo luôn đánh dấu `sms_delivery_verified=false`. Nó không kết nối điện thoại, không gửi SMS, cũng không phán Hub đã khử trùng lặp.

## Nghiệm thu thực máy vẫn cần hoàn thành

Với từng tổ hợp mẫu máy／nhà mạng chính xác, kiểm tra riêng: một lần MO thủ công về miền thực tế, lần thử IMS đầu tiên và đối tác nhận một lần; một lần MT về RPDU, header liên kết, phản hồi gateway và Hub chỉ ghi một lần; sau đó quan sát liên tục ít nhất 180 giây để bao phủ cửa sổ gửi lại trong phản hồi. Rồi kiểm tra SMS cùng nội dung liên tiếp, phân đoạn SMS dài, khởi động lại bình thường và tắt máy đổi SIM, và hồi quy thoại cùng dừng khôi phục. 180 giây chỉ bao phủ cửa sổ phản hồi lần này, không đại diện cho giới hạn thử lại chung của mạng.

Sau đó đã xác định hai điểm sửa qua luồng dữ liệu gốc, và hoàn thành mô phỏng lệnh ARM cùng kiểm tra cấu trúc ELF. Hiện cần xác nhận thực máy việc tải QNX và giao dịch SIP đầy đủ, phán đoán ứng cử viên có loại bỏ việc gửi lại thực tế hay không; [bản ghi kiểm tra](../materials/sms-ack-native-verification.json) giữ rõ các mục chưa kiểm chứng này.

Ứng cử viên ban đầu dựa trên `0091630`; r13 đã tích hợp cấu hình và chẩn đoán, ứng cử viên gốc mặc định tắt. Kho PR mà người dùng nhắc tới chưa được xác nhận; nếu chỉ [bb10root/bb10-volte PR #1](https://github.com/bb10root/bb10-volte/pull/1), head đã đối chiếu là `5e2ecaf5ad6c6e56e05d206e8939dbcad336d1ed`, nội dung liên quan tới lựa chọn carrier, IR92 và ngưỡng VoLTE provisioning, không có sửa liên kết SMS. Payload Python của dự án này không thể ghi đè trực tiếp cài đặt của dự án C đó. Lần này không sao chép triển khai GPL của họ.
