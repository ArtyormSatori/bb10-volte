# Tiến độ kiểm tra thủ công khi thu máy

Ghi riêng theo từng ca máy thật; máy khác cùng model thì lập hồ sơ riêng. Dấu tick đến từ phản hồi rõ ràng của chủ máy, mở lối vào kiểm tra không đồng nghĩa với nghiệm thu thủ công đã qua. Khi đổi phiên bản chỉ kiểm tra bổ sung các mục bị ảnh hưởng, các mục đã xong không yêu cầu lặp lại.

| Ca máy thật | Mobile | Unicom | Telecom |
| --- | --- | --- | --- |
| SQW100-1 · 2026-11-06 | ✓ 460-00; ✓ thẻ chuyển mạng 460-07 | ✓ 460-01 | Đã chấp nhận; vấn đề SMS giữ lại |
| SQW100-1 · 2026-11-23 máy thật mới | 460-07, chủ máy báo bình thường, thiết bị đọc được LTE/IMS 200 OK | Chờ kiểm tra | Chờ kiểm tra |
| SQW100-4 · 2026-11-07 máy mẫu mới | ✓ 460-00 | ✓ Chủ máy báo toàn bộ qua (ngày 8 tháng 11) | Đã chấp nhận; vấn đề trạng thái gửi giữ lại |
| SQC100-3 · 2026-11-08 | ✓ Chủ máy kiểm tra đổi thẻ qua | ✓ 460-01 gọi/âm thanh/LTE/dữ liệu/trang web; SMS cơ bản bình thường | ✓ Chủ máy kiểm tra đổi thẻ qua |
| SQC100-1 · 2026-11-08 | ✓ Chủ máy xác nhận gọi/SMS/lên mạng | ✓ Chủ máy xác nhận gọi/SMS/lên mạng | ✓ Chủ máy xác nhận gọi/SMS/lên mạng |
| SQN100-3 · 2026-11-09 máy mẫu mới | Chờ kiểm tra | Chờ kiểm tra | 460-11 gọi/SMS/dữ liệu cơ bản qua, mục chi tiết chờ kiểm tra |
| SQC100-5 · 2026-11-10 máy mẫu mới | Chờ kiểm tra | 460-01 chờ kiểm tra | Chờ kiểm tra |

Kết quả Unicom của SQW100-4 do chủ máy phản hồi sau khi đã mang thiết bị đi; không thu thập bổ sung PLMN thực tế hay telemetry mới, không ngụy trang phản hồi thành mẫu lấy từ thiết bị. Danh sách thủ công của máy này đã xong, không yêu cầu mang về kiểm tra lặp lại.

Danh sách thủ công mỗi thẻ: gọi đi, gọi đến, âm thanh hai chiều, cuộc gọi giữ trên LTE, gọi trong khi lên mạng, HTTP/HTTPS, SMS ngắn gửi xong và chỉ nhận một lần, SMS dài hai chiều đầy đủ và mỗi bên nhận một lần, hai SMS cùng nội dung nhận đúng hai tin, trang kết nối của ứng dụng. Khi gặp kẹt hay trùng lặp thì ghi lỗi tương ứng, không gửi lại SMS đã tới nơi.

Trạng thái từng mục, phiên bản và nguồn được lưu trong [tiến độ máy đọc được](../materials/device-intake-manual-progress.json); nghiệm thu tự động đầy đủ xem thêm [đăng ký nghiệm thu](../materials/device-intake-validation.json). Giới hạn SMS Telecom mà chủ máy đã chấp nhận không được viết thành SMS đã qua, cũng không kế thừa thành kết quả mặc định cho model mới.

SQC100-3 Unicom: 0.1.0.39/r38, kết quả gọi và dữ liệu trong đợt này khi ứng dụng đóng, rút USB được đăng ký theo phản hồi của chủ máy; sau khi cắm lại thì dịch vụ và tầng dưới của SMS bình thường. Các mục cơ bản đã xong không kiểm tra lại. SMS ngắn hoàn thành trên máy và số lượng chính xác, SMS dài, hai SMS cùng nội dung, trang ứng dụng và các mục vòng đời tiếp theo chưa xác nhận riêng; SMS cơ bản bình thường không thay thế các mục chi tiết này. Theo sắp xếp của chủ máy, tiếp tục nhà mạng khác trước, chi tiết xem [hồ sơ máy này](SQC100-3-INTAKE-2026-11-08.md).


Tiếp theo sau 2026-11-08: chủ máy phản hồi rõ ràng "đổi thẻ Mobile và Telecom của SQC100-3 đều hoàn hảo", hai mạng của máy này được đăng ký là kiểm tra thủ công tổng thể của chủ máy đã qua, không yêu cầu mang về kiểm tra lặp lại. Thiết bị đã rút ra và đổi sang SQC100-1; chưa thu thập bổ sung PLMN thực tế, telemetry hay phiên bản của giai đoạn Mobile/Telecom, vẫn trích dẫn bản 0.1.0.39/r38 đã cài cuối cùng. Phản hồi tổng thể không có số lượng SMS từng mục và chi tiết vòng đời, không điền khống các mục chưa được báo cáo, cũng không tạo nghiệm thu thiết bị đầy đủ 17 mục. Bằng chứng từng mục trước đó của Unicom giữ nguyên phạm vi.


## SQK100-1／2026-11-08

P'9983／KHANE／10.3.3.3216, đã cài bản mobile 0.1.0.40／r39 chạy nền. Root UID 0, sáu file gốc, 75 file ứng dụng, 18 file chạy nền, lối vào khởi động và bản sao lưu cấu hình gốc của máy tính/điện thoại đều đã kiểm tra. Lần đọc gần nhất bằng thiết bị cho thấy SIM là Telecom 460-11, phản hồi lần này chưa thu thập bổ sung.

031 Chủ máy xác nhận: sau khi cài đã khởi động lại, Root thành công, mạng di động đã bật, kích hoạt bình thường. Các bước chuẩn bị này của máy đã xong, không yêu cầu lặp lại; chủ máy tiếp tục dùng ứng viên hiện có để kiểm tra đổi thẻ. Phản hồi này không chỉ định nhà mạng, "mạng di động đã bật" không được đăng ký thành kiểm tra China Mobile đã qua. Gọi, âm thanh, dữ liệu, SMS ba mạng và các mục vòng đời khác vẫn đăng ký riêng theo phản hồi thực đo tiếp theo. Căn cứ xem materials/sqk100-1-intake-2026-11-08.json và ca 031-owner-reboot-activation-confirmed.json.


SQC100-1: nâng cấp lên bản gốc 3216, Root thực tế UID 0, sáu file gốc, 72 file bản mobile và bốn ảnh chụp cấu hình gốc trước khi bật đều đã kiểm tra. Chủ máy tự kích hoạt, chạy nền và lối vào khởi động chưa cài; mạng di động hiện đọc về là OFF, cần bật trước. Lần kích hoạt đầu tiên của ứng dụng vẫn sẽ tạo và kiểm tra bản sao lưu khôi phục của chính nó. Các mục thủ công ba mạng đều chờ phản hồi, không dùng chung kết quả của máy mẫu khác, cũng không yêu cầu SQC100-3 đã qua mang về kiểm tra lại.


Bổ sung mới nhất: Chủ máy SQC100-1 xác nhận rõ ràng gọi, SMS và lên mạng ba mạng đều bình thường, trích dẫn bản 0.1.0.41／r40 đã cài cuối cùng; dòng "chờ phản hồi／mạng OFF" lúc cài đặt ở trên thuộc về ảnh chụp lịch sử. Chưa thu thập bổ sung PLMN thực tế, số lượng SMS chính xác và vòng đời, không điền khống; chức năng cơ bản không cần kiểm tra lại.


Phản hồi mới nhất: chủ máy xác nhận rõ ràng "P9983 kiểm tra thực tế ba mạng đã qua". Ca SQK100-1／2026-11-08 được đăng ký ba mạng là chủ máy báo qua, trích dẫn bản 0.1.0.40／r39 đã cài cuối cùng, không thêm telemetry chưa thu thập, số lượng SMS chính xác hay kết luận vòng đời. Chức năng cơ bản đã xong không kiểm tra lại.


SQN100-3／2026-11-09 là một máy thật khác: sau khi flash lại hệ thống vẫn xảy ra mất file khi khởi động lại và đèn xanh; sau BlackBerryFix, lần khởi động đầu tiên hai dấu đánh dấu biến mất, lần khởi động thứ hai không còn đèn xanh và dấu mới được giữ lại. Sau khi cài lại 0.1.0.43／r43, khởi động lại đọc về thấy điện thoại, file chạy nền và sao lưu hai đầu nhất quán; đăng ký LTE IMS của Telecom 460-11 qua, chủ máy xác nhận gọi đến／gọi đi, âm thanh hai bên, SMS cơ bản gửi/nhận và trang web dữ liệu di động trong lúc gọi bình thường. Số lượng SMS／SMS dài／SMS cùng nội dung, biểu tượng LTE, mục con HTTP và HTTPS và khôi phục khứ hồi chưa xác nhận riêng; Mobile và Unicom chờ kiểm tra.


SQC100-5／2026-11-10: CLASSICVZWNC, 10.3.3.3216, Root UID 0 và sáu file gốc đã kiểm tra; bản mobile nâng cấp từ 0.1.0.19 lên 0.1.0.43, file cài đặt đã kiểm tra. Trước khi nâng cấp đã lưu bốn ảnh chụp cấu hình hiện tại; lần này không cài hay bật chạy nền; trạng thái kích hoạt hiện tại và bản sao lưu khôi phục do ứng dụng quản lý chưa xác nhận. Hiện tại Unicom 460-01; gọi, âm thanh, SMS và dữ liệu thủ công của Mobile, Unicom, Telecom đều chờ kiểm tra.


SQW100-1／2026-11-10 thăm lại: danh tính USB vật lý, thuộc tính thiết bị và khóa máy chủ SSH khớp với ca 2026-11-06, là cùng một máy thật; bản mobile nâng từ 0.1.0.30 lên 0.1.0.43, 83 file ứng dụng kiểm tra qua. Hiện tại Mobile 460-07／kind 2, chạy nền cũ r29, lối vào khởi động và bốn bản sao lưu khôi phục gốc được giữ, IMS connected／200 OK; lần này không nâng cấp chạy nền hay khởi động lại. Chủ máy sẽ tự kiểm tra bản ứng dụng mới, kết quả thủ công chờ phản hồi. Kết quả cùng máy của phiên bản cũ vẫn giữ nguyên phạm vi, không viết chúng hay trạng thái IMS thành nghiệm thu thủ công của bản mới đã qua.


SQC100-5 tiếp theo: đã phát hiện bản 0.1.0.43 đã phát hành thiếu bước kiểm tra dịch vụ cũ trên một số model mở. Sau khi máy này cài 0.1.0.44, kiểm tra lúc chạy có chữ ký trả về "sẵn sàng bật VoLTE"; chạy nền chưa được phiên này bật. Gọi, âm thanh, SMS, dữ liệu ba mạng và vòng đời vẫn chờ phản hồi của chủ máy, không được coi kiểm tra qua là nghiệm thu chức năng. 0.1.0.44／r44 hiện là bản công khai, kết quả giao diện lần này vẫn không đồng nghĩa với nghiệm thu chức năng.


Chủ máy đã xác nhận trang bản thử nghiệm của SQC100-5 hiển thị "sẵn sàng bật VoLTE"; điều này chỉ xác nhận giao diện kiểm tra, không đại diện cho việc đã kích hoạt hay đã qua kiểm tra gọi, âm thanh, SMS và dữ liệu.


SQW100-4／2026-11-10 là máy thật độc lập, khác ca ngày 7 tháng 11. Bản mobile nâng từ 0.1.0.17 lên 0.1.0.44, 65 file kiểm tra qua; lúc nâng cấp không phát hiện SIM, chạy nền cũ r21, lối vào khởi động và bốn bản sao lưu khôi phục gốc được giữ. Lần này không bật chạy nền hay khởi động lại, kết quả thủ công ba mạng và chức năng bản mới chờ phản hồi của chủ máy.


SQC100-3／2026-11-10 thăm lại: danh tính USB, thuộc tính thiết bị và khóa máy chủ SSH khớp với ca 2026-11-08, là cùng một máy thật; bản mobile nâng từ 0.1.0.39 lên 0.1.0.43, 83 file ứng dụng kiểm tra qua. Hiện tại Unicom 460-01／kind 2, chạy nền cũ r38, lối vào khởi động và bốn bản sao lưu khôi phục gốc được giữ; bốn cấu hình hiện tại trước và sau nâng cấp giống nhau. Lần này không nâng cấp chạy nền hay khởi động lại. Trạng thái đăng ký IMS đọc về 200 OK, nhưng trạng thái hệ thống và engine là IDLE; không suy ra chức năng thủ công từ đó. Chủ máy sẽ tự kiểm tra bản ứng dụng mới, kết quả chờ phản hồi; kết quả thủ công ba mạng của phiên bản cũ giữ nguyên phạm vi.


SQC100-3／2026-11-10 tiếp theo: phát hiện một nhiệm vụ khác đã chuẩn bị sẵn bản thử nghiệm tại local của bản mobile có chữ ký 0.1.0.44, nên sau 0.1.0.43 tiếp tục nâng cấp; 65 file ứng dụng kiểm tra qua. Phiên bản này hiện đã công khai. Chạy nền r38 cũ, lối vào khởi động, bốn cấu hình hiện tại và bản sao lưu khôi phục gốc đều được giữ, không khởi động lại hay cập nhật chạy nền. Kiểm tra thủ công bản mới trên thẻ Unicom chờ phản hồi của chủ máy, kết quả lịch sử trong phạm vi gốc của 0.1.0.39 vẫn giữ, không suy ra chức năng qua từ trạng thái IMS hay biên nhận cài đặt.


SQC100-4／2026-11-10 thăm lại: danh tính USB, khóa máy chủ khớp với ca ngày 6 tháng 11, là cùng một máy; bản mobile nâng từ 0.1.0.31 lên 0.1.0.44, 65 file kiểm tra qua. Lúc nâng cấp không nhận ra SIM; chạy nền cũ r29, lối vào khởi động, bốn cấu hình hiện tại và bản sao lưu khôi phục gốc đều được giữ, không khởi động lại hay cập nhật chạy nền. Kết quả thủ công bản mới chờ phản hồi của chủ máy; kết quả thủ công Telecom của bản cũ, vấn đề trạng thái gửi SMS đã chấp nhận và quan sát mạng tại địa điểm lịch sử vẫn giữ nguyên phạm vi, không suy ra chức năng nhà mạng lần này.


SQW100-3／2026-11-10: máy thật WINDERMERENA／10.3.3.3216, đã hoàn thành ghi bản gốc và môi trường Root riêng của máy này, kiểm tra thực tế UID 0, sáu file gốc khớp; mới cài bản mobile 0.1.0.44, 65 file kiểm tra qua. Lúc cài không phát hiện SIM, bốn ảnh chụp cấu hình hiện tại đã lưu và trước/sau khi cài không đổi; ảnh chụp đó không tương đương với bản sao lưu kích hoạt của ứng dụng. Chưa bật chạy nền, chức năng thủ công ba mạng chờ chủ máy lắp thẻ, làm sao lưu theo hướng dẫn của ứng dụng và kích hoạt rồi phản hồi.

SQN100-3／2026-11-11 là một máy thật độc lập khác (không phải máy ngày 9 tháng 11). Hệ thống cũ 10.3.1.2243 đã xóa theo yêu cầu của chủ máy và flash lên bản gốc 10.3.3.3216; hardware ID 8600270A／051D0001, ghi OS gốc và radio đều hoàn thành và khởi động đọc về 3216. Sau đó ghi image Root riêng của máy này (OS thoát 73 là kết quả đã biết của AutoRoot v4, radio hoàn thành bình thường), kiểm tra thực tế UID 0 hiệu lực và sáu file gốc đều khớp. Đã cài bản mobile đã phát hành 0.1.0.44, 65 file kiểm tra qua. Lúc cài Unicom 460-01／kind 2 đang lắp, nguồn vô tuyến OFF, chạy nền chưa cài chưa bật; chủ máy sẽ tự mở ứng dụng làm sao lưu, kích hoạt và kiểm tra theo hướng dẫn, gọi, âm thanh, SMS và dữ liệu ba mạng đều giữ trạng thái chưa biết. Lúc flash pin 40%, thấp hơn ngưỡng 50% mà Q10 ngày 9 tháng 11 đã dùng, mức pin thực tế và lý do đã ghi trong ca 007.

SQN100-3／2026-11-11 tiếp theo: chủ máy khởi động lại bình thường thì bản mobile biến mất và lúc khởi động sáng đèn xanh (vùng dữ liệu bị quay lui, Root và phân vùng hệ thống không bị ảnh hưởng), giống lỗi cùng loại của máy ngày 11-09. Sau khi đối chiếu hash công cụ rồi chạy cùng BlackBerryFix, công cụ hiển thị Fixed; sau khi sửa, lần khởi động đầu tiên không còn sáng đèn xanh, hai dấu mới được giữ đầy đủ sau lần khởi động thứ hai. Sau đó cài lại bản mobile 0.1.0.44 (65 file), lần khởi động thứ ba ứng dụng và dấu đều còn; chủ máy hoàn thành sao lưu và kích hoạt trong ứng dụng, 45 file chạy nền, lối vào khởi động và bốn bản sao lưu cấu hình gốc xuất hiện, sau lần khởi động thứ tư trình quản lý dịch vụ được lối vào khởi động khởi động lại và đạt IMS connected／200 OK, LTE. Tính bền dữ liệu sau sửa, ứng dụng còn lại và tự khởi động của chạy nền lúc mở máy đã kiểm tra thực tế qua; gọi, âm thanh, SMS và dữ liệu ba mạng vẫn chờ phản hồi thủ công của chủ máy, không được lấy đăng ký IMS thay thế.
