# Điện thoại 0.1.0.19 / desktop r21: danh sách kiểm tra nghiệm thu thủ công

Candidate tích hợp vòng này là điện thoại 0.1.0.19, desktop và service nền r21. Kết quả kiểm tra thực tế của phiên bản cũ và candidate này ghi riêng; cuộc gọi SMS trên Q10 đã có của v18/r18, kết quả lên mạng Telecom trên Passport của r21 không tự thay thế nghiệm thu toàn bộ gói của candidate này hay tổ hợp khác. Chủ máy đã chấp nhận một lần khởi động lại do đánh thức đơn lẻ từng xảy ra trên Passport, giữ sự thật lịch sử, không tuyên bố nguyên nhân gốc đã sửa.

Dùng BAR, desktop và hash dịch vụ cuối của lần này ghi từng kết quả; không thay nghiệm thu trên máy thật bằng build hay đăng ký IMS. Chủ máy đã phê duyệt vòng này không thêm kiểm tra lại trên máy thật, mục chưa kiểm tra vẫn ghi là chưa kiểm tra. Chủ máy đã chấp nhận lần khởi động lại do đánh thức đơn lẻ trước đây trên Passport, giữ sự thật lịch sử mà không tuyên bố nguyên nhân gốc đã sửa. Lần khởi động lại kernel do dẫn Android APK trên Q20 là sự kiện khác, tuyến dẫn đó đã ngừng dùng, không kiểm tra lại nữa.

Trước khi Root thành công hệ thống có thể từ chối khởi động ứng dụng; đừng bấm lặp biểu tượng để tạo ra lỗi. Chỉ kiểm chứng lời nhắc chờ khi helper trễ sau khi ứng dụng đã khởi động được. Quyền hệ thống trên điện thoại và khởi động lại bình thường qua menu vẫn do chủ máy thao tác.

Danh sách này không chạy lại thăm dò tự động như chữ ký hỏng, giới hạn ZIP, giải phóng khóa QNX. Trọng tâm là phiên bản cài thực tế, quyền hệ thống, nối tiếp nhiệm vụ hiện có và thao tác đầy đủ mà người dùng thấy được. Mỗi mục ghi "pass / fail / chưa kiểm tra", đừng dùng bản ghi phiên bản cũ điền kết quả phiên bản mới.

Vòng một, hai nhắm vào quy trình **giao thức 2 tự động** của ba máy cơ sở. 23 tùy chọn của tuyến thử nghiệm cũ và phạm vi khôi phục xem đoạn độc lập bên dưới, không áp biên nhận xuất bản gốc tự động hay cam kết gỡ cài đặt đầy đủ cho trial.

## Xác nhận điểm bắt đầu của vòng này trước

- Gói mục tiêu: điện thoại **0.1.0.19**, desktop **0.5.0-r21**, service nền **r21**, giao thức quản lý **2**; đối chiếu SHA256SUMS và báo cáo đọc lại sản phẩm của cùng lần giao candidate.
- Điền từng máy mẫu chính xác, OS, Root, nhà mạng SIM, phiên bản dịch vụ hiện có và trạng thái bắt đầu; không sao chép kết quả máy này sang máy khác. Bản sao lưu gốc giữ lại và không công khai.
- Nhiệm vụ hiện có kiểm tra bản ghi gốc trước, chỉ tiếp tục khi giao diện cho phép và an toàn; không có nhiệm vụ thì bắt đầu từ trạng thái thực tế, không gửi lại thao tác lịch sử. Quyền thư mục chạy của v12 đã sửa đã kiểm chứng trên hai lần cài mới hoàn toàn, máy mới vẫn phải đối chiếu.
- Lịch sử rớt cuộc gọi và timeout khởi động giữ trong bản ghi nghiệm thu, lần pass mới chỉ bao phủ thiết bị, SIM và cửa sổ thao tác của vòng này, không bằng mọi nguyên nhân gốc lịch sử đã giải quyết.
- Mở khóa bình thường trước, chờ lối vào trên máy khôi phục theo phương án Root gốc. Nếu vẫn không kiểm tra được trạng thái gốc, dừng ở bước này để xử lý; đừng khởi động lại lặp, Root lại hay flash lại. SSH chưa trả về không tự chứng minh Root trên máy đã hỏng.

## Vòng một: cài đặt, tiếp tục nhiệm vụ gốc, bật và gọi điện

| Thứ tự | Thao tác thủ công | Tiêu chí pass / khi nào dừng | Kết quả |
| --- | --- | --- | --- |
| 1 | Dùng r21 "thêm → cài ứng dụng điện thoại", hoặc installer BAR trên máy hiện có. Lần xác nhận hệ thống đầu tiên trên điện thoại do chính mình hoàn tất | **SUD success cuối của cùng nhiệm vụ cài + phiên bản đăng ký thực tế 0.1.0.19 + file cài đầy đủ khớp**. completed, biểu tượng hay phiên bản cũ chạy được đều chưa đủ; khi không rõ chỉ tra cứu nhiệm vụ gốc | Chưa điền |
| 2 | Mở khóa bình thường và chấp nhận quyền ứng dụng lần đầu, mở BB10 VoLTE | Thực sự xuất hiện trang thiết bị và trạng thái; phiên bản giao diện ứng dụng là 0.1.0.19, không có lỗi khởi động/QML. Khi không có bộ nhớ đệm thì nhắc kiểm tra thủ công, bản thân màn hình quyền không tính là UI pass | Chưa điền |
| 3 | Chuyển Trung–Anh, mở trang quản lý, thử cảm ứng, bàn phím/quay lại, cuộn nội dung dài và hủy chọn file | Trang đọc được, thao tác tới được; không ngoại suy kết quả Passport sang màn hình vuông nhỏ Q10/Classic | Chưa điền |
| 4 | Khi có nhiệm vụ khôi phục hiện có thì kiểm tra cùng nhiệm vụ; an toàn và giao diện cho phép thì tiếp tục, nhiệm vụ nhiều giai đoạn cũ thiếu bảo vệ thì giữ hiện trường và xuất chẩn đoán; không có thì ghi điểm bắt đầu thực tế | Nền xác nhận đã qua lần khởi động lại thật theo yêu cầu, trình quản lý cũ không còn chạy, khôi phục đã hoàn tất. Không được gửi lặp để ghi đè nhiệm vụ gốc | Chưa điền |
| 5 | Xác nhận vị trí sao lưu, mở bản xuất đã có; có thẻ SD thì kiểm tra thêm xuất SD | Bản trong rõ ràng ghi là cùng máy; bản xuất đã chọn người dùng thông thường đọc và kiểm chứng được. Không rút thẻ để tạo lỗi không chuẩn bị; không có thẻ SD ghi "chưa kiểm tra", không điền thay | Chưa điền |
| 6 | Trên nút chính "cập nhật dịch vụ điện thoại" hay lối vào cập nhật tích hợp ở trang quản lý, thực hiện di chuyển engine cũ | Dùng tải trọng đã ký có sẵn trong BAR cuối, không cần chọn lại ZIP cùng phiên bản. Bản gốc và biên nhận giữ lại, nhiệm vụ và phiên bản hiện tại hiển thị đúng; ghi nghiệm thu cập nhật lên r21 theo điểm bắt đầu thực tế | Chưa điền |
| 7 | Sau khi gửi nhiệm vụ thì rời ứng dụng, rồi mở lại và kiểm tra thủ công | Nhiệm vụ nền vẫn đang chạy hay đã xong; tra cứu cùng bản ghi, không cài lặp. Thăm dò SPAWN_NEWAPP đã pass không thay thế thao tác UI này | Chưa điền |
| 8 | Khởi động lại bình thường theo lời nhắc, mở khóa, chờ thông báo Root thành công của hệ thống rồi chỉ mở một lần và kiểm tra thủ công (mạng có thể mất khoảng 3–5 phút); khi cần thì bật dịch vụ trước | Lần boot hiện tại, SIM hiện tại, tải trọng nhất quán, trình quản lý và service gốc còn sống, IMS 200 OK, LTE bình thường; chỉ trạng thái cũ "đã cài" hay "đã đăng ký" thì chưa đủ | Chưa điền |
| 9 | Dùng trình quay số hệ thống gọi đi, rồi dùng điện thoại khác gọi đến, mỗi cuộc nối ít nhất 2 phút, sau đó gọi đi thêm một lần nữa | Lần nối đầu, âm thanh hai chiều, LTE / 4G suốt quá trình, bốn mục từng mục pass, rồi mới ghi trong ứng dụng. Ứng dụng không quay số thay; lỗi giữ hiện trường, không dựa vào gọi lại liên tục để viết lại kết quả | Chưa điền |
| 9a | Lưu bốn mục nghiệm thu, chờ phản hồi rồi đóng mở lại; trong lúc kiểm chứng thử quay lại một lần | Trong lúc lưu và kiểm chứng kết quả không được thao tác lặp; mở lại hiển thị bản ghi có dấu "lần kiểm tra trước", và không tự kiểm tra. Gói trả về chưa biết chỉ đối chiếu bản ghi gốc, không lưu lặp hay sửa cài đặt vô tuyến; sau khi đổi thẻ hay khởi động lại thì kiểm tra thủ công trạng thái hiện tại | Chưa điền |
| 10 | Kiểm chứng riêng SMS gửi và nhận, ngắn/dài, Trung/Anh, thông báo; rồi gửi hai tin độc lập cùng nội dung | Nội dung đầy đủ, không mất đoạn, không khử trùng lặp sai, không thông báo lặp; quan sát ít nhất 3 phút. Chỉ đăng ký máy này thẻ này phiên bản này, không kế thừa kết quả SMS r14 | Chưa điền |
| 11 | Đối chiếu số của mình, hiển thị nhà mạng; khởi động lại bình thường rồi kiểm tra lại giọng nói và SMS | Bản ghi cuộc gọi thủ công của boot mới nên hết hiệu lực và yêu cầu kiểm chứng lại. Khi cần chính sách Telecom khởi động lại lần hai thì khởi động lại bình thường theo giao diện, không dùng chế độ máy bay thay thế | Chưa điền |

Máy kiểm tra khác chưa cài dịch vụ, ở bước 4 xác nhận "chưa cài" rồi dùng "kích hoạt VoLTE", vẫn phải xuất và kiểm chứng bản gốc trước. Điện thoại đã cài phải đi theo tuyến cập nhật bản cài hiện có.

## Vòng hai: nâng cấp, khôi phục và cùng tồn tại hai đầu

Lưu trước bản gốc, chẩn đoán công khai và kết quả của vòng một, rồi mới làm các thay đổi trạng thái dưới đây. Khi không có phiên bản chữ ký tiếp theo phù hợp hay thiết bị thứ hai thì ghi "chưa kiểm tra", đừng tạo phiên bản giả, bỏ qua chữ ký hay ép hạ cấp.

| Mục | Thao tác thủ công và tiêu chí pass | Kết quả |
| --- | --- | --- |
| Lối vào cập nhật tích hợp trong ứng dụng | Sau khi service cũ khôi phục thì dùng trực tiếp phiên bản tích hợp để cập nhật; ZIP cùng phiên bản không dùng cho bước này, cập nhật ZIP thông thường yêu cầu phiên bản thành phần cao hơn | Chưa điền |
| Cập nhật offline/online | Hủy chọn file không có tác dụng phụ; ZIP phiên bản cao hơn đáng tin sau khi ký kiểm chứng thì có thể cập nhật theo nhiệm vụ. Khi chưa phát hành phiên bản online thì hiển thị chưa phát hành / lối vào offline; lỗi TLS không vòng qua kiểm chứng chứng chỉ | Chưa điền |
| Kiểm tra và phản hồi nghiệm thu | Mở lại bình thường hiển thị trước bộ nhớ đệm có "lần kiểm tra trước", không tự quay vòng; kiểm tra thủ công ghi thời gian. Chỉ ghi thời gian lưu khi vòng này thẻ này thực sự cần nghiệm thu cuộc gọi, nhắc thành công rõ ràng và không thể lưu lặp; không xóa nghiệm thu hiện có để đo tốc độ | Chưa điền |
| Phản hồi cập nhật và hủy | Khu vực cập nhật hiển thị tại chỗ gói đã chọn và lỗi mạng; sau khi hủy kiểm tra hay tải xuống thì nút khôi phục, nhiệm vụ điện thoại hiện có và lỗi giữ nguyên. Sau khi cập nhật Root đã gửi thì không thể dùng nút hủy mạng để dừng | Chưa điền |
| Thay BAR cùng danh tính | Dùng BAR mới thật thay ứng dụng, đối chiếu kết quả SUD cuối và phiên bản đăng ký; cài đặt ứng dụng, nhiệm vụ gốc, bản sao lưu vẫn truy cập được. ZIP tải trọng xong không đại diện cho nâng cấp BAR | Chưa điền |
| Dừng và bật lại | Dừng, khôi phục, khởi động lại bình thường, tiếp tục cùng nhiệm vụ, xác nhận trạng thái gốc; bật lại rồi đăng ký và gọi lại, không viết hoàn tất dừng thành có thể gọi | Chưa điền |
| Cập nhật và rollback tải trọng | Chỉ dùng bản lưu trữ đã kiểm chứng để rollback dịch vụ hay thành phần quản lý, khôi phục và khởi động lại theo yêu cầu; khi thành phần cũ thiếu bảo vệ nhiệm vụ thì giữ phiên bản mới hoặc từ chối hạ cấp thành phần; khi biên nhận nguồn không khớp thì từ chối rõ ràng, không thể giả mạo nguồn sao lưu desktop | Chưa điền |
| Gỡ cài đặt đầy đủ và cài lại | Tiếp tục theo giai đoạn khởi động lại thật; sau khi gỡ file tự có cần lần khởi động lại cuối để kiểm chứng. Bản gốc giữ lại, file chưa biết không xóa; sau khi xong có thể kích hoạt lại. Xóa biểu tượng ứng dụng không thay thế quy trình này | Chưa điền |
| Desktop r21 ↔ điện thoại | Hai đầu đều nhận biết cùng service r21, trạng thái hiện tại và biên nhận; khi một đầu đang ghi thì đầu kia không được ghi; không ép kill tiến trình trên điện thoại người dùng bình thường để lặp kiểm thử lỗi tự động | Chưa điền |
| r15 → r18 tiếp quản | Khi có thêm mẫu cài r15, dừng khôi phục trước, khởi động lại bình thường, rồi dùng r18/cập nhật điện thoại. Kết quả của điểm bắt đầu khác không thay thế nó | Chưa điền |
| Ranh giới trình quản lý cũ | Tải trọng mới nên khiến đầu cũ r14/r15 từ chối trước khi ghi và hướng dẫn nâng cấp. Không thể cam kết ngắt được tiến trình đã qua kiểm chứng cũ; không khởi động đồng thời nhiệm vụ ghi phiên bản cũ | Chưa điền |
| Đổi thẻ và thiết bị khác | Tắt máy đổi thẻ, SIM hiện tại khớp lại với bản ghi nghiệm thu cũ; ghi theo từng máy/nhà mạng. Hậu tố khác và tổ hợp thử nghiệm có kiểm soát không vì xuất hiện trong menu mà thành hỗ trợ đã nghiệm thu | Chưa điền |

## Nghiệm thu riêng: tuyến thử nghiệm có kiểm soát

Trang thử nghiệm nên có 4 cấu hình cũ và 19 cấu hình hậu tố chính xác, tổng 23 mục; trong đó 13 nhóm có thể vào thử nghiệm thủ công có kiểm soát, 6 nhóm Passport chỉ đọc. Đối chiếu từng mục tên và phần cứng chính xác, không dùng cấu hình chung thay hậu tố khác. Khi không có máy thật tương ứng chỉ được ghi là kiểm tra tùy chọn/quyền truy cập, không được điền pass cuộc gọi.

- [ ] Chuyển profile xóa quyền truy cập cũ, mỗi lần bắt đầu kiểm tra lại profile đã cài và điều kiện tương thích hiện tại; mục chỉ đọc không xuất hiện thao tác ghi.
- [ ] Giải thích của 13 thử nghiệm thông thường nêu rõ: không sửa đổi attach Telecom, khôi phục lấy journal PPS lúc khởi động làm chuẩn, không tuyên bố biên nhận xuất bản gốc tự động của giao thức 2.
- [ ] Dừng thử nghiệm sẽ tắt tự khởi động cũ và chờ khôi phục. Trước khi cập nhật phải dừng khôi phục trước và không có install-transaction treo; bản ghi bị gián đoạn giữ lại, từ chối thử lại mù.
- [ ] "Gỡ mục khởi động thử nghiệm" giữ tải trọng riêng và bản sao lưu, không thể hiển thị thành gỡ bỏ đầy đủ của giao thức 2 tự động; không có legacy rollback mới.
- [ ] Bản ghi thử nghiệm đã xuất mang last_checked_not_live, người dùng phân biệt được lần kiểm tra trước và trạng thái thời gian thực. Giọng nói/SMS vẫn phải nghiệm thu độc lập trên từng tổ hợp thật.

## Ghi chép và phán quyết phát hành

Mỗi nhóm kết quả chỉ công khai ngày, phiên bản candidate, mẫu/OS/phương án Root chính xác, tên nhà mạng, giai đoạn thao tác, pass/fail/chưa kiểm tra và mã lỗi đã khử nhạy cảm cần thiết. Không đính kèm ID thao tác cá nhân, đường dẫn riêng, khóa, danh tính SIM, số điện thoại, biên nhận gốc hay nhật ký liên lạc.

Mục chưa kiểm tra giữ "chưa kiểm tra", không được viết "bản điện thoại toàn bộ pass". Kiểm tra tự động và đọc lại gói của v19 / r21 cuối tương ứng cùng một bộ byte; chủ máy đã miễn trừ kiểm tra lại trên máy thật thêm trong vòng này, mục chưa kiểm tra tiếp tục ghi rõ, không kế thừa kết quả gói cũ. Kết quả thủ công tiếp theo có thể làm phụ lục nghiệm thu độc lập gắn với cùng hash, tránh thay đổi byte đã kiểm chứng để bổ sung kết quả; kết quả đã biết trong mã nguồn xem [MOBILE-VALIDATION](MOBILE-VALIDATION.md) và [bằng chứng thiết bị công khai](../materials/mobile-device-validation-2026-11-02.json).

Điện thoại gốc chưa Root vẫn đi theo Root lần đầu bằng máy tính; danh sách này không cung cấp Root thuần điện thoại từ con số không, cũng không yêu cầu sửa cài đặt bảo mật, thay người dùng chấp nhận quyền hệ thống hay vòng qua khóa màn hình.

Ranh giới trước khi khởi động: trước khi Root có hiệu lực, bấm lặp biểu tượng đã kích hoạt trên máy thật việc Launcher từ chối quyền và Navigator chờ vòng, sau đó màn hình đen; đừng dùng cách này để kiểm tra việc chờ Root trong ứng dụng. Chỉ kiểm chứng trễ helper sau khi hệ thống đã cho phép tiến trình ứng dụng khởi động, không được sửa cổng hệ thống hay ép tạo lỗi Root.
