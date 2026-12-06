# Phương án triển khai đầy đủ phiên bản điện thoại gốc BB10

Điểm bắt đầu phương án: 2026-11-02, desktop r14 (6ca9147). Candidate tích hợp hiện tại là điện thoại **0.1.0.19 / desktop và service nền r21 / giao thức quản lý 2**, giữ lối vào hỗ trợ desktop và r20. Thiết bị thực tế, phiên bản, di chuyển và bằng chứng gọi/SMS lấy [bản ghi nghiệm thu](MOBILE-VALIDATION.md) làm chuẩn. Các giai đoạn lịch sử dưới đây không đại diện cho gói mới đã kiểm tra thực tế từng mục.

## Mục tiêu và bàn giao

Cùng một kho giữ lối vào desktop Windows/macOS, thêm ứng dụng gốc BB10 Cascades. Mục tiêu là trên điện thoại **đã có bản cài trên máy hợp lệ và lối vào thực thi Root** hoàn thành tải xuống, cài lần đầu, kích hoạt, kiểm tra trạng thái, kiểm tra sau khi đổi thẻ, cập nhật, dừng khôi phục, gỡ cài đặt đầy đủ và xuất chẩn đoán đã khử nhạy cảm. Giao diện mặc định tự chọn nhà mạng, dùng một nút chính thay đổi theo trạng thái để hướng dẫn hoàn thành. Giữ các khả năng hiện có như trình quay số gốc, âm thanh, SMS, hiển thị số và nhà mạng; chỉ ghi pass sau khi nghiệm thu từng mục trên máy thật.

Bàn giao gồm BAR gốc, ZIP bootstrap trên máy cho terminal Root áp dụng hiện có, mã nguồn đầy đủ, lối vào build có thể lặp lại, hướng dẫn thao tác tiếng Trung và tiếng Anh, bằng chứng nâng cấp/khôi phục và tương thích. Desktop và điện thoại dùng chung engine thiết bị, danh sách tải trọng, hash bản gốc và tiêu chí nghiệm thu. Không được xóa đơn giản ràng buộc tương thích để tăng số máy.

Điện thoại gốc chưa Root vẫn cần quy trình Root lần đầu bằng máy tính hiện có; phiên bản điện thoại hiển thị tiền đề đó. Lối vào cài ứng dụng gốc có thể tích hợp vào bước hoàn tất Root lần đầu hiện có, nhưng không coi việc nâng quyền thuần điện thoại lần đầu là khả năng đã thực hiện.

## Một, bằng chứng và dependency

- Service nền hiện tại `device/unified_service.py` dùng Python 3.2 trên điện thoại, fork/setsid độc lập và bỏ qua SIGHUP; khởi động do `device/unified_boot.sh` và lối vào Root đã nhận diện phụ trách.
- Nhiệm vụ quản lý điện thoại dùng thêm launcher gốc `SPAWN_NEWAPP`. Thăm dò có kiểm soát trên Passport đã kiểm chứng appid=sid=pid và hoàn thành sau khi tiến trình cha thoát; không coi fork/setsid thông thường là bảo đảm đầy đủ sau khi ứng dụng điện thoại thoát. Đóng mở lại UI thật vẫn nghiệm thu riêng.
- `device/unified_install.py` đã có prepare/activate/update, di chuyển cấu hình cũ, sao lưu bản gốc, kiểm chứng tải trọng và kiểm tra cuộc gọi rảnh; desktop `tools/auto_carrier.py` phụ trách lưu tạm, truyền, tải xuống bản sao lưu và biên nhận.
- AutoRoot v4 cung cấp installer trên máy, pkg.bar trong gói, danh sách tin cậy và giai đoạn khởi động; tài liệu tác giả: https://bb10.root.sx/blog/autoroot-v4 . install.sh gốc của tác giả local dùng `/pps/system/installer/upd/current` để cài Term49.
- Root không bằng ứng dụng thông thường có UID 0; danh tính truy cập __root/u_root, pathtrust và installer phải kiểm chứng trên máy thật. Không được coi SSH mặc định dùng được là ứng dụng trên máy dùng được.
- BAR Installer có thể cài BAR trên máy, nhưng bản thân nó không được cài sẵn trong mọi môi trường Root: https://barinstaller.online/ . Cung cấp đường bootstrap cho terminal Root hiện có để giải quyết lối vào lần đầu.
- C++/QML gốc tham khảo ví dụ Cascades chính thức của BlackBerry: https://github.com/blackberry/Cascades-Samples . Build ưu tiên kiểm chứng toolchain container công khai có digest cố định: https://github.com/XIAZY/blackberry10-toolchain . SDK/toolchain bên thứ ba không đưa vào gói mã nguồn sản phẩm.

## Hai, thư mục và ranh giới

- `mobile/native/`: C++ Cascades, QML, mô tả BAR, tham chiếu biểu tượng, build CMake.
- `mobile/runtime/`: lối vào điều khiển trên máy tương thích Python 3.2, giao dịch cài, sao lưu/xuất, kiểm chứng gói, chẩn đoán đã khử nhạy cảm, báo cáo tương thích. UI thông thường không sửa trực tiếp cấu hình vô tuyến.
- `mobile/bootstrap/`: chương trình bootstrap offline chuyên dụng và metadata đóng gói, chỉ cài ứng dụng gốc của dự án này, kiểm chứng kết quả cài hệ thống, không chạy script cài lại Root chung.
- `tools/build_mobile.py`, `tools/package_mobile.py`: build, kiểm chứng, tạo BAR/ZIP bootstrap/gói cập nhật và báo cáo đọc lại.
- `tests/test_mobile_*.py`: giao diện dùng chung, tiêm lỗi, khôi phục, kiểm chứng gói, tương thích desktop, trình bày trạng thái.
- `docs/MOBILE*.md`, `materials/mobile-*.json`: quy trình, nguồn, nghiệm thu và bản ghi hỗ trợ phần cứng.

Engine nghiệp vụ chỉ có một. Code quản lý điện thoại mới không sao chép/viết lại thuật toán IMS. Dữ liệu và dịch vụ nằm trong thư mục riêng của root hiện có; nâng cấp BAR của UI hay thoát không xóa dữ liệu dịch vụ. Phải phân biệt gỡ cài đặt giao diện với dừng khôi phục đầy đủ.

## Ba, quyền trên máy và giao diện điều khiển

UI gọi giao diện lệnh trên máy có giới hạn, các action cố định gồm inspect/status/install/enable/disable/update/rollback/uninstall/export/compatibility. Phản hồi dùng JSON có schema/version/action/operation_id. Cấm truyền lệnh shell tùy ý từ UI. Đường file dùng thư mục cho phép cố định và tên gói đã kiểm chứng; từ chối symlink, directory traversal, đầu vào quá dài và file tạm không thuộc thao tác lần này.

Lần gọi đầu thăm dò UID thực tế, QNX/ARM32, Python3.2, Root helper, pathtrust và truy cập PPS được bảo vệ. Chỉ kiểm tra quyền đọc thì không khởi động/dừng dịch vụ. Hành vi argv/stdin của Root helper đã kiểm chứng trên máy thật; sau khi ứng dụng được phép khởi động mà gặp helper chưa sẵn sàng thì hiển thị trang chờ, chỉ thử lại đọc ở foreground mỗi 10 giây, tạm dừng trong lúc nền, ngủ, hộp xác nhận và chọn file, không tự thử lại thao tác ghi hay coi kết quả ghi chưa biết là lỗi rồi gửi lại. Khi hệ thống từ chối khởi động ứng dụng, trang chờ không chạy được, phải chờ thông báo Root thành công của hệ thống rồi mở lại một lần. Sau khi App có Root chỉ chạy code của dự án này đã kiểm chứng; tin cậy chỉ cấp cho file chính xác, không tin cậy toàn bộ thư mục gốc.

Thao tác cài/cập nhật dùng mutex toàn cục và dấu giao dịch, gắn với thiết bị chính xác và lần khởi động này. Đóng giao diện không hủy giao dịch đã gửi; mở lại đọc cùng giao dịch. Desktop và điện thoại không thể sửa đồng thời. Giao dịch mới mà desktop hiện có chưa nhận diện được phải phát hiện được và từ chối ghi lặp; không chiếm khóa cũ chưa biết. Tra cứu trạng thái không tạo thêm lần khởi động IMS.

## Bốn, cài lần đầu và sao lưu

BAR gốc mang tải trọng và danh sách của phiên bản hiện tại, không cần tải firmware, Python hay toolchain khi cài. Trước khi cài kiểm chứng lại thiết bị, file gốc, SIM, cuộc gọi rảnh, phiên bản đã cài, dung lượng lưu trữ và tính toàn vẹn của gói. prepare hiện có lưu cấu hình gốc thật; người dùng đã cài giữ bản sao lưu gốc đầu tiên.

Sao lưu gồm bản gốc cần thiết hiện tại, danh sách và thông tin khôi phục, không mang dữ liệu người dùng không liên quan. Giữ ít nhất bản sao riêng của root và bản xuất do người dùng chọn; ưu tiên thẻ SD, bộ nhớ trong dùng được nhưng phải nêu rõ ranh giới khôi phục khi cùng đĩa với hệ thống. Sau khi xuất đọc lại từng file để kiểm chứng. Bản ghi sao lưu của điện thoại và desktop phải nêu rõ nguồn, vị trí, hash danh sách và kết quả kiểm chứng; tương thích `desktop-backup-receipt.json` lịch sử, không giả vờ bản sao lưu điện thoại đã có trên máy tính. Phương án chính xác của schema sao lưu chung mới hay trường tương thích do đánh giá xác định.

Sau khi sao lưu xong activate gửi cài đặt và tự khởi động. Sau khi gián đoạn thì khôi phục theo giai đoạn giao dịch; khi không phán đoán được kết quả thao tác thì chỉ kiểm tra, không thực thi lại ghi. IMS gốc và bản sao patch dùng kiểm tra hiện có, không ghi đè engine gốc. Đang gọi thì không cài, chuyển, cập nhật hay khôi phục.

## Năm, tương tác người dùng

Trang chính chỉ hiển thị: nhà mạng của thiết bị và SIM, trạng thái tổng thể, một câu lý do, một thao tác chính. Trạng thái nên gồm đang chờ Root, chưa cài, cần vị trí sao lưu, đang cài, cần khởi động lại bình thường, đang chờ đăng ký, đã đăng ký chờ kiểm chứng cuộc gọi, dùng được, cần khởi động lại lần hai, đã dừng, đang khôi phục, cài bị gián đoạn, xung đột phiên bản và thiết bị đang chờ thích ứng.

Nút chính theo trạng thái là "kiểm tra điện thoại", "kích hoạt VoLTE", "tiếp tục cài", "đã khởi động lại, kiểm tra lại", "xem cách giải quyết". Không để người dùng điền tham số tầng dưới như IMSI, APN, IMPI, địa chỉ patch. Trước khi cài/cập nhật hiển thị sẽ thay đổi gì và vị trí sao lưu; sau đó không lặp ủy quyền vô nghĩa. Ủy quyền hệ thống và xác nhận ứng dụng không lẫn lộn.

Tiến độ theo giai đoạn thực tế; không đưa phần trăm giả. Offline có thể cài và quản lý, tải xuống lỗi thì cung cấp lối vào gói offline. Mọi lỗi giữ lại các bước đã thành công. Mỗi trạng thái thành công phải gắn với lần khởi động hiện tại, SIM hiện tại và IMS/LTE gốc hợp lệ; "đăng ký thành công" và "kiểm chứng cuộc gọi thực tế pass" tách riêng. Kiểm chứng cuộc gọi do người dùng dùng trình quay số hệ thống hoàn tất, không tự quay số hay tạo cuộc gọi tính phí.

Trang nâng cao cung cấp phiên bản, engine hiện tại và cấp hỗ trợ máy, xuất sao lưu, chẩn đoán đã khử nhạy cảm, dừng/khôi phục, gỡ cài đặt đầy đủ, nhập gói cập nhật. Tiếng Anh/Tiếng Trung, màn hình lớn nhỏ, bàn phím và cảm ứng đều bao phủ; văn bản dài cuộn được, xác nhận nguy hiểm có thể hủy, khi bận không cho gửi lặp.

## Sáu, lối vào cài lần đầu trên điện thoại

A. Đã có BAR Installer: trình duyệt điện thoại tải BAR → installer trên máy cài → mở ứng dụng → kiểm tra → sao lưu và kích hoạt → khởi động lại bình thường → kiểm tra và kiểm chứng cuộc gọi.

B. Chỉ có terminal Root hợp lệ: tải ZIP bootstrap gồm BAR và danh sách → chạy lệnh local cố định trong terminal Root hiện có → kiểm chứng gói mục tiêu → gửi nhiệm vụ cài hệ thống → quan sát success của cùng nhiệm vụ và kiểm chứng đăng ký ứng dụng → biểu tượng xuất hiện trên desktop. Ưu tiên kiểm chứng cơ chế installer/pkg.bar của AutoRoot v4; không giả định ghi file PPS là cài thành công. Hết thời gian giữ gói và nhiệm vụ để tiếp tục kiểm tra.

Tiêu chí phán định cài thực tế là SUD success cuối của nhiệm vụ tương ứng đồng thời khớp với phiên bản đăng ký ứng dụng mục tiêu. v6 tới v10 đều có bằng chứng cài; v2 cũ sau khi timeout in completed nhưng phiên bản thực tế không đổi, không thể coi là thành công. Mỗi BAR cuối kiểm đối độc lập phiên bản đăng ký và UI, bản ghi xem tài liệu nghiệm thu.

C. Đã Root nhưng không có terminal hay installer hợp lệ: hiển thị điều kiện thiếu và lối vào khôi phục của phương án Root hiện tại, không thể từ trang web thông thường lấy được quyền thực thi hệ thống. Hỗ trợ cách tích hợp gói Root của tác giả cài sẵn ứng dụng/bootstrap này. v2/v3 lịch sử thích ứng riêng theo helper và cơ chế khởi động thực tế, không ép flash lại.

Theo yêu cầu "không gõ lệnh tay" của chủ máy, mã nguồn thêm lối vào cài lần đầu bằng GUI desktop độc lập: dùng Root SSH gốc đã ủy quyền, kiểm chứng BAR đầy đủ/danh tính cố định/gắn với điện thoại, sao chép installer hiện có đã kiểm chứng vào thư mục riêng, ghi bền rồi gửi SUD một lần. Kết nối lại chỉ đối chiếu cùng nhiệm vụ; cùng phiên bản khớp từng file thì không cài lại, phiên bản mới không hạ cấp, kết quả chưa biết không gửi lại. Nó chỉ cài biểu tượng, không kích hoạt kèm dịch vụ vô tuyến. Code và kiểm thử chuyên biệt pass không đại diện cho QNX hay gói desktop đóng băng đã nghiệm thu; Q20 hiện tại giữ v12 hoàn tất quy trình hiện có rồi mới kiểm chứng lối vào mới. Thử nghiệm Android APK→Root helper trên Q20 xuất hiện lần khởi động lại kernel mới, đã dừng và gỡ APK thử nghiệm, không còn là triển khai candidate.

D. Gốc chưa Root: giữ Root lần đầu bằng máy tính và xác nhận máy chính xác, không cam kết Root thuần điện thoại từ con số không, không gộp flash và kích hoạt VoLTE trên máy thành một bước.

## Bảy, nâng cấp, rollback và gỡ cài đặt đầy đủ

Gói cập nhật phải kiểm chứng chữ ký số của nhà phát hành đáng tin và hash toàn bộ file, không thể chỉ kiểm tra SHA256 đi kèm trong gói. Dùng chữ ký cập nhật sản phẩm độc lập, tách khỏi chữ ký BAR nền tảng BB10; khóa riêng ký sản xuất chỉ ở thư mục riêng của maintainer, khóa kiểm thử và khóa phát hành tách riêng. Nêu rõ nguồn tin cậy của gói cài đầu tiên; khi TLS/CA cũ không kiểm chứng được thì không tắt kiểm chứng chứng chỉ, cung cấp nhập offline.

Kiểm tra online chỉ đọc danh sách phiên bản nhỏ; sau khi người dùng xác nhận mới tải xuống. Điện thoại không mạng vẫn import được gói đã tải. Giới hạn kích thước gói, tổng lượng giải nén, tập thành viên, mục trùng, đường dẫn, symlink và bom nén. Kiểm chứng xong mới ghi vào thư mục tạm riêng của root. Phiên bản gắn với phần cứng, mọi rollback phải là phiên bản đã biết đáng tin và tương thích.

Nâng cấp dịch vụ dùng máy trạng thái thật dừng/khôi phục bằng trình quản lý cũ → khởi động lại bình thường dọn thành phần gốc → sao lưu và cài phiên bản mới → khởi động lại bình thường. UI phải tiếp tục quy trình qua nhiều lần khởi động lại. update hiện có chỉ cho phép tập file Python hữu hạn, trước khi mở rộng cần nêu rõ di chuyển tương thích; không được vòng qua ngưỡng của nó. Nâng cấp giao diện dùng App ID/author ID ổn định, không được mất kết quả hay lối vào khôi phục khi thay chính mình.

Sau khi service cũ sẵn sàng, nút chính của UI và trang quản lý cung cấp lối vào cập nhật tích hợp của BAR hiện tại, không ép chọn ZIP cùng phiên bản; cập nhật ZIP thành phần thông thường vẫn yêu cầu phiên bản cao hơn. r14 → r17 và r15 → r17 nghiệm thu riêng. Passport hiện tại đã hoàn tất di chuyển r14→r16 và UI gốc r16→r17, bản gốc kiểm chứng từng chữ giữ lại. Sau khi v7 phát hiện rớt cuộc gọi thì rút lại kết luận pass cuộc gọi; ba cuộc gọi dài sau khi khởi động lại chính sách r17 và SMS đã được chủ máy xác nhận pass, không ngoại suy kết quả lần này của một máy một thẻ sang tổ hợp khác hay độ ổn định lâu dài.

Gỡ cài đặt đầy đủ dừng trước và khôi phục cấu hình gốc, kiểm tra khôi phục hoàn tất và nhu cầu khởi động lại, rồi gỡ lối vào khởi động/tải trọng mà dự án sở hữu và hash khớp; giữ bản sao lưu gốc có thể xuất. Khi gặp file chưa biết, thay đổi cấu hình ngoài đã có, cuộc gọi đang hoạt động hay không chứng minh được quyền sở hữu thì dừng và nêu rõ lý do. Không được dọn plugin Root khác hay thư mục dùng chung.

## Tám, mở rộng tương thích

Giữ đầy đủ baseline SQN100-3, SQC100-2, SQW100-4 / OS10.3.3.3216 / USIM ba mạng hiện có. Đầu điện thoại và desktop đọc cùng định nghĩa hỗ trợ. SMS, âm thanh, hiển thị số, khả năng đổi thẻ đã nghiệm thu hiện có không bị UI điện thoại hạ cấp.

Thiết bị mới dùng kiểm tra năng lực và phân tầng bằng chứng: nhận diện được máy → image gốc/ABI và cơ chế Root khớp → triển khai thích ứng hoàn tất → nghiệm thu chức năng trên máy thật. Hỗ trợ xuất báo cáo thích ứng không chứa IMEI/PIN/IMSI/số/tài liệu xác thực, gồm hệ thống/mẫu/bản mạch, hash file gốc, kiến trúc, năng lực Root, loại SIM và tính khả dụng của dịch vụ.

Biến thể phần cứng khác có bằng chứng sẵn tiếp tục kiểm tra; file gốc giống nhau cũng không tự bằng hành vi radio, vào mạng và khôi phục giống nhau. Có thể đưa kết luận rõ "có thể nghiên cứu thích ứng", nhưng chỉ khi thỏa điều kiện thích ứng thiết bị đã định nghĩa mới được ghi vào cấu hình, chỉ có bằng chứng trên máy thật mới được ghi là đã kiểm chứng. Không được thêm nút "bỏ qua kiểm tra để tiếp tục". Bằng chứng thiếu của máy mới phải liệt kê chính xác, để việc bổ sung sau không cần thiết kế lại frontend.

Khi tích hợp r15 giữ kiểm tra máy chính xác, 13 nhóm thử nghiệm có kiểm soát, 6 tổ hợp Passport chỉ đọc và phản hồi/hướng dẫn. Các lối vào này không tự thành hỗ trợ mới của bản điện thoại; hành động thực tế thấy được tiếp tục chịu kiểm tra backend dùng chung và ranh giới khôi phục của từng đường.

Gói chữ ký v6 từ định nghĩa dùng chung tạo 19 profile hậu tố chính xác và catalog, trang thử nghiệm gốc tổng 23 mục (4 cấu hình cũ + 19 thử nghiệm). Cấu hình cũ chung chỉ chấp nhận ba hậu tố baseline, còn lại phải chọn exact trial. legacy-start mỗi lần kiểm chứng lại tương thích và cấu hình đã cài; legacy-stop gọi dừng hiện có và chờ khôi phục; legacy-update chỉ cập nhật khi đã dừng trước và không có giao dịch cài; legacy-uninstall chỉ gỡ lối vào khởi động cũ và giữ tải trọng riêng/bản sao lưu, không thêm legacy rollback. 13 thử nghiệm thông thường không có sửa đổi lte_attach, khôi phục bằng journal PPS lúc khởi động không thể mạo nhận biên nhận xuất bản gốc tự động của giao thức 2. Kết quả thử nghiệm xuất phải ghi là last_checked_not_live.

## Chín, cùng tồn tại với desktop và kiểm chứng

- Sau khi điện thoại tạo bản cài, desktop có thể nhận diện, kiểm tra, sao lưu và quản lý; sau khi desktop cài thì điện thoại có thể tiếp quản quản lý. Khi phiên bản giao diện không khớp thì giải thích cách nâng cấp đầu quản lý, không ghi đè trạng thái chưa biết.
- Kiểm thử đơn vị desktop đầy đủ, kiểm chứng manifest, allowlist công khai và kiểm tra phát hành offline tiếp tục pass. Thư mục điện thoại ghi rõ vào danh sách phát hành mã nguồn, không vô tình gồm khóa, SDK, nhật ký thiết bị gốc và sản phẩm tạo ra.
- Kiểm thử tự động bao phủ: gói hỏng/chữ ký sai/traversal/thành viên trùng/máy sai; sao lưu lỗi, ghi lỗi, cập nhật gián đoạn, ranh giới khởi động lại; loại trừ lẫn nhau, trạng thái cũ, lỗi UID hay quyền; khử nhạy cảm và trạng thái Trung–Anh; bản cài desktop và điện thoại hiện có nhận biết lẫn nhau.
- Kiểm chứng build: biên dịch gốc, kiểm tra ELF ARM32/QNX loader/thư viện động, đọc lại manifest BAR và tài sản, đọc lại gói bootstrap, kiểm chứng chữ ký cập nhật.
- Kiểm chứng trên máy thật: lối vào cài lần đầu trên máy; ứng dụng thông thường tới Root; kích hoạt và khởi động lại bình thường; đóng giao diện dịch vụ tiếp tục; khả năng hiện có, gọi hai hướng/âm thanh/LTE, SMS, đổi thẻ; khôi phục sau lỗi cập nhật, dừng và gỡ cài đặt đầy đủ. Ghi riêng theo máy và phiên bản, mục chưa kiểm tra không viết mở rộng.
- Ghi lên thiết bị phải có trước bản sao lưu đã kiểm chứng, kiểm tra rảnh và mục tiêu rõ ràng; không vì kiểm thử phát triển mà flash bừa, sửa baseband hay khởi động lại thiết bị khác.

## Mười, thứ tự triển khai và đánh giá

1. Hai reviewer độc lập chỉ đọc kiểm tra phương án này, triển khai hiện có và bằng chứng, lần lượt từ góc giao dịch/quyền/khôi phục và tương thích/trải nghiệm/bàn giao; trao đổi phát hiện và kiểm tra lại, giải quyết trước vấn đề phương án thực chất.
2. Kiểm chứng build gốc tối thiểu và cơ chế quyền/cài trên máy thật; sau khi xác nhận giao diện thì triển khai song song quản lý trên máy, giao diện gốc, build/gói/nối desktop.
3. Chạy kiểm thử đầy đủ và tiêm lỗi, build gói có thể xem xét, rồi dùng thiết bị thật hoàn tất nghiệm thu có thể thực hiện.
4. Hai reviewer kiểm tra chéo lại trên candidate thực tế. Báo cáo khả năng đã triển khai và kiểm chứng, cùng nghiệm thu còn lại thực sự cần thiết bị khác/gọi thủ công, không dùng phương án pass thay cho nghiệm thu sản phẩm.

## Mười một, giao thức cụ thể sau vòng đánh giá đầu (ràng buộc triển khai)

1. **Biên nhận dùng chung**: `backup-receipt.json` mới dùng schema 2, gồm owner, installation_id/operation_id, source (desktop/mobile), variant, backup_manifest_sha256, hash từng file, loại/định danh đích xuất, kết quả đọc lại từng file. `unified_service.verify()` dùng chung kiểm chứng bản gốc và biên nhận; khi không có biên nhận mới vẫn hỗ trợ desktop-backup-receipt.json lịch sử. Desktop mới và điện thoại đều gọi cùng hàm kiểm chứng biên nhận. Xuất nội bộ trên điện thoại ghi rõ là same_device, thẻ SD là removable; đều không được tuyên bố đã sao lưu lên máy tính.
2. **Mutex dùng chung và giao dịch bền**: lối vào thiết bị mới dùng cùng một khóa file POSIX riêng của root, tiến trình thoát thì kernel giải phóng; khóa tách khỏi journal bền qua khởi động lại. Lối vào đọc/ghi đều cố định Python/environment, nêu rõ dọn các biến kế thừa PYTHONOPTIMIZE, PYTHONINSPECT, giữ kiểm tra assert. Kiểm tra chỉ đọc không lấy quyền ghi hay thay đổi cờ enable.
3. **Ranh giới desktop cũ**: r14/r15 gốc không có khóa mới của vòng này, không thể cam kết an toàn đồng thời với thao tác ghi phiên bản cũ đang chạy. Lần tiếp quản bản cài hiện có yêu cầu giai đoạn bảo trì: dừng và khôi phục service cũ trước, khởi động lại bình thường, từ chối bản cài/cập nhật pending hiện có và trình quản lý vẫn đang chạy. Vân tay file của manifest mới, phase giao dịch mới và kiểm chứng before/after nghiêm ngặt khiến client cũ chưa bắt đầu bị từ chối trước khi ghi; kiểm chứng riêng hành vi từ chối bằng lối vào r14/r15 gốc. Sau này loại trừ đồng thời đầy đủ chỉ đảm bảo cho desktop r17 / bản điện thoại vòng này. Không được mô tả "hash cũ không khớp" là có thể ngắt tiến trình cũ đã qua kiểm chứng.
4. **Gián đoạn cài lần đầu**: sau khi nhận BASE nguyên tử, ghi trước bản ghi quyền sở hữu preparing-v2; bền hóa bản gốc/intent/hash trước, rồi mới ghi tải trọng candidate. Khôi phục chỉ dùng bản gốc đã ghi, chỉ giai đoạn chưa gửi thay đổi vô tuyến mới được phép bổ sung thu thập thiếu. activate dùng write-ahead journal, ghi trước byte trước/sau mong đợi và đường dẫn chính xác, rồi tạo từng lối vào khởi động; sau khi gián đoạn chỉ chấp nhận một trong before/after, nội dung chưa biết thì dừng. btool v2 giữ inode/ACL, addon v4 ghi quyền sở hữu từng file và thư mục. Khôi phục sau mất điện không được nhận lại cấu hình đã thay đổi thành bản sao lưu gốc.
5. **Cập nhật/rollback**: sao lưu Python cũ, manifest và trạng thái enable trước khi thay thế, đọc lại từng file, manifest gửi cuối. Giữ ngưỡng khởi động lại bình thường để dọn thành phần gốc. Rollback chỉ dùng file cũ đã kiểm chứng trong cùng bản lưu trữ cài, cho phép trộn cũ/mới nhưng từ chối byte bên thứ ba; không thể khởi động/kết thúc IMS gốc theo vòng để mô phỏng khôi phục. Trước khi nối tiếp giao dịch đối chiếu cùng thiết bị và digest gói; nhiệm vụ nhiều giai đoạn cũ nếu thiếu bảo vệ nhiệm vụ phiên bản mới thì giữ hiện trường và xuất chẩn đoán. Rollback service cũ có thể giữ thành phần quản lý phiên bản mới, hạ cấp riêng thành phần quản lý không an toàn sẽ bị từ chối.
6. **Gỡ cài đặt**: dừng dịch vụ trước, chờ khôi phục, rồi khởi động lại bình thường, đối chiếu không còn provider gốc/VPN/phần mềm tự có và DCA/PPS đã hoàn nguyên. Chỉ gỡ file và hook có bằng chứng quyền sở hữu và hash, giữ bản sao lưu gốc. Phát hiện thành viên chưa biết không được xóa đệ quy, cũng không thể di chuyển toàn bộ BASE đi rồi tuyên bố gỡ đầy đủ; nên giữ lại và báo cáo rõ ràng.
7. **Tin cậy phát hành**: dùng RSA-2048 trở lên, PKCS#1 v1.5/SHA-256, ký byte UTF-8 chính xác của manifest trong gói; verifier Python3.2 cố định thuật toán, độ dài, padding và khóa công khai được phép, không chạy verifier trong gói. Khóa công khai cố định trong ứng dụng đã version hóa và code điều khiển root, khóa riêng sản xuất chỉ ở thư mục riêng của maintainer. SHA256 chỉ chứng minh tính toàn vẹn, không thay chữ ký nhà phát hành. Đầu vào thư mục dùng chung sao chép vào thư mục tạm riêng root của dự án này, kiểm chứng bản sao đó và kiểm tra lại trước khi thực thi; không trực tiếp chạy bằng Root đầu vào mà ứng dụng khác có thể sửa. Khóa kiểm thử không vào danh sách tin cậy phát hành.
8. **Lối vào trên máy**: helper v4 và giao diện cài hệ thống cần kiểm tra thực tế; v2/v3 đăng ký riêng theo năng lực và script đã kiểm chứng, lối vào chưa biết không ghi. bootstrap hết thời gian thì lưu nhiệm vụ, tiếp tục tra cứu cùng nhiệm vụ, thay vì gửi lặp. Khi môi trường cơ sở thiếu lối vào thì nêu rõ lý do, không thể giả vờ một chạm không điều kiện.
9. **Build gốc**: cố định digest container, tuân thủ ABI Qt4.8/Cascades và gnu++98 mục tiêu, không dùng API Qt5/6. BAR đầu kiểm chứng ELF QNX loader, ARM32, dependency động và manifest nền tảng. Duy trì App ID/Author ID ổn định; hai phiên bản BAR thay thế kiểm chứng không mất nhiệm vụ/bản sao lưu, không thể từ một lần biên dịch thành công suy ra cài/nâng cấp thành công.
10. **Trạng thái thật**: khi đọc trạng thái kiểm tra lại SIM hiện tại và bản ghi đã chọn, trạng thái hết hạn không được hiển thị là dùng được; bản ghi nghiệm thu cuộc gọi của người dùng gắn với lần khởi động/SIM/phiên bản tải trọng lần này, phân biệt với đăng ký IMS. Trường nhạy cảm dùng để đối chiếu trong máy, không trả về UI hay xuất chẩn đoán.
11. **Báo cáo thiết bị không hỗ trợ**: lối vào thu thập chỉ đọc độc lập đi trước việc chấp nhận cài, thu từng mục lỗi và giữ bản mạch chưa biết đã kiểm chứng độ dài/ký tự; không dùng lại installer.identity vốn báo lỗi sớm làm toàn bộ thu thập. Báo cáo trình bày riêng Root, OS, ABI, hash bản gốc, SIM, bằng chứng phần cứng/chức năng, nêu mục thiếu. Bằng chứng SQC100-4 hiện có chưa thiết lập thích ứng thật, không thể liệt kê là đã hỗ trợ; cơ chế báo cáo cung cấp đầu vào cho thích ứng sau.
12. **Trạng thái bàn giao và phiên bản**: phiên bản giao thức quản lý điện thoại là 2, tương ứng desktop r17; desktop r14/r15 trở về trước chỉ được phép bị tải trọng mới từ chối rõ ràng, không thể gọi là quản lý đầy đủ. UI và trang tải xuống theo năng lực nêu ba lối vào Root hiện có và đường gốc chưa Root, không thể dựa vào App chưa cài để thông báo không cài được. Bảng hỗ trợ phân biệt chín tổ hợp giọng nói lịch sử r7/r8, hai tổ hợp SMS r14, phạm vi thử nghiệm có kiểm soát/chỉ đọc r15, phiên bản quản lý mới/Root và mục chưa kiểm tra. Tiến trình cập nhật chạy từ snapshot riêng root đã kiểm chứng, không thể dựa vào thư mục tài sản BAR đang bị thay thế.

Đây là làm rõ cho phương án; chỉ khi triển khai và kiểm thử tương ứng pass mới ghi là đã bàn giao. Ranh giới cứu hộ khi Root lần đầu, phần cứng chưa biết và hệ thống không khởi động được dùng lại chính văn, không vì người dùng mong hỗ trợ toàn diện mà giả mạo kết quả trên máy thật.
