# r65 / bản điện thoại 0.2.7.0

- Thống nhất biểu tượng ứng dụng chính thức của OctoLab (`octoooo.com`) "Brand01 · Mặc Chử" (nền đá mực trong suốt bo tròn `#1C211D` + huy hiệu hình học bảy điểm trắng giấy tuyên + `4G` đồng đỏ thương hiệu ở góc trên phải) và logo hỗ trợ chính thức mới của OctoLab.
- Client desktop Windows (`ui_theme.py`, `gui.py` và hộp thoại) và trang web `bb10-volte.octoooo.com` sáng/tối/trang điện thoại BB10 chuyển toàn diện sang phối màu chính thức "Mặc Chử" của `octoooo.com`, đồng thời đồng bộ lối vào "Ghi âm cuộc gọi BB10" lên `v0.1.0-r2` (BAR `0.1.0.2`).
- Script lõi phía thiết bị `device/` khớp từng byte với `r64`, giữ đầy đủ cấu hình đa mode mặc định hải ngoại của `r64`, `lte_only` tùy chọn, logic ba mạng đại lục và 4 bản sao lưu gốc.

[Release notes](RELEASE-r65.md)

# r64 / bản điện thoại 0.2.6.0

- Cấu hình thử nghiệm hải ngoại (không phải `460`) mặc định giữ cấu hình mạng đa mode gốc (bỏ qua `ensure_lte_mode` khóa cứng `LTE-only=16`, sửa regression mất mạng di động do khóa cứng `LTE-only` của Classic bản Mỹ `SQC100-5` trên KT Hàn Quốc `450-08`, và khi nâng cấp/chuyển đổi tự giải phóng khóa còn sót trước đó); hành vi `460-*` đại lục Trung Quốc không thay đổi.
- Trang nâng cao hải ngoại trên desktop, `OverseasCarrier.qml` gốc trên điện thoại và `tools/overseas_carrier.py init --lte-only` thêm công tắc `lte_only` hải ngoại tùy chọn (Schema 2, mặc định tắt).
- Đưa vân tay tải trọng `r60`–`r63` / bản điện thoại `0.2.5.0` vào `PREVIOUS_PAYLOADS`, hỗ trợ nâng cấp tại chỗ mượt và giữ 4 bản sao lưu gốc nguyên bản.

[Release notes](RELEASE-r64.md)

# r63 / bản điện thoại 0.2.5.0

- Bộ thu thập gói phản hồi chỉ đọc nhãn trạng thái hiển thị, sửa lỗi ghi nhầm banner ẩn "tạm dừng flash" vào gói phản hồi khi chưa khóa; `SetupWizard` và `FirmwareDialog` khi chưa khóa thì xóa text của nhãn đó.
- Khi cài driver Windows dừng do tiến trình xung đột (như `nginx`, `RimDeviceManager`) thì hiển thị trực tiếp tên tiến trình cụ thể, và bổ sung nhắc đóng chương trình xung đột trước khi cài ở trang "Driver Windows".
- Khi card mạng USB đã sẵn sàng mà chưa đọc được máy, ghi `discovery_reason` đã khử nhạy cảm (như `no_link_local_30`, `http_401`, `http_403`, `timeout`, `connection_refused`), nêu rõ hướng xử lý trong giao diện và gói phản hồi.

[Release notes](RELEASE-r63.md)

# r62 / bản điện thoại 0.2.5.0

- Thư mục file lớn tùy chọn trên Windows: các lần tải xuống sau và chuẩn bị Root, nâng cấp bản gốc mới có thể chuyển sang đĩa khác. Không chọn, thư mục hỏng hay không ghi được thì vẫn dùng vị trí cũ, không ngắt thao tác đã bắt đầu.
- Dọn dẹp tick chọn theo mục đích và kích thước, mặc định không xóa. Khóa, kết nối, nhật ký và bản ghi flash không liệt kê; mục đang chạy không thể tick. Sau khi flash xong hỏi có dọn lần này không, mặc định không dọn.

[Release notes](RELEASE-r62.md)

# r60 / bản điện thoại 0.2.5.0

- Sửa bố cục nút và cuộn của `OverseasCarrierDialog` / `AutoCarrierWindow` trên desktop (đưa vào tự kiểm tra hình học song ngữ offline của Windows EXE) và `loadingForm` kẹt ban đầu cùng cô lập lỗi trang chính của `OverseasCarrier.qml` trên điện thoại.
- Phía thiết bị chuẩn hóa `IR.92` `UsePreconditions` thành boolean `b:false`/`b:true`, `SIP_Timer_CSFB` đổi sang giây (`0..120`) và mở rộng `IPsec`/`SIP_transport`/`RegExpiration`; khi tick `allow_isim` và phát hiện ISIM thật thì giữ thông tin xác thực ISIM gốc; sửa `lte_bands_disabled` tránh báo sai trong lúc 3G/2G/tìm mạng; tăng cường hàng đợi thử lại định tuyến host P-CSCF, dọn dẹp khi thoát và khử nhạy cảm IPv6/số hải ngoại liên đầu; thống nhất đường rollback PPS vô tuyến của `unified_dca`.
- `materials/overseas-carriers.json` nâng lên Schema 2 (297 mục sạch, dung lượng -33%, giữ tuyên bố Apache-2.0), gói điện thoại gỡ 4 bản ghi nhận máy lịch sử chưa đọc (gọn 214 KB); `tools/ai_skill.py` thêm subcommand `overseas`, `r59` đưa vào `PREVIOUS_PAYLOADS`.

[Release notes](RELEASE-r60.md)

# r59 / bản điện thoại 0.2.4.0

- Thêm thư viện tham khảo nhà mạng hải ngoại toàn cầu offline dựa trên AOSP công khai (Apache-2.0) cùng lối vào thử nghiệm desktop/điện thoại/CLI, `460-*` đại lục Trung Quốc giữ không regression, không can thiệp.
- Đưa đồng bộ định tuyến host P-CSCF tự nghiên cứu thuần túy, chẩn đoán chỉ đọc `lte_bands_disabled` và khử nhạy cảm `inet_pton(AF_INET6)`.

[Release notes](RELEASE-r59.md)

# r50 / bản điện thoại 0.1.0.50

- Khi bàn giao lúc khởi động gặp timeout thăm dò gốc tạm thời sẽ lấy chứng cứ lại. Khi nền chưa khởi động trong lần khởi động này, sau khi kiểm tra có thể thử lại kết nối.
- Nhiệm vụ cài trên điện thoại bị gián đoạn có thể kiểm tra biên nhận và tiếp tục. Phiên bản mới có thể lưu trữ giao dịch chuẩn bị cũ đã kiểm chứng và chưa sửa cấu hình hệ thống; giao dịch đã bắt đầu ghi tiếp tục đối chiếu tải trọng gốc và bản sao lưu gốc.
- Trước khi ghi cấu hình nhà mạng DCA, lưu bản ghi giao dịch từng file. Có thể khôi phục phần ghi có bản ghi, và giữ hiện trường xung đột không xác định được quyền sở hữu.

[Release notes](RELEASE-r50.md)

# r49 / bản điện thoại 0.1.0.49

- Lúc khởi động chờ hệ thống tìm mạng trước, sau timeout tiếp tục lắng nghe trạng thái mạng; lỗi tiền đề cùng thẻ, đã khôi phục đầy đủ, chưa dùng tài nguyên IMS gốc thì có thể thử lại an toàn.
- Giữ bản ghi khôi phục radio gốc, cung cấp hỗ trợ chọn mạng thủ công rõ ràng, có thể thu hồi; bổ sung khôi phục dừng khi bàn giao khởi động chưa có nhật ký IMS.
- Địa chỉ USB động tiếp tục kiểm chứng khóa host gốc; phía điện thoại phân biệt nâng cấp thành phần và kích hoạt, thêm chẩn đoán băng tần, chọn mạng và roaming đã khử nhạy cảm.
- Thêm phân tích offline và kiểm thử regression gốc cho từ chối cuộc gọi đến. Phản hồi giao diện cuộc gọi đến lặp lại chưa tái hiện được, không thể tuyên bố đã sửa; vòng này không có nghiệm thu trên máy thật mới.

[Release notes](RELEASE-r49.md)

# r48 / bản điện thoại 0.1.0.48

Gia cố bóc hậu tố 3GPP `.mncXX.mcc460.gprs` và dẫn APN bearer mặc định của trạm gốc (như `cmiot`) trước khi fallback `0.xml`, giữ metadata kiểm toán fallback của template gốc; mở rộng bảng ghi đè nhà mạng SE.13 ở trạng thái bộ nhớ và fallback tiếng Trung của `current_ons` thuần số ra toàn bộ 12 dải số thương mại của Mobile, Unicom, Telecom (tương thích nâng cấp và khôi phục `r42`–`r47`); bổ sung bắt `IOError` toàn chuỗi QNX Python 3.2 phía điện thoại, giới hạn timeout `slog2info` 8 giây, ánh xạ `SQW100-3`/P'9983 và chặn ngoại lệ gói cập nhật offline; ứng dụng gốc trên điện thoại khi bấm kích hoạt lần đầu và mở lại sau khởi động lạnh hiển thị trực tiếp lý do từ chối cụ thể như Quảng điện `460-15`, thẻ ISIM 5G, phủ sóng OTA, và kiểm chứng mạnh bốn loại thư mục tài sản chữ ký BAR không còn tàn dư lịch sử; đồng thời sửa đối chiếu vân tay ghép nối desktop, văn bản Trung–Anh và AI Skill tích hợp. Giữ đầy đủ Telecom gửi tin hoàn tất của r46 và biểu tượng BlackBerry, việc chấp nhận toàn dải số của r47 và sửa giọng gọi đến Telecom trên Passport, sau khi dừng nền r42–r47 có thể nâng cấp tại chỗ trực tiếp. Bản điện thoại đồng bộ 0.1.0.48. macOS giữ r43. Xem [mô tả đầy đủ](RELEASE-r48.md).

# r47 / bản điện thoại 0.1.0.47

Bổ sung việc chấp nhận HPLMN thương mại đầy đủ của China Mobile (`460-00`/`02`/`04`/`07`/`08`), China Unicom (`460-01`/`06`/`09`), China Telecom (`460-03`/`05`/`11`/`12`) cùng fallback cố định SHA-256 của XML gốc chỉ đọc (`404.xml`/`36.xml`/`446.xml`) và dẫn APN trống hai giai đoạn, giải quyết vấn đề USIM dải số mới như `460-08` rơi vào `0.xml` báo "không có template tương ứng"; khôi phục `MediaDialog.Omit200OkSdp=1` và giữ `MediaDialog.EarlySdp=0`, sửa regression không tiếng do r45/r46 trên Passport (Q30) gửi lặp `200 OK` SDP sau khi cuộc gọi đến Telecom nối, đồng thời giữ khử trùng `180` của cuộc gọi đến không có tiền đề như Unicom và `200 OK` mang SDP bình thường; desktop và điện thoại tinh chỉnh nhắc lý do từ chối như Quảng điện `460-15`, thẻ ISIM 5G, phủ sóng OTA và bổ sung chẩn đoán media đã khử nhạy cảm. Sau khi dừng nền r42–r46 có thể nâng cấp tại chỗ trực tiếp. Bản điện thoại đồng bộ 0.1.0.47. macOS giữ r43. Xem [mô tả đầy đủ](RELEASE-r47.md).

# r46 / bản điện thoại 0.1.0.46

Sửa vấn đề SMS gửi đi của China Telecom (`460-03`/`460-11`) đã đến nơi nhưng máy local kẹt ở "đang gửi" (sau khi nhận SIP `202 Accepted` của gateway và gửi trạng thái `0x1014`, gửi bù tới `qct_rrm` 3GPP `RP-ACK` `0x1015` local khớp `RP-MR`, Mobile và Unicom giữ đường gốc không đổi); đồng thời sau khi đăng ký VoLTE thành công tự bật biểu tượng BlackBerry ở góc trên phải thanh trạng thái, khi mất mạng, rơi khỏi LTE, dừng hay tiến trình thoát thì tự tắt khôi phục qua QNX `?critical`. Đã kiểm chứng trên máy thật SQC100-2 (Telecom 460-11). Giữ đầy đủ sửa tương thích tín hiệu SIP/SDP gọi đến ba mạng của r45, sau khi dừng nền r42–r45 có thể nâng cấp trực tiếp. Bản điện thoại đồng bộ 0.1.0.46. macOS giữ r43. Xem [mô tả đầy đủ](RELEASE-r46.md).

# r45 / bản điện thoại 0.1.0.45

Thống nhất tín hiệu SIP/SDP gọi đến ba mạng Telecom, Unicom, Mobile (`MediaDialog.EarlySdp=0`, `MediaDialog.Omit200OkSdp=0`), nhắm vào vấn đề tương thích cuộc gọi đến rung là ngắt, chủ gọi không nghe thấy nhạc chờ hay thiếu SDP khi nghe máy qua `UPDATE` sớm/không đáng tin 18x với SBC/TAS ngoại tỉnh và nền tảng nhạc chờ; sau khi dừng nền r42–r44 có thể nâng cấp trực tiếp, biên nhận trên máy thật ngoại tỉnh đang chờ kiểm tra. Bản điện thoại đồng bộ 0.1.0.45. macOS giữ r43. Xem [mô tả đầy đủ](RELEASE-r45.md).

# r44 / bản điện thoại 0.1.0.44

Máy đã mở khi không còn tàn dư service cũ có thể bắt đầu cài mới; máy chưa biết và tàn dư service cũ vẫn chặn, cũng không mượn thư mục khôi phục của máy khác. Bản điện thoại đồng bộ 0.1.0.44. macOS giữ r43. Xem [mô tả đầy đủ](RELEASE-r44.md).

# r42 / bản điện thoại 0.1.0.43

Toàn bộ máy trong thư mục mở ba mạng, trạng thái kiểm tra thực tế hiển thị riêng, đưa phản hồi ba mạng của P'9983 vào; tích hợp ghép nối máy tính, thông báo trạng thái, vòng đời và cải tiến mạng. Xem [mô tả đầy đủ](RELEASE-r42.md).

# Nhật ký cập nhật

r41 local / điện thoại 0.1.0.42: khi cài hay bật VoLTE, phát hiện mạng di động tắt sẽ thử tự bật; sau khi xác nhận ON thì kiểm tra lại SIM và điều kiện thích ứng. Kiểm tra trạng thái và nền lúc khởi động không tự thay đổi công tắc. Yêu cầu lỗi giữ nhiệm vụ gốc và bản sao lưu. Candidate này chưa cài trên máy thật, nghiệm thu phần cứng đang chờ kiểm tra.

r40 local / điện thoại 0.1.0.41: thêm phạm vi thử nghiệm ba mạng SQC100-1/CLASSICROW/OS3216, giữ file gốc và kiểm tra khôi phục; kết quả thủ công của chủ máy đăng ký từng mục, máy khác không mở rộng phạm vi.

r39 local / điện thoại 0.1.0.40: thêm phạm vi thử nghiệm ba mạng, danh tính chính xác và kiểm tra khôi phục của P'9983 SQK100-1/KHANE; kết quả thủ công đang chờ chủ máy kiểm tra, phạm vi máy khác không đổi.

## Candidate local r36 / bản điện thoại 0.1.0.37 · Giữ dịch vụ gọi và chờ sự kiện

SIM tạm không đọc được, giám sát/nhật ký/file trạng thái lỗi không còn là căn cứ dừng IMS đang chạy; chỉ xử lý khi đổi thẻ thật có danh tính nhất quán nhiều lần và cuộc gọi rảnh. Sau khi ổn định dùng chờ sự kiện PPS chỉ đọc, giữ bảo vệ dừng/đổi thẻ nhẹ 30 giây và kiểm tra đầy đủ 5 phút; khi năng lực sự kiện không dùng được thì quay về tần suất thấp, chờ lâu cũng kết thúc thăm dò tần suất cao. Trạng thái giống nhau không ghi đĩa nữa. Điện thoại và desktop thống nhất cung cấp quy trình thủ công sau khi đổi thẻ: khởi động lại, kiểm tra, tiếp tục theo trạng thái.

IMS gốc và khởi tạo cần thiết khi khởi động lại cùng thẻ giữ nguyên, giao diện có thể đóng. Candidate này chưa cài lên điện thoại hay phát hành, tính liên tục cuộc gọi thực tế, chờ sự kiện, tiêu thụ điện chờ và khởi động lại sau khi hệ thống xóa giao diện vẫn chờ kiểm tra thực tế. [Hành vi và ranh giới kiểm chứng](MOBILE-LIFECYCLE-2026-11-08.md).

## Candidate local r35 / bản điện thoại 0.1.0.36 · Chi phí nền và thông báo kiềm chế

Foreground giữ sáng màn hình tối đa 10 phút, chuyển sang nền là dừng thăm dò giao diện; giai đoạn đầu kích hoạt vẫn kiểm tra mỗi 3 giây, sau khi kết nối liên tục 60 giây đổi sang quan sát mỗi 30 giây, ghi trạng thái lặp và quét nhật ký giảm tần suất. Nền phiên bản mới mặc định chỉ LTE; trang quản lý cung cấp lối vào dừng và khôi phục chế độ mạng gốc. Khi xác nhận cần khởi động lại, lỗi cấu hình đã biết hay khôi phục chưa hoàn tất thì có thể nhắc xem ứng dụng, chờ đợi và gián đoạn không xác định được giữ im lặng.

Đây là candidate local độc lập, chưa cài lên điện thoại nghiệm thu hiện tại, chưa phát hành công khai; tiêu thụ điện kiểm tra thực tế, gọi/SMS chỉ LTE và thông báo tự động thật không kế thừa kết luận của phiên bản trước. [Hành vi đầy đủ và ranh giới nghiệm thu](MOBILE-IDLE-NOTICES-2026-11-07.md).

Bổ sung thêm nhắc đổi thẻ: khi xác nhận đổi SIM trong cùng lần khởi động thì hướng dẫn khởi động lại bình thường; sau khi khởi động lại do đổi thẻ, khi xác nhận thẻ mới thì hướng dẫn mở ứng dụng xem trạng thái. Danh tính không rõ không hiện, dùng kiểm tra hiện có mà không thêm watcher nền.

## Candidate local r34 / bản điện thoại 0.1.0.35 · Trạng thái bận còn sót của SMS

SQW100-4 sau khi trạng thái gửi SMS Telecom kẹt thì đổi sang thẻ Mobile, LTE bình thường nhưng IMS chưa gửi yêu cầu đăng ký. Kiểm chứng tại chỗ hai lớp dịch vụ SMS gốc đều rảnh, dọn cờ bận PPS còn sót và khởi động lại bình thường, gọi Mobile, âm thanh, LTE/dữ liệu và SMS ngắn, dài, cùng nội dung đều pass. Nền mới trên tuyến khởi động bình thường đã kiểm chứng SQW100-1/SQW100-4, Mobile/Unicom, chỉ trước khi IMS khởi động đối chiếu hash file gốc, cửa sổ code thời gian thực, cùng SIM và trạng thái rảnh hai lớp, lưu chứng cứ trước rồi hiệu chỉnh một trường PPS; phiên bản chưa biết, bận thật, cuộc gọi đang hoạt động hay IMS đều không xử lý. Desktop và bản điện thoại thêm nhắc chờ SMS bận rõ ràng. Không gửi lại SMS hay sửa kết quả tin nhắn, vấn đề biên nhận gửi hoàn tất của Telecom vẫn chưa sửa. Hiện là candidate local, nâng cấp, khởi động và nghiệm thu client ghi riêng.

Nâng cấp thực tế và kiểm chứng cuối đã hoàn tất: SQW100-4/Mobile 460-00 này khởi động bình thường tự đăng ký, trang điện thoại 0.1.0.35 và trang web, Windows r34 kiểm tra trước trên máy thật pass. 18 file nền, 57 thành phần quản lý có chữ ký và bản sao lưu hai đầu đã kiểm chứng. Kết quả gọi/SMS và khôi phục đầy đủ theo bản ghi 118 nêu rõ dùng lại kiểm tra thực tế nền trước của máy này, 17 mục danh sách đã đăng ký pass. Lần khởi động sạch cuối không cố tái hiện nhánh tự dọn; kết quả mới trên máy này của Unicom vẫn chờ phản hồi. Xem chi tiết [bản ghi kiểm tra lại](SQW100-4-RETEST-2026-11-07.md).

## Local r33 / mobile 0.1.0.34 · 2026-11-07

SQW100-4 trên máy thật mới đã hoàn tất kiểm chứng gọi Telecom, âm thanh hai chiều, LTE/dữ liệu, HTTP/HTTPS, khởi động bình thường và trang điện thoại; chủ máy chấp nhận vấn đề đã biết "SMS đã đến nhưng máy vẫn hiển thị đang gửi". Hai đầu thêm giải thích tương ứng, giữ kích hoạt tự đổi thẻ Mobile 460-00, Unicom 460-01, Telecom 460-11. Lần này chỉ cập nhật giải thích client và tài liệu nghiệm thu, file nền không đổi; Mobile, Unicom trên máy này do chủ máy sau đó tự đổi thẻ kiểm tra, kết quả đăng ký riêng. Xem [bản ghi kiểm tra lại trên máy này](SQW100-4-RETEST-2026-11-07.md).

## Local r32 / mobile 0.1.0.33 · 2026-11-07

Sửa lọc file JSON ở trang ghép nối máy tính, và thêm nút "đọc yêu cầu Downloads"; chỉ có một yêu cầu khớp thì nạp trực tiếp, nhiều yêu cầu thì vẫn cần chọn tay. Trong kiểm tra thực tế 0.1.0.32, chủ máy trong file selector không thấy yêu cầu đã truyền vào và đọc lại đúng, nên phiên bản gốc không ghi là pass nghiệm thu ghép nối. Kiểm chứng ủy quyền và tải trọng nền không đổi, tiến độ kiểm tra thực tế xem [kiểm tra lại SQW100-4](SQW100-4-RETEST-2026-11-07.md).

## Local r31 / mobile 0.1.0.32 · 2026-11-07

Ứng dụng chính thêm tùy chọn "quản lý → kết nối máy tính": chọn yêu cầu khóa công khai do desktop xuất, đối chiếu vân tay và bấm ủy quyền, không cần nhập lệnh terminal. Desktop giữ bước dự phòng bằng terminal, tiếp tục đối chiếu tài liệu trả về và kết nối Root thực tế. Sửa hash chuẩn của danh sách tải trọng r21 đã kiểm chứng, cho phép nền cũ cập nhật theo quy trình dừng, khôi phục và nâng cấp gốc; khi đang chạy hay file bị sửa độc lập thì vẫn không cho nâng cấp. Build và nghiệm thu trên máy này xem [kiểm tra lại SQW100-4](SQW100-4-RETEST-2026-11-07.md), chưa phát hành công khai.

## Local r30 / mobile 0.1.0.31 · 2026-11-07

Cập nhật giải thích kiểm tra thực tế Mobile của SQC100-4: SIM 460-00 đã nhận diện, LTE bật ở cả hệ thống và baseband, nhưng chưa quét được LTE Mobile, giữ chưa thích ứng và đóng lối vào. Không sửa quyền truy cập nhà mạng hay code giọng/SMS gốc; giữ phạm vi Telecom đã pass, kết luận đóng của Unicom và kết quả hiện có của máy khác. Build và bản ghi cài thiết bị xem [bản ghi kiểm tra SQC100-4](SQC100-4-INTAKE-2026-11-06.md).

## Local r28 / mobile 0.1.0.29 · 2026-11-07

Theo yêu cầu của chủ máy, đặt Unicom của SQC100-4 thành không hỗ trợ thích ứng, gỡ lối vào thử cài hai đầu; kiểm tra trước tự động và thủ công dùng chung đồng thời từ chối tổ hợp này, import cấu hình cũ cũng không thể cài hay khởi động, khôi phục lịch sử vẫn dùng được. Giữ phạm vi Telecom đã pass và nhắc SMS, Mobile chờ kiểm tra trên máy này. Candidate hai đầu đã build độc lập và pass kiểm chứng chữ ký cùng tự kiểm tra offline Windows, chưa cài lên điện thoại hay phát hành công khai. Xem [bản ghi SQC100-4](SQC100-4-INTAKE-2026-11-06.md).

## Local r27 preview / mobile 0.1.0.28 · 2026-11-07

Thêm phạm vi kích hoạt tự động chính xác của SQC100-4/CLASSICNA/10.3.3.3216/Telecom 460-11/USIM không ISIM. Chủ máy chấp nhận với lỗi đã biết SMS Telecom sau khi gửi vẫn hiển thị "đang gửi", SMS tiếp theo có thể bị chặn; hai đầu nhắc rõ ràng, SMS không ghi là pass. Nhà mạng chưa kiểm chứng vẫn bị giới hạn. Kiểm tra trước trên máy thật Windows r27, cài mobile v28 và trang kết nối, dừng khôi phục và tự đăng ký sau khởi động lại bình thường đều đã kiểm chứng; chưa phát hành công khai. Xem [bản ghi nhận máy SQC100-4](SQC100-4-INTAKE-2026-11-06.md).

## Local r22 preview / mobile 0.1.0.22 · 2026-11-06

Thêm giới hạn tổ hợp chính xác SQW100-1/WINDERMEREEMEA/Mobile 460-07, nhận diện số chuyển mạng theo SIM hiện tại; nhắc desktop, trang chính điện thoại, thư mục candidate và ngưỡng thiết bị dùng chung đồng bộ. Thử nghiệm trên máy thật riêng pass gọi, âm thanh, SMS, dữ liệu và dừng/gỡ cài đặt đầy đủ khôi phục. Bản điện thoại cuối pass đọc lại cài, tự đăng ký sau khởi động lại bình thường, gọi đến gọi đi và bốn mục gọi của lần khởi động hiện tại; gói đóng băng Windows kiểm tra trước trên máy thật pass. Thao tác GUI hai đầu chưa thực hiện vẫn liệt kê riêng là chưa biết. Chưa phát hành công khai. Xem chi tiết [bản ghi nhận máy SQW100-1](SQW100-1-INTAKE-2026-11-06.md).

## v0.5.0-r20 / mobile 0.1.0.15

Bản phát hành thử nghiệm điện thoại gốc Q20/Passport; desktop tích hợp BAR đã kiểm chứng; sửa tương thích ZIP cài QNX và tiến trình con; trang hỗ trợ OctoLab ở góc trên phải điện thoại; website phân biệt hướng dẫn desktop và điện thoại, điện thoại chia hai lối vào installer/BAR thủ công; R2 cùng phiên bản direct link và tích hợp nhánh. Xem chi tiết [phạm vi phát hành](RELEASE-r20.md).

## 0.5.0-r15 — Kiểm tra tiền đề theo máy, thử nghiệm candidate và hướng dẫn đầy đủ

Sửa trang Root không thể phát hiện lại và mất trạng thái chuẩn bị khi ngắt kết nối ngắn; nêu ranh giới hỗ trợ trước theo hậu tố đầy đủ và nhà mạng. Cung cấp 13 nhóm candidate thủ công và 6 nhóm chẩn đoán chỉ đọc Passport, yêu cầu sáu file gốc và điều kiện điện thoại thực tế pass, cài và khởi động tách riêng, tự khởi động tắt. Whitelist thích ứng tự động giữ ba hậu tố đã nghiệm thu, candidate mới không có nghiệm thu trên máy thật mới.

Tích hợp hướng dẫn hình ảnh và chữ Trung–Anh 9 bước, video giọng nữ tiếng Trung Edge 3 phút 39 giây kèm phụ đề, và ZIP phản hồi khử nhạy cảm local. Phản hồi giữ lỗi trước khi thử lại, ràng buộc candidate và tóm tắt kiểm chứng gốc, không tự tải lên. Gói Windows và Mac đã ký công chứng, website và README dùng cùng mã nguồn phát hành; nhánh bản điện thoại giữ độc lập. Xem [đánh giá phát hành](RELEASE-REVIEW-R15-2026-11-02.md).

## 0.5.0-r14 — Sửa SMS trên máy thật và Root lần đầu Mac/Windows

Dịch vụ bật liên kết ACK SMS gốc. Q20/Unicom và Passport/Mobile pass SMS ngắn, SMS dài hai đoạn, hai tin độc lập cùng nội dung và quan sát không trùng, âm thanh hai chiều ngắn và LTE bình thường. Hoàn tất Root lần đầu Mac/Q20, Windows/Passport và tự khởi động sau khởi động lại qua menu. Sửa thiếu thư mục addons trên hệ thống mới, địa chỉ phát hiện USB, bộ đệm nhắc gốc, phán định hoàn tất Windows và Mac loader/kết nối lại ở cuối; giữ bằng chứng lỗi và quy tắc dừng nghiêm ngặt. Phạm vi và giới hạn trên máy thật xem [bản ghi nghiệm thu](SMS-ROOT-ACCEPTANCE-2026-11-01.md).

**Tiếng Việt** | [简体中文](UPDATELOG.zh.md) | [English](UPDATELOG.en.md)

## 0.5.0-r13 · Tích hợp phiên, quy trình firmware và chẩn đoán SMS · 2026-11-01

Tích hợp chuẩn bị Root ba máy, nâng cấp hệ thống cũ và sửa ghép nối điện thoại của r11/r12, thêm giải thích vào mạng chính xác của SQC100-4, giữ bảo vệ chấp nhận máy hiện có. Môi trường chạy kèm trên Mac dùng CA đáng tin của hệ thống, tiếp tục bắt buộc kiểm chứng TLS. Nhắc lỗi import firmware tương thích EXE gốc của Q20, tránh đánh lạc người dùng đi tìm .7z.

Bổ sung nhận diện tải trọng thích ứng khởi động Mobile Q20 bị sót trước đây `a517c79c…`, giữ phiên bản gốc và kiểm chứng từng file. Thêm kiểm thử regression danh sách lịch sử thật có thể vào kiểm tra, danh sách bị sửa sẽ bị từ chối trước khi tải lên.

Hợp nhất cấu hình miền gửi SMS, khôi phục giá trị gốc, nâng cấp bản sao lưu tải trọng cũ và lấy chứng cứ offline đã khử nhạy cảm. Candidate MT ACK gốc hoàn tất biên dịch có thể tái hiện, mô phỏng ARM và kiểm chứng chín tổ hợp ba địa chỉ cơ sở, nhưng chưa có nghiệm thu trên máy thật QNX/gateway, nên mặc định tắt; khởi động hàng ngày tiếp tục tạo image IMS giọng đã biết. Không thể tuyên bố SMS lặp đã loại bỏ. Nâng cấp OS cũ trên máy thật, Root lần đầu, chạy Intel Mac và ổn định lâu dài vẫn chưa nghiệm thu.

Nội dung đầy đủ xem [bản ghi đánh giá phát hành](RELEASE-REVIEW-2026-11-01.md). Windows EXE, DMG Mac universal đã ký công chứng, mã nguồn đầy đủ và mã kiểm chứng dùng cùng mã nguồn đóng băng; tải xuống Trung–Anh trên website đồng bộ r13.

## 0.5.0-r12 · Kiểm tra phiên bản, nâng cấp bản gốc và ủy quyền điện thoại · Candidate local

Tích hợp chuẩn bị Root Q10/Q20/Passport của r11, thêm phân luồng theo OS chính xác, xác nhận xóa rõ ràng khi nâng cấp bản gốc, ghi bản gốc và đọc lại lúc khởi động, xác nhận Root riêng và bản ghi chuẩn bị có thể tiếp tục. Phiên bản chưa biết, cao hơn, nhiều thiết bị, tài liệu không khớp và kết quả flash không chắc chắn đều dừng; nâng cấp bản gốc không chấp nhận ngoại lệ thoát 73 của Root. OS/radio đã ký trên Mac dùng hash cố định độc lập, ba bản gốc thật đã tách lại kiểm chứng.

Ủy quyền điện thoại xuất hướng dẫn thao tác cùng số hiệu; trước khi chạy kiểm tra UID 0, đường file và kết quả pathtrust, giải thích Root helper gạch dưới kép và PAIR viết hoa, sửa hiển thị bước bản ghi khôi phục không đồng bộ. Tải xuống r10 công khai giữ bản phát hành gốc; vòng kín nâng cấp OS cũ trên máy thật của candidate local vẫn chờ nghiệm thu, xem [nâng cấp hệ thống](FIRMWARE-UPGRADE.md).

## 0.5.0-r11 · Root lần đầu ba máy và tải xuống từ không gian cực · Candidate local

Thêm chuẩn bị Root tự động, kiểm chứng phân vùng và flash theo giai đoạn cho firmware tương ứng của Q20, Passport; giữ bảo vệ máy, image, xác nhận và trạng thái chưa biết. Sau khi import hiển thị gần nút chuẩn bị và lý do mờ, bổ sung sao chép link không gian cực và hướng dẫn tải. Ba firmware Windows build offline thật pass; chưa flash lần đầu trên điện thoại.

Phạm vi kiểm chứng local xem [bản ghi quy trình Root ba máy](../materials/root-workflow-validation-2026-11-01.json): build offline ba máy từ mã nguồn Windows, build offline Q20/Q30 của EXE và tự kiểm tra pass; chưa flash lần đầu trên máy thật. Trang chia sẻ không gian cực và tải file nhỏ pass, firmware lớn vòng này chưa tải đầy đủ kiểm chứng chữ ký.

## Candidate mã nguồn · Liên kết MT ACK · 2026-11-01

Đường SMS 3GPP raw gốc không đưa Call-ID xuống vào In-Reply-To của MESSAGE báo cáo. Candidate lưu ngữ cảnh theo SMS manager và số tham chiếu RP, bổ sung header liên kết ACK/ERROR và mục tiêu gateway của lần đó; giữ RPDU, Call-ID của mình và số lần gửi không đổi. Khi số tham chiếu xung đột, hết hạn hay bắt thất bại thì không đoán liên kết. Nâng cấp tải trọng đã biết bao phủ sao lưu và thay thế của `ims_image.py`.

Thêm shim C/ARM có thể tái hiện, danh sách tạo, kiểm thử regression mô phỏng mã máy và bản ghi kiểm chứng ELF/điểm gọi của chín tổ hợp. Image tạm Mobile và Unicom/Telecom đều dùng chung đường này; tải QNX, gateway SIP chấp nhận và Hub không lặp lại chưa kiểm chứng trên máy thật. Candidate chưa triển khai hay phát hành, xem chi tiết [định vị gốc và ranh giới kiểm chứng](SMS-ACK-NATIVE.md).

## Candidate mã nguồn · Cấu hình miền SMS và lấy chứng cứ · 2026-11-01

Áp dụng tường minh `SMS_Over_IP_Network_Indication` gốc, bổ sung cấu hình chọn miền ngoài tuyên bố khả năng SMS; lưu giá trị gốc, khôi phục và nâng cấp bản sao lưu tải trọng cũ đều bao phủ trường mới. Không sửa số lần thử lại gốc. Thêm công cụ phân tích liên kết SIP/RP offline, báo cáo công khai không chứa số, Call-ID hay nội dung SMS.

Kiểm tra 19 nhật ký lịch sử, phát hiện SIP 400 của ACK Mobile Q20, và `400 Cannot find In-Reply-To` rõ ràng của Telecom Passport. Tổ hợp khác thiếu giao dịch SMS, không thể tính là pass. Candidate chưa triển khai hay phát hành, gửi thành công và nhận lặp MT đều chờ kiểm chứng trên máy thật; chín mục nghiệm thu trước đây vẫn giới hạn trong phạm vi giọng, đổi thẻ và hiển thị đã ghi. Xem chi tiết [xử lý SMS](SMS-DIAGNOSTICS.md).

## Chưa phát hành · Chẩn đoán phản hồi Telecom SQC100-4 · 2026-11-01

Giao diện chính ưu tiên hiển thị chặn vào mạng thực tế, tránh chỉ nhấn mạnh số lượng IMS; cài đặt dịch vụ dữ liệu ON và trạng thái thực tế OFF giải thích riêng. Khi chưa cài không dùng số lượng IMS để ám chỉ tàn dư cài. Mục đang chờ được chọn có thể xem nhắc xuống dòng đầy đủ dưới danh sách, sao chép tóm tắt đồng thời nêu phạm vi thích ứng ba mạng của máy phần cứng chính xác.

Chỉ sửa chẩn đoán và trình bày trên desktop; SQC100-4 chưa đưa vào thích ứng tự động ba mạng, tải trọng phía điện thoại và điều kiện chấp nhận không đổi. Vòng này không có máy gốc của người phản hồi, không thể dựa vào đó tuyên bố đã sửa vào mạng thật. Xem [bản ghi chẩn đoán mạng](NETWORK-DIAGNOSTICS.md).

## Cập nhật desktop · Trang hoàn tất, chia sẻ và tài liệu công khai · 2026-11-01

Bổ sung chia sẻ Trung–Anh, lối vào OctoLab, GitHub Star, email liên hệ và donate tự nguyện. Thống nhất thích ứng hiển thị hoàn tất sau khi đăng ký trong lần khởi động này, tương thích Passport khởi động lại thêm và kết nối lại USB. Chỉ công khai ảnh trưng bày QR đã thay avatar cá nhân, ảnh chụp màn hình nhận tiền gốc không vào gói phát hành. README thêm ảnh nghiệm thu ba máy ba mạng và minh họa giao diện Windows, website thống nhất hiển thị với người dùng "phiên bản mới nhất đã hỗ trợ". Tải trọng điện thoại giữ phiên bản đã nghiệm thu không đổi; biên nhận phát hành và nghiệm thu giữ phiên bản chính xác, hash file và phạm vi chưa kiểm tra.

## 0.5.0-r8 · Hiển thị số máy Q10, Passport · 2026-11-01

Q10 sau khi đổi sang Unicom gọi bình thường, nhưng số trong trình quay số trống; service thống nhất gốc chỉ gọi bổ sung số xác thực trên Q20. r8 mở rộng quy trình này sang ba máy đã hỗ trợ, vẫn yêu cầu kết quả xác thực REGISTER 200 của lần khởi động hiện tại, SIM hiện tại và tiến trình gốc. Cập nhật bộ nhớ đệm hiển thị và khôi phục không ghi bản ghi SIM hay cài đặt vô tuyến.

Đồng thời sửa vấn đề số SIM cũ bị nhầm thành giá trị khôi phục của thẻ mới, và giữ bản ghi rollback gốc của ghi bị gián đoạn; số đã hiển thị đúng cũng lưu bộ nhớ đệm xác thực hiện tại, tránh mất căn cứ sau khi nhật ký xoay vòng. Hỗ trợ nâng cấp từ bản sao lưu tải trọng r7 đã nhận diện. Chính sách vào mạng và engine IMS dùng lại r7.

Quy trình chung Windows/Mac thêm giai đoạn khởi động lại thêm rõ ràng, lý do và nút "đã khởi động lại, kiểm tra lại". Cửa sổ chính và cửa sổ quản lý đều hiển thị kết quả theo trạng thái của lần khởi động này; bộ nhớ đệm đăng ký cũ, chỉ có LTE hay vừa bật đều không hiển thị đăng ký thành công. Sau khi kết nối lại USB thì kiểm tra lại, bản cập nhật đã dừng nhắc bật trước, tránh khởi động lại lặp hay cài lặp.

Regression đầy đủ chạy 474 mục, 473 mục pass, 1 mục bỏ qua. Hiển thị số Unicom trên Q10 đã được chủ máy xác nhận đúng, r8 ngắt USB gọi đi nối 48,268 giây, mẫu đều là LTE; Passport r8 sau lần khởi động bình thường thứ hai đã tự hoàn tất đăng ký Telecom. Gọi trên máy thật, đổi thẻ và hiển thị số ghi riêng theo phiên bản tải trọng thực tế, kết quả mới nhất xem [ma trận nghiệm thu](../materials/unified-carrier-acceptance.json) và [quy trình thống nhất](AUTO-CARRIERS.md).

Nghiệm thu cuối 2026-11-01: chín tổ hợp máy/nhà mạng chính xác pass nghiệm thu chức năng trên tải trọng r7/r8 đã ghi, cả ba máy hiện đều cài r8. Vòng cuối đổi thẻ không cắm máy tính, gọi hai chiều của Q10 Telecom, Q20 Unicom, Passport Mobile đều nối trên 35 giây, chủ máy xác nhận âm thanh, LTE và số của mình đúng, Passport đồng thời hiển thị đúng "中国移动". Q10 Telecom chỉ lấy nhóm cuối làm nghiệm thu vòng này; vấn đề số đối phương trước đây ghi riêng, không phán pass lần quay số đầu của vòng này. Sáu mục đổi thẻ không cắm máy tính và ba mục baseline thẻ ban đầu ghi riêng, giữ phân biệt bằng chứng giữa thời gian SIP và thời gian chủ máy xác nhận. Nghiệm thu USB thật trên Mac vòng này tạm hoãn, đóng gói, tự kiểm tra, ký và công chứng không thay thế mục đó.

Website Trung–Anh đồng bộ giải thích cài một lần, tắt máy đổi thẻ rồi tự thích ứng, Passport khởi động lại thêm, phạm vi nghiệm thu từng mục, và cung cấp tải xuống R2 cùng phiên bản và GitHub. Mã nguồn website đưa vào kho này và gói phát hành mã nguồn.

## 0.5.0-r7 · Chính sách vào mạng LTE liên tục Mobile trên Q10 · 2026-10-31

Tiến độ nghiệm thu r7: r6 đã pass tự đăng ký sau khởi động bình thường và gọi hai chiều khi rút USB của Q20 Telecom và Passport Unicom, thời gian nối lần lượt 58,3/54,1 giây và 36,9/37,7 giây; mỗi bên 450 mẫu đều là LTE. Q20 có một cuộc gọi đi không nối trước đó do chủ máy chủ động hủy. Q10 Mobile r6 ban đầu đăng ký bình thường, nhưng sau đó nhận mạng từ chối lý do 18, baseband tự đổi chế độ từ 19 có LTE sang 3, mất mạng và không gọi được; vòng này không tính pass. r7 chỉ thêm cho Q10 Mobile chính sách vào mạng data-centric có sao lưu cấu hình gốc, giữ chính sách Telecom hiện có, khi đổi lại Unicom thì khôi phục chính sách gốc. Bản sửa vẫn chờ kiểm tra lại trên máy thật, chín tổ hợp chưa pass hết. Cột số máy của Passport Unicom vẫn trống, liệt kê riêng thành giới hạn hiển thị; không thể dùng số hay biểu tượng 4G thay cho nghiệm thu cuộc gọi.

## 0.5.0-r6 · Chờ trạng thái rảnh lúc khởi động · 2026-10-31

Tiến độ nghiệm thu r6: Q10 Telecom r5 đã pass gọi hai chiều trên 35 giây khi rút USB; vòng đầu sau khi tắt máy đổi thẻ, chủ máy xác nhận gọi hai chiều Mobile trên Q10 bình thường, nhật ký đang chờ đọc. Q20 đổi sang Telecom và Passport đổi sang Unicom đều chọn đúng nhà mạng, nhưng thoát ở kiểm tra rảnh trước khi IMS khởi động. r6 thêm chờ rảnh ổn định có giới hạn: sau khi xác nhận liên tục hai lần dịch vụ gọi, IMS và VPN đều rảnh mới tiếp tục, chờ tối đa 180 giây; timeout hay yêu cầu dừng không vào ghi chính sách mạng mới. Bản sửa vẫn chờ kiểm tra lại trên máy thật, chín tổ hợp chưa nghiệm thu pass. Biểu tượng 4G và hiển thị số máy không riêng làm bằng chứng đăng ký giọng thành công.

## 0.5.0-r5 · Khôi phục lựa chọn mạng LTE đã đóng · 2026-10-31

- Q10 trên máy thật phát hiện chế độ mạng đã lưu chỉ gồm 2G/3G, tham số baseband đúng vẫn không vào được LTE. Bổ sung LTE qua giao diện `configure_rats` của hệ thống phiên bản cố định, đối chiếu phản hồi giao diện và đọc lại kép, giữ chế độ khác.
- Cài đặt gốc ghi lại trước khi ghi; khi dừng thì khôi phục chế độ và mức ưu tiên gốc. Giá trị gốc "chưa đặt mức ưu tiên" -1 lưu trong bản sao lưu, yêu cầu mã hóa theo giao thức hệ thống thành 0 không có mức ưu tiên. Sửa độc lập không bị ghi đè.
- Passport Telecom r4 đã pass tự đăng ký sau khởi động lại bình thường và gọi ngắn hai chiều khi rút USB; r5 và đổi thẻ liên nhà mạng vẫn chờ nghiệm thu trên máy thật.

## 0.5.0-r4 · Khôi phục cấu hình lúc khởi động và phán đoán khởi động lại · 2026-10-31

- Ghi riêng thay đổi chính sách baseband và khôi phục file nguồn DCA; file nguồn tái tạo lúc khởi động, không còn kích riêng yêu cầu khởi động lại lần nữa của Passport. Khi thực sự thay đổi chính sách vẫn cần khởi động lại bình thường.
- Khi khôi phục cấu hình cũ chỉ phát hành trường thực tế vẫn cần khôi phục, tránh xóa lặp cấu hình giọng đã không còn.
- Hỗ trợ cập nhật sao lưu của tải trọng r1/r2/r3 đã biết; thêm kiểm thử regression khởi động liên tục, cùng lần khởi động không được vòng qua yêu cầu khởi động lại. Nghiệm thu đổi thẻ trên máy thật vẫn đang tiến hành.

## 0.5.0-r3 · Sửa phát hành vào mạng Telecom · 2026-10-31

- Sửa vấn đề phát hành lặp vô hiệu khi PPS đã là data-centric, baseband đọc lại vẫn là giá trị gốc; Passport trên máy thật đã kiểm chứng phát hành chính sách gốc → data-centric có thể khôi phục giá trị baseband 1. Khởi động và gọi vẫn chờ kiểm tra lại.
- Thêm cập nhật sau khi dừng, sao lưu phiên bản cũ và khôi phục gián đoạn của tải trọng r1/r2 đã biết; không sửa binary gốc hay lối vào khởi động.
- Giao diện không còn coi REGISTER 200 trong bộ nhớ đệm là đã đăng ký hiện tại.

## 0.5.0-r2 · Candidate thích ứng tự động ba mạng · 2026-10-31

- Windows / Mac dùng chung cài đặt, sao lưu gốc, di chuyển service cũ và chọn cấu hình theo SIM lúc điện thoại khởi động. Sau khi cài lần đầu, đổi thẻ rồi khởi động lại bình thường, không cần flash lại; phạm vi xem [giải thích ba mạng](AUTO-CARRIERS.md).
- Giao diện chính ưu tiên nhận diện service thống nhất, tránh service cũ bị cài hay khởi động lại; thêm lối vào bật lại.
- r2 chỉ bổ sung quản lý desktop, tải trọng điện thoại khớp từng byte với r1. Q20 Mobile đã pass khởi động lại tải trọng mới, ngắt USB và gọi ngắn hai chiều; tổ hợp khác và đổi thẻ vẫn đang nghiệm thu.

## 0.4.0-r1 · Candidate thích ứng Telecom local · 2026-10-31

Q20 SQC100-2 Telecom hoàn tất gọi ngắn hai chiều, tự khôi phục sau khởi động lại bình thường và kiểm tra lại khi rút USB; App thêm quản lý thích ứng Root cũ có kiểm chứng danh sách cố định. Q10 SQN100-3 thêm chuyển thủ công data-centric 460-11, trước khi ghi cấu hình yêu cầu máy tính kiểm chứng bản sao lưu gốc; khi dữ liệu LTE chưa sẵn sàng vẫn cấm cấu hình IMS. Giới hạn vòng đời Q30 giữ nguyên. Thêm bản ghi thành công của bạn SQC100-4 để đối chiếu và kiểm chứng đường tải nhà mạng/nội dung. Xem chi tiết [phạm vi và giới hạn nghiệm thu](TELECOM-PORT.md).

## 0.3.3-r9 · Tải xuống dự phòng qua Baidu Netdisk · 2026-10-31

- Q10, Classic / Q20, Passport / Q30 thêm lối vào trình duyệt dự phòng Baidu Netdisk; có thể hiển thị mã trích xuất và sao chép đầy đủ thông tin chia sẻ.
- Giữ lối vào không gian cực và kiểm chứng import theo máy. Trang chia sẻ Baidu không tham gia đo tốc độ tự động, tải direct link firmware hay tiếp tục ngắt quãng.

## 0.3.3-r8 · Tải firmware theo mẫu phần cứng · 2026-10-30

- Thêm lối vào trình duyệt "tải trong nước (không gian cực)", ba firmware bản gốc đã tải lên và cung cấp file kiểm chứng; chia sẻ trang web và direct link tải tự động tách riêng, giữ kiểm chứng import theo máy.
- Q10, Classic / Q20, Passport / Q30 dùng chung một bộ ánh xạ mẫu phần cứng chính xác, tải tự động, link trình duyệt và kiểm chứng import local chuyển đồng bộ; không mặc định Q10 nữa.
- Mẫu chưa biết, xung đột hay kết nối nhiều BlackBerry thì dừng; offline có thể chọn rõ mẫu. Trước khi tải và chuẩn bị Root kiểm tra lại, đổi mẫu xóa lựa chọn image cũ.
- Cố định kích thước gói bản gốc Q20 / Passport mới, SHA-256 và node tải đã đối chiếu. Build và flash Root tự động vẫn giới hạn Q10, giữ giới hạn tương thích điện thoại gốc.

## 0.3.3-r7 · Sửa cờ dịch vụ mạng tổ hợp · 2026-10-29

- Sửa lỗi bỏ sót của r6 chỉ phán đoán network_service bằng 1; tổ hợp chứa cờ khẩn cấp như 33555457 cũng sẽ chặn cài, khởi động và cập nhật.
- Đối chiếu từng bit dịch vụ dữ liệu LTE; bitmap thiếu hay không hợp lệ giữ chưa biết, không còn chỉ dựa vào cnice connected=true để cho qua. Báo cáo và giao diện hiển thị riêng cờ khẩn cấp và bit dịch vụ dữ liệu LTE.
- Giữ giới hạn file ghi đè APN; khi điện thoại thực tế vẫn không vào mạng thì không thể coi hiển thị cũ "chỉ còn giới hạn cấu hình" là đã khôi phục. Bản sửa này chưa giải quyết lỗi vào mạng thực tế của thiết bị.

## 0.3.3-r6 · Bản kiểm thử chẩn đoán mạng Q20 local · 2026-10-29

- Sửa vấn đề LTE chỉ còn dịch vụ khẩn cấp vẫn hiển thị kiểm tra 4G pass; trạng thái đã biết không dùng được không thể bị số đọc connected=true cũ ghi đè.
- Đọc trạng thái thực tế của dịch vụ dữ liệu, cài đặt dịch vụ dữ liệu và trạng thái tồn tại/bật/có thể kết nối/đã kích hoạt của internet; khi thiếu APN hay connected thì tiếp tục giữ chưa biết, không dùng active thay cho kết nối thành công.
- Chi tiết kiểm tra và tóm tắt xử lý phân biệt trạng thái OFF và cài đặt OFF, ghi dịch vụ mạng và bitmap băng tần LTE đã qua kiểm chứng loại/phạm vi; không suy nhà mạng hay đăng ký thành công từ bitmap.
- Giữ file ghi đè APN của người dùng và giới hạn baseline trước khi cài gốc. Phiên bản này sửa chẩn đoán, không có nghĩa đã sửa vào mạng Telecom trên Q20; căn cứ và giới hạn xem [bản ghi chẩn đoán mạng](NETWORK-DIAGNOSTICS.md).

## Chưa phát hành · Giải thích cấu hình cuộc gọi đến và đối chiếu phương án upstream · 2026-10-29

- Chi tiết kiểm tra và tóm tắt xử lý sao chép/xuất thống nhất hiển thị sáu quan sát cấu hình cuộc gọi đến hiện có, bổ sung giải thích khác biệt giao diện và đánh số ổn định; thiếu, giá trị không hợp lệ giữ là chưa biết, giá trị quan sát không làm nghiệm thu cuộc gọi hay cho phép thao tác.
- Lưu trữ khác biệt cấu hình của commit cố định bb10root VoLTE Addon, hướng có thể thử nghiệm và phương án chưa dùng, kèm giải thích Trung–Anh và bản ghi nguồn đọc được bằng máy.
- Chỉ sửa giải thích và tài liệu trên desktop; tải trọng phía điện thoại, template nhà mạng, phán đoán đăng ký, điều kiện cài/khôi phục và phạm vi nghiệm thu phần cứng giữ phiên bản gốc. Chưa build hay phát hành EXE/DMG mới.

## 0.3.3-r5 · Chẩn đoán hai nền tảng và phát hành mã nguồn đầy đủ · 2026-10-29

- Hiển thị từng mục giá trị hiện tại, giá trị yêu cầu và đề xuất của kiểm tra chính sách giọng, trạng thái mã hóa, tiến trình IMS, VPN và cấu hình; giá trị chưa đọc được không còn lẫn với giá trị bình thường.
- Đọc từng mục ở tầng dưới, một mục lỗi giữ kết quả mục khác; dùng điều kiện cài gốc.
- Mục đang chờ ưu tiên, lọc và khu đọc giải thích đầy đủ; có thể sao chép tóm tắt xử lý kèm sửa đổi phần mềm và đánh số, xuất JSON giữ cùng snapshot.
- Phân biệt chưa cài, đang chạy và đọc lỗi; kiểm tra tự khởi động đã pass không còn hiển thị yêu cầu tắt tự khởi động.
- Tổng hợp template `ctlte` Telecom và chẩn đoán APN của r4, cung cấp Windows EXE, DMG Mac universal2 và ZIP mã nguồn build từ cùng mã nguồn; kết quả ký, công chứng và kiểm tra đi kèm phụ lục phát hành.
- Đưa video demo dọc Q10 trước đây, phụ đề, ảnh bìa, bằng chứng duyệt và script ghi; tài liệu công khai dùng đường tương đối và danh sách hash tường minh, bộ nhớ đệm build ở lại local.
- Vẫn là bản thử nghiệm; đóng gói và kiểm thử regression không đại diện cho nghiệm thu máy, nhà mạng hay gọi trên điện thoại thật mới.

## 0.3.3-r4 · Bản kiểm thử chẩn đoán local · 2026-10-29

- Template thử Telecom bổ sung nhận diện `ctlte`, giữ kết nối dữ liệu thực tế, cấu hình gốc và kiểm tra trạng thái trước khi cài.
- Nhắc APN phân biệt template không khớp, khớp nhưng chưa kết nối, trạng thái chưa biết; báo cáo ghi tên APN trong whitelist cố định và trạng thái kết nối độc lập.
- Kiểm tra cấu hình trước khi cài cung cấp kết quả chỉ đọc từng mục; cấu hình không mặc định không bằng hỏng, kiểm tra trước không tự xóa hay reset. Snapshot LTE không chứng minh đăng ký thành công hay băng tần thực tế.
- Regression phần mềm local và kiểm tra đóng gói không thay kiểm tra lại Telecom Q20 trên máy thật; chưa phát hành hay thiết lập kết luận nghiệm thu cuộc gọi mới.

## 0.3.3-r3 · 2026-10-29

- Tự so sánh tốc độ mẫu thực tế của từng node tải, ưu tiên node nhanh hơn trên mạng hiện tại; khi lỗi hay chậm kéo dài thì chuyển, và giữ tiến độ dùng được.
- Tiếp tục qua node đối chiếu nội dung chồng lấn, phân biệt ETag từng node, kiểm chứng SHA-256 đầy đủ vẫn bắt buộc; bổ sung node direct link firmware Q10 và image công cụ đã kiểm chứng.
- Trang Root lần đầu thêm chọn nguồn tải qua trình duyệt, sao chép link, chọn file hay dán đường dẫn để import firmware; import hoàn toàn offline, sau khi kiểm chứng thành công có thể tiếp tục chuẩn bị tự động.
- Windows EXE và DMG Mac universal dùng chung trình tải; tải trọng phía điện thoại vẫn là `0.3.3`. Lần này không thêm flash điện thoại hay nghiệm thu cuộc gọi.

Tải gói và file kiểm chứng tương ứng từ [Release lần này](https://github.com/Octo-o-o-o/bb10-volte/releases/tag/v0.3.3-r3). Chi tiết tải xem [hướng dẫn lần đầu](FIRST-RUN.md#tải-bị-gián-đoạn-hoặc-luôn-thất-bại).

## 0.3.3-r2 · 2026-10-29

Sửa trở ngại import thư mục flash cũ phát hiện trong nghiệm thu Q10 thật: khi thư mục chứa nhiều hay rất sâu file build, có thể chọn "chỉ kiểm tra thư mục hiện tại", không cần di chuyển khóa hay viết tay cấu hình SSH. Giao diện hiển thị rõ phạm vi quét; nhiều nhóm khóa, thiếu danh tính điện thoại đáng tin hay quét lớp này chưa đầy đủ thì vẫn dừng, và chỉ sau khi kiểm chứng Root thực tế thành công mới ghi nhớ kết nối.

Đồng thời sửa vấn đề ánh xạ file QNX thật khiến ủy quyền điện thoại báo sai bố cục không hỗ trợ: kiểm chứng file ủy quyền và khóa host theo danh tính file thực tế, không chỉ so chữ đường dẫn. Sau khi nâng cấp có thể lưu lại script cùng số hiệu ở bước ủy quyền đầu, giữ khóa gốc và tiến độ.

Phiên bản này chỉ cập nhật ứng dụng desktop, tải trọng phía điện thoại vẫn là `0.3.3`. Windows EXE, DMG Mac universal đã công chứng, hash và phạm vi nghiệm thu thực tế xem [Release lần này](https://github.com/Octo-o-o-o/bb10-volte/releases/tag/v0.3.3-r2). Service điện thoại đang chạy bình thường có thể kết nối kiểm tra trực tiếp, không cần Root lại.

## 0.3.3-r1 · 2026-10-29

Phiên bản này tích hợp toàn bộ nhánh phát triển local. Phiên bản desktop là `0.3.3-r1`, tải trọng phía điện thoại là `0.3.3`, tiếp tục cung cấp dưới dạng pre-release thử nghiệm.

- **Kết nối điện thoại**: dùng "kết nối điện thoại / trợ giúp kết nối" hướng dẫn kiểm tra USB, mạng, danh tính điện thoại, ủy quyền đăng nhập và Root hợp lệ. Có thể chọn thư mục flash gốc để khôi phục tài liệu cá nhân, đường SSH và bí danh đưa vào cài đặt nâng cao; kết nối lỗi không tự vào Root lần đầu.
- **Tiếp tục thao tác chưa xong**: khi mở lại kiểm tra lại lần kết nối thành công trước; giữ khóa gốc, số hiệu yêu cầu và bước của ủy quyền chưa xong, chuẩn bị image đã xong có thể kiểm chứng lại rồi tiếp tục. Khi kết quả flash không rõ thì vẫn tạm dừng.
- **Khôi phục tải xuống**: tài liệu cố định hỗ trợ tiếp tục ngắt quãng, thử lại có giới hạn, tiến độ kích thước và tốc độ, cùng nhắc lỗi có thể thao tác. Khi máy chủ không hỗ trợ tiếp tục thì tải lại an toàn; sau khi xong vẫn phải qua kiểm chứng SHA-256, bộ nhớ đệm lỗi không dùng làm tài liệu hợp lệ.
- **Control giao diện**: thống nhất kiểu nút, ô nhập, dropdown, tab, thanh tiến độ và thanh cuộn, tối ưu cuộn cửa sổ gọn và trang hướng dẫn, giữ hành vi bàn phím và control gốc.
- **Nghiên cứu cộng đồng**: thêm bản ghi cộng đồng có nguồn và phạm vi áp dụng, cùng chẩn đoán cấu hình cuộc gọi đến chỉ đọc; xem trong "thêm → nghiên cứu cộng đồng và tiến độ thích ứng" và báo cáo xuất. Trường hợp cộng đồng không bằng nghiệm thu trên máy thật của dự án này.
- **Bảo vệ tương thích**: tổ hợp máy hay nhà mạng chưa kiểm chứng yêu cầu tắt tự khởi động và khởi động thủ công; cài, khởi động và tự khôi phục của Passport giữ tạm dừng, cho tới khi vòng đời provider được kiểm chứng. Tùy chọn thử nghiệm không thể vòng qua giới hạn này.
- **Tích hợp phát hành**: giữ chẩn đoán kết nối Mac trước đây, lối vào thử nghiệm Root Q10 gốc, khởi động IMS và sửa nghiệm thu; khi hợp nhất nhánh lịch sử giữ bản sửa tiếp theo, cập nhật hướng dẫn sử dụng Trung–Anh.
- **Sửa liên nền tảng**: sửa phạm vi cuộn cũ sau khi nội dung hướng dẫn Mac ngắn lại, bổ sung đường thư viện động SSL và truyền tiến trình con cho build cô lập, và đóng gói tường minh thư viện SSL/crypto; trước khi công chứng chạy tự kiểm tra ứng dụng offline không phụ thuộc môi trường build.

### Tải xuống và cập nhật

Lấy Windows x64 EXE, DMG Mac Apple Silicon / Intel universal hay ZIP mã nguồn công khai từ [Release lần này](https://github.com/Octo-o-o-o/bb10-volte/releases/tag/v0.3.3-r1), và đối chiếu SHA-256 của từng gói. Kết quả build, tự kiểm tra, công chứng và kiểm tra cuối đi kèm Release.

Khi đã có dịch vụ gọi bình thường, sau khi cập nhật ứng dụng desktop thì kết nối và kiểm tra trạng thái điện thoại trước. Đừng Root lại hay flash lại chỉ để cập nhật desktop; nâng cấp tải trọng điện thoại cần kiểm tra trước và xác nhận riêng. Khóa cá nhân và tài liệu kết nối không nằm trong gói phát hành.

### Phạm vi kiểm chứng

Lần kiểm tra này bao phủ regression mã nguồn, whitelist và hash file công khai, tài nguyên đóng gói hai nền tảng và tự kiểm tra ứng dụng offline; kết quả cuối lấy phụ lục nghiệm thu của Release làm chuẩn. Windows EXE chưa ký Authenticode. Gói Mac dùng ký Developer ID, công chứng Apple và quy trình đính kèm ticket.

Bản phát hành này không thêm nghiệm thu flash lần đầu trên điện thoại, ủy quyền bền, khởi động lại, gọi điện, ổn định lâu dài hay chạy thực tế trên Intel. Bản ghi trên máy thật Q10 / Unicom và Mac r5 trước đây giữ phiên bản và phạm vi gốc, không thể thay nghiệm thu tải trọng `0.3.3`. Q20 / Passport không được dùng image flash lần đầu của Q10.

## 0.3.2-r6 · 2026-10-29

Sửa phát hiện Root Mac và chẩn đoán USB, bổ sung hướng dẫn kết nối cho ba trạng thái điện thoại, tích hợp lối vào thử nghiệm chuẩn bị lần đầu Q10 gốc macOS 14+ và flash theo giai đoạn, và sửa tương thích quyền và mã hóa console của kiểm thử Windows. Chi tiết và phạm vi kiểm chứng gốc xem [Release r6](https://github.com/Octo-o-o-o/bb10-volte/releases/tag/v0.3.2-r6).
