# Lần đầu sử dụng và chuẩn bị kết nối

Phiên bản hiện tại đã mở cổng tự động tương thích ba mạng cho toàn bộ **16 mẫu máy trong danh mục** gồm Q10, Q20 Classic, Passport và P'9983 (chi tiết xem [ma trận tương thích](../materials/compatibility-matrix.json) và [Tự động tương thích ba mạng](AUTO-CARRIERS.md)), đồng thời hiển thị trạng thái hỗ trợ của đúng mẫu máy và bản ghi kiểm chứng trên máy thật trước khi tải và flash. Mẫu máy chưa có trong danh mục, hoặc chỉ khôi phục hệ thống / Root độc lập, có thể chọn rõ mục đích sử dụng tương ứng. Bản macOS đã đóng băng ở `v0.5.0-r43`; bản Windows tiếp tục được bảo trì.

`0.3.3-r3` vào từ "Kết nối điện thoại / Trợ giúp kết nối", đường dẫn file SSH chuyển sang cài đặt nâng cao. Ứng dụng r6 đã phát hành trở về trước vẫn dùng một phần tên cổng cũ dưới đây; bản Windows EXE, Mac DMG và mã nguồn của bản này dùng chung quy trình mới. Khi mở lại sẽ kiểm tra lại lần kết nối thành công trước, ủy quyền và lần chuẩn bị image đã xong có thể tiếp tục; kịch bản đầy đủ xem [Quy trình kết nối](CONNECTION-FLOW.md).

**Tiếng Việt** | [简体中文](FIRST-RUN.zh.md) | [English](FIRST-RUN.en.md) · [GUI](GUI.md)

Candidate `0.5.0-r12` bổ sung [Nâng cấp hệ thống](FIRMWARE-UPGRADE.md): khi thấp hơn OS 10.3.3.3216 thì chuẩn bị firmware gốc tương ứng trước, xác nhận xóa dữ liệu rồi nâng cấp và đọc lại phiên bản, sau đó xác nhận riêng để Root. Khi phiên bản chưa biết hoặc cao hơn thì dừng. Việc chuẩn bị chung nâng cấp và Root cần ít nhất 24 GB; yêu cầu 15 GB chỉ làm Root dưới đây không áp dụng cho chuẩn bị chung. Việc nâng cấp OS cũ trên máy thật vẫn chờ nghiệm thu.

Hướng dẫn "Lần đầu sử dụng" phụ trách kiểm tra kết nối, thành phần kết nối Windows, driver USB và Root lần đầu. Candidate nội bộ `0.5.0-r11` đã nối firmware tương ứng, chuẩn bị image và flash theo giai đoạn cho Q10, Q20, Q30. Việc kiểm tra hằng ngày và cài đặt dịch vụ gọi trên màn hình chính không cần tải lại các tài liệu này.

## Kết nối lần đầu trên Mac

Người dùng Mac xem trước [Hướng dẫn kết nối điện thoại](MACOS.md): mã nguồn đã nối phần chuẩn bị gốc thử nghiệm và thực thi theo giai đoạn sau khi xác nhận cho Q10, Q20, Q30 trên macOS 14+ (r14 đã hoàn thành lần flash gốc đầu tiên trên Mac Apple Silicon / Q20, các tổ hợp khác vẫn chờ kiểm chứng); đã Root và có cấu hình cá nhân thì có thể nhập hoặc kiểm tra trực tiếp; đã Root nhưng không có file Windows cũ nào thì Mac này có thể tạo khóa độc lập, ủy quyền rõ ràng trong terminal Root hợp lệ đã có trên điện thoại. Không có tài liệu và không có terminal Root hợp lệ thì không kết nối trực tiếp được. Ủy quyền mới sẽ thêm bền vững khóa công khai SSH của điện thoại, phải do chính mình quyết định rồi nhập `PAIR`; không coi chế độ nhà phát triển là Root.

Mac mới và điện thoại có thể dùng đầu đọc thẻ microSD và trình quản lý file trên điện thoại để chuyển script công khai và kết quả, không giả định Finder gắn được bộ nhớ trong, không cần Link cũ; các bước chuyển cụ thể và phạm vi chưa kiểm thử xem [Khôi phục kết nối](RECOVER-CONNECTION.md#mac-không-có-file-cũ-thì-truyền-script-ủy-quyền-và-kết-quả-như-thế-nào).

Màn hình chính của `0.3.2-r5` đã phát hành đã đạt nghiệm thu kết nối hằng ngày trên Mac, nhưng hướng dẫn lần đầu có báo sai chẩn đoán Root và thiếu thông tin USB; mã nguồn trong kho đã sửa không có nghĩa DMG cũ đã cập nhật, xem [Bản ghi nghiệm thu Mac](../materials/macos-device-validation-2026-10-28.json).

## Đã Root hoặc đã bật VoLTE

Khi đã Root nhưng không có file kết nối, có thể nhấn "Khôi phục kết nối": dùng khóa riêng hiện có để dựng lại cấu hình, hoặc ủy quyền máy tính này qua terminal Root đã có trên điện thoại. Windows và Mac dùng chung quy trình này, xem [Hướng dẫn khôi phục kết nối](RECOVER-CONNECTION.md).

Kết nối và mở khóa điện thoại, nhấn "Kiểm tra thiết bị". Ứng dụng sẽ tìm kết nối đã lưu trên máy, thư mục làm việc Root cá nhân, cấu hình bên cạnh chương trình portable và alias `bb10-root` / `q10-root` rõ ràng; không tìm đệ quy trên đĩa hay dùng khóa riêng dùng chung. Kết nối tự động chưa lưu chỉ giới hạn ở địa chỉ USB trực tiếp, và giữ kiểm chứng khóa host. Địa chỉ tùy chỉnh hãy chủ động nhập cấu hình của mình.

Cấu hình cũ chỉ định nghĩa `q10-root` sẽ tự khớp. Sau khi kết nối thành công chỉ lưu đường dẫn cấu hình và alias, khóa riêng ở lại thư mục gốc. Dịch vụ đã cài sẽ đọc trạng thái hiện tại: đăng ký và LTE bình thường thì hiện đã bật, đang khởi động thì hiện đang chờ; việc đang chạy chiếm cấu hình cuộc gọi là trạng thái dự kiến, không tính là cài đặt thất bại.

**Cấu hình kết nối có thể để trống.** Nhấn "Kiểm tra thiết bị" sẽ kiểm tra `root-kit/ssh_config` và `root-kit-*/ssh_config` trong thư mục cá nhân, kiểm chứng kết nối với điện thoại rồi tự điền; lần mở sau sẽ khôi phục cấu hình thành công lần trước. Hướng dẫn lần đầu tạo các file này ở bước "Tự động chuẩn bị image Root", sau khi flash xong và kiểm chứng Root sẽ tự mang về màn hình chính. Ngay cả khi đóng chương trình trước lúc lưu kết nối, lần kiểm tra sau vẫn tìm được thư mục làm việc có số hiệu. Khi có nhiều bộ file, chọn theo kiểm chứng kết nối thực tế, không được chỉ vì file mới hơn mà cho là khớp. Điện thoại đã Root mà không có khóa tương ứng cần nhập tài liệu cá nhân gốc, hoặc ủy quyền máy tính này trong terminal Root hợp lệ đã có.

USB, chế độ nhà phát triển, SSH, Root và IMS là các tầng khác nhau. **Tắt chế độ nhà phát triển không có nghĩa Root mất hiệu lực; khi đã có SSH Root hợp lệ thì không cần giữ bật chế độ nhà phát triển.** Chương trình đọc mẫu máy, hệ thống và cờ chế độ nhà phát triển qua thông tin phát hiện USB ẩn danh, kiểm chứng quyền truy cập qua SSH bình thường; không tạo rồi bỏ ngay phiên dịch vụ nhà phát triển.

Nếu điện thoại vừa khởi động lại, hãy chờ Root và IMS khởi động lần lượt rồi kiểm tra lại. Với AutoRoot có sẵn, có thể mở BlackBerry World một lần để kích hoạt khởi động nội bộ; cửa hàng báo "không có kết nối mạng" hay loading mãi không có nghĩa Root thất bại. Khi SSH vẫn từ chối, có thể khởi động lại bình thường từ menu nguồn trên điện thoại rồi chờ Root. Khi khóa không khớp, hãy nhập cấu hình gốc, không được tắt kiểm chứng hay flash lặp lại vì lý do đó.

## Chuẩn bị và thực hiện lần đầu thử nghiệm trên Mac

Mã nguồn hiện tại có thể chuẩn bị tài liệu và image cá nhân cho Q10, Q20, Q30 trên macOS 14+ ở "Lần đầu sử dụng → Root lần đầu", ứng dụng lấy và kiểm chứng bb10mt/7-Zip gốc theo kiến trúc, libusb/LZO riêng, không cần cài Homebrew. Bản thân việc chuẩn bị không chạm BootROM, không flash; giữ AppWorld, và đối chiếu hàm băm phân vùng gốc. Việc flash phải đối chiếu lại điện thoại duy nhất, biến thể cụ thể, địa chỉ USB `169.254.0.2` và bản sao lưu; Mac còn phải tích "Đã đối chiếu điện thoại chưa Root, hiểu phạm vi kiểm chứng của lần flash thử nghiệm", xác nhận riêng việc xóa dữ liệu rồi mới mở Terminal thực thi theo giai đoạn.

`0.5.0-r14` đã nối phần chuẩn bị Root tự động và flash theo giai đoạn cho Q10, Classic (Q20), Passport (Q30). Hãy chọn firmware tương ứng theo đúng mẫu phần cứng; lần flash đầu sẽ xóa dữ liệu. Việc build và kiểm chứng offline firmware Windows của ba mẫu đã đạt. r14 đã hoàn thành Root lần đầu, UID 0 khóa mới, cài đặt lần đầu và tự khởi động sau khi khởi động lại từ menu bình thường trên Windows / Passport SQW100-4 và Mac Apple Silicon / Q20 SQC100-2; giai đoạn gốc chạy qua cổng nghiệm thu, nghiệm thu đầy đủ lần đầu dùng GUI, lần flash đầu Q10 và flash USB trên Intel vẫn chưa xong. Q20 dùng EXE gốc STA100/Z30 đã kiểm chứng, Passport dùng gói nén và baseline phân vùng của riêng mình; không lấy image Q10.

Mọi lỗi gốc, thiếu bằng chứng hoàn thành, hủy hay trạng thái chưa biết trên Mac đều tạm dừng và giữ hiện trường, không thử lại, không tự tiếp nối radio; **ngoại lệ thoát 73 của Windows không dùng được cho Mac**. r6 chưa làm lần flash gốc đầu tiên trên Mac, r5 cũ không có tích hợp mới này. Điều kiện và ranh giới đầy đủ xem [Root lần đầu trên Mac](MACOS.md#mac-có-thể-root-lần-đầu-không).

## Chuẩn bị lần đầu trên Windows

1. Mở "Lần đầu sử dụng", phát hiện điện thoại và mạng USB. **Ngay cả khi mạng USB đã bình thường lúc bật máy, Root lần đầu hay nâng cấp hệ thống gốc vào giai đoạn Bootrom vẫn phụ thuộc driver USB gốc của BlackBerry (`RimUsb`) và `BlackBerry Device Manager`**. Nếu chưa cài hoặc kết nối Bootrom hết thời gian khi flash, hãy vào trang "Driver Windows", ứng dụng sẽ tự tải tài liệu cố định, kiểm chứng gói cài đặt BlackBerry, MSI và chữ ký thư mục driver của Microsoft, rồi cài qua UAC Windows bình thường. Driver đã sẵn sàng thì không cần cài lại.
2. Mở khóa theo nhắc trên điện thoại; lần kết nối nhà phát triển đầu có thể thao tác ở "Cài đặt → Bảo mật và riêng tư → Chế độ nhà phát triển". Ứng dụng hiển thị trạng thái đọc được, không thay điện thoại xác nhận những điều cần thiết. Người dùng mã nguồn thiếu SSH có thể nhấn "Chuẩn bị thành phần kết nối" để tự lấy, không cần cài riêng OpenSSH.
3. Q10, Q20 hay Q30 chưa Root thì vào "Root lần đầu", đối chiếu biến thể `SQN100-*`, `SQC100-*` hay `SQW100-*` thực tế. Chuẩn bị ít nhất 15 GB dung lượng trống và sao lưu điện thoại.
4. Nhấn "Tự động chuẩn bị image Root". Ứng dụng tự lấy AutoRoot v4, firmware cố định của mẫu đã chọn, libusb, LZO, 7-Zip portable và DLL OpenSSL cố định trong MinGit; kiểm chứng toàn bộ hàm băm. Người dùng không cần cài thêm Git, 7-Zip hay dự án Root khác. Mỗi lần tạo khóa cá nhân độc lập, đồng thời build và kiểm chứng image OS / radio của cùng lần tạo. **Bước này không flash điện thoại.**
5. Sau khi xác nhận sao lưu, mẫu máy và xóa dữ liệu, mới được vào flash. Ứng dụng đối chiếu lại mẫu máy của điện thoại USB duy nhất, hàm băm image và trạng thái Root; Root đã kiểm chứng hay vấn đề khóa rõ ràng sẽ chặn flash. OS và radio chạy theo thứ tự. Mật khẩu thiết bị chỉ nhập trong cửa sổ flash của nhà cung cấp, không truyền qua tham số lệnh của ứng dụng.
6. Sau khi điện thoại khởi động lần đầu, hoàn thành cài đặt cần thiết, mở BlackBerry World một lần, quay lại "Kiểm tra kết nối" để kiểm chứng UID 0 hợp lệ. Rồi quay về màn hình chính, kiểm tra lại và cài VoLTE. Bản thân Root thành công không chứng minh đăng ký nhà mạng hay cuộc gọi đã đạt.

Kết quả thoát chưa biết, bị gián đoạn hay không khớp quy trình đã ghi sẽ tạm dừng và giữ trạng thái, cấm thử lại mù. Với công thức AutoRoot cố định này, chỉ khi OS đã ghi tới 100%, sau đó đồng thời xuất hiện hai lỗi an toàn đã ghi và mã thoát là 73, mới nối tiếp radio theo hướng dẫn của tác giả; các lỗi khác không bỏ qua. Phân loại này trong mã nguồn có kiểm thử hồi quy. Căn cứ xem [AutoRoot v4](https://bb10.root.sx/blog/autoroot-v4) và bản ghi flash Q10 trước đây; cuối cùng vẫn cần kiểm tra radio, khởi động và UID 0.

## Chuẩn bị firmware theo mẫu phần cứng

`0.3.3-r8` thống nhất chọn tải tự động, liên kết trình duyệt và kiểm chứng nhập nội bộ theo mẫu phần cứng; không dùng tên gói ứng dụng hay Q10 mặc định để quyết định đích. Khi nhận diện được một điện thoại thì chọn kết quả phát hiện; khi mẫu chưa biết, nhiều điện thoại hay lựa chọn xung đột thì dừng. Khi chuẩn bị offline, ngắt điện thoại trước rồi chọn rõ mẫu máy.

| Điện thoại | Mẫu phần cứng | Firmware cố định | Kích thước |
| --- | --- | --- | --- |
| Q10 | SQN100-1 đến SQN100-5 | `Q10_10.3.03.3216_SQN100-1-2-3-4-5.7z` | 1,57 GB |
| Classic / Q20 | SQC100-1 đến SQC100-5 | `Q20_10.3.03.3216_STA100-1-2-3-4-5-6.exe` | 3,07 GB |
| Passport / Q30 | SQW100-1 đến SQW100-4 | `Passport_10.3.03.3216.7z` | 1,57 GB |

Tên STA100/Z30 của Q20 lấy từ gói gốc dùng chung; ở đây tải về là EXE gốc đầy đủ, không chạy nó. Nhập thành công chỉ hoàn thành kiểm chứng firmware gốc; vẫn cần nhấn "Tự động chuẩn bị image Root", rồi xác nhận flash. Nghiệm thu Root và VoLTE là hai bước độc lập. Mỗi firmware có kích thước và SHA-256 cố định trong [danh sách nguồn](../materials/sources.json), cache tách theo file và hàm băm; chọn sai file mẫu máy sẽ bị từ chối.

Mã nguồn có thể lấy trước tài liệu: `python tools/fetch_materials.py --variant SQC100-1 --with-usb-drivers`; đổi mẫu máy thành mẫu thực tế của điện thoại. Bỏ `--variant` chỉ tải công cụ công cộng, không còn mặc định lấy firmware Q10.

Mạng trong nước có thể nhấn "Tải trong nước (Không gian cực)" trong ứng dụng, hoặc mở [chia sẻ firmware gốc](https://t3.znas.cn/9jkbxczhAK4), tải file theo tên hiển thị trên giao diện rồi nhập. Thư mục gồm ba firmware gốc và danh sách kiểm chứng, không cần đăng nhập, không cần mã trích xuất, chỉ đọc; tạo ngày 2026-10-30, đặt 180 ngày, tối đa 1000 lần, hiệu lực thực tế lấy trang chia sẻ làm chuẩn. Trang chia sẻ không tham gia chọn nút đo tốc độ tải tự động hay tiếp tục ngắt quãng. Việc tự động tải image lâu dài nên cung cấp liên kết file HTTPS cố định và hỗ trợ Range.

Cổng dự phòng là [chia sẻ firmware Baidu Netdisk](https://pan.baidu.com/s/1zLsoynq3nkOs7AwgSM7rqw?pwd=fp4r), mã trích xuất `fp4r`. Cũng có thể nhấn "Tải dự phòng (Baidu Netdisk)" hay "Sao chép liên kết dự phòng" trong ứng dụng, thao tác sau sẽ sao chép luôn mã trích xuất. Tải file gốc đầy đủ theo mẫu máy đích như giao diện hiển thị, rồi chọn "Kiểm chứng và nhập firmware"; thời hạn chia sẻ lấy trang netdisk làm chuẩn, trang chia sẻ không phải liên kết trực tiếp để tải tự động.

## Tải bị gián đoạn hoặc luôn thất bại

Bản desktop `0.3.3-r3` hỗ trợ đo tốc độ tự động, chuyển nút dự phòng, tiếp tục qua nút, và nhập offline sau khi tải bằng trình duyệt. EXE / DMG cũ cần cập nhật. Firmware Q10 khoảng 1,57 GB, thanh trạng thái hiển thị nút hiện tại, kích thước đã tải, phần trăm, tốc độ và lý do chuyển.

- Khi file chưa cache có nhiều nguồn, đọc song song mỗi nút tối đa mẫu 256 KiB, so sánh tốc độ gồm cả thời gian kết nối; toàn bộ lần đo tốc độ chờ tối đa 6 giây. Ưu tiên nút nhanh hơn đo được lần này và đang dùng được; nút đo tốc độ thất bại vẫn có thể thử làm dự phòng. Kết quả đo tốc độ không đảm bảo toàn bộ file luôn tải nhanh nhất.
- Hết thời gian, mất mạng, lỗi HTTP, lỗi chứng chỉ hay phản hồi không hợp lệ sẽ tự thử nút khác đã cấu hình. Tải qua nhiều nút liên tục 15 giây không nhận được dữ liệu sẽ thử lại; mỗi 20 giây quan sát tốc độ một lần, dưới 16 KiB/s thì thử nút khác. Mỗi nút chỉ vì chậm mà chuyển một lần, tránh khi mọi đường đều chậm lại ngắt quãng tiến độ đang có.
- Mỗi file thử tối đa `max(5, số nút × 2)` lần truyền. Lỗi tạm thời lùi dần, `Retry-After` chờ tối đa 60 giây, nhưng không làm chậm nút khác đang dùng được. Khi tất cả thất bại thì giữ tiến độ, lần chuẩn bị sau hay khởi động lại có thể tiếp tục. Lỗi đĩa và quyền dừng ngay, không thử lại nhiều lần như lỗi mạng.
- Tiến độ tải ràng buộc với SHA-256 cố định. Việc tiếp tục qua nút không dùng lại ETag của nút khác, mà đối chiếu tối đa 64 KiB nội dung chồng ở cuối rồi mới nối thêm. Máy chủ không hỗ trợ tiếp tục thì tải lại từ đầu; chỉ file khớp SHA-256 đầy đủ mới được giải nén hay thực thi. r42 trở về trước giữ nội dung hỏng thành `.invalid-*`; từ r43 xóa file lớn không hợp lệ, chỉ giữ bản ghi nhỏ, xem [Giải thích dọn dẹp đĩa](DISK-CLEANUP.md).
- Cache đã kiểm chứng không đo tốc độ, không lên mạng. Hai ứng dụng không thể ghi cùng một file. Nút dự phòng của Q10 vẫn thuộc Internet Archive; công cụ dùng image cùng phiên bản chỉ định của Tsinghua, USTC, Huawei Cloud hay SourceForge. Nếu mọi nguồn đều không tới được, có thể dùng proxy tải hoặc nhập thủ công dưới đây. Không dùng máy chủ tự dựng của người bảo trì, cũng không dùng proxy công cộng chưa kiểm chứng hay firmware phiên bản khác.

Tải và nhập thủ công:

1. Ở "Kết nối điện thoại / Trợ giúp kết nối → Root lần đầu", phát hiện hoặc chọn rõ mẫu phần cứng trước, tìm "Firmware mẫu tương ứng: tải bằng trình duyệt hoặc nhập nội bộ".
2. Ở "Nguồn tải bằng trình duyệt", chọn trang gốc hay nút dự phòng, rồi nhấn "Tải firmware bằng trình duyệt" để tải firmware đầy đủ của mẫu tương ứng như giao diện liệt kê. Cũng có thể "Sao chép liên kết tải" sang công cụ tải hỗ trợ tiếp tục. **Đừng giải nén**.
3. Nhấn "Chọn file…" hoặc dán đường dẫn đầy đủ của file nội bộ, rồi nhấn "Kiểm chứng và nhập firmware". Hỗ trợ dấu ngoặc kép khi Windows "Sao chép địa chỉ file", và hậu tố tên file `(1)` do trình duyệt tự thêm; kiểm chứng theo nội dung và lưu thành tên cache chuẩn.
4. Sau khi nhập đạt, Q10, Q20, Q30 đều nhấn "Tự động chuẩn bị image Root" bên dưới vùng nhập. Khi image sẵn sàng, tích đã sao lưu và đồng ý xóa dữ liệu, rồi nhấn "Bắt đầu flash Root"; popup hiển thị đúng mẫu máy đích. Bên cạnh nút sẽ liên tục nêu điều kiện chưa thỏa. Ứng dụng sẽ dùng lại firmware; công cụ khác còn thiếu vẫn cần tải. Bản thân việc nhập hoàn toàn offline, chỉ sao chép và kiểm chứng file, không chuẩn bị image hay flash điện thoại.

Khi image đã chuẩn bị nhưng nút vẫn xám vì kết nối chưa đối chiếu, có thể nhấn "Phát hiện lại kết nối & mẫu máy" trên trang "Root lần đầu". Khi mất kết nối, nhiều thiết bị hay tạm thời không đọc được mẫu máy, hướng dẫn giữ lựa chọn image hiện tại và hủy xác nhận xóa dữ liệu; sau khi đối chiếu lại điện thoại duy nhất vẫn cần xác nhận lại. Khi phát hiện mẫu máy chính xác khác, lựa chọn image cũ sẽ bị xóa. Bản thân việc phát hiện lại không flash điện thoại.

Trong lúc nhập hiển thị tiến độ, file gốc đã chọn không di chuyển hay xóa. File chưa xong, hỏng hay sai phiên bản sẽ bị từ chối, cache hiện có và tiến độ tiếp tục được giữ. Lần nhập đầu cần đủ chỗ cho một firmware đầy đủ; lần sau mã nguồn phát hiện cache đúng thì chỉ kiểm chứng, không sao chép nữa, thành công sẽ dọn file tiếp tục dư thừa.

Bản cũ cũng có thể lấy gói nén đầy đủ từ địa chỉ gốc trong [Danh sách tài liệu Root](../materials/sources.json), **giữ nguyên tên file trong danh sách, đừng giải nén**, rồi đặt thủ công vào thư mục dưới đây và chuẩn bị lại. Ứng dụng sẽ kiểm tra SHA-256 trước; file đã đầy đủ và đúng thì không tải lại.

| Cách dùng | Thư mục tải |
| --- | --- |
| Windows EXE | `%LOCALAPPDATA%\bb10-volte\private\downloads` (có thể dán vào thanh địa chỉ Explorer) |
| Ứng dụng macOS | `~/Library/Application Support/bb10-volte/private/downloads` |
| Mã nguồn | `downloads/` ở thư mục gốc kho |

Các lần thử lại này chỉ dùng để tải tài liệu. Việc flash điện thoại bị gián đoạn hay trạng thái chưa biết vẫn tạm dừng theo quy tắc cũ, không tự thử lại flash.

## Nền tảng và ranh giới kiểm chứng

- `0.5.0-r14` đã nối phần chuẩn bị Root tự động và flash theo giai đoạn cho Q10, Classic (Q20), Passport (Q30). Hãy chọn firmware tương ứng theo đúng mẫu phần cứng; lần flash đầu sẽ xóa dữ liệu. Việc build và kiểm chứng offline firmware Windows của ba mẫu đã đạt. r14 đã hoàn thành Root lần đầu, UID 0 khóa mới, cài đặt lần đầu và tự khởi động sau khi khởi động lại từ menu bình thường trên Windows / Passport SQW100-4 và Mac Apple Silicon / Q20 SQC100-2; giai đoạn gốc chạy qua cổng nghiệm thu, nghiệm thu đầy đủ lần đầu dùng GUI, lần flash đầu Q10 và flash USB trên Intel vẫn chưa xong.
- Ứng dụng Mac cung cấp kết nối, trạng thái, quy trình VoLTE và nhắc thao tác trên điện thoại cho máy đã Root; phần chuẩn bị gốc và thực thi theo giai đoạn trên macOS 14+ đã hoàn thành kiểm chứng trên máy thật Mac Apple Silicon / Q20 ở r14, r5 cũ không có tích hợp mới này, xem [Các bước và phạm vi chưa nghiệm thu](MACOS.md#mac-có-thể-root-lần-đầu-không). Không được lấy việc khởi động DMG hai kiến trúc hay build image làm nghiệm thu lần flash đầu trên Mac.
- Lần này đã kiểm chứng tải cố định và kiểm chứng công cụ portable, tạo khóa cá nhân độc lập, build và đối chiếu hai image Root, tài liệu driver và kiểm chứng chữ ký, cùng kết nối và đọc dịch vụ của Q10 đã Root. Nhánh flash tự động đã hoàn thành hồi quy mô phỏng, **chưa flash thật trên điện thoại chưa Root, cũng không flash lại điện thoại đang bật hiện tại**. Hướng dẫn mới vẫn là tính năng thử nghiệm.
- Root, lần chuẩn bị driver đầu cần internet hoặc tài liệu cố định đã cache trước; chương trình không có kích hoạt online, kiểm tra trả phí hay phụ thuộc chạy AI. Firmware gốc và khóa cá nhân không đóng vào gói cài công khai.

Nguồn tải và hàm băm: [Công cụ lần đầu](../materials/first-run-tools.json), [Tài liệu Root](../materials/sources.json), [Driver](../materials/usb-drivers.json). Mã nguồn dùng `downloads/` và `private/` trong kho; Windows EXE dùng `%LOCALAPPDATA%\bb10-volte\private` của người dùng hiện tại. Giữ thư mục làm việc cá nhân để tiện kết nối và khôi phục.

Không gian cực và Baidu Netdisk đều tải qua trình duyệt hệ thống. Sau khi nhấn "Tải trong nước (Không gian cực)", vào thư mục `BB10-Stock-Firmware-10.3.3.3216`, nhấn "Tải" ở bên phải firmware đích. "Sao chép liên kết Không gian cực" có thể dùng thủ công khi trình duyệt chưa mở; nếu chia sẻ đặt mã trích xuất, mã cũng sẽ hiển thị và sao chép. Lưu file gốc xong quay lại ứng dụng để kiểm chứng nhập; đừng chạy EXE gốc của Q20. Trang chia sẻ không phải liên kết trực tiếp tải tự động, thời hạn và số lần chia sẻ lấy trang làm chuẩn.
