# Đóng góp

Chào đón báo cáo và pull request bằng tiếng Anh và tiếng Trung. Hướng dẫn báo cáo vấn đề bằng tiếng Trung xem [ISSUES.md](docs/ISSUES.md).

Chào đón báo cáo kết quả kiểm tra — dùng được hay không đều được — cho các tổ hợp thiết bị BB10, phiên bản OS, khu vực và nhà mạng, bao gồm Q10, Classic (Q20) và Passport (Q30). Hãy ghi đầy đủ phiên bản OS, mẫu máy, nhà mạng và khu vực để có thể đánh giá tính tương thích. Cho tới nay mới chỉ có Q10 SQN100-3 / BB10 OS 10.3.3.3216 / China Unicom 460-01 tại Bắc Kinh được kiểm chứng trên máy thật.

## Báo cáo sự cố

Ghi rõ dùng được hay lỗi, mẫu máy và biến thể, phiên bản BB10, nhà mạng/khu vực/MCC/MNC, phiên bản dự án hoặc commit, cách chạy (mã nguồn/EXE/DMG), hệ điều hành máy chủ, lệnh/giai đoạn và lỗi đã ẩn thông tin nhạy cảm. Với cuộc gọi, ghi rõ thời gian và múi giờ, chiều gọi đi/gọi đến, đổ chuông/bắt máy, âm thanh từng chiều, LTE có duy trì không, hoạt động khi rút USB và khôi phục sau khi khởi động lại. Khi chạy từ mã nguồn, ghi thêm phiên bản Python.

Đừng đính kèm `private/`, image Root, khóa SSH, trace SIP gốc, số điện thoại, IMSI/ICCID/IMEI/PIN hay tài liệu xác thực. Hãy chia sẻ các trường trạng thái không định danh và hàm băm firmware. Đọc lại nội dung trước khi đăng công khai.

## Thay đổi dự án

1. Giữ cho mã trên thiết bị tương thích với **Python 3.2**. Công cụ trên desktop dùng Python 3.14.
2. Giữ nguyên kiểm tra hàm băm file gốc, kiểm tra quyền sở hữu tiến trình/cấu hình và khả năng khôi phục. Hỗ trợ thêm một thiết bị khác cần ABI gốc, bản vá và kiểm chứng phần cứng riêng; gỡ bỏ chốt hàm băm không phải là bằng chứng tương thích.
3. Cập nhật cả [README.md](README.md) và [README.en.md](README.en.md) khi yêu cầu, lệnh hay tuyên bố kiểm chứng thay đổi.
4. Chạy các bài kiểm tra và [kiểm tra build/phát hành](docs/BUILD.en.md). Nếu payload của thiết bị thay đổi, tạo lại manifest bằng `python tools/bb10.py manifest` và xem lại diff.
5. Giữ các bổ sung công khai trong allowlist tường minh ở `tools/check_release.py`. Stage chúng, rồi chạy `python tools/check_release.py --check-git` trước khi commit.
6. Mô tả trong pull request những gì đã thay đổi, vì sao, đã kiểm chứng ra sao và những giới hạn phần cứng còn lại.

Đóng góp cho mã và tài liệu gốc của dự án được phân phối công khai theo [Giấy phép phi thương mại PolyForm 1.0.0](LICENSE). Khi gửi pull request hoặc đóng góp, bạn cam đoan mình có quyền cấp — và theo đây cấp cho OctoLab — giấy phép bản quyền và bằng sáng chế vĩnh viễn, toàn cầu, không độc quyền, miễn phí, miễn phí bản quyền, không thể thu hồi (kèm quyền cấp phép lại theo cả điều khoản phi thương mại lẫn thương mại trả phí) để sử dụng, sửa đổi, tái tạo và phân phối đóng góp của bạn như một phần của dự án này. Giữ nguyên ghi công bên thứ ba; đừng thêm firmware độc quyền hay thông tin xác thực riêng của thiết bị vào kho.
