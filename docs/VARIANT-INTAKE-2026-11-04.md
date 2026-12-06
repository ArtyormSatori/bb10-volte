> Lịch sử: r42 đã mở toàn bộ model theo thư mục, các giới hạn lối vào bản cũ dưới đây đã được thay bằng chính sách mới. Phạm vi hiện tại lấy [bảng tương thích](COMPATIBILITY.md) làm chuẩn, kết quả thử nghiệm cũ vẫn giữ nguyên theo phiên bản gốc.

# 2026-11-04 Thiết bị chờ nhận: chuẩn bị thích ứng theo từng model

Cập nhật thích ứng hàng loạt ngày 2026-11-07: về sau áp dụng [thử nghiệm trước, nghiệm thu tập trung và đăng ký theo bằng chứng](INTAKE-FAST-PATH.md), cùng một ứng viên đã đóng băng ưu tiên kiểm tra xong các nhà mạng trong kế hoạch, rồi mới đồng bộ tập trung hai đầu và đóng gói. Mobile 460-00 của SQW100-1 cuối cùng đã nghiệm thu trên điện thoại 0.1.0.30／Windows r29, Mobile 460-07, Unicom 460-01 giữ bằng chứng hiện có, Telecom 460-11 đã thích ứng và liệt kê riêng vấn đề SMS. Mô tả "trước khi nhận máy／chỉ chỉ-đọc" dưới đây là phạm vi chuẩn bị mang tính lịch sử.

Kết luận mới nhất về SQC100-4 ngày 2026-11-07: Telecom đã đạt (khuyết điểm SMS đã biết được giữ lại theo ủy quyền của chủ máy); Unicom không hỗ trợ thích ứng và đã đóng lối vào thử cài; Mobile 460-00 đã nhận diện, nhưng chưa quét được LTE khả dụng, tạm chưa thích ứng. Mô tả giai đoạn nhận máy dưới đây giữ nguyên theo thời gian, xem chi tiết [bản ghi độc lập](SQC100-4-INTAKE-2026-11-06.md).

Tiến triển máy thật tiếp theo (2026-11-06): SQC100-4 đã nhận và đọc được CLASSICNA, hardware ID 9700270A, OS gốc 10.3.3.3057 / radio 10.3.3.3058. Kết nối USB định hướng hai máy và đọc thông tin bootloader gốc trên Windows đã đạt, đã hoàn tất flash hệ thống gốc và Root OS/radio, đọc lại sau khi bật máy với hệ thống Root đạt, UID 0 hợp lệ, sáu vân tay file gốc và SIM Telecom 460-11 đã kiểm chứng, đang kiểm tra mạng mobile và LTE; chưa hoàn tất nghiệm thu VoLTE Telecom. Xem chi tiết [bản ghi nhận máy độc lập](SQC100-4-INTAKE-2026-11-06.md), chưa có nghĩa đã qua nghiệm thu VoLTE.

Tiến triển máy thật tiếp theo (2026-11-06): SQW100-1 đã nhận, việc thích ứng ứng viên local và nghiệm thu cuộc gọi cuối cùng trên bản điện thoại cho Mobile 460-07 đã hoàn tất, xem chi tiết [bản ghi nhận máy độc lập](SQW100-1-INTAKE-2026-11-06.md). Phần dưới giữ ảnh chụp phạm vi giai đoạn chuẩn bị ngày 4 tháng 11; không mở rộng kết quả của máy này sang hậu tố hay nhà mạng khác.

Đây là bản ghi chuẩn bị trước khi nhận máy, không phải nghiệm thu máy thật hay phát hành phiên bản mới. Thông tin đăng ký đến từ chủ máy, không thay thế model đầy đủ đọc thực tế từ điện thoại; SQW100-1 theo báo cáo đã gửi đi, chưa xác nhận có nhận được hay không. Các thiết bị còn lại có đến hay không cũng chưa xác nhận.

## Thiết bị dự kiến trong đợt này

| Model đầy đủ đăng ký | Phạm vi ứng viên hiện tại | Điểm khác biệt cần xác nhận trước tiên sau khi nhận máy |
| --- | --- | --- |
| SQN100-1 | Ứng viên thủ công Telecom 460-11 | Dữ liệu LTE B5 local, SIM, model, file gốc và Root/bootloader; không suy ra ba mạng đều dùng được |
| SQN100-5 | Ứng viên thủ công Telecom 460-11 | Đối chiếu riêng các mục tương tự như SQN100-1, không được chia sẻ nghiệm thu thiết bị |
| SQC100-3 | Ứng viên thủ công Mobile 460-00, Unicom 460-01, Telecom 460-11 | Dữ liệu B3 khu vực hiện tại, board, file gốc và bootloader; ba SIM nghiệm thu riêng |
| SQC100-4 | Telecom 460-11 thích ứng tự động; Unicom không hỗ trợ thích ứng; Mobile chưa qua đăng ký mạng LTE | Hai lần quét LTE Unicom không phát hiện mạng khả dụng, chủ máy yêu cầu đóng tuyến này |
| SQC100-5 | Ứng viên thủ công Mobile 460-00, Unicom 460-01, Telecom 460-11 | Dữ liệu B3 khu vực hiện tại, board, file gốc và bootloader; không lấy kết quả của -3 làm kết quả của -5 |
| SQW100-1 | Ba mạng chỉ kiểm tra và xuất chỉ-đọc | Đối chiếu danh tính, file gốc và vòng đời dừng／khôi phục; chưa kiểm chứng xong thì không mở cài đặt, khởi động hay khôi phục |

Băng tần và ứng viên hiện tại là phạm vi nghiên cứu, không chứng minh phủ sóng địa phương, SIM đăng ký mạng, IMS, cuộc gọi hay tin nhắn thành công. Tổ hợp trong nước của SQN100-2/-4 trong đợt này tiếp tục bị chặn; danh tính model thật của SQW100-2 chưa kiểm chứng. Căn cứ chi tiết xem [phương án thích ứng toàn hậu tố](ALL-VARIANTS-COVERAGE-PLAN.md) và [thử nghiệm local model ứng viên](VARIANT-LOCAL-TRIALS.md).

## Tài liệu chuẩn bị trên máy này

Thư mục nghiên cứu local `research/variant-intake-20261104` lưu 42 quyết định "model × nhà mạng" tạo ngoại tuyến, 19 cấu hình ứng viên gắn model đầy đủ với nhà mạng, và bản ghi thiết bị trống của từng model trong 6 model trên. Giá trị trống có nghĩa chưa quan sát, không phải đã đạt; bản ghi không chứa địa chỉ chủ máy, số điện thoại, mã định danh SIM, khóa riêng, nhật ký liên lạc gốc hay nội dung tin nhắn. Cấu hình ứng viên của `SQW100-1` chỉ dùng để kiểm tra và xuất, không phải giấy phép cài đặt.

Các tài liệu này được tạo dựa trên mã nguồn hiện tại; khi xử lý thiết bị chính thức phải đối chiếu lại mã nguồn hiện tại, phiên bản gói, thiết bị thực tế và nhà mạng, không được lấy ảnh chụp này làm ủy quyền cho tương lai. Trạng thái đăng ký hay đã gửi do người dùng cung cấp không được coi là bản ghi máy thật.

## Trình tự sau khi thiết bị đến

1. Đăng ký trạng thái nhận máy từng thiết bị, xem ngoại hình, bật máy và chức năng cơ bản, đọc từ hệ thống điện thoại model đầy đủ, OS / radio và board có thể đọc được; ghi kết quả đo thực tế vào bản ghi riêng của model đó. Khi model không khớp thì dừng lại đối chiếu, không được dùng nhãn bưu kiện, tên dòng hay tên file firmware để suy tiếp.
2. Xác nhận chủ máy đã sao lưu và cho phép xóa sạch, ghi lại hệ thống hiện có, Root, SIM, dữ liệu LTE khả dụng và các công cụ thích ứng đã có; giữ lại bản sao lưu gốc. Trường mà thăm dò chỉ-đọc không đọc được thì giữ là không rõ, không được đoán.
3. Nếu thực sự cần nâng cấp hay Root, dùng firmware 10.3.3.3216 khớp với hậu tố thực tế, tài liệu gốc, bootloader và khóa tạo riêng cho máy mục tiêu; đối chiếu BootROM ID, nguồn bootloader đầy đủ và hash, ghi riêng từng lần ghi OS / radio và đọc lại sau khi bật máy. Việc công thức tồn tại không có nghĩa model hay nền tảng host đó đã hoàn tất nghiệm thu flash đầu tiên; khi không chắc về bootloader thì dừng, không được áp dụng hậu tố khác hay vòng qua kiểm tra.
4. Đọc lại sáu vân tay file gốc của model này, trạng thái QNX/Root, board, loại SIM, PLMN quê nhà, mẫu nhà mạng gốc, dữ liệu LTE và trạng thái dịch vụ hiện có. Khi hash thực tế không khớp phiên bản đã biết thì phân tích điểm khác, không được thêm hash mới cho qua một cách đơn giản.
5. Ứng viên thủ công của Q10 / Classic phải qua toàn bộ kiểm tra, cài đặt và khởi động thực hiện riêng, ban đầu không bật tự khởi động; SQW100-1 giữ chỉ-đọc, cho đến khi vòng đời dừng, khôi phục và khởi động lại của nó có bằng chứng độc lập và triển khai tương ứng.
6. Với từng nhà mạng có thể kiểm tra, ghi riêng phiên bản thực tế và kết quả của desktop và bản điện thoại: cài đặt, bật/dừng, IMS, cuộc gọi đến／đi, âm thanh hai chiều, LTE trong cuộc gọi, dữ liệu sau cuộc gọi, tin nhắn ngắn, tin nhắn dài, tin nhắn trùng nội dung, khôi phục và khởi động lại bình thường. Mục chưa thực hiện điền không rõ; không lấy đăng ký thành công thay cho kết quả cuộc gọi, không lấy kết quả của một SIM hay một client để suy ra tổ hợp khác.

## Cách desktop và bản điện thoại giữ tương ứng về sau

- `materials/device-support.json` ghi lại thư mục nghiên cứu và ứng viên băng tần; `tools/device_support.py`, `tools/variant_trials.py` trên desktop đưa ra phạm vi theo **model đầy đủ + nhà mạng**. Mục thư mục, công thức Root và cấu hình ứng viên đều không thể tự nó ủy quyền dịch vụ tự động.
- Giới hạn model, board, hệ thống và SIM của dịch vụ tự động do `device/carrier_policy.py`, `device/unified_install.py` và các file phía điện thoại dùng chung thực thi. Danh sách tự động hiện tại chỉ có SQN100-3, SQC100-2, SQW100-4. Model mới phải có bằng chứng của chính model đó, board thực tế và nhà mạng tương ứng trước, rồi mới rà soát mã và đường khôi phục; không được cho qua trực tiếp theo dòng Q10/Q20/Passport.
- Thư mục ứng viên trên điện thoại do `tools/package_mobile.py` tạo từ kế hoạch ứng viên desktop; các tùy chọn hiển thị trong `mobile/native/assets/Experimental.qml` vẫn bảo trì riêng, `mobile/runtime/worker.py` và `device/compatibility.py` đối chiếu lại model thật và quyền. `tests/test_mobile_trials.py` kiểm tra thư mục và giới hạn thực thi, `tests/test_variant_ui_labels.py` kiểm tra từng model, nhà mạng, cờ chỉ-đọc và giá trị đã chọn hiển thị khớp với thư mục đã tạo.
- Migration bản cũ hiện có `device/unified_migrate.py` chỉ nhận ba model lịch sử; trước khi mở quy trình tự động cho model mới, cần xử lý cài đặt sạch và các thành phần cũ hiện có theo đo thực tế của máy đó, không được đoán thư mục cũ hay tái sử dụng trực tiếp sao lưu của model khác. Cấu hình thủ công cũ phía điện thoại còn có giới hạn model lịch sử riêng, cũng không được nới lỏng mù quáng chỉ vì danh sách tự động thay đổi.
- Sau khi thích ứng xong, đăng ký bằng chứng thực tế riêng theo model, OS, nhà mạng, SIM, phiên bản desktop và phiên bản điện thoại, rồi đồng bộ thư mục hỗ trợ, bảng trạng thái website, giao diện, ghi chú phát hành và danh sách đóng gói, chạy kiểm tra nhất quán liên đầu và hồi quy khôi phục. Ứng dụng desktop và BAR／payload điện thoại phải build, đối chiếu và nghiệm thu riêng; kiểm tra mã nguồn đạt không đồng nghĩa gói phát hành hay máy thật đạt.

Kết quả đo voice thực tế lịch sử của ba model hiện có cũng không bằng nghiệm thu đầy đủ của mọi phiên bản hiện tại; đặc biệt r21 / điện thoại 0.1.0.19 vẫn chưa hoàn tất nghiệm thu máy thật toàn gói Q10. Lấy [README](../README.md) hiện tại và bằng chứng của phiên bản tương ứng làm chuẩn.
