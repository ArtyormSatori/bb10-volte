# Nghiệm thu và bằng chứng có thể tái hiện

**Tiếng Việt** | [简体中文](VALIDATION.zh.md) | [English](VALIDATION.en.md)

Mọi thời điểm trong bài này đều là UTC+8 (Asia/Shanghai).

## 2026-10-28: Gói phát hành Mac và kết nối Q10 thực tế hàng ngày

Kiểm tra DMG do người dùng cung cấp, khớp từng byte với phụ lục phát hành `v0.3.2-r5` trên GitHub, không phải build từ mã nguồn. Mac mini / Apple M6 / macOS 27.2 (26B123) chạy thực tế arm64; điện thoại Q10 SQN100-3 / BB10 10.3.3.3216 / Unicom 460-01, service 0.3.2 hiện có vẫn chạy. SHA-256, phương pháp và kết quả từng lớp xem [bản ghi công khai đã khử nhạy cảm](../materials/macos-device-validation-2026-10-28.json).

| Lớp | Kết quả và bằng chứng |
| --- | --- |
| Gói phát hành | SHA-256 khớp Release; kiểm chứng codesign, spctl, stapler của ứng dụng/DMG pass; dual-arch đã kiểm chứng, Intel chưa chạy thực tế |
| USB | VID/PID `0fca:8017`, hai vòng cắm rút khiến thiết bị USB và giao diện tương ứng cùng biến mất/khôi phục; IORegistry gắn Apple CDC-NCM |
| Mạng USB | DHCP tự lấy `169.254.0.2/30`, route tới `169.254.0.1`, địa chỉ nguồn TCP thực tế thuộc về giao diện đã xác nhận; không cài thêm driver, không sửa IP tay |
| SSH / Root | Dùng lại tài liệu kết nối cá nhân được chính chủ cho phép lấy lại; danh tính host đáng tin hiện có khớp, xác thực khóa công khai, UID 0 hợp lệ đều pass |
| GUI / dịch vụ | Giao diện chính nhận diện máy/hệ thống, đọc service hiện có running / IMS connected / 200 OK / LTE; cài khi đang chạy bị chặn đúng như kỳ vọng |
| Gọi đến/gọi đi thủ công | Chủ máy xác nhận đều nối, âm thanh hai chiều bình thường, 4G/LTE suốt quá trình; máy này 23 lần lấy mẫu khoảng mỗi 5,2 giây đều running / 200 OK / LTE. Thời gian bắt đầu/kết thúc và thời lượng gọi thực tế chưa ghi, lấy mẫu không đại diện cho bản ghi radio liên tục |
| Kết nối lại USB / mở lại ứng dụng | Sau khi cắm lại, SSH, Root, trạng thái IMS khôi phục nghiêm ngặt; mở lại ứng dụng khôi phục cấu hình thành công |
| Hướng dẫn lần đầu | **r5 đã phát hành lỗi**: Python `-c` bị giới hạn an toàn EUID 0 hiện có trên điện thoại từ chối, nhưng báo nhầm thành vấn đề kết nối; sự thật USB trên Mac chưa hiển thị đầy đủ |
| Chưa kiểm tra | Khởi động lại điện thoại (chủ máy vòng này chọn không làm), Intel, ủy quyền ghi mới trên Mac mới không có tài liệu, truyền file microSD qua lại, Root lần đầu, cài/cài lại dịch vụ, tổ hợp khác và ổn định lâu dài |

Không sửa code dự án, ủy quyền điện thoại/tham số gọi/hệ thống hay cài đặt card mạng; kiểm tra chỉ đọc tạm lưu theo triển khai hiện có rồi dọn file chẩn đoán. Tài liệu kết nối cá nhân được chính chủ ủy quyền import được bảo vệ giữ trên Mac, bản ghi công khai không chứa đường dẫn cá nhân, vân tay host, định danh thiết bị hay khóa. Nhật ký gốc và ảnh chụp màn hình ở lại thư mục bằng chứng riêng local.

Kho hiện tại sửa riêng chẩn đoán quyền của hướng dẫn lần đầu, thông tin USB Mac và hướng dẫn kết nối; các thay đổi mã nguồn này không ghi lại vào DMG r5 đã phát hành. Bản ghi này không chứng minh gói mới đã phát hành, cũng không coi kiểm thử local/mô phỏng của script ủy quyền mới là pass ghi bền trên điện thoại. Thao tác người dùng xem [hướng dẫn Mac](MACOS.md).

## Tích hợp Root lần đầu trên Mac của nhánh này (không đại diện cho nghiệm thu flash thật)

Mã nguồn hiện tại thêm chuẩn bị lần đầu Q10 gốc macOS 14+, kiểm chứng tool/dependency cố định, khóa cá nhân và build image, cùng lối vào thực thi OS/radio qua Terminal sau khi xác nhận riêng. Tool lấy từ gói v4 của tác giả gốc, 7-Zip chính thức và Homebrew bottles cố định, giải nén trong thư mục làm việc cá nhân; không cài Homebrew, thư viện toàn cục hay extension hệ thống. Phiên bản, kiến trúc và hash cố định xem [danh sách tool Root Mac](../materials/macos-root-tools.json).

Maintainer trên Mac arm64 hiện tại kiểm chứng kiến trúc tool thực tế, dependency và chạy thành công `--help` gốc; sau đó chuẩn bị offline Q10 đã khởi động và build `batch` tự hoàn tất, kích thước/hash của 4 phân vùng gốc và hash gốc của radio đối chiếu pass, khóa độc lập, giữ AppWorld và đầu ra OS unsigned / radio signed bản gốc đã xác nhận. Chẩn đoán Root mã nguồn qua SSH đáng tin hiện có kiểm chứng chỉ đọc UID 0 hợp lệ, danh sách stage tạm trước và sau đều là 22 mục gốc, thu thập USB Mac nhận diện giao diện NCM thật và `169.254.0.2`. Xem chi tiết [bản ghi kiểm tra phát triển](../materials/macos-development-2026-10-29.json). Đây là kiểm chứng mã nguồn, build offline và kết nối Root hiện có, **không phải pass flash Root lần đầu trên điện thoại**. Kiểm thử phán đoán ngoại lệ gốc chỉ chứng minh quy tắc dừng với đầu vào đã biết: mọi lỗi/thiếu bằng chứng đều dừng, ngoại lệ thoát 73 của Windows không được cho qua trên Mac.

**Nhánh này không chạy `info`, `loader` hay `flash` trên điện thoại, không khởi động lại/flash lại Q10 đã bật vòng này, cũng không có kết quả flash lần đầu trên Mac thật.** Flash gốc, tương tác mật khẩu, bàn giao OS/radio và tự khôi phục Root sau flash cần một vòng nghiệm thu trên máy dự phòng được ủy quyền rõ ràng khác; tích hợp mã nguồn, build image offline và tự kiểm tra gói không thay thế được nó. DMG r5 đã phát hành không gồm tích hợp mới của nhánh này. Người dùng sau đó chọn phát triển trước, không thêm kiểm thử; thao tác đã bắt đầu kết thúc tự nhiên, không khởi động thêm kiểm thử hay thao tác trên máy thật. Biến thể phần cứng cụ thể và tài liệu flash lần đầu khớp của Q30 chưa Root chưa xác nhận, chuẩn bị riêng sau, tuyệt đối không dùng lại firmware Q10.

## Kiểm tra trước v0.2.0 và giao diện desktop (2026-10-27)

Trên Windows 43 mục kiểm thử regression local pass, bao phủ tổ hợp tương thích và điều kiện từ chối, thay đổi SIM, kết quả cài chưa biết không thử lại, giữ đầu vào truyền sau lỗi, lỗi đọc lại không khởi động và lọc trường riêng tư. GUI đã khởi động và pass kiểm tra trước trên điện thoại thật, vô hiệu hóa đúng lối vào cài/cập nhật của thiết bị đang chạy.

Sáu file Python phía điện thoại đã biên dịch pass trên Python **3.2.2** kèm theo Q10. Kiểm tra trước đọc Q10 / SQN100-3 / OS 10.3.3.3216, hash gốc, USIM 460-01, LTE và 3gnet đều pass; tải trọng v0.1.0 hiện có đầy đủ và đang chạy, nên cài, cập nhật và khởi động lặp không được cho qua. Vòng này chỉ tạm lưu file kiểm tra, không sửa cấu hình gọi, cũng không dừng hay nâng cấp dịch vụ hiện tại.

**Trong giai đoạn kiểm tra v0.2.0 này, quy trình GUI/cài mới chưa hoàn tất nghiệm thu cài, cập nhật và khôi phục trên máy thật đầy đủ.** Nghiệm thu thiết bị v0.3.1 tiếp theo xem tiết cuối bài này. Bản ghi cuộc gọi dưới đây thuộc bản thường trú trước đó, đừng coi là nghiệm thu quy trình mới vòng này. Kiểm thử đơn vị của tỉnh và nhà mạng khác chỉ kiểm chứng phán đoán nhánh, không cấu thành bằng chứng hỗ trợ trên máy thật. Xem chi tiết [bản ghi đọc được bằng máy vòng này](../materials/desktop-workflow-validation-2026-10-27.json).

## Kiểm tra thực tế có giới hạn đã hoàn tất (2026-10-27)

Thiết bị kiểm tra: một Q10 SQN100-3, BB10 10.3.3.3216, thẻ chính China Unicom Bắc Kinh, HPLMN46001, USIM, không ISIM. Thiết bị đối chiếu thẻ phụ Android là Lenovo TB350XC / Android 12, đăng ký IMS, khả năng thoại MMTEL bình thường.

- Trước khi sửa: 13:16 INVITE gọi đến tới Q10, điện thoại do domain selection VoPS0 trả 488; gọi đi chọn CS, sau đó báo NO_SRV.
- Sau khi sửa thử nghiệm ngắn: REGISTER 200; VoPS vẫn 0, vdp E3, giọng thường chọn PS2; khôi phục đầy đủ pass.
- Gọi đi thực tế: 13:57:39.327 gửi INVITE; 13:57:43.534 nhận INVITE 200; 13:57:43.551 gửi ACK; 13:57:50.317 gửi BYE và nhận 200.
- Gọi đến thực tế: 13:57:21.324 vào 180 Ringing, sau đó đối phương CANCEL/487. Đoạn ghi này chứng minh đổ chuông, không làm bằng chứng đã nghe máy.
- 366 snapshot trạng thái toàn bộ LTE; phản hồi tổng thể của người dùng "hoàn hảo rồi". Âm thanh chưa ghi rõ từng hướng.
- 14:02 kết thúc: khôi phục bốn lớp đều pass. NV00 đọc lại hai lần, provider=-1, danh tính/APN/bản sao tạm và VPN tự có đã khôi phục hay dọn sạch, LTE bình thường.

Nhật ký gốc chứa dữ liệu liên lạc cá nhân, ở lại hồ sơ thử nghiệm riêng. Công khai kết quả giao thức trên, không cung cấp số có thể nhận diện, định danh SIM hay tài liệu xác thực.

## Bảng nghiệm thu bản thường trú của kho này

| Kiểm tra | Kết quả |
| --- | --- |
| Kiểm tra cú pháp phía máy tính | Pass |
| 15 mục kiểm thử quyền sở hữu, khôi phục, chặn đầu ra, timeout và PPS khởi động lại | Pass |
| Biên dịch Python 3.2 phía điện thoại toàn bộ tải trọng | Pass, installer biên dịch và kiểm chứng hash từng file |
| Chạy độc lập sau khi cài, đăng ký IMS | Pass, 15:10 xác nhận connected/REGISTER 200/LTE |
| stop khôi phục NV00/provider=-1/APN | Pass, 15:12 trình quản lý dừng, không còn tiến trình IMS, NV00/provider=-1 |
| Dừng rồi khởi động lại | Pass, 15:16 instance mới connected/REGISTER 200/LTE |
| Instance thường trú vượt cửa sổ 30 phút gốc | Pass, instance khởi động 15:34 tới 16:32 vẫn connected/REGISTER 200/LTE |
| Module phụ trợ tái tạo từ mã nguồn công khai | Pass, khớp hoàn toàn SHA-256 với module trên máy thật |
| Bốn đầu vào tải xuống tập trung và kiểm chứng SHA-256 | Pass |
| Tạo lại khóa tự có và chuẩn bị offline bộ Root | Pass; không thay khóa điện thoại hiện tại |
| Tái tạo offline image Root từ bộ mới | Pass; IFS/RCFS/SIG2/MBR và radio giữ hash baseline |
| Trích lại offline driver Windows và kiểm chứng chữ ký | Pass; chữ ký BlackBerry EXE và Microsoft CAT Valid, MSI khớp danh sách trong gói đã ký |
| Khởi động lại bình thường bản sửa rồi addon khôi phục | Pass, 16:36:20 khởi động lại, 16:44:02.121 đăng ký thành công |
| Rút máy tính vẫn gọi được | Pass, chủ máy xác nhận sau khi ngắt USB hoàn tất gọi đến, gọi đi và âm thanh hai chiều |
| Gọi đến nghe máy và âm thanh hai chiều | Gọi ngắn pass, sau khi nối khoảng 14,226 giây; 20 giây trở lên vẫn chờ bổ sung |
| Gọi đi nghe máy và âm thanh hai chiều | Gọi ngắn pass, sau khi nối khoảng 5,636 giây; 20 giây trở lên vẫn chờ bổ sung |
| Hai cuộc gọi đều giữ 4G | Chủ máy xác nhận; 64 mẫu trạng thái vòng này toàn bộ LTE / IMS connected |

Trong lần khởi động lại đầu, người dùng xác nhận desktop và 4G Unicom, Root cũng tự khởi động; lúc đó niềm tin lối vào và xử lý đối tượng PPS trống có vấn đề, đã sửa và thêm kiểm tra regression. Bản sửa lúc 15:35, 15:50 đều xác nhận REGISTER 200/LTE; sau đó hoàn tất nghiệm thu khởi động lại bình thường lần hai và gọi ngắn dưới đây. Quá trình lỗi và khôi phục có giới hạn ghi riêng vào [hồ sơ vấp ngã](archive/PITFALLS.md).

## Nghiệm thu khởi động lại buổi chiều và gọi khi rời máy tính (bản thường trú sớm)

Nội dung dưới đây từ [bản ghi nghiệm thu 2026-10-27](../materials/call-acceptance-2026-10-27.json), thời gian ghi 17:00:56 (UTC+8), máy, hệ thống và thẻ Unicom giống thử nghiệm trên.

- Khởi động lại bình thường: 16:36:20; Root addon chạy 16:39:14, Root sẵn sàng 16:39:27, IMS đăng ký 16:44:02.121. Từ khởi động tới đăng ký khoảng **7 phút 42 giây**; không mở AppWorld tay, cũng không khởi động lại dịch vụ từ máy tính.
- Chủ máy theo yêu cầu rút USB rồi thực hiện hai cuộc gọi bằng trình quay số hệ thống, và trả lời "mọi thứ hoàn hảo, đã cắm lại", xác nhận nghe máy gọi đến, gọi đi, âm thanh hai chiều, 4G và chạy khi rời USB.
- Gọi đến: 16:49:45.472 nhận INVITE, 16:49:53.126 trả 200, 16:49:53.320 nhận ACK, 16:50:07.352 BYE, 16:50:07.592 BYE 200. Từ nối tới kết thúc khoảng **14,226 giây**.
- Gọi đi: 16:50:11.685 INVITE, 16:50:16.922 INVITE 200, 16:50:16.928 ACK, 16:50:22.558 BYE, 16:50:22.822 BYE 200. Từ nối tới kết thúc khoảng **5,636 giây**.
- 64 mẫu trạng thái toàn bộ LTE / IMS connected; sau khi cắm lại USB, dịch vụ vẫn enabled, trình quản lý còn sống, IMS connected, REGISTER 200, LTE. Tải trọng đã cài tương ứng mã nguồn kho.

Vòng này chứng minh gọi ngắn trên một máy và khôi phục sau khởi động lại bình thường trên, không chứng minh đã hoàn tất nghiệm thu 20 giây mỗi lần đề xuất dưới đây, cũng không chứng minh ổn định lâu dài, mất điện đột ngột hay gọi khẩn cấp. Bản ghi liên lạc gốc tiếp tục giữ trong hồ sơ riêng, tài liệu chỉ ghi kết luận đã khử nhạy cảm.

## Thứ tự kiểm thử thủ công

1. `status` xác nhận instance hiện tại là `running`, REGISTER 200, LTE.
2. Điện thoại khác gọi Q10; ghi thời gian, Q10 nghe máy rồi hai bên nói chuyện, giữ 20 giây, cúp máy.
3. Q10 dùng trình quay số hệ thống gọi lại; cũng xác nhận âm thanh hai chiều, 20 giây và 4G.
4. Khởi động lại Q10 bình thường, chờ Root và dịch vụ sẵn sàng; lặp lại 2, 3.
5. Ngắt USB máy tính, chờ vài phút rồi lặp lại một lần; xác nhận không phụ thuộc máy tính hay cửa sổ giới hạn thời gian.
6. Cuối cùng kết nối lại và lưu trạng thái. Instance, thời điểm và nhật ký sau khởi động lại nên ghi riêng.

Đừng coi 200 của REGISTER, 200 của SUBSCRIBE/UPDATE/PRACK là INVITE 200. Cuộc gọi đầy đủ ít nhất đối chiếu giao dịch INVITE, ACK, kết thúc phiên, và kết hợp phản hồi giọng người thật.

Chưa kiểm tra máy/phiên bản/nhà mạng khác, roaming, chuyển cell, chờ dài, gọi khẩn cấp hay thay đổi chính sách phía mạng. Giữ dấu rõ ràng cho các phạm vi này.

## Khôi phục lỗi ban đêm 2026-10-27 và gia cố 0.3.1

Chủ máy dọn ứng dụng đã chọn và khởi động lại rồi báo gọi lỗi. Đối chiếu thấy dependency gốc của 0.1.0, toàn bộ tải trọng cài và hash Root addon đều nhất quán; dịch vụ do chờ APN IMS độc lập timeout 45 giây, tự khôi phục rồi thoát. REGISTER 500 đã có bản ghi trước khi gỡ ứng dụng, chưa thể quy timeout cho một ứng dụng bị gỡ cụ thể.

Sau khi xóa trạng thái lỗi và khởi động lại bình thường, không cài lại ứng dụng hay flash lại firmware, 0.1.0 lúc 22:48:49.980 nhận REGISTER 200 mới. Chủ máy xác nhận gọi đến, gọi đi, âm thanh hai chiều và 4G suốt quá trình đã khôi phục. Bản ghi riêng kiểm chứng độc lập một đoạn INVITE 200 / ACK / BYE gọi đến, nối khoảng 7,134 giây; không thể coi đoạn đó là bằng chứng gọi 20 giây trở lên.

Gia cố 0.3.1: 85 mục kiểm thử nhánh thiết bị pass, sau khi tích hợp đóng gói desktop tổng **95 mục kiểm thử** pass, kiểm tra file phát hành pass; trên Q10 hiện tại hoàn tất dừng khôi phục, kiểm chứng tải trọng cũ, biên dịch Python 3.2, đọc lại nâng cấp, khởi động lại và REGISTER 200 / LTE. Dọn thư mục tạm Python mới cũng pass trên máy thật. Bản sửa sau đó hoàn tất tự khôi phục sau khởi động lại bình thường và nghiệm thu gọi ngắn hai chiều, xem chi tiết [bản ghi có cấu trúc](../materials/startup-hardening-2026-10-27.json) và [nghiệm thu đóng gói desktop](../materials/desktop-package-acceptance.json).

- addon chạy tự động 23:21:30, Root sẵn sàng 23:21:45, IMS tự có đăng ký thành công lúc **23:26:27.291**. Không mở AppWorld tay, cũng không khởi động lại dịch vụ từ máy tính. Từ Root sẵn sàng tới đăng ký khoảng **4 phút 42 giây**; vòng này không đo tổng thời gian khởi động.
- Gọi đi: 23:30:18.753 INVITE, 23:30:23.103 INVITE 200, 23:30:23.117 ACK, 23:30:30.465 BYE, sau đó nhận BYE 200; nối khoảng **7,362 giây**.
- Gọi đến: 23:30:37.565 INVITE, 23:30:42.313 INVITE 200, 23:30:42.485 ACK, 23:30:46.987 BYE, sau đó trả BYE 200; nối khoảng **4,674 giây**.
- Chủ máy theo yêu cầu kiểm tra gọi hai chiều, âm thanh hai chiều và 4G phản hồi "đều không có vấn đề". **208 mẫu trạng thái toàn bộ LTE / IMS connected**; lần đọc lại cuối vẫn enabled/running, tiến trình gốc tự có còn sống, REGISTER 200 của lần khởi động hiện tại, tải trọng cài khớp danh sách.
- Phiên sớm khác lúc 23:29 kết thúc bằng INVITE 487, không tính là đã nghe máy; lý do kết thúc chưa xác định. Nghiệm thu thực tế lấy hai phiên INVITE 200 / ACK / BYE đầy đủ sau đó làm chuẩn.

Vòng này USB giữ kết nối; nghiệm thu ngắt USB trước đây giữ trong bản ghi độc lập buổi chiều. Các thời lượng trên vẫn thuộc gọi ngắn, không tính là hoàn tất kiểm thử gọi 20 giây trở lên. APN IMS sẵn sàng ngay vòng chờ đầu; ranh giới vòng hai, ba chỉ do kiểm thử đơn vị bao phủ, chưa tạo trễ nhân tạo trên máy thật. Kết thúc chỉ dừng bộ ghi chỉ đọc, dịch vụ giữ bật và không có cửa sổ hết hạn.

## 2026-10-28: Nghiệm thu tăng tốc khởi động 0.3.2

Cùng Q10, firmware và thẻ Unicom hoàn tất cập nhật 0.3.2, biên dịch Python 3.2 trên điện thoại và đọc lại tải trọng; 107 mục kiểm thử local pass. Cập nhật chỉ tối ưu bàn giao khởi động của IMS gốc chưa đăng ký, giữ giới hạn chờ APN/đăng ký gốc và đường chạy gọi. Dữ liệu đầy đủ xem [bản ghi tăng tốc và gọi](../materials/startup-latency-2026-10-28.json).

| Phạm vi quan sát | Thời gian |
| --- | --- |
| 0.3.1, từ Root sẵn sàng tới đăng ký IMS | 282,291 giây |
| 0.3.2, khởi động sau khi khôi phục bằng nhấn giữ, từ Root sẵn sàng tới đăng ký | 43,498 giây; không tính là nghiệm thu khởi động lại bình thường |
| 0.3.2, khởi động lại bình thường qua menu điện thoại, từ Root sẵn sàng tới đăng ký | 44,698 giây; giảm 84,17% so với baseline |
| Lần khởi động lại bình thường qua menu đó, từ BootTime hệ thống tới đăng ký | 227,698 giây |

BootTime của lần khởi động lại bình thường qua menu là 00:35:20, Root sẵn sàng 00:38:23, IMS tự có nhận REGISTER 200 lúc 00:39:07.698. Trong lúc đó không mở AppWorld/Term49 tay, cũng không khởi động lại dịch vụ từ máy tính. Instance rảnh gốc nhận một SIGTERM; sau khi nó thoát thì tiếp tục cấu hình và quy trình đăng ký hiện có.

Chủ máy theo yêu cầu kiểm tra gọi đến, gọi đi, âm thanh hai chiều và 4G sau khi rút USB phản hồi "đều bình thường", và cắm lại USB. Tín hiệu độc lập xác nhận gọi đến 00:46:18.579 INVITE 200 / ACK / BYE, nối khoảng **6,088 giây**; gọi đi 00:46:55.841 INVITE 200 / ACK / BYE, nối khoảng **5,894 giây**. Một cuộc gọi đi sớm khác kết thúc bằng INVITE 487, không tính vào bằng chứng nghe máy, lý do kết thúc chưa xác định. 163 mẫu trạng thái toàn bộ LTE / IMS connected; cuối cùng vẫn bật, đang chạy, REGISTER 200 của lần khởi động hiện tại, tải trọng khớp. Bộ ghi chỉ đọc đã dừng, dịch vụ gọi không có thời hạn.

Vòng đầu do máy tính phát lệnh khởi động lại xảy ra màn hình đen không phản hồi, người dùng nhấn giữ phím nguồn rồi khôi phục; nguyên nhân chưa xác định, vòng đó lưu riêng và không tính là pass khởi động lại bình thường. Sau đó khởi động lại qua menu điện thoại và kiểm tra lại gọi trên pass. Thao tác hàng ngày dùng menu nguồn trên điện thoại để khởi động lại.

Đây vẫn là gọi ngắn, không thể gọi là hoàn tất kiểm thử gọi 20 giây hay gọi dài. 44,698 giây là thời gian **đăng ký** sau khi Root sẵn sàng, không phải tổng thời gian khởi động máy, cũng chưa kiểm tra thời điểm chính xác đăng ký xong là gọi được ngay. Phạm vi chưa kiểm chứng ổn định lâu dài, roaming, chuyển cell và gọi khẩn cấp vẫn giữ nguyên.

## 2026-10-28: Tích hợp nghiên cứu cộng đồng 0.3.3

Thêm khớp bằng chứng cộng đồng, chẩn đoán cấu hình chỉ đọc, tương thích trạng thái LTE/lte và giới hạn vòng đời provider Passport. Bản ghi cộng đồng liệt kê riêng trong [giải thích nghiên cứu](COMMUNITY-RESEARCH.md), không hợp nhất vào nghiệm thu trên máy thật của dự án này. Lần này chưa kết nối điện thoại, chưa triển khai tải trọng, chưa làm nghiệm thu gọi hay khởi động lại mới; kết quả Q10 trên vẫn thuộc phiên bản lịch sử của từng bên.

Tác giả sau đó xác nhận tái dùng giấy phép, bổ sung phản hồi gọi hai chiều Classic VZW, và nhắc tự khởi động có thể kẹt animation khởi động; tổ hợp chưa nghiệm thu từ đây chỉ cho phép khởi động thủ công. Sau khi hợp nhất chức năng khôi phục kết nối của nhánh main mới nhất, kiểm thử 175 mục, kiểm tra cú pháp và tự kiểm tra GUI mã nguồn cấm mạng Python trên Windows Python 3.14.9 pass. Phạm vi đầy đủ xem [bản ghi kiểm chứng](../materials/community-integration-validation-2026-10-28.json); không có build EXE / DMG mới hay nghiệm thu chạy Python 3.2 trên điện thoại.
