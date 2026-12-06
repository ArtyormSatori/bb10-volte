# Ứng dụng gốc trên điện thoại: cài đặt và sử dụng

**Tiếng Việt** | [简体中文](MOBILE-INSTALL.zh.md) | [English](MOBILE-INSTALL.en.md)

Khi cài đặt hay bật VoLTE, nếu phát hiện mạng di động đang tắt, bấm "tiếp tục bật VoLTE" sẽ thử tự bật mạng di động trước. Chương trình xác nhận đã ON và đối chiếu lại SIM rồi tiếp tục nhiệm vụ gốc; bản sao lưu đã hoàn tất được giữ lại. Khi hệ thống từ chối, hết thời gian hay trạng thái không rõ, hãy kiểm tra cài đặt mạng di động và chế độ máy bay rồi tiếp tục. Tự bật chỉ chạy kèm thao tác kích hoạt tường minh, làm mới trạng thái và nền lúc khởi động không tự bật mạng. Bản này nghiệm thu trên máy thật đang chờ kiểm tra.

Bản phát hành hiện tại: desktop r42 / bản điện thoại 0.1.0.43, dùng giao thức quản lý 2. Tất cả hậu tố thư mục của bốn dòng máy đều mở lối vào ba mạng, đã kiểm tra thực tế và chưa biết ghi riêng. Gồm tùy chọn [ủy quyền máy tính trong điện thoại](COMPUTER-PAIRING.md), hướng dẫn đổi thẻ và nhắc trạng thái SMS Telecom. Kết quả kiểm tra thực tế lịch sử của từng máy không thay thế nghiệm thu toàn bộ gói của bản này; xem chi tiết [bản ghi phát hành](RELEASE-r42.md). Lối vào tải xuống xem [desktop installer](https://bb10-volte.octoooo.com/mobile-installer.html) và [BAR thủ công](https://bb10-volte.octoooo.com/mobile-manual.html).

Bản này thêm sáng màn hình tối đa 10 phút ở foreground, dừng làm mới giao diện ở nền, giảm tần suất kiểm tra/ghi đĩa sau khi kết nối ổn định, mặc định chỉ LTE và lối vào khôi phục chế độ mạng gốc, cùng nhắc cần xử lý chỉ gửi cho kết quả rõ ràng. Tiêu thụ điện chờ thực tế, gọi/SMS chỉ LTE và thông báo vẫn chờ nghiệm thu trên máy thật; xem chi tiết [hành vi và phạm vi kiểm chứng](MOBILE-LIFECYCLE-2026-11-08.md).

Bản này sẽ kiểm tra trạng thái bận còn sót của SMS trong lần khởi động bình thường đã kiểm chứng của Passport, xác nhận dịch vụ SMS rảnh rồi mới xử lý. Nếu vẫn hiển thị "đang chờ dịch vụ SMS rảnh", hãy xuất báo cáo, đừng gửi lại SMS đã đến hay khởi động lại liên tục. Vấn đề trạng thái gửi Telecom vẫn giữ riêng.
Trang này đồng thời mô tả tương tác mã nguồn tiếp theo chưa phát hành: kiểm tra cuộc gọi là tùy chọn, sau khi khởi động lại hàng ngày không cần mở ứng dụng. Gói 0.1.0.43 đã phát hành vẫn dùng lời nhắc cũ; cơ chế tự khởi động nền không thay đổi vì lần điều chỉnh giao diện này.

**Tuyến khuyên dùng: Root sẵn sàng → BAR gốc → dịch vụ cài hệ thống BB10 đăng ký → sao lưu và bật trong điện thoại.** Installer trên máy và hỗ trợ bằng máy tính là các lối vào cài lần đầu khác nhau của cùng một ứng dụng gốc; cài biểu tượng không bằng bật dịch vụ. Bản này gồm bản sửa proxy CTNET Telecom, phiên bản và phạm vi kiểm tra thực tế từng thiết bị xem [bản ghi nghiệm thu](MOBILE-VALIDATION.md).

Nghiệm thu tập trung dùng [danh sách kiểm tra nghiệm thu thủ công một lần](MOBILE-MANUAL-ACCEPTANCE.md). Nhiệm vụ hiện có xử lý trước theo lời nhắc; khởi động lại bình thường và chờ tới thông báo Root thành công của hệ thống, rồi mở ứng dụng và kiểm tra nhiệm vụ gốc, không cần bật hay cập nhật lặp. v8 đã được chủ máy kiểm chứng tự hoàn tất nhiệm vụ dừng cũ và cập nhật r16→r17; bản ghi nghiệm thu cuộc gọi của v10 đã kiểm chứng đóng mở lại vẫn giữ.

## Xác định dùng đường nào trước

| Trạng thái điện thoại | Bắt đầu từ đâu | Có thể hoàn toàn không cắm máy tính không |
| --- | --- | --- |
| Đã Root, đã có installer BAR trên máy dùng được | Trình duyệt điện thoại tải BAR, dùng installer hiện có mở | Có tuyến trên máy; vẫn phải kiểm chứng môi trường Root đó, phiên bản cài cuối và quyền |
| Đã Root, không có installer BAR trên máy dùng được | Dùng desktop r42 "thêm → cài ứng dụng điện thoại" dẫn một lần | Lần đầu cần máy tính; sau khi cài thì bấm quản lý trong điện thoại |
| Đã có terminal Root hợp lệ, installer trên máy AutoRoot v4 | Tùy chọn bootstrap ZIP và lệnh tương ứng phiên bản trong gói | Giữ tuyến terminal; mỗi phiên bản mục tiêu phải kiểm chứng độc lập, không yêu cầu người dùng thông thường gõ lệnh tay |
| Gốc chưa Root | Dùng quy trình Root lần đầu và cài đặt hiện có trên Windows/Mac | Hiện không thể hoàn tất từ con số không trên điện thoại |
| AutoRoot v2/v3 hay Root khác | Kiểm chứng riêng helper local, cài BAR và quyền khởi động | Không áp dụng kết luận của v4; hỗ trợ engine v2 trên Q20 không bằng bootstrap trên máy đã kiểm chứng |

Tác giả AutoRoot v4 đã giải thích unsigned BAR và helper quyền local; điều này không có nghĩa mọi hệ thống "đã Root" đều có cùng môi trường. Xem [giải thích của tác giả](https://bb10.root.sx/blog/autoroot-v4). Ứng dụng không tải xuống hay chạy lỗ hổng Root, không flash máy, cũng không sửa PathTrust toàn cục.

**Người dùng không muốn nhập lệnh**: khi đã có installer BAR trên máy thì bấm trực tiếp để cài; khi không có thì dùng desktop "thêm → cài ứng dụng điện thoại", nó dùng BAR tích hợp và đã kiểm chứng. Thử nghiệm Android APK gọi Root helper trên Q20 xuất hiện khởi động lại kernel, tuyến đó đã dừng; ZIP thông thường không phải installer gốc có thể bấm.

## Lần đầu cài ứng dụng

1. Lấy BAR và thông tin kiểm chứng của mục tiêu **0.1.0.43** từ cùng lần giao candidate hay HTTPS Release chính thức của dự án. Khi đã có BAR Installer thì dùng nó mở; xác nhận cài hệ thống do bạn hoàn tất.
2. Khi không có installer BAR trên máy, kết nối điện thoại đã Root, trên desktop r42 chọn "thêm → cài ứng dụng điện thoại", kiểm tra máy và xác nhận; desktop dùng BAR tích hợp, đối chiếu gói đầy đủ, danh tính ứng dụng, kết quả cài và file. Khi kết quả không rõ thì tra cứu nhiệm vụ gốc, không gửi lặp. Người dùng quen terminal Root cũng có thể dùng `INSTALL.txt` của bootstrap ZIP cùng phiên bản.
3. Cài thành công cần SUD success cuối của cùng nhiệm vụ và phiên bản ứng dụng đăng ký thực tế 0.1.0.43; biểu tượng cũ hay chỉ nhắc completed không đủ chứng minh thành công.
4. Mở khóa bình thường, chấp nhận quyền hệ thống, mở ứng dụng đối chiếu phiên bản; lần đầu không có bộ nhớ đệm thì bấm kiểm tra. Khi lối vào Root không dùng được thì khôi phục theo cách gốc, không vòng qua quyền hệ thống hay khóa màn hình.

Nguồn đáng tin của lần tải đầu rất quan trọng. Khóa công khai đi kèm trong BAR chỉ bảo vệ thành phần tiếp theo, không thể tự chứng minh BAR này đến từ dự án. Trang phát hành phải đồng thời công bố SHA-256 và vân tay khóa công khai phát hành cố định; bootstrap ZIP, BAR, ZIP thành phần chạy không được dùng lẫn.

## Quy trình kích hoạt đơn giản nhất

**Khi có bản cài cũ hay nhiệm vụ khôi phục thì kiểm tra trước.** Xử lý nhiệm vụ gốc theo lời nhắc trên trang chính, không thể dùng nhiệm vụ mới ghi đè. Nhiệm vụ nhiều giai đoạn cũ nếu thiếu bảo vệ an toàn phiên bản mới, ứng dụng sẽ giữ hiện trường và nhắc xuất chẩn đoán, không tự chạy tiếp. Sau khi service cũ được hỗ trợ dừng, khôi phục và khởi động lại bình thường, nút chính cung cấp "cập nhật dịch vụ điện thoại"; dùng tải trọng tích hợp trong BAR cập nhật lên r42, không cần chọn thêm ZIP cùng phiên bản. r42 gồm bản sửa proxy cho cấu hình Telecom cụ thể. Chỉ điện thoại thực sự chưa cài dịch vụ mới thực hiện lần "bật" đầu dưới đây.

1. Chọn vị trí sao lưu. Khi có thẻ SD đã gắn thì ưu tiên dùng thẻ SD; khi không có thì có thể dùng Documents trong điện thoại. Bản trong không phòng được mất toàn bộ máy hay hỏng bộ nhớ, sau đó nên lưu thêm một bản khác.
2. Bấm **bật VoLTE**. Chương trình kiểm tra lại thiết bị/file gốc/SIM hiện tại/trạng thái cuộc gọi rảnh, lưu bản gốc, rồi xuất bản sao lưu và đọc lại từng file để kiểm chứng. Sao lưu lỗi thì không kích hoạt. Trong lúc gửi và kiểm chứng hiển thị nhắc chờ và chặn thao tác lặp; nhiệm vụ chạy nền trên điện thoại, sau khi đóng mở lại có thể tra cứu thủ công cùng nhiệm vụ.
3. Dùng menu nguồn **khởi động lại bình thường** theo lời nhắc. Service tự động đã bật sẽ khởi động theo máy, mạng sẵn sàng có thể mất khoảng 3–5 phút; khi đã có nhiệm vụ chưa xong thì vẫn phải mở ứng dụng kiểm tra và tiếp tục theo lời nhắc. Khi cần mở, chờ trước thông báo Root thành công của hệ thống; khi biểu tượng không phản hồi thì đừng bấm liên tục. Khi chính sách mạng của Passport thay đổi có thể cần thêm một lần khởi động lại bình thường, giao diện sẽ giải thích riêng.
4. Sau khi dịch vụ kết nối là có thể dùng trình quay số hệ thống nghe/gọi. Kiểm tra và ghi cuộc gọi là **tùy chọn**: có thể xác nhận trong lúc dùng thực tế gọi đi, gọi đến, âm thanh hai chiều và LTE trong lúc gọi, rồi chọn ghi lại. Ứng dụng không quay số thay; đăng ký IMS thành công không bằng cuộc gọi thực tế đã kiểm chứng. Nghiệm thu thiết bị chính thức có thể dùng riêng [danh sách kiểm tra nghiệm thu thủ công](MOBILE-MANUAL-ACCEPTANCE.md).
5. Khả năng SMS kiểm tra riêng. Bản ghi cuộc gọi tùy chọn chỉ có hiệu lực cho lần khởi động, SIM và tải trọng dịch vụ hiện tại; sau khi khởi động lại, đổi thẻ hay tải trọng thay đổi, bản ghi cũ không đại diện cho môi trường hiện tại đã kiểm chứng, nhưng không ảnh hưởng tiếp tục sử dụng.

Sau này đổi thẻ thì tắt máy trước rồi đổi, khởi động bình thường là tự chọn nhà mạng đã hỗ trợ. Quản lý hàng ngày không cần USB, SSH, desktop thường trú hay máy tính online.

Bản này tích hợp [popup kết nối thành công và thông báo BlackBerry Hub](MOBILE-CONNECTION-NOTIFICATION.md): service nền mỗi lần khởi động, sau khi lần đầu xác nhận SIM hiện tại đã đăng ký thì nhắc một lần, không cần mở ứng dụng. Service hiện có cần nâng cấp theo quy trình cập nhật; kiểm thử thông báo độc lập của SQW100-1 đã được chủ máy xác nhận, tự kích hoạt khi khởi động đầy đủ vẫn chờ nghiệm thu.

Sau khi cài lần đầu hay nâng cấp, nếu không có bộ nhớ đệm, trang chính sẽ mời bạn kiểm tra thủ công một lần. Sau đó mở bình thường, quay lại foreground hay mở khóa thì hiển thị trước kết quả lần trước, không tự phát hiện; khi có nhiệm vụ chưa xong với danh tính rõ ràng thì sẽ tự đối chiếu một lần ở foreground. Sau khi khởi động lại hàng ngày không cần mở ứng dụng; khi cần xác nhận trạng thái thời gian thực hay quản lý dịch vụ thì mở và kiểm tra. Trạng thái cũ không thể ủy quyền trực tiếp thay đổi, khi lưu bản ghi cuộc gọi tùy chọn cũng sẽ kiểm tra lại SIM, lần khởi động và IMS hiện tại. Ứng dụng kiểm tra hết thời gian khi 150 giây không có tiến độ kiểm chứng thực tế, toàn bộ yêu cầu giới hạn 15 phút; các timeout lệnh tầng dưới độc lập khác không đổi.

## Cập nhật, dừng, khôi phục

- **Cập nhật phiên bản tích hợp trong ứng dụng**: sau khi service cũ hoàn tất dừng khôi phục, có thể áp dụng trực tiếp tải trọng đã ký tích hợp trong BAR hiện tại. Lối vào này dùng cho bản cài cũ tiếp quản, không cần tải lại ZIP cùng phiên bản.
- **Cập nhật thành phần chạy**: trang nâng cao kiểm tra online, hoặc chọn `-update.zip` phiên bản cao hơn đã phát hành chính thức. ZIP cùng phiên bản hay phiên bản cũ không dùng cho cập nhật thông thường. Tải xuống chịu giới hạn kích thước, chứng chỉ HTTPS và tên miền; trong Root kiểm chứng chữ ký riêng và tạo snapshot riêng. Nhà phát hành chưa biết, file thay đổi hay đường dẫn bất thường sẽ bị từ chối.
- **Cập nhật giao diện ứng dụng**: cài BAR phiên bản mới cùng App ID/author ID. ZIP thành phần không thay giao diện C++/QML. Giữ danh tính ứng dụng gốc là tiền đề cho nâng cấp ghi đè và giữ cài đặt ứng dụng.
- **Tiếp quản engine cũ trên desktop**: khi tải trọng cũ được hỗ trợ cập nhật lên r42, phải dừng trước, chờ khôi phục, khởi động lại bình thường, rồi dùng ứng dụng mới cập nhật lên giao thức quản lý 2; từng điểm bắt đầu nghiệm thu riêng. Hãy dùng đầu quản lý desktop r42; desktop cũ không thể quản lý tải trọng mới chưa biết. Desktop mới và điện thoại dùng chung khóa và bản ghi giao dịch phía thiết bị, không thể ghi đồng thời; không thể cam kết chặn được tiến trình cũ đã qua kiểm chứng cũ.
- **Rollback**: theo lời nhắc thỏa điều kiện dừng và khởi động lại bình thường cần thiết, dùng bản lưu trữ rollback service hay thành phần quản lý của lần cập nhật trước; không thể chọn file tùy ý làm bản gốc. Để bảo vệ nhiệm vụ, thành phần quản lý có thể giữ phiên bản mới, thành phần quản lý cũ không rollback an toàn được sẽ bị từ chối. Nếu engine cũ chỉ nhận biên nhận desktop thật, mà lần này chỉ có bản sao lưu điện thoại, rollback sẽ từ chối, không giả mạo nguồn desktop.
- **Gỡ cài đặt đầy đủ dịch vụ**: chọn gỡ trong ứng dụng. Dừng trước, khôi phục, khởi động lại bình thường, rồi tiếp tục kiểm chứng và gỡ tải trọng và lối vào khởi động mà dự án sở hữu; theo lời nhắc khởi động lại bình thường lần nữa, kiểm chứng trạng thái gốc. Bản sao lưu gốc và chẩn đoán vẫn giữ. Cuối cùng có thể gỡ biểu tượng ứng dụng trong hệ thống.
- **Xóa trực tiếp biểu tượng** không gỡ service nền. File chưa biết, thay đổi của bên thứ ba, giao dịch khôi phục chưa kết thúc sẽ chặn dọn dẹp; không xóa rộng thư mục.

Sao lưu và báo cáo lưu trong `BB10-VoLTE/<ID thao tác ngẫu nhiên>/` của bộ nhớ đã chọn. **Bản sao lưu gốc dùng để khôi phục, đừng tải lên công khai.** "Báo cáo chẩn đoán" và "báo cáo tương thích" chỉ gồm trường trong allowlist, không gồm IMSI, ICCID, IMEI, số điện thoại, digest SIM hay nhật ký gốc. Vị trí xuất giữ trong giao diện.

## Thiết bị nào dùng được

Lối vào thư mục của Q10 SQN100-1～5, Q20 SQC100-1～5, Passport SQW100-1～4, P'9983 SQK100-1～2 đều đã mở. Danh tính SQW100-2 vẫn chờ kiểm chứng; lối vào tồn tại không đại diện cho mẫu sản xuất đã xác nhận. Đã kiểm tra thực tế, chưa kiểm tra và lỗi lịch sử đều cho phép thử, phạm vi chi tiết xem [bảng thích ứng máy đầy đủ](COMPATIBILITY.md).

Chạy vẫn cần Root hợp lệ, OS `10.3.3.3216`, file gốc khớp, USIM không ISIM, nhà mạng đã mở và bản sao lưu có thể khôi phục. Mẫu mạng thuộc về hiện có là Mobile `460-00/07`, Unicom `460-01`, Telecom `460-11`. Không chặn theo trạng thái kiểm tra thực tế hay mô tả băng tần, nhưng phần mềm không thể thêm băng tần phần cứng không có. Công thức firmware của Root lần đầu đối chiếu độc lập, SQK100-2 chưa có công thức flash đầu.

Các hậu tố đã thống nhất vào tuyến tự động trên trang chính, trang nâng cao không còn cung cấp menu thử nghiệm hậu tố cũ. Cấu hình chung cũ và cơ chế khôi phục của bản cài thử nghiệm hiện có giữ lại; người dùng mới kiểm tra, sao lưu và bật theo trang chính là đủ.

### Ranh giới khôi phục của tuyến thử nghiệm

"Xuất sao lưu bản gốc → kích hoạt → cập nhật/rollback/gỡ cài đặt đầy đủ" ở trên là quy trình **giao thức 2 tự động**, không áp trực tiếp cho tuyến thử nghiệm cũ. Thử nghiệm thông thường lịch sử không dùng sửa đổi attach Telecom, khôi phục của nó dựa vào journal PPS lưu mỗi lần khởi động, không thể tuyên bố đã lấy được biên nhận xuất bản gốc tự động của giao thức 2. Cần chuẩn bị riêng dữ liệu cá nhân; bản ghi kiểm tra thử nghiệm đã xuất mang `last_checked_not_live`, chỉ là lần kiểm tra trước, không phải trạng thái thời gian thực hay nghiệm thu cuộc gọi.

- **Dừng thử nghiệm**: tắt dấu tự khởi động thử nghiệm cũ và chờ khôi phục, không chỉ gửi yêu cầu dừng.
- **Cập nhật thử nghiệm**: phải dừng và khôi phục trước, không có giao dịch cài treo, rồi mới dùng quy trình cập nhật engine cũ hiện có. install-transaction bị gián đoạn giữ lại, không thể thử lại mù hay xóa bản ghi.
- **Gỡ mục khởi động thử nghiệm**: gọi tuyến cũ gỡ lối vào khởi động, giữ tải trọng riêng và bản sao lưu; điều này không bằng gỡ file đầy đủ của giao thức 2 tự động.
- **Không có rollback thử nghiệm mới**: không thể áp nút rollback của giao thức 2 tự động hay cam kết biên nhận bản gốc cho bản cài thử nghiệm. Bản thân chẩn đoán chỉ đọc lịch sử không có ủy quyền ghi.

Thiết bị chưa nhận diện cũng có thể tạo báo cáo tương thích một phần; thiếu một thuộc tính không khiến mọi sự thật đều mất. Thêm máy cần file gốc tương ứng, lối vào Root, băng tần vô tuyến/ABI, khôi phục và bằng chứng gọi thực tế. Chỉ mở rộng tên máy hay hủy ngưỡng hash không thể thêm hỗ trợ đáng tin.

Desktop r42 và điện thoại dùng chung quyền truy cập máy và thư mục đã kiểm tra thực tế; kiểm chứng offline không tính là nghiệm thu trên máy thật mới của bản điện thoại. Quy trình build và phát hành xem [build và phát hành trên điện thoại](MOBILE-RELEASE.md), chi tiết tương tác xem [hợp đồng giao diện](MOBILE-UX.md).
