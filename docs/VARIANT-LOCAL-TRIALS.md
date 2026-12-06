> Lịch sử: r42 đã mở toàn bộ model theo thư mục, các giới hạn lối vào bản cũ dưới đây đã được thay bằng chính sách mới. Phạm vi hiện tại lấy [bảng tương thích](COMPATIBILITY.md) làm chuẩn, kết quả thử nghiệm cũ vẫn giữ nguyên theo phiên bản gốc.

# Thử nghiệm local cho hậu tố mới

Cập nhật SQC100-4 ngày 2026-11-07: Telecom 460-11 giữ quy trình tự động và cảnh báo SMS đã biết; Unicom được đánh dấu là không hỗ trợ thích ứng theo yêu cầu của chủ máy, lối vào thử cài thủ công đã đóng; Mobile 460-00 không qua được đăng ký mạng LTE. Hiện xuất 14 ứng viên, trong đó 11 thủ công, 3 chỉ đọc. Xem [bản ghi SQC100-4](SQC100-4-INTAKE-2026-11-06.md).

[Hướng dẫn kiểm thử và biểu mẫu phản hồi có thể sao chép theo đúng model đầy đủ, tải về và chuyển tiếp trực tiếp](https://bb10-volte.octoooo.com/trials.html).

**Tiếng Việt** | [简体中文](VARIANT-LOCAL-TRIALS.zh.md) | [English](VARIANT-LOCAL-TRIALS.en.md) · [Nghiên cứu đầy đủ](ALL-VARIANTS-COVERAGE-PLAN.md)

Ứng viên local r29／điện thoại 0.1.0.30 ngày 2026-11-07: SQW100-1／WINDERMEREEMEA bổ sung Mobile 460-00, cùng Unicom 460-01, Mobile 460-07, Telecom 460-11 vào quy trình tự động chính xác. Chức năng nền riêng của Mobile 460-00 và khởi động lại bình thường đã đạt; cài gói mới, trang, dừng/khôi phục nghiệm thu riêng theo từng phiên bản. Vấn đề SMS Telecom gửi bị kẹt và nhận trùng lặp vẫn giữ lại, không chặn việc bật. Xem [bản ghi nhận máy](SQW100-1-INTAKE-2026-11-06.md). Lần này chỉ mở rộng PLMN Mobile đã kiểm chứng, không tăng số lượng ứng viên model/nhà mạng; các MNC khác không mở. 19 mô tả cấu hình r15 dưới đây ghi lại phạm vi phát hành cũ.

Đây là **lối vào thử nghiệm** chuẩn bị cho trường hợp chưa có thêm máy thật phối hợp, không có nghĩa các hậu tố này đã mở thành công. Nó tái sử dụng dịch vụ thủ công hiện có, thêm ràng buộc đúng model, kiểm tra sáu file gốc, cấu hình nhà mạng cố định và tách riêng bước cài đặt/khởi động; không đưa model đang chờ thích ứng vào whitelist dịch vụ tự động ba mạng.

Chỉ dùng cho điện thoại đã có AutoRoot v4 / Root SSH hợp lệ. Khi chưa có Root thì dừng ở hướng dẫn chuẩn bị, không yêu cầu người dùng xóa sạch và flash lại chỉ để cung cấp báo cáo. Image và bootloader của Root mới vẫn xử lý theo giới hạn từng hậu tố trong nghiên cứu đầy đủ.

## Tổ hợp có thể giao cho người thử

| Hậu tố phần cứng | Ứng viên thử thủ công |
|---|---|
| SQN100-1、SQN100-5 | Telecom 460-11, cần có dữ liệu LTE B5 khả dụng tại địa phương |
| SQC100-1、SQC100-3、SQC100-5 | Mobile 460-00、Unicom 460-01、Telecom 460-11 |
| SQW100-3 | Cả ba nhà mạng đều kiểm tra và xuất trước; dừng/khôi phục gốc chưa kiểm chứng, cài đặt vẫn bị chặn |

Hiện tổng cộng 11 ứng viên thủ công, 3 ứng viên chỉ đọc. Tất cả đều yêu cầu điện thoại thật đạt OS 10.3.3.3216, QNX ARM32, Root, file gốc, USIM không có ISIM, PLMN quê nhà, dữ liệu LTE hợp lệ, mẫu gốc và kiểm tra trạng thái sạch. Giao tần số không đảm bảo phủ sóng địa phương hay cuộc gọi thành công.

Các model đã thích ứng SQN100-3, SQC100-2, SQW100-4 tiếp tục dùng "thích ứng tự động ba mạng". Tổ hợp trong nước của SQN100-2/-4, SQC100-4/Mobile, và SQW100-2 chưa xác nhận danh tính không có đường thử cài này. Các MNC khác hay ISIM không nằm trong đợt thử này.

## Thao tác của người dùng

SQW100-3 chỉ thực hiện kiểm tra và xuất phản hồi, bỏ qua các bước 4–7 dưới đây; không cài đặt, khởi động hay thực hiện dừng/khôi phục. Hướng dẫn Passport có thể chuyển tiếp trực tiếp đã viết riêng theo quy trình chỉ đọc.

1. Dùng Windows EXE r15 hoặc macOS DMG, đối chiếu SHA-256 kèm theo gói. r15 có lối vào ứng viên, nhưng không có nghĩa model mới đã được nghiệm thu. Toàn bộ đợt thử dùng cùng một gói; nếu điện thoại đã có dịch vụ tự động ba mạng đang chạy hoặc transaction điện thoại, giữ nguyên hiện trạng, không dùng lối vào thử nghiệm để ghi đè.
2. Vào từ "Thêm → Thử nghiệm local model ứng viên", chọn hậu tố đầy đủ trong "Cài đặt → Giới thiệu" của điện thoại và nhà mạng thực tế, bấm "Kiểm tra điều kiện máy này". Giao diện chính thức cũng vào được từ "Thêm → Thử nghiệm local model ứng viên". Lần kiểm tra đầu tiên không tự tick đồng ý thử nghiệm, cũng không cài đặt, flash hay khởi động lại.
3. Khi không đạt, xử lý theo từng mục cụ thể; qua "Thêm → Xuất báo cáo kiểm tra" để lưu JSON. Phiên bản file không rõ, hậu tố sai, thiếu dữ liệu LTE, SIM không khớp hay khôi phục chưa kiểm chứng thì không thể bỏ qua bằng cách bấm lại nhiều lần hay sửa cấu hình.
4. Sau khi ứng viên thủ công qua kiểm tra kỹ thuật, người dùng tick rõ đồng ý thử nghiệm và kiểm tra lại, rồi xác nhận đã có sao lưu, SIM đã mở VoLTE và không có cuộc gọi. Bấm "Cài đặt và kiểm chứng" chỉ cài đặt, không tự khởi động. Đường này không sửa chính sách đăng ký mạng của baseband; điện thoại Telecom phải đã có dữ liệu LTE bình thường.
5. Sau khi đọc lại cài đặt xong thì bấm riêng "Khởi động và kiểm chứng". Dùng trình quay số hệ thống của điện thoại tự kiểm tra cuộc gọi đến, cuộc gọi đi, âm thanh hai chiều và LTE suốt cuộc gọi. Đăng ký thành công chỉ là điều kiện để bắt đầu kiểm tra cuộc gọi, không được coi là nghiệm thu cuộc gọi.
6. Kiểm tra tin nhắn ngắn, tin nhắn dài, hai tin nhắn nội dung giống hệt nhau nhưng gửi riêng và việc gửi tin nhắn; quan sát sau đó có gửi lại trùng lặp không. Không cần đưa nội dung tin nhắn hay số đối phương vào phản hồi.
7. Bấm "Thêm → Dừng và khôi phục", chờ đối chiếu khôi phục hoàn tất. Rồi khởi động lại bình thường, xác nhận không tự khởi động. Sau khi khởi động lại nếu muốn thử tiếp, chọn cùng ứng viên, kiểm tra lại và khởi động thủ công; không tháo lắp SIM khi đang nóng. Khi dừng/khôi phục không đạt thì giữ lại báo cáo, không cài lại.
8. Qua "Gặp vấn đề / Phản hồi" để lưu ZIP phản hồi, kèm báo cáo kiểm tra đã khử nhạy cảm và bảng kết quả thử nghiệm. Mục chưa làm điền "chưa kiểm tra", không được lấy đăng ký IMS hay mã thoát chương trình điền thay thành công.

Nếu kết nối SSH thất bại, vẫn cần hệ điều hành máy tính, tên file gói thử nghiệm và lỗi kết nối cụ thể. Sau khi bản điện thoại sẵn sàng có thể tái sử dụng cùng điều kiện thử nghiệm để bỏ bước truyền này; công cụ này không cài bản điện thoại, cũng không triển khai lại transaction cài đặt trên điện thoại.

## Tài liệu local và lối vào mã nguồn

Nút "Xuất cấu hình thử nghiệm và bảng kết quả" của cửa sổ ứng viên sẽ tạo thư mục con mới trong thư mục đã chọn, chứa 19 cấu hình gắn model, bảng phạm vi 42 ô và bảng kết quả trống, không kết nối điện thoại, không ghi đè thư mục cũ.

Môi trường mã nguồn có thể chạy:

```sh
python tools/gui.py --variant-trials
python tools/gui.py --trial-variant SQC100-3 --trial-operator unicom
python tools/variant_trials.py --export /path/to/new-trial-folder
```

Windows EXE và Mac DMG universal của r15 đều có lối vào thử nghiệm cùng Python/Tk. Gói r14 cũ không có lối vào này; đợt này không có thêm nghiệm thu máy thật cho hậu tố mới.

## Hợp nhất với bản điện thoại

- Tái sử dụng cấu hình do `tools/variant_trials.py` tạo và logic phân tích/kiểm chứng của `device/profiles.py` giữ tiền tố `variant-trial-`; phía điện thoại không được import trực tiếp module công cụ phụ thuộc đường dẫn desktop/bản dịch.
- Inspect/install/start legacy trên điện thoại dùng chung `device/compatibility.py`, nên ràng buộc model, sáu hash, chính sách thủ công và giới hạn khôi phục Passport đều được kiểm tra lại ở phía thiết bị.
- Tập trường cho phép trong đầu ra báo cáo của điện thoại cần thêm `variant_trial`, để giữ lại board chưa biết đã kiểm chứng, sáu hash và mục tiêu thử nghiệm. Trường này không phải giấy phép cài đặt, cũng không phải bản ghi máy thật đã đạt.
- Tự khởi động trong cấu hình cố định là false. Sau khi cài đặt không kèm start; giao diện điện thoại cũng phải tách hai bước. Không được để UI hiển thị "ứng viên có thể kiểm tra" thành "đã hỗ trợ".
- Khi nhánh này cập nhật tập hợp cho phép thay thế cố định thì chỉ tăng thêm hai file Python đã rà soát `profiles.py` và `compatibility.py`, nhị phân gốc vẫn không cho phép thay thế. Sau khi hợp nhất với transaction bản điện thoại thì tạo lại hai danh sách payload và hồi quy migration r14, nửa cài đặt và khôi phục.

Whitelist dịch vụ tự động, bản vá gốc và đường khôi phục cho hậu tố Passport bổ sung không được nới lỏng. Hậu tố mới có chính thức được hỗ trợ hay không cần quyết định từng mục dựa trên báo cáo thật nhận được và bản ghi cuộc gọi/SMS/khôi phục.
