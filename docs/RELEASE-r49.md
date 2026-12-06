# r49 / bản điện thoại 0.1.0.49

Cập nhật Windows và bản điện thoại; macOS tiếp tục đóng băng ở v0.5.0-r43.

## Thay đổi

- Khi khởi động, chờ hệ thống dò mạng trước, hết thời gian chờ thì tiếp tục lắng nghe trạng thái mạng; lỗi tiền điều kiện chưa dùng tài nguyên IMS gốc, cùng SIM và đã khôi phục đầy đủ thì có thể thử lại an toàn.
- Giữ lại bản ghi khôi phục sóng gốc, cung cấp tính năng hỗ trợ chọn mạng thủ công rõ ràng, có thể thu hồi; bổ sung khôi phục sau khi tạm dừng khi quá trình bàn giao lúc khởi động chưa có nhật ký IMS.
- Địa chỉ USB động tiếp tục kiểm tra khóa máy chủ gốc; phía điện thoại phân biệt nâng cấp thành phần với kích hoạt, bổ sung chẩn đoán băng tần, chọn mạng và chuyển vùng đã ẩn thông tin nhạy cảm.
- Bổ sung phân tích ngoại tuyến cho cuộc gọi đến bị từ chối và kiểm tra hồi quy gốc. Phản hồi về giao diện cuộc gọi lặp lại vẫn chưa tái hiện được, không được tuyên bố đã sửa; đợt này không có thêm nghiệm thu trên máy thật.

## Nâng cấp và khôi phục

Giữ lại quyền truy cập 12 đầu số ba nhà mạng, hướng dẫn APN, đường SMS và thoại của r48. Các bản nền r42–r48 sau khi kiểm tra sao lưu gốc và tải trọng có thể nâng cấp tại chỗ: kiểm tra trạng thái trong ứng dụng, làm theo hướng dẫn để tạm dừng, cập nhật và khởi động lại bình thường; không xóa mã thông báo khởi động hay gỡ mạnh nhà cung cấp mã hóa. Bản BAR mới cập nhật giao diện và thành phần chạy; chỉ cập nhật ZIP thành phần sẽ không thay thế giao diện gốc.

Chọn mạng thủ công chỉ dùng `volte lock-network`/`unlock-network` khi được yêu cầu rõ ràng, cần đúng danh tính, tệp gốc khớp, đúng SIM hiện tại, có sao lưu và tài nguyên vô tuyến đang rảnh. Cài đặt MANUAL mà người dùng đã có được giữ nguyên. Kết nối IMS không thay thế nghiệm thu gọi hai chiều, âm thanh, tin nhắn và dữ liệu di động.

## Phạm vi kiểm tra

Bản này chạy hồi quy Python đầy đủ, ma trận ARM/Thumb gốc, kiểm tra tệp công khai và quyền riêng tư, tài nguyên đã ký trên điện thoại và đọc lại BAR, tự kiểm tra Windows EXE ngoại tuyến và kiểm tra tĩnh/trình duyệt đối với trang web song ngữ Trung–Anh; kết quả pipeline cuối cùng xem trong GitHub Actions của cùng thẻ. Bằng chứng trên thiết bị gốc, ba nhà mạng và vòng đời vẫn theo đúng phạm vi phiên bản thực tế của chúng.

Hiệu quả thực tế trên máy thật của chờ mạng, điều phối chế độ sóng, thử lại cùng SIM, chọn mạng thủ công và USB động vẫn chờ kiểm tra; không tuyên bố có cải thiện thời lượng pin. Các manh mối và bằng chứng phản bác hiện có về sự cố giao diện cuộc gọi đến xem [biên bản điều tra](CALL-REJECTION-INVESTIGATION-2026-11-17.md), giới hạn thao tác xem [hướng dẫn chờ mạng và chọn mạng](NETWORK-RESILIENCE.md). Windows EXE vẫn chưa có chữ ký nhà phát hành Authenticode.
