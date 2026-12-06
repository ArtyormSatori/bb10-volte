# Hướng dẫn sử dụng bb10-volte

**Tiếng Việt** | [简体中文](GUI.zh.md) | [English](GUI.en.md)

<!-- unified-current:start -->
**Cổng khuyên dùng hiện tại (tự động tương thích ba mạng / ứng dụng trên điện thoại):** Đã mở cho toàn bộ **16 mẫu máy trong danh mục** gồm Q10, Q20 Classic, Passport, P'9983 (OS 10.3.3.3216, USIM 4G thông thường không ISIM), hỗ trợ tự nhận diện China Mobile, China Unicom, China Telecom (gồm dự phòng `0.xml` gốc theo dải số và phương án giữ provider sau khi khởi động lại). Điện thoại đã Root hãy nhấn trước vào **Tự động tương thích ba mạng** hay **Cài đặt ứng dụng điện thoại** ở phía trên; sau lần cài đầu, khởi động lại bình thường là có hiệu lực, sau đó tắt máy đổi thẻ không cần máy tính. Phạm vi, bước thao tác và trạng thái nghiệm thu trên máy thật của từng mẫu xem [Tự động tương thích ba mạng](AUTO-CARRIERS.md) và [ma trận tương thích](../materials/compatibility-matrix.json).

- **Driver flash trên Windows**: Ngay cả khi mạng USB đã sẵn sàng lúc bật máy, Root lần đầu hay nâng cấp hệ thống gốc vào giai đoạn Bootrom vẫn cần driver USB gốc của BlackBerry (`RimUsb`) và `BlackBerry Device Manager`. Hãy tự chuẩn bị và cài ở trang "Lần đầu sử dụng → Driver Windows"; nếu lần flash trước bị gián đoạn và tạm dừng, nhấn **Xem nhật ký flash và gỡ tạm dừng…** ở phía trên, đối chiếu nhật ký rồi gỡ tạm dừng.
- **Phản hồi vấn đề**: Mỗi bước chính (gồm cài ứng dụng điện thoại, nâng cấp, driver và tự động tương thích ba mạng) đều có **Gặp vấn đề / Phản hồi**, có thể xem trước và lưu ZIP đã khử nhạy cảm (gồm mã lỗi gần đây, tóm tắt trạng thái và trích đoạn nhật ký flash đã khử nhạy cảm). Chi tiết xem [Giải thích phản hồi](FEEDBACK.md).
- **Thử nghiệm nhà mạng ngoài `460` ở nước ngoài (r59/r60+)**: Khi cắm SIM ngoài `460` hoặc đã có cấu hình thử nghiệm ở nước ngoài, cửa sổ "Tự động tương thích ba mạng" và trang quản lý trên điện thoại sẽ hiện cổng cài đặt nhà mạng nước ngoài (thẻ `460-*` ở Trung Quốc đại lục mặc định ẩn, giữ một chạm không cần cấu hình). Hỗ trợ tìm kiếm 297 tham số tham khảo AOSP offline (Apache-2.0 Schema 2), APN dữ liệu/IMS tùy chỉnh, `allow_isim` tùy chọn (thẻ ISIM thật giữ thông tin xác thực SIM gốc), dự phòng `0.xml` an toàn của gốc, `IR.92` (giá trị boolean `UsePreconditions`) và tham số PPS `ims` trong danh sách trắng (`SilentRedial`, `SIP_Timer_CSFB` theo giây, `IPsec`, `SIP_transport`, `RegExpiration`), đồng thời có thể lưu sau khi dừng dịch vụ hoặc xóa bằng một chạm.
- **Lưu ý về macOS**: Bản macOS đã đóng băng ở `v0.5.0-r43`, không cập nhật nữa; bản desktop Windows và bản điện thoại BB10 tiếp tục được bảo trì.

Các giải thích phiên bản 0.3/0.4 dưới đây giữ lại làm giải thích lịch sử cho cổng từng nhà mạng cũ, kết nối và chức năng Root lần đầu; trong đó giới hạn Passport của engine thẻ đơn cũ không còn áp dụng cho cổng tự động tương thích ba mạng thống nhất ở trên.
<!-- unified-current:end -->

Trang "Root lần đầu" của `0.3.3-r8` thêm mục "Tải firmware mẫu máy tương ứng". Sau khi nhận diện một thiết bị sẽ tự chọn đúng mẫu phần cứng của nó, đồng thời cập nhật tên file, liên kết trình duyệt và kiểm chứng nhập; trước khi bắt đầu tải hay chuẩn bị Root hãy đối chiếu lại mẫu máy USB. Khi chưa nhận diện, nhiều thiết bị hay mẫu máy xung đột thì dừng, không quay về Q10. Đổi mẫu máy sẽ xóa lựa chọn image cũ và đường dẫn nhập. Khi chưa kết nối điện thoại có thể chọn rõ mẫu máy để chuẩn bị offline. Mã nguồn hiện tại và build `0.5.0-r11` đã nối phần chuẩn bị Root tự động và flash theo giai đoạn cho Q10, Classic (Q20), Passport (Q30). Hãy chọn firmware tương ứng theo đúng mẫu phần cứng; lần flash đầu sẽ xóa dữ liệu. Việc build và kiểm chứng offline firmware Windows của ba mẫu đã đạt, lần flash đầu của hướng dẫn mới chưa nghiệm thu trên điện thoại chưa Root; quy trình gốc trên Mac vẫn cần nghiệm thu trên máy thật.

Lần tải firmware của `0.3.3-r9` còn cung cấp "Tải dự phòng (Baidu Netdisk)" và "Sao chép liên kết dự phòng". Khi có mã trích xuất sẽ hiển thị bên cạnh nút, và sao chép cùng liên kết dự phòng. Tải file gốc đầy đủ theo tên file hiển thị của mẫu máy đích, rồi chọn "Kiểm chứng và nhập firmware"; trang chia sẻ không tham gia đo tốc độ tải tự động hay chọn nút tiếp tục ngắt quãng.

Khi khởi động, giao diện desktop theo ngôn ngữ giao diện ưu tiên của hệ thống: môi trường tiếng Trung hoặc không đọc được ngôn ngữ thì hiển thị tiếng Trung, môi trường ngôn ngữ khác hiển thị tiếng Anh. Đổi ngôn ngữ hệ thống rồi khởi động lại ứng dụng là có hiệu lực.

Từ 0.3.3 thêm "Thêm → Nghiên cứu cộng đồng & tiến độ tương thích". Kiểm tra trước và báo cáo xuất gồm bằng chứng cộng đồng khớp chính xác và ảnh chụp cấu hình gọi đến chỉ đọc, không thay thế nghiệm thu cuộc gọi. Engine thẻ đơn cũ đã tạm dừng thao tác tự động trên Passport, nhưng mọi hậu tố Passport đều đã mở qua **Tự động tương thích ba mạng** và **Cài đặt ứng dụng điện thoại** ở phía trên, chi tiết xem [Tự động tương thích ba mạng](AUTO-CARRIERS.md) và [Nghiên cứu cộng đồng](COMMUNITY-RESEARCH.md).

`0.3.3-r3` dùng quy trình mới "Kết nối điện thoại / Trợ giúp kết nối"; tên cổng của ứng dụng r6 đã phát hành trở về trước có thể vẫn là "Kiểm tra thiết bị / Lần đầu sử dụng". Bản Windows EXE, Mac DMG và mã nguồn của bản này dùng chung quy trình mới.

Đây là giao diện desktop cho thiết bị BlackBerry 10, dùng chung quy trình cố định với dòng lệnh. Windows có thể dùng [EXE](WINDOWS-EXE.md) độc lập, macOS có thể dùng `.app` theo [Hướng dẫn DMG](MACOS.md); người dùng không cần cài riêng Python. Cách dùng mã nguồn cần Python 3.14 (kèm Tk) và OpenSSH. Lần chuẩn bị đầu có thể vào từ "Lần đầu sử dụng"; Windows Q10 hỗ trợ chuẩn bị tài liệu, image cá nhân và flash sau khi xác nhận rõ ràng, nhánh này còn có cổng thử nghiệm chuẩn bị gốc và thực thi theo giai đoạn trên macOS 14+ (chưa flash đầu trên máy thật, DMG r5 cũ không có), xem [Hướng dẫn Mac](MACOS.md#mac-có-thể-root-lần-đầu-không). Kết nối cần cấu hình cá nhân của thiết bị tương ứng và mạng dùng được, không cần Codex, công cụ AI khác hay tài khoản đám mây. Q10 hiện tại đã hoàn thành nghiệm thu mạng USB trên Mac, kiểm tra hằng ngày và gọi trên máy thật, phạm vi xem [Hướng dẫn kết nối Mac](MACOS.md).

Khi dùng mã nguồn, từ thư mục phát hành đã giải nén đầy đủ, nhấn đúp `Start-GUI.cmd`, hoặc chạy `python tools/gui.py`. Hãy giữ nguyên cả thư mục; không được chỉ sao chép script giao diện. Khi kiểm chứng gói cài không khớp, hãy quay về gói phát hành đầy đủ, khách hàng không thể bỏ qua bước kiểm tra bằng cách tạo lại danh sách.

"Thêm → Vị trí lưu trữ & dọn dẹp đĩa" có thể chọn thư mục dùng cho lần tải và chuẩn bị sau này, và chọn dọn cache theo mục đích, kích thước. Không chọn cũng không ảnh hưởng kết nối, cài đặt hay flash. Giải thích xem [Dọn dẹp đĩa](DISK-CLEANUP.md).

## Gợi ý kết nối trên Mac

Thẻ kết nối trên màn hình chính của Mac cung cấp các bước ngắn về cắm dây, mở khóa, cấu hình cá nhân/khôi phục và cổng "Hướng dẫn kết nối Mac"; hướng dẫn đi kèm ứng dụng, không cần mạng. Thao tác cụ thể cho ba trường hợp chưa Root, đã Root nhưng không có file, đã Root và có tài liệu cá nhân xem [Hướng dẫn Mac](MACOS.md). Khi không có file Windows cũ, có thể ủy quyền độc lập cho Mac trong terminal Root hợp lệ đã có, `PAIR` sẽ thêm bền vững khóa công khai của điện thoại; không có tài liệu và không có terminal Root hợp lệ thì không kết nối trực tiếp được. Ứng dụng không tự đổi IP, cài Link cũ hay hạ kiểm chứng host.

Các gợi ý giao diện và bản sửa hướng dẫn lần đầu này thuộc mã nguồn kho hiện tại; DMG `0.3.2-r5` đã phát hành chưa gồm các thay đổi này. Màn hình chính của r5 đã kiểm thử trên máy thật và dùng được, nhưng bước phát hiện Root bằng Python `-c` của hướng dẫn lần đầu sẽ bị chính sách của một số điện thoại từ chối và báo sai vấn đề kết nối, thông tin USB cũng có thể chưa hiển thị. Đừng coi kiểm thử mã nguồn tương đương nghiệm thu DMG mới.

## 1. Kết nối và kiểm tra trước

"Kiểm tra chi tiết" sẽ xếp mục chờ xử lý lên trước, có thể tích "Chỉ xem mục chờ xử lý". Trước khi cài, trạng thái từng mục hiển thị **giá trị hiện tại, giá trị yêu cầu, lý do và đề xuất bước tiếp theo** của chính sách thoại, crypto provider, tiến trình IMS, VPN đang hoạt động và mục cấu hình ghi đè; chọn một dòng có thể đọc giải thích đầy đủ bên dưới. Đọc thất bại và chưa thực hiện hiển thị riêng, không coi chưa biết thành 0 hay bình thường; một mục đọc thất bại vẫn giữ các số đọc thành công khác.

Khi gặp vấn đề có thể nhấn "Sao chép tóm tắt gỡ lỗi" gửi cho người bảo trì, hoặc "Xuất báo cáo kiểm tra" để giữ JSON. Tóm tắt gồm bản sửa phần mềm, biến thể thiết bị, thời gian kiểm tra, quyền thao tác và chi tiết số B/C, không gồm khóa, định danh điện thoại hay văn bản gốc của cấu hình. Cửa sổ chi tiết luôn hiển thị ảnh chụp lúc mở, sau khi kiểm tra lại cần mở lại. Khi chưa cài công cụ này sẽ không diễn giải trạng thái không mặc định thành công cụ này đang chạy, cũng không đề xuất gọi dừng khôi phục của công cụ này; nguồn vẫn cần kiểm chứng. Bước kiểm tra khởi động đã đạt hiển thị giải thích đạt.

Mã nguồn hiện tại còn hiển thị thống nhất quan sát cấu hình gọi đến I01–I06 trong chi tiết và tóm tắt gỡ lỗi: trạng thái IMS, mạng truy nhập, VoLTE provisioning, miền thoại kỹ thuật, miền thoại DCA và IR92 preconditions. Giá trị thiếu hay không hợp lệ hiển thị "không biết", các dòng này chỉ giải thích số đọc, không đặt giá trị yêu cầu, không tính là mục chờ xử lý. Miền thoại kỹ thuật và miền thoại DCA thuộc giao diện khác nhau, giá trị không đổi cho nhau được; một giá trị của provisioning hay preconditions cũng không chứng minh gọi đến thành công. Toàn bộ giải thích dùng lại ảnh chụp đã có, không tăng lần đọc, ghi hay tự sửa trên điện thoại. Căn cứ kỹ thuật và phương án chưa dùng xem [Đối chiếu plugin upstream](UPSTREAM-ADDON-COMPARISON.md).

Màn hình chính hiển thị trạng thái kết nối gần nhất, nhà mạng và kết luận kiểm tra; chỉ mục chờ xử lý mới xuất hiện trong danh sách kiểm tra. Nhấn "Kiểm tra chi tiết" để xem toàn bộ kiểm tra. "Thêm" giữ trạng thái dịch vụ, dừng khôi phục, xuất báo cáo, cài đặt kết nối nâng cao và hướng dẫn.

Màn hình chính và hướng dẫn dùng chung component bo góc nhẹ: nút, hộp thả xuống, ô nhập, tab và thanh tiến độ giữ cùng tầng thị giác, đồng thời giữ thao tác bàn phím chuẩn và gợi ý tiêu điểm. Thanh cuộn chỉ hiển thị khi nội dung vượt phạm vi nhìn thấy, tự cập nhật khi co giãn cửa sổ hay nội dung giải thích thay đổi. Theme tích hợp offline, không có phụ thuộc chạy thêm.

Trên trang chính nhấn "Kết nối điện thoại", chương trình tìm kết nối đã có và kiểm tra trạng thái thực tế; khi cần xử lý sẽ mở "Trợ giúp kết nối". Không cần tìm file cấu hình SSH trước. Alias `q10-root` cũ vẫn khớp; cấu hình thủ công nâng cao và alias nằm ở "Thêm → Cài đặt kết nối nâng cao". Máy tính từng kết nối thành công khi mở lại ứng dụng sẽ kiểm tra lại điện thoại hiện tại một lần, không tự cài đặt hay flash.

"Trợ giúp kết nối" có thể chọn trực tiếp cả thư mục flash trước đây, nhận diện đúng một bộ tài liệu đăng nhập và sau khi xác nhận nguồn sẽ tạo cấu hình trên máy; cũng có thể ủy quyền lại qua terminal Root hợp lệ đã có trên điện thoại. Số hiệu, khóa và bước ủy quyền trên điện thoại được giữ sau khi đóng. Khi xác nhận điện thoại chưa Root thì mới vào phần chuẩn bị lần đầu độc lập; kết nối thất bại không có nghĩa chưa Root. Kịch bản đầy đủ xem [Quy trình kết nối](CONNECTION-FLOW.md), điều kiện tiên quyết về quyền xem [Khôi phục kết nối](RECOVER-CONNECTION.md).

Chọn cấu hình nhà mạng hay nhấn "Tùy chỉnh" có thể sửa MCC/MNC, APN dữ liệu và IMS, loại IP, miền, thời gian chờ và tự khởi động, hỗ trợ nhập/xuất JSON. ID hồ sơ và vân tay cấu hình gốc đặt ở trang "Nâng cao". Sau khi nhận diện Q20 / Q30 hay chọn cấu hình chưa thực nghiệm sẽ hiển thị tùy chọn thử nghiệm; thay đổi cấu hình làm kiểm tra trước cũ mất hiệu lực. Chi tiết xem [Hướng dẫn cấu hình](PROFILES.md).

Sau khi kiểm chứng kết nối sẽ tiếp tục kiểm tra, tự nhận diện Q10 / Classic (Q20) / Passport (Q30), kiểm tra OS, Root, hàm băm 4 file gốc, SIM/MCC/MNC, LTE, APN đã chọn, cấu hình gốc, dịch vụ hiện có và trạng thái trước khi cài. Thu gọn chi tiết đã đạt không làm giảm mục kiểm tra hay nới điều kiện.

Kiểm tra trước tải bốn module kiểm tra và yêu cầu cấu hình lên thư mục tạm ngẫu nhiên, chỉ ủy quyền script cần thực thi, xong sẽ dọn các file này; không cài dịch vụ hay ghi đè modem, PPS, APN, VPN. Mất kết nối có thể để lại thư mục tạm. Kiểm tra trước đầy đủ cần điện thoại đã Root.

Giải thích kết quả:

- Khớp điều kiện tương thích hiện tại: chỉ nói điều kiện kỹ thuật khớp, vẫn cần nhà mạng mở và nghiệm thu cuộc gọi.
- Có điều kiện chưa sẵn sàng: SIM, Root, LTE hay mạng dữ liệu chưa sẵn sàng, xử lý xong thử lại.
- Chưa thực nghiệm tương thích · có thể thử nghiệm: đã bật thử nghiệm và điều kiện kỹ thuật đạt; vẫn phải nghiệm thu gọi từng máy.
- Cần tương thích: SIM không khớp cấu hình, ISIM, cấu hình gốc không khớp hay định dạng danh tính chưa biết, cấm cài đặt.
- Điều kiện kỹ thuật then chốt chưa đạt: xung đột danh tính, phiên bản hay hàm băm gốc không khớp, cấm cài đặt. Công tắc thử nghiệm không thể lách qua.

Khi dịch vụ cũ đang chạy, tính tương thích có thể đạt, nhưng trạng thái trước khi cài sẽ không đạt. Trước khi cập nhật, hãy cúp máy, thực hiện "Dừng và khôi phục", rồi kiểm tra trước lại.

## 2. Quy trình cài đặt cố định

Sau khi kiểm tra đạt sẽ hiện hộp xác nhận và thao tác phù hợp trạng thái hiện tại. Xác nhận đã sao lưu, thẻ này đã mở VoLTE, hiện không có cuộc gọi, rồi nhấn "Cài đặt và kiểm chứng". Dịch vụ có thể khởi động đã có hiển thị "Khởi động và kiểm chứng"; khi cần cập nhật dùng "Thêm → Cài đặt / Cập nhật và kiểm chứng".

Quy trình là: kiểm chứng danh sách cố định → kết nối và tải lên → kiểm tra trước mới nhất → kiểm tra trước lại trên điện thoại → ghi phiên bản cố định → đọc lại toàn bộ file → khởi động → chờ đăng ký theo cấu hình (mặc định 180 giây). Toàn bộ quá trình dùng cùng một bộ mã và quy tắc, giao diện không tạo lệnh vá tạm.

Việc cài đặt đặt tự khởi động theo cấu hình đã chọn; tắt rồi vẫn khởi động thủ công được. Quan sát đăng ký mặc định 180 giây, có thể sửa trong trình soạn thảo. Lần khởi động đầu có thể tải lại mạng vô tuyến trong chốc lát. Giữ kết nối, đừng đổi thẻ, quay số hay chạy đồng thời công cụ cài khác; trong lúc thao tác sẽ khóa kết nối, cấu hình và nút.

"Đăng ký IMS đạt" chưa phải nghiệm thu cuộc gọi xong. Phải dùng trình quay số hệ thống kiểm chứng gọi đến, gọi đi, âm thanh hai chiều, toàn trình 4G, rời máy tính và kiểm tra lại sau khi khởi động lại bình thường. Công cụ không tự quay số. Quan sát quá hạn chỉ đánh dấu "đăng ký chờ xác nhận", không cài lại hay tự kết luận thành công.

**Giải thích thời gian chờ khởi động lại sau khi cài đặt xong:** Thực nghiệm khởi động lại bình thường trên Q10 v0.3.2 ngày 2026-10-28, từ lúc hệ thống khởi động tới khi đăng ký IMS tổng cộng khoảng **3 phút 48 giây**; trong đó BB10 và Root khởi động khoảng **3 phút**, từ lúc Root sẵn sàng tới khi đăng ký IMS khoảng **45 giây** (thực đo 44,7 giây). **45 giây không phải tổng thời gian bật máy.** Đây là bản ghi trên một máy ở Bắc Kinh dùng Unicom, thời gian thực tế tùy theo máy và trạng thái mạng. Khi thấy thông báo desktop, 4G hay Root thành công, hãy tiếp tục chờ đăng ký IMS đạt rồi mới thử gọi. Hãy ưu tiên khởi động lại bình thường từ menu nguồn trên điện thoại; nguyên nhân một lần màn hình đen trước đây do lệnh máy tính kích hoạt vẫn chưa xác định. Màn hình chính chỉ hiển thị nhắc nghiệm thu cuộc gọi ngắn, thời gian chi tiết giữ trong hướng dẫn này.

## 3. Khôi phục và gián đoạn

"Thêm → Dừng và khôi phục" tắt tự khởi động, dừng dịch vụ của dự án này, đồng thời đọc lại chính sách gốc và dọn trạng thái. Chỉ khôi phục cấu hình thuộc về dự án này; sửa đổi bên ngoài hay xung đột quyền sở hữu sẽ chặn xử lý tiếp.

Sau khi mất kết nối, hãy kiểm tra trước lại và xem trạng thái. Việc cài đặt bị gián đoạn sẽ giữ `install-transaction.json` hoặc thể hiện thành thư mục chưa đầy đủ; cấm ghi đè mù, xóa bản ghi khôi phục hay flash lại. Phiên bản hiện tại sẽ nhận diện và chặn ghi lặp, nhưng chưa cung cấp tự sửa ở điểm gián đoạn bất kỳ. Cần người bảo trì xử lý thủ công theo bản ghi cài đặt riêng.

Qua "Trợ giúp kết nối → Điện thoại chưa Root, hoặc chưa chắc chắn" có thể mở phần chuẩn bị Root lần đầu sau khi xác nhận rõ trạng thái. Lần chuẩn bị đầu tích hợp chuẩn bị Root Q10 trên Windows và flash sau khi xác nhận, cùng chuẩn bị gốc thử nghiệm và thực thi theo giai đoạn trên macOS 14+ (chưa flash đầu trên máy thật); việc flash sẽ xóa dữ liệu điện thoại, không dùng nó để sửa vấn đề khóa của máy đã Root. Ranh giới thực tế của mẫu máy khác và lần flash đầu trên Mac xem [Lần đầu sử dụng](FIRST-RUN.md).

## 4. Báo cáo và phạm vi tương thích

"Thêm → Xuất báo cáo kiểm tra" chỉ lưu mục kiểm tra được phép, kết quả và mẫu máy/hệ thống/MCC/MNC, không gồm IMSI đầy đủ, IMEI, ICCID, PIN, số điện thoại, khóa SSH, địa chỉ host hay nhật ký SIP gốc. Công cụ không tự tải báo cáo lên. Mã lỗi nội bộ giữ trong báo cáo, màn hình chính hiển thị đề xuất xử lý.

Bản chẩn đoán nội bộ `0.3.3-r4` bổ sung nhận diện `ctlte`, và trong "Kiểm tra chi tiết" và báo cáo hiển thị riêng APN và template có khớp không, dữ liệu có thực sự kết nối không, trước khi cài những cấu hình nào không khớp điều kiện mặc định. Tên APN chỉ cho phép tên cố định công khai, giá trị khác hiển thị "khác", không xuất văn bản gốc. Hồ sơ tùy chỉnh đã có không tự thêm APN mới; có thể chọn lại template Telecom hoặc đối chiếu danh sách tùy chỉnh. Cấu hình không mặc định có thể đến từ cài đặt điện thoại hay công cụ khác, không được kết luận thẳng là hỏng; kiểm tra trước không xóa cấu hình hay sửa APN. Khi kiểm thử, hãy kiểm tra và xuất báo cáo trước, khi điện thoại không lên mạng di động được thì đừng bỏ qua điều kiện cài đặt. Báo cáo cũ không có các mục chi tiết này, không thể từ một giá trị `false` riêng lẻ mà suy ra nguyên nhân.

(Dưới đây là hành vi lịch sử của engine kiểm tra trước thẻ đơn cũ) Trong engine thẻ đơn cũ, Q20 hiển thị "Chưa thực nghiệm tương thích · có thể thử nghiệm", Passport hiển thị "Chính sách khôi phục chờ kiểm chứng" và được màn hình chính dẫn thẳng tới "Tự động tương thích ba mạng". Khi điều kiện kỹ thuật không khớp vẫn cấm cài đặt. Báo cáo gồm cấu hình đã chọn và vân tay file, tiện cho phản hồi; đừng điền thông tin cá nhân vào tên tùy chỉnh. Trạng thái thực nghiệm mới nhất của từng mẫu xem [ma trận tương thích](../materials/compatibility-matrix.json) và [Giải thích tương thích](COMPATIBILITY.md). Q20 / Q30 không được flash image Root của Q10.

Tác giả cộng đồng bổ sung phản hồi về animation khởi động của thẻ tự khởi động: tổ hợp mẫu máy/nhà mạng chưa nghiệm thu phải tắt tự khởi động ở "Tùy chỉnh → Tùy chọn vận hành" rồi kiểm tra lại. Desktop, CLI và phía điện thoại đều giới hạn ở khởi động thủ công; baseline Q10 đã nghiệm thu giữ nguyên hành vi cũ.
