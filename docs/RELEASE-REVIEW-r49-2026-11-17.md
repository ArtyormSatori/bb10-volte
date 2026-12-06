# Đánh giá tích hợp r49 — 2026-11-17

Ứng cử được đánh giá tích hợp triển khai khả năng chống chịu mạng sau r48 và quá trình điều tra từ chối cuộc gọi, tiếp theo là các thay đổi đóng gói r49 / mobile 0.1.0.49. Đây là đánh giá và kiểm chứng của người duy trì tích hợp, không phải đánh giá độc lập lần hai. macOS vẫn đóng băng ở r43.

## Phạm vi và phát hiện

- Đã đánh giá mọi thay đổi mới so với bản phát hành r48, bao gồm chờ mạng, các giai đoạn thử native, chuyển đổi SIM, quyền sở hữu và khôi phục radio/lựa chọn, truyền tải USB và ghim khóa máy chủ, ánh xạ trạng thái desktop/mobile, riêng tư chẩn đoán, đầu vào phát hành và hướng dẫn song ngữ.
- Đã tái hiện và sửa một race khi tắt trước nhật ký IMS đầu tiên: trình quản lý đang chạy bị ngắt trong lúc bàn giao hoặc chờ SIM trước đây để nguyên lựa chọn thủ công thuộc sở hữu. `unified_service.locked_prepare()` giờ kiểm chứng bản cài đặt và khôi phục lựa chọn thuộc sở hữu cùng chế độ radio dưới khóa quản lý khi bị tắt tường minh. Tắt máy bình thường và khôi phục dựa trên nhật ký giữ nguyên đường hiện có. Kiểm thử chèn lỗi thất bại trước bản sửa và qua sau bản sửa, bao gồm cả lan truyền lỗi dọn dẹp.
- Đã kiểm chứng băm canonical chính xác của tải trọng r48 đã xuất bản được chấp nhận để nâng cấp và mọi file đã thay đổi đều nằm trong tập cập nhật được phép. Các ranh giới sao lưu gốc, ABI native, cùng SIM và nhà mạng/khởi động lại hiện có vẫn giữ nguyên.
- Các kiểm thử từ chối cuộc gọi bác bỏ hai vị trí vá native được đề xuất; chúng không tái hiện hay sửa giao diện cuộc gọi đến lặp lại được báo cáo. Phép biến đổi IMS trong sản phẩm giữ nguyên so với r48. Trình phân tích ngoại tuyến chỉ xuất số lượng/mã trạng thái có giới hạn và từ chối ghi đè file hiện có.
- Cả tám đầu nhánh remote có sẵn đều đã là tổ tiên của main. Stash cũ trước r13 mô tả các thay đổi đã tích hợp tại commit r13 đã ghi; nó không được áp lại lên công việc sau đó. Ảnh chụp khôi phục local giữ nguyên các object gốc của nó và các thay đổi working-tree ban đầu.

## Các kiểm tra ứng cử đã hoàn thành

| Kiểm tra | Kết quả quan sát được |
| --- | --- |
| Toàn bộ bộ kiểm thử Windows Python 3.14.9 | 1.198 kiểm thử; 1.133 qua, 65 bỏ qua; không lỗi/thất bại |
| Bộ kiểm thử chống chịu mạng và hủy | 34 qua, gồm ba kiểm thử ranh giới hủy mới |
| Ma trận SMS ARM/Thumb | 192 tổ hợp model/PLMN trên ba nền ASLR: 576 lần thực thi; kiểm tra cấu trúc ELF qua |
| Bao phủ từ chối cuộc gọi | Hồi quy đường native và riêng tư đã chạy trong toàn bộ bộ local |
| Đầu vào công khai | Danh sách cho phép Git, băm tải trọng, quét riêng tư, liên kết Markdown, bản dịch đã tạo và kiểm tra biên dịch đã qua |
| Gói mobile native | Build bằng toolchain đã ghim đã qua; chữ ký nhà phát hành, 65 file đã cài và 64 digest SHA-512 asset BAR đã kiểm chứng |
| Website | Kiểm tra JavaScript, 23 kiểm thử tĩnh và 32 kiểm thử trình duyệt đã qua |

Quá trình tự kiểm tra tệp thực thi Windows riêng cho bản phát hành, kiểm chứng qua lại kho lưu trữ mã nguồn, CI Ubuntu/Windows cuối cùng và kiểm tra ẩn danh GitHub/R2/website được ghi cùng bản phát hành đã xuất bản. Bỏ qua kiểm thử không phải là qua; phạm vi bao phủ POSIX theo nền tảng và fixture native riêng khác nhau giữa Windows local và CI công khai.

## Giới hạn còn lại

Không liên hệ hay thay đổi điện thoại nào. Chờ mạng, đối chiếu radio, thử lại an toàn, lựa chọn tường minh và USB động cần kiểm thử trên thiết bị theo từng phiên bản. Bằng chứng mẫu máy/nhà mạng/cuộc gọi/SMS/dữ liệu hiện có vẫn gắn với thiết bị và phiên bản gốc của nó. Mức dùng pin chưa được đo. Không tuyên bố nghiệm thu phát hành mới nào cho Windows 10, Intel Mac hay macOS.

Báo cáo giao diện cuộc gọi đến lặp lại vẫn chưa được giải quyết. Xem [bản điều tra](CALL-REJECTION-INVESTIGATION-2026-11-17.md), [hướng dẫn mạng](NETWORK-RESILIENCE.en.md) và [ghi chú phát hành](RELEASE-r49.en.md).
