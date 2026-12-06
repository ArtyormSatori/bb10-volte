# Ứng dụng macOS và kết nối điện thoại

**Bản macOS ngừng bảo trì (2026-11-09):** Do hạn chế về nhân lực bảo trì, bản macOS đóng băng ở **v0.5.0-r43**, sau này không bảo trì hay phát hành cập nhật nữa. Gói cài và mã nguồn của bản này tiếp tục giữ để tải. Bản Windows và bản điện thoại không bị ảnh hưởng bởi điều chỉnh này.

r14: Mac Apple Silicon / Q20 SQC100-2 đã hoàn thành Root lần đầu gốc, UID 0 khóa mới trên điện thoại, khởi động lại bình thường từ menu và SMS / gọi ngắn hai chiều. Việc dùng GUI đầy đủ lần đầu, Root lần đầu trên mẫu máy khác và flash USB trên Intel vẫn chưa kiểm chứng. Nội dung ghi r5/r6/2026-10-29 dưới đây là bản ghi lịch sử; phạm vi mới nhất xem [Nghiệm thu trên máy thật](SMS-ROOT-ACCEPTANCE-2026-11-01.md).

<!-- unified-current:start -->
**Phiên bản macOS cuối cùng: `bb10-volte-0.5.0-r43-macos-universal.dmg`.** Tải và mã nguồn cố định xem [v0.5.0-r43](https://github.com/Octo-o-o-o/bb10-volte/releases/tag/v0.5.0-r43). Bản này dùng quy trình tự động tương thích ba mạng và tải trọng mobile 0.1.0.43; cập nhật sau này của nền tảng khác không có nghĩa macOS cũng có cập nhật. Lần cài đầu và tắt máy đổi thẻ xem [Quy trình thống nhất](AUTO-CARRIERS.md). Chữ ký, công chứng và tự kiểm tra offline của r43 đã đạt, không có thêm nghiệm thu điện thoại thật trên Mac. Bản ghi lịch sử dưới đây giữ nguyên phiên bản và phạm vi kiểm chứng gốc.
<!-- unified-current:end -->


**Tiếng Việt** | [简体中文](MACOS.zh.md) | [English](MACOS.en.md) · [Lần đầu sử dụng](FIRST-RUN.md) · [Khôi phục kết nối](RECOVER-CONNECTION.md)

Bản candidate lần này cung cấp `.dmg` universal cho macOS và `.dmg.sha256` cùng tên; phiên bản đã phát hành xem [Releases](https://github.com/Octo-o-o-o/bb10-volte/releases). Đối chiếu SHA-256 xong mở DMG, kéo `bb10-volte.app` vào "Ứng dụng" rồi khởi động. Không cần cài thêm Python, Tk hay OpenSSH, cũng không cần tự build ứng dụng. Ứng dụng dùng `/usr/bin/ssh` và `/usr/bin/scp` của hệ thống; file riêng lưu trong `~/Library/Application Support/bb10-volte/private`.

## Dùng hằng ngày khi đã có kết nối

1. Kết nối điện thoại bằng cáp dữ liệu USB và mở khóa, cho phép nhắc kết nối phụ kiện của macOS. Chờ mạng USB sẵn sàng; nếu không có mạng, kiểm tra "Kết nối tới Mac" trong "Cài đặt → Lưu trữ và truy cập → Kết nối USB" trên điện thoại. Sạc được hay thấy ổ lưu trữ không có nghĩa mạng USB thành công.
2. Mở ứng dụng, cấu hình kết nối có thể để trống, nhấn "Kiểm tra thiết bị"; ứng dụng sẽ kiểm chứng cấu hình cá nhân đã lưu trên máy, thành công sẽ tự điền, lần khởi động sau sẽ khôi phục. Cũng có thể "Chọn thủ công" `ssh_config` hợp lệ trên máy; alias `q10-root` cũ tự khớp, alias tùy chỉnh ở "Thêm → Tùy chọn kết nối".
3. Đối chiếu mẫu máy, hệ thống và trạng thái dịch vụ. Khi dịch vụ đã có hiển thị "Dịch vụ gọi 4G đã bật" thì có thể dùng thẳng trình quay số hệ thống, không cần cài lại, ủy quyền lại hay Root lại. Lần cài đầu thì theo [Hướng dẫn GUI](GUI.md) để qua kiểm tra trước và xác nhận; đăng ký IMS vẫn cần kiểm chứng gọi đến, gọi đi, âm thanh hai chiều và LTE thật.
4. Sau khi rút/cắm lại USB, nhấn "Kiểm tra lại" hay "Kiểm tra thiết bị", rồi "Xem trạng thái" khi cần. Kết quả kiểm tra lần trước mà giao diện giữ không phải chỉ báo đang online theo thời gian thực.

Trong lần thực nghiệm một máy ngày 2026-10-28, Mac mini / Apple M6 / macOS 27.2 với Q10 SQN100-3 / BB10 10.3.3.3216 / Unicom 460-01 tự thiết lập mạng USB qua driver CDC-NCM tích hợp của Apple, DHCP phía máy tính nhận `169.254.0.2/30`. Lần này **không cài thêm driver, cũng không sửa IP thủ công**. Đây không phải cam kết miễn driver cho mọi Mac, phiên bản macOS hay chế độ USB của điện thoại; đừng cài trước BlackBerry Link cũ, coi libusb là driver mạng USB, hay hạ cài đặt bảo mật hệ thống.

## Lần đầu dùng trên Mac này: chọn theo trạng thái điện thoại

### Điện thoại chưa Root

`0.5.0-r14` đã nối phần chuẩn bị Root tự động và flash theo giai đoạn cho Q10, Classic (Q20), Passport (Q30). Hãy chọn firmware tương ứng theo đúng mẫu phần cứng; lần flash đầu sẽ xóa dữ liệu. Việc build offline ba firmware đã đạt; r14 đã hoàn thành Root lần đầu gốc trên Windows / Passport và Mac Apple Silicon / Q20, kiểm chứng khóa mới và tự khởi động sau khi khởi động lại bình thường. Việc dùng GUI đầy đủ lần đầu, lần flash đầu Q10 và flash USB trên Intel vẫn chưa nghiệm thu. macOS 14+ dùng công cụ gốc, sau khi xác nhận riêng sẽ mở Terminal thực thi theo giai đoạn, xem [Root lần đầu trên Mac](#mac-có-thể-root-lần-đầu-không). Mạng USB và chế độ nhà phát triển đều không thay thế Root.

### Điện thoại đã Root, có tài liệu kết nối của mình

- **Trên máy đã có `ssh_config` đầy đủ, hợp lệ**: kiểm tra theo các bước dùng hằng ngày ở trên, hoặc chọn nó ở "Lần đầu sử dụng → Nhập kết nối đã có". Khóa riêng đăng nhập mà cấu hình tham chiếu và `known_hosts` tin cậy phải tồn tại, kiểm chứng khóa host được giữ.
- **Tài liệu ở máy tính khác của mình, hoặc chỉ có khóa riêng đăng nhập**: lấy lại khóa riêng đăng nhập cá nhân của điện thoại này và khóa công khai host RSA tin cậy / `known_hosts` qua cách an toàn do mình kiểm soát, dùng "Lần đầu sử dụng → Khôi phục kết nối → Có khóa riêng đăng nhập" để dựng lại cấu hình. Đường dẫn tuyệt đối `C:\…` trong cấu hình Windows không dùng nguyên trên Mac được; cổng này sẽ tạo thư mục được bảo vệ và đường dẫn đúng cho Mac. Đừng dùng khóa riêng dùng chung của người khác, cũng đừng lấy khóa riêng phía server `ssh_host_rsa_key` của điện thoại làm khóa riêng đăng nhập của máy tính.

Việc dựng lại cấu hình sẽ lưu bản sao cá nhân được bảo vệ trên Mac, đối chiếu nguồn tin cậy và vân tay host rồi mới kiểm chứng danh tính điện thoại và UID 0 hợp lệ; không vì việc này mà thêm ủy quyền trên điện thoại. Chi tiết xem [Khôi phục kết nối](RECOVER-CONNECTION.md).

### Điện thoại đã Root, không có file Windows cũ hay bất kỳ tài liệu kết nối nào

**Không cần file Windows cũ, nhưng cần điện thoại đã có terminal Root dùng được và cấu hình SSH được hỗ trợ.** Ở "Lần đầu sử dụng → Khôi phục kết nối → Không có file kết nối", tạo khóa độc lập cho Mac này, chỉ xuất `bb10-pair-số hiệu.py` chứa khóa công khai. Sau khi chạy script trong terminal Root đã có trên điện thoại, phải do chính mình nhập `PAIR` thì mới thêm ủy quyền: việc này sửa bền vững file ủy quyền SSH trên điện thoại, hãy sao lưu trước và giữ ủy quyền gốc. Ủy quyền mới không Root lại, flash lại hay sửa tham số cuộc gọi. Nếu SSH chưa chạy, có thể nhập thêm `START` để tạm khởi động dịch vụ đã có; việc này không đảm bảo SSH tự bật sau khi khởi động lại.

Mac mới không cần duyệt ổ trong điện thoại qua Finder, cũng không cần cài Link cũ. Có thể dùng thẻ microSD đọc/ghi được và đầu đọc thẻ trên Mac để chuyển file: Mac xuất script ra thẻ rồi đẩy an toàn → lắp thẻ lại vào điện thoại → trình quản lý file trên điện thoại sao chép script vào **Downloads trong bộ nhớ thiết bị** → chạy trong terminal Root đã có theo đúng lệnh ứng dụng hiển thị → trình quản lý file trên điện thoại sao chép `-result.json` cùng số hiệu trong Downloads nội bộ ra thẻ → lấy thẻ ra an toàn, dùng đầu đọc thẻ Mac nhập vào **đúng Mac đã tạo yêu cầu ban đầu**. Giữ nguyên số hiệu và tên file, khóa riêng luôn ở trên Mac, đừng định dạng hay xóa thẻ.

Ứng dụng đối chiếu nguồn kết quả, số hiệu yêu cầu, khóa công khai trên máy và khóa công khai host của điện thoại, rồi kiểm chứng UID 0 hợp lệ bằng kiểm chứng host nghiêm ngặt. Khi không có tài liệu đăng nhập dùng được, cũng không có terminal Root hợp lệ thì không kết nối trực tiếp được; hãy khôi phục quyền truy cập trong công cụ Root gốc trên điện thoại trước. Quy trình đầy đủ gồm chuyển file bằng thẻ, ghi ủy quyền mới và bố cục Root của bên thứ ba lần này chưa nghiệm thu trên máy thật, các bước cụ thể và giới hạn xem [Khôi phục kết nối](RECOVER-CONNECTION.md).

## Khi kết nối thất bại, gỡ lỗi theo từng tầng

- **Thiết bị USB không xuất hiện**: kiểm tra mở khóa, cáp dữ liệu, quyền phụ kiện và chế độ USB trên điện thoại. Rút/cắm để đối chiếu thiết bị USB BlackBerry trong Thông tin hệ thống, đừng chỉ dựa vào việc sạc được.
- **Thiết bị xuất hiện nhưng không có giao diện mạng**: kiểm tra driver gắn thực tế và chế độ "Kết nối tới Mac". Đừng đoán `enX`; số hiệu giao diện thay đổi theo máy tính và lần rút/cắm. Trước khi xác nhận nguyên nhân, đừng cài driver cũ hay phần mở rộng hệ thống.
- **Đã có giao diện mạng**: điện thoại mặc định `169.254.0.1`, máy tính mặc định `169.254.0.2`; xác nhận tuyến tới điện thoại và địa chỉ nguồn thực tế thuộc giao diện USB đó. Một số ủy quyền cũ giới hạn nguồn ở `169.254.0.2`, sau khi đổi sang địa chỉ máy tính khác mà xác thực thất bại thì không được kết luận khóa hỏng vì lý do đó. Ứng dụng không tự sửa card mạng khác, tuyến mặc định hay DNS; khi cần cấu hình tạm, hãy ghi lại giá trị gốc rồi khôi phục sau khi xong.
- **SSH thất bại**: mạng không thông, TCP 22 bị từ chối, vân tay host không khớp, khóa riêng đăng nhập chưa được ủy quyền và Root chưa sẵn sàng xử lý riêng từng cái. Khi vân tay host thay đổi, đối chiếu tài liệu tin cậy gốc, đừng tắt kiểm chứng; SSH Root hợp lệ đã có không yêu cầu giữ bật chế độ nhà phát triển.
- **Đã kết nối nhưng chẩn đoán quyền chưa xong**: giữ nguyên lỗi, đừng coi lệnh từ xa thất bại thành mất mạng, đừng hạ cài đặt bảo mật điện thoại để xóa lỗi. Khi dịch vụ đã cài đang chạy mà chiếm cấu hình cuộc gọi là trạng thái dự kiến, không nên cài lại vì lý do đó.

## Gói phát hành hiện tại và phạm vi kiểm chứng

DMG được kiểm thử thật là DMG có byte giống hệt tệp đính kèm `v0.3.2-r5` trên GitHub: chữ ký, công chứng, chạy thực tế trên Apple Silicon, SSH/UID 0 nghiêm ngặt, đọc thiết bị và dịch vụ hiện có, gọi hai chiều thủ công của chủ máy và nối lại USB đều đạt. Chủ máy xác nhận âm thanh hai chiều bình thường, toàn trình LTE; lần này không ghi thời lượng gọi thực tế, cũng không khởi động lại điện thoại. Intel chỉ kiểm chứng kiến trúc đi kèm gói, không có kết luận trên máy Intel thật.

**Hướng dẫn "Lần đầu sử dụng" của r5 đã phát hành vẫn có lỗi đã biết**: dùng Python `-c` để phát hiện Root, bị giới hạn bảo mật hiện tại của điện thoại từ chối rồi báo sai vấn đề kết nối; trường USB cũng có thể hiển thị "Chờ xác nhận". "Kiểm tra thiết bị" trên màn hình chính hằng ngày đã kiểm thử trên máy thật và dùng được. r6 gồm bản sửa mã nguồn và hướng dẫn giao diện cho các vấn đề này; bản build, tự kiểm tra và bản ghi công chứng của gói mới đi kèm Release. Bản ghi máy thật r5 dưới đây không thay thế nghiệm thu điện thoại của gói mới r6. Ủy quyền lần đầu, Root lần đầu, cài/cài lại dịch vụ, ổn định lâu dài, mẫu máy/nhà mạng khác vẫn ngoài phạm vi nghiệm thu Mac lần này.

Chi tiết xem [Nghiệm thu theo từng tầng](VALIDATION.md#2026-10-28-gói-phát-hành-mac-và-kết-nối-q10-thực-tế-hàng-ngày), [bằng chứng đã khử nhạy cảm](../materials/macos-device-validation-2026-10-28.json); cách build ở dưới, người dùng thông thường không cần thực hiện.

## Mac có thể Root lần đầu không?

Upstream có đường kỹ thuật gốc cho Mac, **r6 đã tích hợp phần chuẩn bị lần đầu và flash theo giai đoạn thử nghiệm, nhưng chưa nghiệm thu lần flash đầu trên Mac bằng máy thật**. DMG `0.3.2-r5` đã phát hành không chứa phần mã này, đừng coi hướng dẫn này là tính năng DMG cũ đã có.

### Quy trình thử nghiệm và điều kiện

1. Kiểm tra biến thể chính xác Q10 `SQN100-*`, Q20 `SQC100-*` hay Passport `SQW100-*` trong "Giới thiệu" trên điện thoại rồi sao lưu dữ liệu. Chuẩn bị ít nhất 15 GB dung lượng. **Lần flash đầu sẽ xóa dữ liệu điện thoại**; đã Root mà chỉ thiếu tài liệu kết nối thì dùng khôi phục kết nối, đừng dùng lần flash đầu để sửa khóa.
2. Ở "Lần đầu sử dụng → Root lần đầu", chọn biến thể thực tế, nhấn "Tự động chuẩn bị image Root". **Bước này chỉ chuẩn bị file trên Mac, không kết nối BootROM, không flash điện thoại**. Chuỗi công cụ yêu cầu macOS 14+, tách khỏi phạm vi hệ thống của GUI hằng ngày; ứng dụng lấy AutoRoot/7-Zip chính thức cố định và bb10mt khớp kiến trúc, cùng gói libusb/LZO chính thức cố định của Homebrew. Chỉ giải nén vào thư mục làm việc cá nhân, giữ giấy phép và kiểm chứng SHA-256, không cần cài Homebrew, thư viện toàn cục hay tắt cài đặt bảo mật.
3. Mỗi thư mục làm việc tạo khóa riêng đăng nhập cá nhân và khóa host của điện thoại độc lập, thay ủy quyền mặc định, giữ AppWorld. Sau khi build, đối chiếu hàm băm phân vùng gốc và radio; việc thực thi gốc dùng tải trọng OS unsigned đã build và radio signed gốc, không nhấn đúp `.exe` autoloader của Windows trên Mac. Việc build image và việc flash thực tế nghiệm thu riêng.
4. Sau khi đối chiếu sao lưu và mẫu máy, tích "Đã sao lưu và đối chiếu mẫu máy, đồng ý xóa dữ liệu điện thoại"; Mac còn phải tích "Đã đối chiếu điện thoại chưa Root, hiểu phạm vi kiểm chứng của lần flash thử nghiệm". Sau khi nhấn "Bắt đầu flash Root" vẫn cần xác nhận riêng việc xóa. Chương trình kiểm chứng lại điện thoại USB duy nhất và biến thể thực tế, hàm băm image/công cụ và địa chỉ USB máy tính `169.254.0.2`; Root hợp lệ đã có hay vấn đề khóa rõ ràng sẽ chặn flash lại. Không được xóa lỗi bằng cách đổi card mạng khác, gateway mặc định hay DNS.
5. Mac mở Terminal nhìn thấy được để chạy giai đoạn OS/radio, mật khẩu chỉ nhập khi terminal gốc cần, nhập ẩn, không vào tham số GUI hay nhật ký. **Mọi lỗi gốc, thiếu bằng chứng hoàn thành từng file, hủy hay thoát chưa biết đều tạm dừng và giữ trạng thái, không tự thử lại hay tiếp nối radio**. Upstream có thể vẫn xuất success sau khi báo lỗi, chương trình không chỉ dựa vào dòng này hay exit 0 để kết luận thành công. Ngoại lệ nối tiếp "100% + hai nhắc an toàn + thoát 73" của công thức Windows cố định không áp dụng cho công cụ gốc trên Mac.
6. Sau khi flash thật xong vẫn cần bật điện thoại để hoàn thành cài đặt cần thiết, khởi động theo cách Root gốc, quay lại kiểm tra kết nối để kiểm chứng nghiêm ngặt danh tính điện thoại và UID 0 hợp lệ. Root thành công không có nghĩa VoLTE đạt, dịch vụ gọi cần nghiệm thu riêng theo quy trình kiểm tra trước và gọi thật.

Cổng thử nghiệm này không có nghĩa mọi Mac, gói Root hay biến thể Q10 đều đã qua flash thật, cũng không flash lại điện thoại đã bật trong lần này. Nếu giai đoạn ký OS xuất hiện lỗi gốc, hiện tại phải dừng lại; trước khi nghiệm thu trên máy dự phòng chưa Root riêng, không đoán lỗi có thể bỏ qua hay tự nối tiếp radio. Công cụ và phụ thuộc cố định xem [Danh sách công cụ Root trên Mac](../materials/macos-root-tools.json).

### Tác giả gốc và căn cứ mã nguồn

[Giải thích của tác giả gốc AutoRoot v4](https://bb10.root.sx/blog/autoroot-v4) đưa ra cách dùng `bb10mt batch` để build image trên Linux/macOS. README của commit cố định [`d45b66b`](https://github.com/bb10root/bb10mt/blob/d45b66ba9594a2912dd005e3607da1d4825fb06e/README.md), [mục tiêu build Darwin](https://github.com/bb10root/bb10mt/blob/d45b66ba9594a2912dd005e3607da1d4825fb06e/bb10mt.lpi) và [triển khai flash USB](https://github.com/bb10root/bb10mt/blob/d45b66ba9594a2912dd005e3607da1d4825fb06e/uflash.pas) gồm mục tiêu gốc Apple Silicon/Intel và logic flash/BootROM. Việc mã nguồn có các khả năng này không có nghĩa lần flash thật trên máy này thành công.

Bản ghi kiểm chứng Mac ngày 2026-10-29: công cụ gốc arm64 `--help`, chuẩn bị offline Q10 và build `batch` đã xong; kích thước/hàm băm của 4 phân vùng gốc và hàm băm radio gốc đối chiếu đạt, tạo ra OS unsigned và radio signed gốc tương ứng với khóa cá nhân. Chẩn đoán Root của mã nguồn còn kiểm chứng chỉ đọc UID 0 hợp lệ qua kết nối tin cậy đã có, thư mục tạm kiểm tra trước và sau đều là 22 mục gốc. **Các điều này không chứng minh lần flash đầu trên Mac thành công**; chưa chạy `info`, `loader` hay `flash` vốn sẽ kết nối BootROM/khởi động lại điện thoại. Sau khi thao tác đã khởi động tự kết thúc, theo lựa chọn của người dùng chỉ phát triển, không thêm kiểm thử nữa; lúc đó biến thể Q30 cụ thể và tài liệu flash đầu khớp vẫn chưa sẵn sàng. Lần này đã nối tài liệu và nhánh build tương ứng cho ba loại máy, việc build gốc và flash thật trên Mac vẫn cần nghiệm thu riêng. Xem [Bản ghi kiểm tra phát triển](../materials/macos-development-2026-10-29.json) và [Phạm vi nghiệm thu độc lập](VALIDATION.md#tích-hợp-root-lần-đầu-trên-mac-của-nhánh-này-không-đại-diện-cho-nghiệm-thu-flash-thật).

## Chuẩn bị build trên Mac

Dùng thư mục làm việc độc lập mới. Script dưới đây lấy gói cài Python 3.14.9 chính thức của Python Software Foundation từ [danh sách cố định](../materials/macos-runtime.json), kiểm chứng SHA-256 và chữ ký Installer, chỉ giải nén vào thư mục làm việc của người dùng, không chạy trình cài, không sửa Python hệ thống. Gói cài gồm Tcl/Tk và runtime universal2; script tạo venv độc lập trong cùng thư mục làm việc và cài [phụ thuộc build cố định](../tools/macos-freeze-requirements.txt). Lần tải phụ thuộc đầu cần mạng.

```bash
python3 tools/prepare_macos_runtime.py --build-root "$HOME/WorkSpace/bb10-volte-build"
```

Nếu thư mục làm việc đã tồn tại, hãy chọn thư mục mới, script sẽ không ghi đè. Khi đã tải gói chính thức trước, có thể thêm `--installer /path/to/python-3.14.9-macos11.pkg`, vẫn kiểm chứng hàm băm và chữ ký. Thư viện chạy gốc của Python 3.14.9 yêu cầu tối thiểu Intel macOS 10.15 / Apple Silicon macOS 11; phạm vi hệ thống của ứng dụng cuối cùng vẫn lấy lần build và nghiệm thu thực tế làm chuẩn.

## Build, ký và công chứng

1. Xác nhận keychain có danh tính **Developer ID Application** cần cho phân phối ngoài store, và đã cấu hình Keychain profile cho `notarytool`. Khóa riêng và thông tin công chứng ở lại keychain, không đưa vào kho.
2. Chạy build trong phiên GUI của người dùng đã đăng nhập; phiên SSH có thể không truy cập keychain được bảo vệ dữ liệu. `macos_session_job.py` tạo thư mục task độc lập cho mỗi thao tác và xuất nhật ký cùng mã thoát:

   ```bash
   build="$HOME/WorkSpace/bb10-volte-build"
   python3 tools/macos_session_job.py --job-root "$build" --cwd "$PWD" \
     --environment "$build/build-environment.json" -- \
     "$build/venv/bin/python" "$PWD/tools/build_macos.py" --identity 'Developer ID Application: YOUR NAME (TEAMID)'
   ```

   Trình build dùng danh sách tài nguyên tường minh, tạo `.app` universal2, ký thành phần nhúng, bật Hardened Runtime, và đọc lại từng tài nguyên cùng giấy phép nguồn mở. Đầu vào hay hàm băm không khớp sẽ dừng.
3. Dùng `codesign --verify --deep --strict --verbose=2 dist/bb10-volte.app` để kiểm tra chữ ký. Dùng `ditto -c -k --keepParent` để nén `.app` rồi dùng `xcrun notarytool submit --keychain-profile <profile>` để gửi; chờ trạng thái **Accepted** rồi chạy `xcrun stapler staple` và `validate` cho `.app`.
4. Đặt `.app` đã gắn ticket và lối tắt tới `/Applications` trong thư mục staging mới, dùng `hdiutil create -format UDZO -srcfolder <staging>` để tạo DMG; ký DMG bằng cùng Developer ID, rồi gửi công chứng Apple. Sau khi chấp nhận, chạy `stapler staple` và `validate` cho DMG.
5. Dùng `codesign`, `spctl`, `stapler` để kiểm tra ứng dụng và DMG. Gắn DMG ở chế độ chỉ đọc, chạy `--self-test` của ứng dụng trong sandbox tiến trình từ chối kết nối mạng; kiểm tra thêm biểu tượng, sửa cấu hình, trợ giúp và file tích hợp. Sandbox giới hạn tiến trình ứng dụng, không có nghĩa toàn bộ Mac đã ngắt mạng.
6. Phát hành DMG, SHA-256, bản ghi build và nghiệm thu. Bước chưa thực hiện trên điện thoại thật giữ dấu chưa kiểm chứng. Việc gửi công chứng và dấu thời gian chữ ký cần người bảo trì có mạng; sau khi gắn ticket, người dùng có thể lấy bằng chứng công chứng kèm gói khi offline.

[Kiến trúc & chữ ký PyInstaller](https://pyinstaller.org/en/stable/feature-notes.html#macos-multi-arch-support) · [Apple Developer ID](https://developer.apple.com/developer-id/) · [Quy trình công chứng Apple](https://developer.apple.com/documentation/security/customizing-the-notarization-workflow)
