# bb10-volte — Mang VoLTE lên Q10, Q20, Passport, P’9983

**Bản macOS ngừng bảo trì (2026-11-09):** Do hạn chế về nhân lực bảo trì, bản macOS được chốt ở **v0.5.0-r43**, về sau không còn bảo trì hay phát hành cập nhật. Gói cài đặt và mã nguồn của bản này vẫn được giữ lại để tải về. Bản Windows và bản trên điện thoại không bị ảnh hưởng bởi đợt điều chỉnh này.

**Bản desktop r65 · bản điện thoại 0.2.7.0.** Q10, Q20, Passport, P’9983 có thể thử ba nhà mạng Trung Quốc đại lục bằng một cú nhấp, đồng thời hỗ trợ thư viện tham khảo ngoại tuyến cho các nhà mạng ngoài `460` ở nước ngoài (Apache-2.0 Schema 2, 297 mục) và tham số thử nghiệm tùy chỉnh. Thử nghiệm ở nước ngoài mặc định giữ nguyên cài đặt mạng đa chế độ gốc của nhà sản xuất (có thể tích chọn ép chỉ dùng LTE), hành vi với `460` đại lục không đổi. Giao diện sẽ ghi rõ những nhà mạng chưa được kiểm chứng trên máy thật.

Chủ máy cho biết cả ba nhà mạng đều đã thông: SQC100-1, P’9983 SQK100-1. SQK100-2 chưa được kiểm chứng. SQW100-2 chưa xác minh được danh tính. Vẫn cần Root, hệ thống 10.3.3.3216, file gốc khớp nhau, và bản sao lưu có thể khôi phục được.

[Bảng tương thích](docs/COMPATIBILITY.md) · [Ghi chú bản này](docs/RELEASE-r65.md)

Bản này bao gồm [chờ mạng liên tục sau khi bật máy, thử lại an toàn trên cùng SIM và hỗ trợ chọn mạng thủ công tùy chọn](docs/NETWORK-RESILIENCE.md). Hành vi mới vẫn đang chờ nghiệm thu trên máy thật ở phiên bản tương ứng.

## Có gì mới trong bản này

- Thống nhất biểu tượng ứng dụng “Brand01 · Mực nâu đỏ” chính thức của OctoLab (`octoooo.com`), bảng màu giao diện Windows, màu sắc toàn bộ website, đồng thời cập nhật BAR gốc trên điện thoại lên `0.2.7.0` và ghi âm cuộc gọi đi kèm lên `v0.1.0-r2` (engine trên thiết bị ở `device/` giống hệt `r64`).
- Thử nghiệm với nhà mạng ngoài `460` ở nước ngoài mặc định giữ nguyên chế độ đa mạng gốc (không còn tự động gọi `ensure_lte_mode()` để ép khóa chỉ dùng LTE), đồng thời tự giải phóng trạng thái khóa `LTE-only` còn sót lại trước đó, tránh mất mạng khi baseband nước ngoài/dòng Verizon chuyển chế độ đa mạng hoặc trong kịch bản CSFB; đồng thời hỗ trợ tích chọn `lte_only` theo nhu cầu ở trang nâng cao trên desktop, trang cấu hình nước ngoài trên điện thoại và dòng lệnh (mặc định tắt).
- Logic quản lý mạng và bảo vệ chỉ dùng LTE hiện có của các nhà mạng `460-*` tại Trung Quốc đại lục được giữ nguyên hoàn toàn.
- Đưa vân tay payload của `r60`–`r63` / bản điện thoại `0.2.5.0` vào `PREVIOUS_PAYLOADS`, hỗ trợ nâng cấp trực tiếp tại chỗ lên `r64` / `0.2.6.0` và giữ nguyên 4 bản sao lưu gốc ban đầu.
- macOS vẫn cố định ở bản chốt r43. Bản này không có nghiệm thu cuộc gọi, SMS hay dữ liệu mới nào.

## Cách dùng

- Chưa Root: dùng Windows hoặc Mac. Flash máy sẽ xóa sạch điện thoại, hãy sao lưu trước.
- Đã Root: cài bản điện thoại, kiểm tra, sao lưu và bật ngay trên điện thoại. Sau đó không cần kết nối máy tính nữa.
- Ứng dụng sẽ yêu cầu bạn khởi động lại rồi khởi động lại lần nữa. Đổi SIM thì tắt máy trước. Khi Passport chuyển vào/ra nhà mạng Telecom, hãy khởi động lại thêm một lần theo hướng dẫn.
- Kết nối máy tính cần bật chế độ nhà phát triển. Chỉ dùng điện thoại thì cần Root. Không nhận ra điện thoại thì thử đổi sang cáp truyền được dữ liệu.

## Ứng dụng biến mất sau khi khởi động lại, đèn LED xanh bật sáng khi bật máy

Một số ít điện thoại BB10 sau khi khởi động lại bình thường sẽ mất ứng dụng hoặc dữ liệu, đồng thời đèn thông báo chuyển sang màu xanh; đây là vấn đề lịch sử của hệ thống điện thoại/phân vùng dữ liệu, không phải do kích hoạt VoLTE gây ra. Công cụ sửa chữa lịch sử, giá trị kiểm tra và bản ghi kiểm chứng trên hai máy Q10 được tổng hợp tại [bb10-blue-led-recovery](https://github.com/Octo-o-o-o/bb10-blue-led-recovery). Sau khi sửa, hãy tự tạo file kiểm tra mới và khởi động lại bình thường để xác nhận, đừng chỉ dựa vào thông báo “Fixed” của công cụ mà cho là đã xong.

## BlackBerry Passport đã flash Android 11 (và nền tảng Android 11 32-bit dùng chip Qualcomm)

Kho này (`bb10-volte`) chỉ dành cho hệ thống **BlackBerry 10 (OS 10.3.3.3216 / QNX)** gốc (bộ cài SSH/BAR + runtime `/radio/bin/ims_rrm`). Nếu BlackBerry Passport của bạn đã được flash **Android 11 (LineageOS 18.1)**, kiến trúc, kênh truyền và ngăn xếp IMS ở tầng người dùng hoàn toàn khác, hãy dùng dự án chị em là ngăn xếp VoLTE/IMS gốc cho Android 11 32-bit dùng chip Qualcomm, phát hành độc lập (thiết bị Profile đầu tiên đã được xác minh chính là Passport `wolverine`):

- Trang chủ dự án và tải trực tiếp: [qcom32-volte.octoooo.com](https://qcom32-volte.octoooo.com/)
- Kho mã nguồn mở GitHub: [Octo-o-o-o/qcom32-volte](https://github.com/Octo-o-o-o/qcom32-volte)

## Công cụ đi kèm: Ghi âm cuộc gọi thuần ngoại tuyến cho BB10 (`bb10-call-recorder`)

Khi cần bật ghi âm cuộc gọi tự động cho điện thoại BlackBerry 10 đã Root, hãy cài ứng dụng độc lập mã nguồn mở **[Ghi âm cuộc gọi BB10 (bb10-call-recorder)](https://github.com/Octo-o-o-o/bb10-call-recorder)** (không có quyền truy cập mạng, lưu thành file WAV `16 kHz` phát trực tiếp được trên BB10, cung cấp file `.bar` trên điện thoại và trợ lý một cú nhấp trên Windows tự dùng lại cặp ghép của máy này):

- Tới thẳng khu vực tải trên trang chủ: [bb10-volte.octoooo.com/#recorder](https://bb10-volte.octoooo.com/#recorder)
- Kho mã nguồn mở GitHub: [Octo-o-o-o/bb10-call-recorder](https://github.com/Octo-o-o-o/bb10-call-recorder)

## Tải về

| Máy tính | Yêu cầu hệ thống |
| --- | --- |
| Windows | **Windows 10 / Windows 11, 64-bit (x64)** |
| Mac · chip Apple | **macOS 11 Big Sur trở lên** |
| Mac · Intel | **macOS 10.15 Catalina trở lên** |

**Không hỗ trợ Windows 7, Windows 8 / 8.1 hay Windows 32-bit.** DMG universal cho Mac chứa cả hai kiến trúc chip Apple và Intel; **lần đầu chuẩn bị Root cần thêm macOS 14 trở lên**.

Windows 11 và chip Apple đã thử khởi động. Windows 10 và Intel chưa thử. Xem chi tiết trong [Hướng dẫn bản Windows](docs/WINDOWS-EXE.md) và [Hướng dẫn bản Mac](docs/MACOS.md).

Khi chuẩn bị lặp lại nhiều lần hoặc sau thất bại mà dung lượng đĩa bị chiếm nhiều, xem [hướng dẫn vị trí lưu trữ và dọn dẹp thủ công](docs/DISK-CLEANUP.md). r43 đã có bản sửa dùng lại bộ nhớ đệm và dọn phần thừa của quá trình build.

[Bản sửa lỗi vẽ hình và kết quả đối chiếu](docs/WINDOWS-UI-PERFORMANCE.md) cho tình trạng Windows mở, chuyển trang và kéo cửa sổ bị giật đã có trong bản tải Windows hiện tại bên dưới.

Khi không mở được GitHub, dùng R2 của trang chủ. Hai nơi là cùng một file, trước khi chạy hãy đối chiếu SHA-256.

| File | Tải trực tiếp qua R2 | Dự phòng qua GitHub |
| --- | --- | --- |
| Windows x64 EXE | [Tải về](https://bb10-downloads.octoooo.com/v0.5.0-r65/bb10-volte-0.5.0-r65-windows-x64.exe) | [Tải về](https://github.com/Octo-o-o-o/bb10-volte/releases/download/v0.5.0-r65/bb10-volte-0.5.0-r65-windows-x64.exe) |
| macOS universal DMG (bản chốt r43) | [Tải về](https://bb10-downloads.octoooo.com/v0.5.0-r43/bb10-volte-0.5.0-r43-macos-universal.dmg) | [Tải về](https://github.com/Octo-o-o-o/bb10-volte/releases/download/v0.5.0-r43/bb10-volte-0.5.0-r43-macos-universal.dmg) |
| ZIP mã nguồn đầy đủ (gồm cả mã nguồn website) | [Tải về](https://bb10-downloads.octoooo.com/v0.5.0-r65/bb10-volte-0.5.0-r65-experimental.zip) | [Tải về](https://github.com/Octo-o-o-o/bb10-volte/releases/download/v0.5.0-r65/bb10-volte-0.5.0-r65-experimental.zip) |
| Mã kiểm tra SHA-256 | [Xem](https://bb10-downloads.octoooo.com/v0.5.0-r65/SHA256SUMS.txt) | [Xem](https://github.com/Octo-o-o-o/bb10-volte/releases/download/v0.5.0-r65/SHA256SUMS.txt) |

Cả EXE và DMG đều tích hợp sẵn Python và Tk; Windows đồng thời tích hợp SSH/SCP, Mac dùng SSH/SCP của hệ thống. Windows EXE hiện chưa có chữ ký Authenticode của nhà phát hành. Ứng dụng Mac và DMG dùng chữ ký Developer ID, đã qua công chứng và đính kèm vé; bản Intel chỉ đối chiếu kiến trúc trong gói, chưa chạy thử trên máy Intel thật. r14 đã bổ sung lần đầu Root trên Mac/Q20, cùng kiểm chứng thực tế trên Q20/Unicom và Passport/Mobile về SMS và gọi thoại hai chiều trong thời gian ngắn.

## Giao diện Windows

`0.5.0-r14` đã bổ sung [nâng cấp OS phiên bản thấp và khớp mẫu máy](docs/FIRMWARE-UPGRADE.md), kiểm tra trước các lệnh cấp quyền trên điện thoại cùng hướng dẫn thao tác đi kèm. Nâng cấp sẽ xóa dữ liệu điện thoại, cần xác nhận riêng; quy trình nâng cấp khép kín trên hệ thống cũ và máy thật vẫn đang chờ nghiệm thu. Các bản tải ở trên đã bao gồm những quy trình mới này.

![Giao diện tự động thích ứng ba nhà mạng trên Windows](website/src/assets/windows-setup.jpg)

Đây là ảnh chụp giao diện chương trình thật ở trạng thái demo đã ẩn thông tin nhạy cảm; ảnh minh họa lối vào cài đặt, kiểm tra lại sau khi khởi động lại và hoàn tất, không dùng làm bằng chứng kiểm chứng trên máy thật. Windows và Mac dùng chung một quy trình tự động thích ứng.

## Bắt đầu nhanh

Dưới đây là các bước cài đặt trên máy tính. Điện thoại đã Root rồi thì cài trực tiếp bản điện thoại.

### Cài đặt trên máy tính

1. Trước tiên, xác nhận chính xác mẫu máy, hệ thống, USIM đã đăng ký VoLTE và còn hiệu lực (không có ISIM), Root SSH và tài liệu kết nối đáng tin. **Cài đặt tự động thích ứng không đồng nghĩa với lần đầu Root.**
2. Mở file EXE trên Windows hoặc kéo ứng dụng Mac vào “Ứng dụng” rồi khởi động. Kết nối điện thoại qua USB và mở khóa, vào mục “Tự động thích ứng ba nhà mạng”.
3. Đối chiếu thiết bị hiện tại, bấm “Sao lưu và cài đặt tự động thích ứng”. Chương trình lưu lại, tải về và kiểm tra cấu hình gốc, rồi cài đặt, đọc lại và kích hoạt.
4. Khởi động lại bình thường bằng menu nguồn của điện thoại, mở khóa rồi chờ khoảng 3–5 phút, bấm “Đã khởi động lại, kiểm tra lại”. Nếu Passport báo cần khởi động lại bình thường thêm một lần nữa, hãy hoàn tất theo phần giải thích nguyên nhân. Chỉ khi SIM của lần bật máy này, đăng ký IMS gốc và LTE đều đã được xác nhận thì mới hiển thị thành công.
5. Rút cáp USB, dùng trình quay số hệ thống để gọi đi và nhận cuộc gọi đến, mỗi chiều chờ **đồng hồ đếm trên màn hình sau khi kết nối đạt 00:35**, đối chiếu âm thanh hai chiều, LTE duy trì suốt cuộc gọi, nhà mạng và số của chính bạn.
6. Về sau cứ tắt máy bình thường để đổi SIM, bật máy lại là tự thích ứng. Khi Passport chuyển vào hoặc rời nhà mạng Telecom, chờ khoảng 5 phút rồi khởi động lại bình thường thêm một lần. Cắm nóng SIM không nằm trong quy trình đã nghiệm thu.

Khi nâng cấp một payload cũ đã nhận diện, trước tiên dừng và khôi phục cài đặt cũ, khởi động lại bình thường để xóa thành phần cũ, rồi cài đặt và kích hoạt bản mới rồi khởi động lại bình thường. Giữ lại bản sao lưu gốc và biên nhận nâng cấp. File lạ, thiếu bản sao lưu, đang trong cuộc gọi hay xung đột với cài đặt độc lập sẽ chặn thao tác ghi. Xem hướng dẫn đầy đủ tại [tự động thích ứng ba nhà mạng](docs/AUTO-CARRIERS.md).

### Lần đầu Root và kết nối

Điện thoại đã Root và có SSH đáng tin thì không cần flash lại. `0.5.0-r14` đã tích hợp tính năng chuẩn bị Root tự động và flash theo từng giai đoạn cho Q10, Classic (Q20), Passport (Q30). Hãy chọn firmware đúng theo mẫu phần cứng chính xác; lần flash đầu tiên sẽ xóa sạch dữ liệu. Việc build và kiểm tra ngoại tuyến cho ba firmware trên Windows đã xong. r14 đã hoàn tất lần đầu Root, khóa UID 0 mới, lần cài đầu và tự khởi động sau khi khởi động lại bằng menu bình thường trên Windows/Passport SQW100-4 và Mac chip Apple/Q20 SQC100-2; giai đoạn gốc dùng cổng nghiệm thu để thực thi, lần dùng GUI đầu tiên đầy đủ, lần flash đầu trên Q10 và flash qua USB trên Intel vẫn chưa nghiệm thu. Chuẩn bị ít nhất 15 GB dung lượng trống. Sau khi nhập, bấm “Tự động chuẩn bị image Root”, xong rồi xác nhận flash, xem [lần đầu sử dụng](docs/FIRST-RUN.md).

Trình duyệt firmware hỗ trợ tải qua [ZSpace](https://t3.znas.cn/9jkbxczhAK4) và lối vào dự phòng Baidu Netdisk trong ứng dụng; sau khi tải về, kiểm tra theo mẫu máy rồi nhập, thời hạn hiệu lực của link chia sẻ theo trang web. Chúng khác với các bản tải EXE/DMG ở trang này. Xem [lần đầu sử dụng](docs/FIRST-RUN.md), [hướng dẫn Mac](docs/MACOS.md) và [hướng dẫn kết nối](docs/GUI.md).

### Chạy từ mã nguồn và build

```powershell
git clone https://github.com/Octo-o-o-o/bb10-volte.git
cd bb10-volte
python tools/check_release.py --check-git
python tools/gui.py
```

Chạy từ mã nguồn cần Python 3.14 (gồm Tk); quá trình chuẩn bị Root đầy đủ dùng hỗ trợ Zstandard của phiên bản này. File `/radio/bin/ims_rrm` gốc không bị ghi đè, quá trình cài đặt dùng bản sao độc lập đã kiểm tra; file gốc không khớp sẽ dừng lại. Tài liệu cố định, nguồn gốc phía trên và giấy phép xem tại [sources.json](materials/sources.json) và [NOTICE](NOTICE.md).

### Skill trợ lý AI tích hợp (hỗ trợ các AI tự nhận diện mẫu máy và thao tác)

Kho tích hợp sẵn Agent Skill chuẩn [`.agents/skills/bb10-volte/SKILL.md`](.agents/skills/bb10-volte/SKILL.md) và cổng JSON có cấu trúc không giao diện [`tools/ai_skill.py`](tools/ai_skill.py). Dùng trợ lý lập trình AI như Antigravity, Codex, Claude Code, Cursor mở kho này (hoặc cài Skill bằng `npx skills add Octo-o-o-o/bb10-volte`) là AI có thể tự hoàn tất việc nhận diện chỉ đọc đối với mẫu máy/OS/Root/SIM của **16 hậu tố phần cứng BB10** (`SQN100-1..5`, `SQC100-1..5`, `SQW100-1..4`, `SQK100-1..2`), ghép nối máy tính, cài BAR bản điện thoại, sao lưu/kích hoạt/kiểm tra trạng thái/khôi phục VoLTE ba nhà mạng, cùng việc nâng cấp 3216 và chuẩn bị lần đầu Root sau khi có xác nhận của người dùng:

```powershell
python tools/ai_skill.py detect
python tools/ai_skill.py models --variant SQC100-1
```

Việc kiểm tra phần mềm, tự kiểm tra gói đóng băng, ký và công chứng, và cuộc gọi thật trên điện thoại được nghiệm thu riêng. Gói phát hành mã nguồn dùng danh sách file tường minh và quét thông tin nhạy cảm; khóa riêng, nhật ký liên lạc gốc, số điện thoại và mã định danh thiết bị không có trong tài liệu công khai. Mã nguồn website và kiểm tra xem tại [website/README](website/README.md).

[Đóng gói Windows](docs/WINDOWS-EXE.md) · [Đóng gói macOS](docs/MACOS.md) · [Build mã nguồn](docs/BUILD.md) · [Quy trình thống nhất](docs/AUTO-CARRIERS.md) · [Hướng dẫn đóng góp](CONTRIBUTING.md) · [Giấy phép phi thương mại / dùng thương mại cần xin phép](LICENSE)

Lịch sử thích ứng từng nhà mạng riêng lẻ, bằng chứng cộng đồng và giới hạn của bản cũ được giữ lại trong các tài liệu và nhật ký thay đổi, không dùng để thay thế phạm vi quy trình thống nhất hiện tại ở trên. Mời bạn gửi mẫu máy chính xác và kết quả đã ẩn thông tin nhạy cảm tại [Issues](https://github.com/Octo-o-o-o/bb10-volte/issues); đừng tải lên khóa riêng, thư mục private hay nhật ký số điện thoại gốc.

## Giấy phép và hỗ trợ

Dự án này dùng **[Giấy phép phi thương mại PolyForm 1.0.0](LICENSE) (miễn phí cho cá nhân phi thương mại + xin phép thương mại trả phí, hai làn song song)**: dùng cá nhân, tự mày mò nghiên cứu, trao đổi sửa đổi giữa những người yêu thích và mục đích giáo dục/cộng đồng phi thương mại được **miễn phí hoàn toàn**; mọi mục đích thương mại (bao gồm nhưng không giới hạn **dịch vụ flash/cài đặt/kích hoạt thu phí, bán thiết bị có cài sẵn phần mềm, đóng gói hoặc bán lại dưới hình thức khác**) đều bị cấm, cần liên hệ trước với `octoooo@octoooo.com` để xin phép thương mại trả phí.

Sau khi cài đặt và xác nhận đã đăng ký, trang hoàn tất cung cấp nút “chia sẻ cho bạn bè” bằng tiếng Trung và tiếng Anh, GitHub Star và ủng hộ cà phê tùy chọn. Việc chia sẻ chỉ sao chép nội dung và link trang chủ, bạn tự gửi đi; Alipay và WeChat đều hỗ trợ ¥9.90 / ¥19.90 / ¥29.90 / số tiền tùy chọn. Dùng cá nhân phi thương mại không cần trả phí hay ủng hộ; ủng hộ cà phê tự nguyện chỉ thể hiện tấm lòng cá nhân, **không cấu thành phép thương mại**. Chi tiết xem [hoàn tất và hỗ trợ](docs/SUPPORT.md).

Gói công khai mã nguồn chỉ gồm chương trình, tài liệu đã ẩn thông tin nhạy cảm và tài nguyên công khai rõ ràng; không chứa khóa SSH riêng, nhật ký thiết bị gốc, số cá nhân, ảnh chụp biên nhận gốc hay firmware gốc. Mã QR công khai dùng biểu tượng OctoLab, giữ nguyên nơi nhận tiền gốc; sau khi quét, hãy đối chiếu người nhận và số tiền trong ứng dụng thanh toán.

<sub>[Trang chủ dự án](https://bb10-volte.octoooo.com/) · [Sản phẩm của OctoLab](https://octoooo.com/) · [Liên hệ nhà phát triển](mailto:octoooo@octoooo.com)</sub>
