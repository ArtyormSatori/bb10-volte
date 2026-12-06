> Chỉ để nghiên cứu lịch sử. Không được cài bởi bản desktop hay bản di động r20. Dịch vụ hiện tại dùng payload thống nhất r18 đã rà soát.

# Khôi phục sau khi khởi động lại trên Passport Telecom

Baseline lần này là phương án Telecom đã được Cursor triển khai và chạy thông trên Passport SQW100-4. Trước tiên sao lưu đầy đủ 304 file từ điện thoại, kiểm tra từng mục trong 15 file payload của danh sách gốc. Wrapper điều khiển gốc có SHA-256 là `e1206f67ca8a48100de53a68523c65c22448e0728b92bfcb1e12f627cf729eb7`, lần này chỉ cập nhật wrapper Python đó, 14 mục payload còn lại gồm module gốc, thành phần IMS, driver mã hóa phần mềm, yêu cầu cấu hình và shell khởi động đều giữ nguyên từng byte.

## Mục thiếu và thứ tự khôi phục

Quy trình Telecom gốc vẫn là kiểm tra thủ công trong 1.800 giây. Hết hạn, nó dừng IMS theo thiết kế, khôi phục nguồn DCA và UE0/voice0, đồng thời xóa cờ ưu tiên dữ liệu. Telecom vừa không nằm trong danh sách cho phép tự khởi động, hàm cấu hình tự động cũng chưa nối vào đường khởi động lạnh nhanh của Telecom. Vì vậy kiểm tra thủ công thành công không đồng nghĩa với việc sau đó chạy lâu dài được hay tự khôi phục sau khi khởi động lại.

Trạng thái tại chỗ của lần khởi động lại này là: SIM thuộc 460-11, UE0, dịch vụ khẩn cấp GSM/460-00, không có IMS riêng; provider phần mềm đã bị khởi động lại bình thường xóa sạch. Tiến trình tên độc lập đã chạy trong chu kỳ bật máy mới, nhưng nó đã không ép “中国电信” lên mạng dịch vụ khác một cách đúng đắn. Bản vá tên không sửa tham số radio hay IMS.

Trước tiên đối chiếu và lưu trữ bản ghi chạy cũ đã khôi phục, lưu lại bốn file DCA gốc lên máy tính và kiểm tra hàm băm, ghi ưu tiên dữ liệu qua quy trình DCA gốc của Cursor. Chủ máy khởi động lại bình thường từ menu nguồn để baseband của Passport đọc lại UE1. Lần này không coi chế độ máy bay là khởi động lạnh cho baseband. Sau khởi động lạnh đã khôi phục LTE bình thường 460-11, tiến trình tên tự khôi phục “中国电信”.

## Thay đổi wrapper

- Đưa cấu hình cơ bản của Telecom vào phạm vi tự khởi động “có thể cấp phép bằng biên nhận máy thật”, tiếp tục yêu cầu biên nhận cuộc gọi hai chiều, âm thanh hai bên, LTE và hội thoại SIP đầy đủ; không ghi trước cờ thành công.
- Biên nhận Telecom thêm ràng buộc vân tay của SIM hiện tại. Trước khi cấu hình tự động, kiểm tra lại biên nhận, cờ bền vững, kế hoạch sao lưu DCA và SIM hiện tại; một SIM khác của cùng nhà mạng cũng không được dùng chung biên nhận của SIM này.
- Trình quản lý tự động trước tiên nối lệnh gọi Telecom sớm nhất của `prepare_connection` công cộng sang quy trình Passport, rồi ở giai đoạn cấu hình gọi đường khởi động lạnh nhanh `telecom_ensure_lte` vốn đã chạy thông, đồng thời ghi kế hoạch khôi phục DCA vào journal lần này. Kết nối tầng dưới, bản vá IMS gốc và cấu hình APN giữ nguyên phương án gốc.
- Kiểm tra thủ công vẫn dùng chế độ kiểm tra có hạn. Sau khi người dùng nghiệm thu, bật cổng AutoRoot v4 hiện có, trình quản lý chính thức sau khi khởi động lại bình thường đi theo đường dịch vụ tự động gốc, không tạo deadline kiểm tra thủ công hay watchdog thủ công. Khi dừng vẫn khôi phục cấu hình theo kiểm tra thuộc quyền gốc và giữ provider phần mềm tới khi khởi động lại bình thường, không gỡ provider khi đang trực tuyến.

Bộ khôi phục tại chỗ độc lập này chỉ bao quát SIM Telecom đã nghiệm thu trên máy này. Bộ lập lịch đổi SIM chung của các phiên khác và tích hợp chương trình Windows/Mac là công việc khác, không viết lại trực tiếp trong lần này.

## Nghiệm thu

Tiến độ hiện tại, hàm băm cấu hình và kết quả gọi thoại/khởi động lại thực tế xem tại [bản ghi tại chỗ](../../materials/passport-telecom-recovery-2026-10-31.json). Trước khi bản ghi hoàn tất, đăng ký IMS thủ công không đồng nghĩa với vượt qua nghiệm thu gọi thoại hai chiều hay tự khởi động lại.

```powershell
python -m unittest discover -s experiments/passport_telecom_recovery -p 'test_passport_*.py' -v
```

57 kiểm tra gồm giữ provider gốc, bảo vệ tiến trình và cấu hình lạ, cùng tự khởi động Telecom, lease cũ hết hạn không ảnh hưởng trình quản lý tự động, từ chối đổi SIM cùng nhà mạng và thuộc quyền của kế hoạch DCA. Khởi động lại thật và âm thanh vẫn lấy chủ máy và tín hiệu tại chỗ làm chuẩn.

Lần thử tự động đầu tiên đã kích hoạt nhưng bỏ sót nhánh Telecom sớm nhất của hàm công cộng, rơi vào chờ bị động của IMS gốc; máy tính dừng lại trước mọi cấu hình provider/IMS, giữ lại bản ghi chưa đạt của lần đó. Bản thứ hai bổ sung nhánh đó, đồng thời dùng trực tiếp mã nguồn thực tế của `prepare_connection` công cộng để thêm kiểm tra hồi quy. Bản thứ hai đã vượt qua khởi động lại bằng menu thực tế: trình quản lý mới do autoroot-v4-addon khởi động, thời gian từ trình quản lý tới đăng ký trực tuyến là 36,334 giây, số lần máy tính khởi động là 0. Nó không có lease thủ công hay watchdog trong chu kỳ bật máy hiện tại; tổng thời gian bật máy chưa đo.

Sau khi khởi động lại, kiểm tra thấy nguồn omadm đã về trạng thái trường thiếu gốc đã sao lưu, ba nguồn còn lại vẫn là nội dung data_centric riêng. Tất cả đều thỏa điều kiện “nội dung gốc hoặc nội dung ứng dụng riêng” mà bộ kiểm tra trong kế hoạch gốc của Cursor cho phép; giá trị UE gốc là 1, LTE Telecom bình thường và IMS trực tuyến. Script quan sát báo cáo trạng thái thực tế theo đó, không ghi lại DCA để thỏa assertion quá chặt.

Nghiệm thu cuối: sau khi khởi động lại bình thường, cổng bật máy tự đăng ký, sau đó rút USB để hoàn tất nghiệm thu gọi đến, gọi đi, âm thanh hai bên và LTE, tên do chủ máy xác nhận là đúng. Sau khi tín hiệu bắt máy, thời gian lần lượt khoảng 5,872/13,741 giây, 55 mẫu đều là LTE. Hạn thủ công gốc là 16:16:57 giờ địa phương; kiểm tra lại lúc 16:17:40 vẫn là cùng trình quản lý tự động và cùng tiến trình IMS gốc, giữ connected/200 OK và LTE, thư mục hiện tại không có lease hay watchdog. Lúc này tiến trình tự động đã chạy khoảng 13 phút, không được diễn đạt là đã hoàn tất kiểm tra ngâm dịch vụ tự động 30 phút.

Snapshot riêng cuối cùng gồm 365 file, 8.929.918 byte, tải về xong tất cả hàm băm đều đạt. SIP đầy đủ và file danh tính chỉ lưu trong thư mục riêng; bản ghi công khai chỉ chứa kết luận và tham số đã ẩn thông tin nhạy cảm.
