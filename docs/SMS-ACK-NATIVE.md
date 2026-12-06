# Ứng cử viên sửa liên kết ACK gốc của MT SMS

**Phạm vi phát hành r14:** dịch vụ bật sửa liên kết ACK gốc của MT. SMS ngắn gốc, SMS dài hai đoạn, hai tin nhắn độc lập cùng nội dung, không quan sát thấy trùng lặp và cuộc gọi ngắn hai chiều trên Q20／Unicom và Passport／di động đã qua. Phạm vi đầy đủ xem [nghiệm thu thực máy](SMS-ROOT-ACCEPTANCE-2026-11-01.md). Trình kiểm tra ngoại tuyến vẫn chỉ chứng minh điều kiện lệnh và ELF, trình tạo mặc định giữ chế độ thoại để so sánh một cách tường minh.

[English](SMS-ACK-NATIVE.en.md) · [Miền SMS và lấy chứng cứ](SMS-DIAGNOSTICS.md)

Ngày 2026-11-01, lần điều tra ngoại tuyến đầu tiên đã xác định cấu trúc liên kết còn thiếu và triển khai ứng cử viên mã nguồn. Sau đó lần khởi động đầu tiên của ứng cử viên riêng trên Q20 đã kích hoạt SIGSEGV trong trình tải động QNX, trước cả chương trình chính IMS. Việc thêm đoạn LOAD thứ ba khiến địa chỉ cơ sở tái định vị văn bản của trình tải này bị thay thế; kiểm tra ELF chung và mô phỏng điểm gọi không bao phủ giới hạn của nền tảng này.

Ứng cử viên sửa đổi giữ hai header LOAD, mở rộng ánh xạ RX gốc và giữ nguyên phạm vi bao phủ RW gốc cùng phần đệm 0. Cả bản gốc và bản sửa đều qua liệt kê phụ thuộc `LD_TLO=1` trên cùng máy, ứng cử viên cũ tái hiện sự cố trong cùng lần kiểm tra đó. Bản sửa sau đó đã thực sự khởi động trên Q20 Root-v2, kiểm tra code là RX, bộ đệm là RW; lần REGISTER đó bị timeout, không quan sát được phản hồi SIP, đã dừng và khôi phục. Bản ghi thất bại lần đó được giữ lại; lần flash lại AutoRoot v4 mới sau đó, ACK gateway, nhận SMS và hồi quy cuộc gọi đã qua. Tiến độ xem [bản ghi nghiệm thu thực máy](SMS-ROOT-ACCEPTANCE-2026-11-01.md).

## Kết quả xác định vị trí

Đối tượng phân tích là `ims_rrm` của OS 10.3.3.3216, SHA-256 là `043d38b0f08cf6a9696ef405f3976679e32ff9ad943ec35294c3d3da69a12b67`. Các địa chỉ dưới đây đều là địa chỉ ảo tĩnh của ELF này; hai vị trí hook cũng bằng độ lệch file, khi chạy phải cộng địa chỉ cơ sở tải. Không áp dụng địa chỉ cho firmware khác.

| Vị trí gốc | Hành vi đã kiểm chứng |
| --- | --- |
| `SmsManagerImpl::onTransactionStart`, `0x2eed42` | Vào nhánh raw nhận MESSAGE, lối vào này được nhiều loại nội dung dùng chung. `0x2eeff2` gọi `0x218098` để lấy phần thân, rồi gọi `onSmsRaw`; ở đây `r5` là cùng một SMS manager. Ứng cử viên tại đây đối chiếu tường minh 3GPP Content-Type. |
| `ImsEngineSmsMgr::onSmsRaw`, `0xdaf7a` | `0xdb0ae..0xdb0e4` lưu P-Asserted-Identity chiều xuống vào engine `+0x548`. TLV gửi cho dịch vụ SMS di động không mang Call-ID chiều xuống. |
| `ImsApiSmsSend::process`, `0x7c0de` | Nhánh báo cáo RP lấy địa chỉ gateway nêu trên tại `0x7c8ec`, `0x7ca8e` gọi raw send qua bảng ảo của SMS manager, không truyền Call-ID chiều xuống. |
| `SmsManagerImpl` raw send, `0x2ee2c4` | Nhánh 3GPP tạo MESSAGE mới qua `0x303a5c`. `0x2ee3c6` gọi setter của Request-URI; sau đó nộp giao dịch. Ở đây `r4` là manager, `r9` là độ dài RPDU, `r10` là con trỏ RPDU. |

Đường này giữ lại RPDU, nhưng không đưa Call-ID chiều xuống gốc vào `In-Reply-To` của ACK. Trong nhị phân có chuỗi của header này và thao tác chung, không có nghĩa phía gửi SMS sẽ tạo nó; ví dụ tham chiếu tại `0x1b55ec` thuộc về logic xóa header chung. Việc ACK tự tạo Call-ID mới là hành vi bình thường của giao dịch độc lập, không thể thay nó bằng Call-ID chiều xuống để sửa.

[ETSI TS 124 341 V12.6.0 §5.3.2.4](https://www.etsi.org/deliver/etsi_ts/124300_124399/124341/12.06.00_60/ts_124341v120600p.pdf) yêu cầu `In-Reply-To` của báo cáo RP trỏ tới Call-ID của MESSAGE chiều xuống, Request-URI và To trỏ tới gateway trong P-Asserted-Identity chiều xuống đó.

Bằng chứng lịch sử phù hợp với khiếm khuyết này, nhưng mức độ bằng chứng khác nhau:

- Passport SQW100-4／Telecom 460-11: ACK của `capture-01` sau đó nhận rõ `400 Cannot find In-Reply-To`, tại dòng 868; MT, ACK lần lượt bắt đầu từ dòng 797, 844.
- Q20 SQC100-2／di động 460-00: ACK của `capture-19` sau đó nhận `400 Decode SIP message Fail`, tại dòng 4371; MT, ACK lần lượt bắt đầu từ dòng 4300, 4347. Phản hồi này không chỉ rõ In-Reply-To, không thể chỉ dựa vào SIP 400 mà quy về cùng nguyên nhân.
- Q20／Unicom 460-01: vẫn chỉ có tóm tắt phản hồi của người dùng. Bốn lần gửi lại, số tham chiếu và "delivered over SIP" chưa được kiểm chứng độc lập trong nhật ký gốc của thiết bị này.

SHA-256 của hai nhật ký lịch sử, siêu dữ liệu và phân tích giao dịch đã khử nhạy cảm nằm trong [bản ghi điều tra lần đầu](../materials/sms-investigation-2026-11-01.json). Đường dẫn slog2 của nhật ký sẽ ẩn giá trị header liên kết, không thể chỉ dựa vào việc nhật ký lược bỏ hay placeholder `PII` để chứng minh bản tin trên đường thiếu header; kết luận lần này đồng thời dựa vào luồng dữ liệu gốc. Tài liệu hiện có không thể kết luận gateway Unicom có khiếm khuyết đã biết.

## Ứng cử viên sửa như thế nào

[driver/sms_ack.c](../driver/sms_ack.c) lưu ngữ cảnh chiều xuống trước callback nhận, và bổ sung liên kết trước khi phía gốc nộp giao dịch ACK. Nó chỉ xử lý RP-DATA (loại 1) của `application/vnd.3gpp.sms` và RP-ACK／RP-ERROR tương ứng (loại 2／4). Nhánh 3GPP2 gốc, MO RP-DATA, RP-SMMA và chiến lược thử lại giữ nguyên hành vi gốc.

Khóa bộ đệm là danh tính SMS manager và số tham chiếu RP; giá trị gồm Call-ID, URI gateway, RPDU đầy đủ và thời gian. Dùng 32 slot, hạn 180 giây, header tối đa 511 byte, RPDU tối đa 255 byte. RPDU đầy đủ chỉ dùng cho kiểm tra xung đột trong bộ nhớ, không ghi hay xuất nội dung SMS; thời hạn là ranh giới triển khai thận trọng của ứng cử viên này, không phải giới hạn thử lại của nhà mạng.

Khi nhận được báo cáo khớp, dùng gateway của lần MT đó, tránh mượn địa chỉ từ "tin nhắn cuối cùng nhận được". `In-Reply-To` ghi Call-ID gốc; Request-URI dùng giao diện tạo, kiểm tra và sao chép của loại URI gốc; To viết thành `<URI>`, để giữ ý nghĩa các tham số URI như `;user=phone`, theo [RFC 3261 §20.10](https://www.rfc-editor.org/rfc/rfc3261#section-20.10). Call-ID riêng của ACK và RPDU giữ nguyên.

Khi cùng một số tham chiếu đang hoạt động ứng với Call-ID, gateway hay RPDU khác nhau, khóa đó bị đánh dấu mơ hồ, dù trước đó đã tạo ACK cũng không ghi đè. Việc truyền lại hoàn toàn giống nhau không kéo dài hạn bộ đệm. Khi thiếu trường, danh tính nhiều giá trị, địa chỉ không phân tích được, vượt giới hạn, bộ đệm đầy hay hết hạn thì giữ hành vi gốc. Việc bỏ lỡ một lần bắt khi nhận (như cạnh tranh khóa bộ đệm hay lấy thời gian thất bại) sẽ làm thế hệ bộ đệm cũ mất hiệu lực, tránh dùng nhầm số tham chiếu cũ sau khi khôi phục. In-Reply-To đã có không bị ghi đè. Khóa bộ đệm chỉ bảo vệ truy cập bộ nhớ, không giữ qua các lần gọi API gốc.

Các ranh giới này nghĩa là ứng cử viên không đảm bảo sửa được mọi lưu lượng bất thường; nó tránh đoán mò khi liên kết chưa đủ. Không thêm giao dịch gửi mới, tự gửi lại hay khử trùng lặp ở Hub, nên sẽ không lấy lý do nội dung giống nhau để loại bỏ SMS.

## Ranh giới nhị phân và ABI

[device/ims_image.py](../device/ims_image.py) vẫn tạo bản sao tạm từ file gốc đã kiểm tra SHA-256. Code mới thêm là triển khai độc lập do dự án này tự viết (cấp phép theo [LICENSE](../LICENSE)), không phân phối firmware gốc hay sao chép triển khai GPL của dự án khác trong kho.

- Hook nhận: `0x2eeff2` lệnh gốc `29 f7 51 f8`, tức `BL 0x218098`. Lưu thanh ghi, bắt ngữ cảnh, trả về `message + 0x20` của getter gốc.
- Hook báo cáo: `0x2ee3c6` lệnh gốc `c7 f6 c5 fc`, tức `BL 0x1b5d54`. Chạy setter URI gốc trước, rồi thử bổ sung liên kết; giữ r4–r11 và căn chỉnh ngăn xếp.
- Dùng ánh xạ header gốc để tìm `0x16d14c`, kiểm tra header tồn tại `0x2185e8`, setter header dạng sao chép `0x218e80`. SAL String là một con trỏ dữ liệu; độ dài phần thân dùng hàm gốc `0x1ffa94`. Con trỏ giá trị của mảng header nằm ở `+4`, số lượng ở `+8`, khớp với trình đọc gốc `0x218574`.
- Loại giá trị URI gốc có kích thước `0x7c`, các lối vào tạo／kiểm tra／sao chép／hủy lần lượt là `0x23ea94`, `0x23c596`, `0x1b5d54`, `0x66140`. Lối vào Thumb dùng bit thấp 1; PLT `clock_gettime` `0x5b57c` dùng trạng thái ARM.
- Lệnh gọi thời gian theo ABI `clock_gettime(2, ...)` sẵn có của nhị phân này, đọc hai trường 32-bit. Khi lấy thời gian thất bại hay thời gian đi ngược thì không liên kết; không dùng giá trị macro của phiên bản QNX khác để đoán ABI của firmware này.

ELF giữ nguyên hai header LOAD gốc và hai PT_NOTE; mở rộng ánh xạ RX gốc, code vẫn nằm tại `0x500000` nơi độ lệch file và địa chỉ ảo bằng nhau. Ánh xạ RW gốc sau đó bao phủ phạm vi gốc của nó, phần đệm 0 ở đuôi mở rộng tới vùng bộ đệm bắt đầu tại `0x4a3000`; code mới thêm và bảng unwind nằm ngoài phạm vi trang RW. Toàn bộ 15.823 mục unwind ARM gốc được sao chép sau khi tái định vị, kèm thêm mục unwind của shim; địa chỉ tải gốc, import động, trình thông dịch và RELRO không đổi, không có đoạn RWX. Code SMS gốc chỉ sửa hai điểm gọi 4 byte nêu trên. Ánh xạ tiến trình thực tế của bản sửa Q20 đã được kiểm chứng, không thể mở rộng thành bằng chứng chạy trên thiết bị khác.

Việc kiểm tra ngoại tuyến bao phủ cấu trúc ELF và thực thi lệnh, **không thay thế nghiệm thu tích hợp API C++ gốc của BB10, ngăn xếp SIP và mạng**. Liệt kê phụ thuộc qua cũng không chứng minh IMS đăng ký, SMS hay cuộc gọi dùng được.

## Phạm vi ba máy ba mạng

| Biến thể chính xác | Di động 460-00 | Unicom 460-01 | Telecom 460-11 |
| --- | --- | --- | --- |
| Q10 SQN100-3 | Dùng chung hai điểm gọi này | Dùng chung hai điểm gọi này | Dùng chung hai điểm gọi này |
| Q20 SQC100-2 | Dùng chung; SIP 400 của ACK trong lịch sử | Dùng chung; biến thể của người dùng chưa xác nhận | Dùng chung hai điểm gọi này |
| Passport SQW100-4 | Dùng chung hai điểm gọi này | Dùng chung hai điểm gọi này | Dùng chung; lịch sử bị từ chối rõ do thiếu header liên kết |

Cả chín cấu hình đều bật SMS 3GPP gốc, dùng cùng firmware có hash cố định. Bản sao tạm của di động còn sửa thêm hành vi thoại EarlySdp, không đổi điểm gọi SMS; Unicom và Telecom dùng cùng một bản sao tạm khác. [Bản ghi kiểm tra chín tổ hợp](../materials/sms-ack-native-verification.json) chứa hash image thực tế đã tạo và kết quả mô phỏng điểm gọi dưới ba địa chỉ cơ sở ASLR khác nhau cho từng loại. "Dùng chung" trong bảng là kết luận về bao phủ code, không được coi là nghiệm thu tái hiện hay sửa SMS trên chín máy／chín mạng. Không mở rộng sang biến thể, firmware, WFC hay SMS 3GPP2 khác.

Ngoài ra đã so sánh từng byte [kho lưu trữ nhị phân lịch sử](../materials/sms-ack-native-archives.json) của ba thiết bị trên các khoảng miền SMS, engine, nhận, tạo báo cáo và hai điểm gọi: file gốc của Q20, Passport có hash giống nhau; image tạm Telecom r6 lịch sử của Q10 có hash khác, nhưng mọi khoảng SMS nêu trên đều giống nhau. Đây là kiểm tra trên kho lưu trữ cục bộ, không phải kết quả đọc lại ba máy thực trong lần này.

## Tái hiện và mục chờ nghiệm thu

Trình biên dịch cố định là Zig 0.13.0, không tự tải hay cài đặt. Người duy trì chạy tại thư mục gốc mã nguồn:

```text
python tools/build_sms_ack.py --zig <Zig-0.13.0-executable>
python -m pip install unicorn==2.1.4
python -m unittest discover -s tests -p "test_sms*.py" -v
python tools/verify_sms_ack.py --native private/ims_rrm --report private/new-sms-ack-verification.json
```

Lệnh đầu tiên biên dịch lại và so sánh machine code đã nộp; chỉ `--write` tường minh mới cập nhật nó. [Danh sách tạo](../materials/sms-ack-shim.json) cố định mã nguồn C, machine code, ký hiệu, tùy chọn biên dịch và dữ liệu unwind. Trình kiểm tra chỉ đọc file gốc cục bộ, từ chối SHA-256 không xác định, đầu ra không chứa nhật ký gốc, số, địa chỉ hay nội dung SMS. CI cài Unicorn trên Windows／Linux và chạy cùng bộ hồi quy machine code; lần thực thi cục bộ này chạy trên Windows.

Kiểm tra bao phủ dãy E3→FA→FB→0C được tạo theo phản hồi, gateway xen kẽ, xung đột cùng số tham chiếu, thời hạn, cạnh tranh bộ đệm, lỗi đồng hồ, đầu vào lỗi, header liên kết đã có, tham số URI và ABI nhiều địa chỉ cơ sở. Trường hợp dùng bốn số tham chiếu này là đầu vào tổng hợp, không phải phát lại bản tin gốc của người dùng.

Bước thực máy tiếp theo nên xác nhận IMS tạm có thể tải bình thường trên QNX trước, rồi thu thập ngắn cùng một MT và ACK ở dạng SIP gốc: kiểm tra `In-Reply-To == Call-ID chiều xuống`, số tham chiếu RP, Request-URI／To của gateway và phản hồi SIP thành công, đồng thời quan sát ít nhất 180 giây để Hub chỉ thêm một lần. Sau đó kiểm tra SMS đồng thời, phân đoạn SMS dài, nội dung trùng hợp lệ, MO, thoại, khởi động lại bình thường／tắt máy đổi SIM và dừng khôi phục. Công tắc, lưu và bước khôi phục của nhật ký file SIP gốc xem [tài liệu lấy chứng cứ](SMS-DIAGNOSTICS.md#xem-sip-và-in-reply-to).

Trình nâng cấp sẽ sao lưu và thay `ims_image.py` của payload đã biết, image tạm mới chỉ được tạo sau khi dịch vụ khởi động lại bình thường; tiến trình đang chạy sẽ không bị ghi nóng. Ứng cử viên gốc trong mã nguồn chính thức vẫn mặc định tắt; thất bại nghiệm thu riêng của Q20 và bản sửa xem phần trên, nghiệm thu thoại cũ không dùng được cho image mới. Cái người dùng nói tới `bb10root/bb10-volte main+PR#1` là một dự án C khác, payload Python của dự án này không thể ghi đè trực tiếp cài đặt của nó; cần dựa trên cùng file gốc đã kiểm tra để dùng cách tích hợp tương ứng và nghiệm thu thực máy.

## Ứng cử viên hồi đáp hoàn tất cục bộ cho SMS gửi đi của Telecom (MO SMS-over-IMS) (r46)

Trong mạng China Telecom (`460-03`／`460-11`), sau khi RP-DATA `application/vnd.3gpp.sms` chiều lên (loại `0x00`) được gửi qua SIP `MESSAGE`, IP-SM-GW của Telecom trả về SIP `202 Accepted`, SMS thực tế đã tới đối tác, nhưng gateway không gửi thêm SIP `MESSAGE` mang 3GPP `RP-ACK` nữa. Việc phân tích mã hợp ngữ (disassembly) của `ims_rrm` và `qct_rrm` gốc của OS 10.3.3.3216 xác nhận:

- `ImsEngineSmsMgr::onSmsDeliverySuccess` của `ims_rrm` (`0xdaa5e..0xdab48`) khi nhận `202 Accepted` chỉ tạo và gửi `NOTIFY_SMS_OUTGOING_RP_PDU_STATUS` (TLV `0x1014`: `(0x103d=0, 0x103e=tx_id)`).
- `0xe5080..0xe6234` của `qct_rrm` ở chế độ SMS 3GPP chỉ ghi `0x1014` là tầng truyền SIP đã nhận, không đẩy máy trạng thái SMS gửi đi; phải tiếp tục nhận `NOTIFY_SMS_INCOMING_RP_PDU` (TLV `0x1015`) và qua `SmsDecode3gppSmRlPdu` (`0xf2cd`) của `libradioutil.so.0.1` giải mã ra 3GPP `RP-ACK` khớp `RP-MR` (2 byte `03 <RP-MR>`), mới hoàn tất giao dịch gửi đi và xóa trạng thái "đang gửi" của Hub.

Do đó, r46 trên cùng bản sao tạm `ims_rrm` cố định thêm công tắc tường minh `telecom_mo_ack=True` (r46 bao phủ `460-03`／`460-11`, r47 mở rộng sang toàn bộ bốn dải số thương mại của Telecom `460-03`／`05`／`11`／`12`; di động／Unicom giữ nguyên `sms_ack_binary` 2 hook gốc):

- `0x2ee3c6` thay bằng `sms_telecom_tx_hook`: với báo cáo chiều xuống (`0x02`／`0x04`) giữ liên kết `In-Reply-To` gốc; với MO 3GPP RP-DATA chiều lên (`0x00`, độ dài `>= 3`) đọc SIP `tx_id` tại `msg+0x14` và `RP-MR` tại `rpdu[1]` rồi ghi vào `mo_cache` độc lập (16 slot, hạn 180 giây), địa chỉ cơ sở bộ đệm `cache` vẫn cố định tại `0x4a3000` để giữ nguyên độ lệch `sms_busy_recovery` hiện có.
- `0xdaae2` (thay `BL 0x139084`) khi tạo TLV `0x1014` sẽ khớp và lấy ra `RP-MR` đang chờ hoàn tất theo `(engine=r5, tx_id=*(sp+0x20))`; `0xdab44` (thay `BL 0x11ec60`) gọi bộ gửi gốc trước để chuyển TLV `0x1014`, chỉ khi IPC gốc trả về `>= 0` và có bản ghi vừa lấy ra hợp lệ mới tái dùng `0x139084` và `0x11ec60` gốc ngay sau đó để gửi bù TLV `0x1015` 28 byte (`0x1041={0x03, RP-MR}`, `0x1042={0x02}`, `0x1044={0,0,0,0}`).
- Các lối vào hook đều dùng stub hợp ngữ `.thumb_func` tường minh để căn chỉnh ngăn xếp 8 byte và vào triển khai C qua `BLX`, tránh lệnh `BL` Thumb nhảy thẳng tới hàm ARM gây lỗi lệnh không hợp lệ. Mô phỏng ASLR ngoại tuyến 64 nhóm và kiểm tra ELF đã qua, và đã xác nhận qua trên thực máy `SQC100-2` (China Telecom `460-11`).
