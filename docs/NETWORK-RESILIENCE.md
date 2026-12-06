# Chờ mạng khi khởi động, chế độ LTE và chọn mạng thủ công

**Tiếng Việt** | [简体中文](NETWORK-RESILIENCE.zh.md) | [English](NETWORK-RESILIENCE.en.md) · [Ba nhà mạng thích ứng](AUTO-CARRIERS.md)

Bài này mô tả hành vi của **r49/bản điện thoại 0.1.0.49**; r48 cũ/bản điện thoại 0.1.0.48 không có các cải tiến này. File phát hành hiện có và gói đóng bản macOS r43 giữ nguyên. Phản hồi khắc phục sự cố của một chiếc Classic là đầu vào thiết kế, không phải nghiệm thu phiên bản mới cho mọi mẫu máy, khu vực hay nhà mạng.

## Hành vi mặc định

- Giữ chế độ tự chọn mạng của hệ thống, tương thích với chế độ MANUAL mà người dùng đã chọn trong cài đặt hệ thống. Nền sẽ không tự ý khóa một PLMN nào chỉ vì chờ mạng quá thời gian.
- Trước hết cho quá trình tìm LTE sẵn có của hệ thống một cửa sổ ngắn, rồi mới dùng chiến lược kích hoạt LTE-only sẵn có. Sau khi hệ thống đổi giá trị tần số vô tuyến từ 16 thành 19 và các giá trị hợp lệ khác, quy trình chuẩn bị khởi động có thể phối hợp trạng thái, bản ghi khôi phục gốc vẫn được giữ.
- Sau khi chờ mạng ở giai đoạn đầu vượt quá cửa sổ cũ, nền tiếp tục chỉ lắng nghe thay đổi mạng PPS ở chế độ chỉ đọc, với chu kỳ tối đa 30 giây làm phương án dự phòng để quan sát yêu cầu dừng. Khi chưa khởi động IMS gốc cũng có thể dùng việc lắng nghe; khi khả năng sự kiện không khả dụng thì dùng chờ có giới hạn, không tuyên bố là không tốn pin.
- Trong thời gian chờ mạng, giải phóng khóa quản lý, cho phép kiểm tra trạng thái hoặc dừng dùng. Việc dừng dùng một cách tường minh sẽ khôi phục cấu hình và trạng thái chọn mạng do công cụ quản lý; khi tắt máy bình thường thì không ép tải lại chính sách vô tuyến.
- Chỉ khi thực sự bước vào cấu hình gốc mới nộp token khởi động gốc của lần khởi động này. Khi giai đoạn đầu thất bại mà cấu hình khôi phục đầy đủ, cùng SIM, không có IMS gốc/VPN đang hoạt động/provider mã hóa thì giao diện hiển thị "Thử lại kết nối". Khi đã bước vào cấu hình gốc, đổi SIM, hoặc chiến lược vào mạng của Passport yêu cầu khởi động lại thì vẫn phải khởi động lại bình thường; không thể xóa token thủ công để vượt qua.

LTE-only không có fallback 2G/3G. Khi liên tục không có phủ sóng LTE thì nên xem cài đặt mạng, khi cần thì dừng dùng và khôi phục, không được coi "nền đang chờ" là cuộc gọi đã dùng được.

## Hỗ trợ chọn mạng LTE của nhà mạng gốc (tùy chọn)

Lối vào nâng cao nằm trong JSON CLI trên desktop; trên điện thoại cũng có thể dùng tính năng chọn mạng thủ công sẵn có của hệ thống. Hỗ trợ của công cụ phải được thực thi một cách tường minh, sẽ không tự kích hoạt bởi việc chờ mạng khi khởi động:

```bash
python tools/ai_skill.py volte probe
python tools/ai_skill.py volte lock-network
python tools/ai_skill.py volte status
python tools/ai_skill.py volte unlock-network
```

Cần có nền đã cài đặt khớp với mã nguồn hiện tại, và qua kiểm tra đầy đủ về mẫu máy, OS, Root, file gốc, SIM và bản sao lưu khôi phục. Mạng di động phải bật, cuộc gọi đang rảnh, không có IMS/VPN gốc, và provider mã hóa chưa được dùng; khi tài nguyên đang dùng thì từ chối thao tác, không kết thúc IMS hiện có.

Mục tiêu ưu tiên dùng PLMN cùng nhà mạng đã bám sóng tại chỗ, nếu không thì dùng ứng cử viên hỗ trợ: di động `460-00`, Unicom `460-01`, Telecom `460-11`. Không được lấy thẳng HPLMN của USIM dải số mới làm mạng trạm gốc chắc chắn đang phát. Các mục tiêu này không đảm bảo phù hợp với mọi mạng chia sẻ hay khu vực; khi không có hiệu quả thì khôi phục AUTO, hoặc dùng lựa chọn thủ công của hệ thống để chọn mạng thực tế khả dụng.

Công cụ chỉ tiếp quản trạng thái chọn mạng vốn là AUTO. Khi người dùng đã đặt MANUAL thì trả về `system_manual_selection_preserved`, giữ nguyên cài đặt gốc; mạng đang bám sóng không chứng minh đáng tin cậy mục tiêu đã chọn ban đầu, nên không đoán giá trị khôi phục.

Lưu bản ghi khôi phục trước, gửi `scan_mode` rồi đọc lại trạng thái thực tế, sau đó gửi `network_select` với MCC/MNC dạng chuỗi và RAT dạng số nguyên. Biên nhận không tương đương với bám sóng, đăng ký hay cuộc gọi. Khi thất bại thì thử khôi phục AUTO; khi việc khôi phục không chắc chắn hoặc vô tuyến đã tắt thì giữ lại bản ghi và trả về lỗi. Việc hủy bỏ tường minh, dừng dùng và lần nhận diện đổi SIM tiếp theo sẽ dọn bản ghi khóa của công cụ này.

## USB và chẩn đoán

Khi đối tác `/30` của một thiết bị BlackBerry USB thay đổi, kết nối desktop có thể tái sử dụng danh tính SSH hiện có và việc kiểm tra khóa host nghiêm ngặt. Phải là cùng một cặp địa chỉ link-local `/30` của điện thoại và máy tính; nhiều thiết bị, host từ xa khác hay cấu hình proxy sẽ không bị đoán rồi ghi đè.

Không viết lại giới hạn nguồn `from=` của khóa Root cũ, mở rộng địa chỉ lắng nghe SSH hay tắt kiểm tra khóa host. Nếu ủy quyền cũ chỉ chấp nhận nguồn cố định, sau khi phát hiện đối tác động vẫn có thể xác thực thất bại; nên đối chiếu ủy quyền gốc hoặc dùng quy trình ghép đôi sẵn có, chứ không flash lại hay bỏ qua xung đột khóa.

Khi phát hiện HTTP khả dụng nhưng SSH bị từ chối, trước hết mở khóa và chờ dịch vụ Root; điều này không chứng minh chưa Root, cũng không chứng minh màn hình khóa là nguyên nhân duy nhất.

Chẩn đoán hiển thị AUTO/MANUAL, cài đặt roaming, bitmap băng tần LTE và danh sách đã giải mã, không xuất định danh cell hay danh tính SIM. Cờ roaming, khả năng băng tần và IMS 200 OK không thay thế được nghiệm thu dữ liệu, cuộc gọi hai chiều, âm thanh và SMS. Lần đăng ký đầu tiên của SIM mới có thể cần vài phút, đừng vì `connecting` thoáng qua mà bật lại liên tục hay khởi động lại liên tiếp.

## Kiểm tra cục bộ và mục chờ nghiệm thu

Kiểm tra hồi quy ngoại tuyến bao phủ việc phối hợp tần số vô tuyến 19, khôi phục cài đặt độc lập, chờ ở giai đoạn đầu và dừng, ranh giới token khởi động gốc, đổi SIM/bảo vệ tài nguyên, biên nhận chọn mạng và quay lui khi thất bại, địa chỉ USB và cố định khóa, cùng nhắc nâng cấp bản điện thoại và tương thích giao thức cũ.

Vòng này không kết nối hay sửa đổi điện thoại. Việc chờ mạng khi khởi động ở vùng phủ sóng yếu, hiệu quả chọn mạng PPS với các hậu tố khác nhau, thử lại cùng SIM, khôi phục chọn mạng/đổi SIM, USB động và tổ hợp ủy quyền SSH cũ, mức tiêu thụ điện thực tế vẫn cần thực đo trên ứng cử viên phù hợp; bản ghi nghiệm thu của phiên bản hiện có không được suy rộng thành lần này đã qua.
