# Lưu trữ riêng về khắc phục sự cố và các lỗi đã gặp

Các nội dung này dùng để hiểu bằng chứng và tránh lặp lại sai lầm. Thứ tự thao tác chính thức xem [Hướng dẫn cài đặt](../INSTALL.md).

| Thử nghiệm / Phán đoán sai | Kết quả thực tế | Kết luận rút ra |
| --- | --- | --- |
| Alt+phải Shift+H, nhập escr ở trang cài đặt | Mở Assistant hoặc không phản hồi | Không được giả định cổng vào của nền tảng cũ dùng được trên máy BB10 này |
| Mở escreen:// từ thanh địa chỉ trình duyệt, liên kết web | Trình tìm kiếm nhảy tới hoặc toast "không mở được" | Không dựa vào cổng màn hình kỹ thuật để hoàn thành phương án này nữa |
| Kết nối USB bằng Sachesi | Tìm kiếm liên tục | Chuyển sang chuỗi Root/USB mạng/SSH thực sự hoạt động |
| AppWorld cứ tải mãi | Xuất hiện Term49, sau đó root SSH dùng được | Việc kích hoạt Root và việc cửa hàng kết nối thành công là hai điều kiện khác nhau |
| Term49 pidin không có quyền | Tồn tại `/tmp/root.done` | Quyền của terminal ứng dụng thường không bằng quyền root SSH; kiểm tra bằng UID hiệu lực |
| Đã có 4G và SMS nên IMS chắc bình thường | `ims` ánh xạ tới 3gnet thường | Dữ liệu 4G, PDN riêng cho IMS, đăng ký IMS, thoại thực tế phải nghiệm thu riêng từng cái |
| Chép nguyên tham số IMS của một máy Android khác | Đối chiếu đọc được IPv6/P-CSCF/MMTEL | Tham số lấy từ mạng và SIM của chính máy Q10, không sao chép danh tính, khóa, MBN của thiết bị khác |
| Khởi động IMS trước hay lập APN trước | Cả hai thứ tự đều không có tuyến đường hợp lệ | Trở ngại cốt lõi là cấu hình chọn nền tảng/giao diện, không đơn thuần là thứ tự trước sau |
| Danh sách mạng IMS_always_on | Bộ phân tích trên máy thực tế là văn bản boolean | Phỏng đoán kiểu dữ liệu vô ích; phương án mảng sau đó bị từ chối ngoại tuyến |
| Tạo IPsec SA trả về 22 liền đoán sai độ dài khóa | Thuật toán NULL có sẵn trong triển khai gốc, nhưng nhà cung cấp phần mềm bị vô hiệu | Đọc phạm vi thuật toán và trạng thái nhà cung cấp; sau khi khôi phục nhà cung cấp phần mềm gốc, kiểm tra tổng hợp trên máy và đăng ký thực tế đều qua |
| Ghi PPS đặt tùy chọn thoại là 3 liền cho là đã có hiệu lực | EFS vẫn 00 | Gọi API gốc 20 byte theo giá trị mới được 03; PPS/API/NV dùng cách liệt kê khác nhau |
| LTE Voice Support=true tức là hỗ trợ VoLTE | IMS Voice Support độc lập = false | Phân biệt hai trường NAS; số TLV của truy vấn và thông báo cũng khác nhau |
| REGISTER 200 tức là gọi thành công | Vòng quay số đầu tiên diễn ra sau khi cửa sổ giới hạn kết thúc; vòng thứ hai đang trực tuyến vẫn thất bại | Phải ghi lại thời hạn thực tế và PID của từng vòng, phân biệt giao dịch SIP |
| Trực tuyến nhưng gọi hai chiều thất bại | Cuộc gọi đến bị lựa chọn domain trên máy từ chối 488; cuộc gọi đi chuyển sang CS báo NO_SRV | Sau khi sửa chính xác nhánh VoPS thoại thường trong bản sao tách biệt, xuất hiện cuộc gọi IMS thật |
| Đọc toàn bộ slog không lọc theo phiên bản | Lẫn bản ghi và lỗi của tiến trình trước | Chỉ dùng PID hiện do mình sở hữu và thời điểm của lần này |
| Cửa sổ dài chỉ lấy nhật ký một lần ở cuối | Bản ghi tạo VPN sớm nhất bị ghi đè, lúc dừng lại xuất hiện profile mới | Giữ liên tục bằng chứng quyền sở hữu, sau khi dừng lấy thêm một lần, và dùng stdout của tiến trình con đó để bổ sung chứng cứ |
| Dọn dẹp gặp VPN lạ vẫn tiếp tục xóa | Triển khai gốc thận trọng từ chối xóa, nhà cung cấp thuật toán vẫn bật | Chỉ xóa UID của chính mình khi có đủ bằng chứng; không được gỡ đối tượng lạ chỉ để "dọn cho sạch" |
| Thoát SSH tương đương kết thúc tác vụ trên điện thoại | Rút USB khiến kết nối máy tính bị reset, nhưng bài kiểm tra trên điện thoại vẫn sống | Đối chiếu tiến trình trên điện thoại và cơ chế khôi phục độc lập; dịch vụ dài hạn cần xác định rõ vòng đời của mình |
| Lệnh khởi động lại xong thấy USB phản hồi liền cho là đã bật | Có lần dừng ở logo BlackBerry, người dùng nhấn nút nguồn một lần để đặt lại rồi mới về màn hình chính | Phản hồi USB, màn hình chính, 4G và SSH phải kiểm tra riêng, không được flash mù nhiều lần |
| Gói gốc bb10mt chạy trực tiếp trên Windows | Thiếu libusb, LZO, DLL OpenSSL | Cố định nguồn/phiên bản/kiến trúc của dependency; LZO cần đúng tên DLL tương ứng |
| Đợi tiến trình con thoát rồi mới đọc PIPE | Đầu ra pidin của QNX làm đầy ống nhỏ, kiểm tra trước khi cài đặt hết thời gian | Dùng tệp tạm riêng để hứng đầu ra, giữ lại thời gian chờ; đã chặn trước khi sửa cấu hình mạng |
| Chỉ tin tệp Python, không tin shell lối vào | Chạy run.sh báo Operation not permitted | Khi cài đặt, cấp quyền pathtrust cho từng tải trọng và lối vào addon; lối vào do máy tính điều khiển cũng kiểm tra rõ ràng |
| Root Python dùng trực tiếp -c | BB10 cấm rõ lối vào -c khi euid0 | Lưu chẩn đoán đã xem xét thành tệp, rồi thực thi theo quy trình pathtrust của môi trường Root |
| Lúc cài đặt cấp pathtrust liền cho là sau khởi động lại vẫn đủ | Nhật ký Root chứng minh lối vào addon đã chạy, nhưng run.sh mà nó gọi chưa được cấp quyền lại | Addon mỗi lần sau khi Root sẵn sàng sẽ cấp quyền rõ ràng cho lối vào tầng tiếp theo rồi mới khởi động dịch vụ |
| Tiến trình IMS thoát trước liền khôi phục mạng ngay | QNX khi tắt máy có thể kết thúc IMS trước; lúc đó carrier cũng đang tải lại, việc khôi phục tự động gây xung đột | Lối thoát gốc không phải stop rõ ràng thì giữ lại sổ sách; lần khởi động sau đối chiếu, tránh tải lại băng tần giữa lúc tắt máy |
| Đối tượng PPS tồn tại liền cho là thuộc tính cũng còn | Sau khởi động lại đối tượng tự tạo vẫn còn, nhưng thuộc tính không bền đã biến mất, đọc được đối tượng rỗng | Dùng sổ sách cài đặt để xác nhận đối tượng của mình, cho phép ghi lại đối tượng rỗng hoặc khôi phục; có trường lạ vẫn dừng lại |
| PowerShell 5.1 kế thừa đường dẫn mô-đun của phiên bản khác | Tự động nhập mô-đun Authenticode thất bại | Tập lệnh đã ký tải mô-đun của chính nó rõ ràng từ PSHOME hiện tại; kiểm tra riêng 5.1 và 7 |
| Áp cùng một nhóm quyền kế thừa OI/CI cho cả tệp và thư mục một cách đệ quy | Một số tệp trong thư mục lưu trữ thành ACL rỗng, không đọc được | Chỉ đặt quyền kế thừa ở gốc thư mục riêng, các mục con kế thừa bình thường; đã khôi phục và kiểm tra từng tệp trong 224 tệp riêng đều đọc được |

## Các lần khôi phục đã xảy ra

Một lần thử nghiệm khiến mạng tạm thời chỉ còn gọi khẩn cấp. Sau khi khôi phục cấu hình gốc và người dùng đặt lại máy, màn hình chính và 4G của China Unicom đã trở lại, sau đó kiểm tra độc lập trạng thái XML, PPS và APN gốc. Không vì vậy mà flash thêm firmware lạ.

Một vòng khác vì nhật ký dài bị ghi đè nên giữ lại hai VPN của mình. Lần khắc phục đầu tiên dừng lại khi bằng chứng chưa đủ, không sửa thiết bị; sau khi bổ sung nhật ký muộn và bằng chứng stdout của cùng một tiến trình, xóa profile của mình và khôi phục nhà cung cấp thuật toán. Thất bại này trở thành căn cứ cho việc kiểm tra quyền sở hữu và lấy bổ sung sau khi dừng như hiện nay.

Nhật ký gốc, cấu hình gốc, phiên bản lỗi và các điểm kiểm tra đầy đủ của các sự kiện này được lưu trong hồ sơ riêng của thí nghiệm gốc. Thư mục công khai chỉ giữ kết luận, điều kiện kích hoạt, hướng giải quyết; mã cài đặt hiệu lực được duy trì riêng, tránh để người dùng chạy nhầm thí nghiệm đã bỏ.

## Hết thời gian chờ khi khởi động sau khi dọn dẹp ứng dụng (tối 2026-10-27)

Bản 0.1.0 sau khi chờ hệ thống IMS thoát đã không kiểm tra lại kết quả mạng sẵn sàng lấy được vài phút trước đó. APN IMS độc lập không kết nối trong 45 giây liền bước vào khôi phục rồi thoát; màn hình desktop vẫn hiển thị 4G không chứng minh dịch vụ vẫn đang chạy. Tại hiện trường từng thấy trong lúc khôi phục, trình quản lý di động báo cáo tải lại internet nhiều lần, trong PPS thiếu mục internet và IMS. Việc tải lại XML gốc một lần không sửa được, khởi động lại bình thường thì khôi phục; không cài lại ứng dụng, cũng không flash lại firmware. Bằng chứng hiện có không thể kết luận việc gỡ ứng dụng gây ra lỗi này.

Bản 0.3.1 bổ sung kiểm tra lại mạng sau khi chờ thoát, tối đa ba vòng chờ APN IMS và dấu trạng thái của lần khởi động hiện tại. Việc thử lại chỉ chờ kết nối AlwaysOn gốc khôi phục, tiếp tục kiểm tra danh tính và quyền sở hữu cấu hình, không đặt lại băng tần gốc nhiều lần. Các trường hợp biên bổ sung bao phủ đổi SIM, mất LTE, cấu hình bị chương trình khác sửa và dừng chủ động.

Ngoài ra phát hiện BB10 thiếu shell `rmdir`, khiến kiểm tra trước thành công để lại thư mục tạm rỗng. Trình dọn dẹp mới dùng Python 3.2 xóa từng tệp đã đối chiếu của lần này rồi xóa thư mục rỗng; thư mục cũ và thư mục có nội dung không rõ không dọn hàng loạt.

Bản đã gia cố tự đăng ký sau khi khởi động lại bình thường, và đã nghiệm thu qua cuộc gọi ngắn hai chiều bằng trình quay số hệ thống cùng âm thanh hai phía; 208 mẫu vẫn giữ LTE / IMS connected. Từ lúc Root sẵn sàng đến khi đăng ký mất khoảng 4 phút 42 giây, không được coi gợi ý "Root thành công" là đã gọi được. Thời lượng thực tế, phạm vi bằng chứng gốc và các mục chưa kiểm tra xem [biên bản nghiệm thu](../VALIDATION.md); trình ghi kết thúc không ảnh hưởng dịch vụ thường trú.

## Các trường hợp biên trong lúc tăng tốc khởi động (2026-10-28)

Phần chờ hơn 4 phút chủ yếu đến từ quy trình khởi động không có profile của IMS gốc: sau khoảng 300 giây chờ cấu hình còn khoảng 60 giây chờ thoát ACL. Chỉ rút ngắn giới hạn chờ của trình quản lý sẽ báo lỗi sớm hơn, không làm tiến trình gốc thoát sớm hơn. Bản 0.3.2 đổi sang xác nhận hai lần trạng thái rảnh, cùng một ảnh gốc và nhật ký PID hiện tại rồi tối đa gửi một lần SIGTERM; khi không chứng minh được điều kiện thì vẫn chờ bị động, không dùng lệnh kết thúc cưỡng bức.

Lần này lại quan sát thấy REGISTER 200 toàn cục của hệ thống lúc mới khởi động lại là giá trị cũ, trong khi public status thực tế là disconnected. Việc bàn giao sớm phải kết hợp nhật ký không profile của PID gốc hiện tại, ảnh tiến trình thực tế, thư mục cuộc gọi trống và không có VPN đang hoạt động, không được chỉ nhìn một trường đăng ký.

Máy tính gửi `/proc/boot/shutdown -S reboot` từng gây màn hình đen, nhấn nhanh nút nguồn không phản hồi; không lấy được trạng thái SSH đã xác thực mới trong giai đoạn đó. Chủ máy nhấn giữ nút nguồn rồi khởi động bình thường. Nguyên nhân lần bất thường này chưa xác định, lưu riêng, không tính là nghiệm thu khởi động lại bình thường. Sau đó khởi động lại từ menu nguồn trên điện thoại trở về màn hình chính bình thường, đăng ký tự động cũng thành công. Nghiệm thu hằng ngày dùng khởi động lại từ menu điện thoại, không lặp lại lệnh khởi động lại từ máy tính đó.

Sau khi khôi phục bằng nhấn giữ, lần khởi động lại từ menu bình thường tiếp theo, thời gian từ Root sẵn sàng đến đăng ký IMS lần lượt là 43.498 và 44.698 giây. Lần sau tính từ BootTime của hệ thống đến lúc đăng ký vẫn cần 227.698 giây, không được quảng cáo thời gian đăng ký sau Root thành thời gian bật toàn bộ máy. Phạm vi chính xác xem [biên bản tăng tốc](../../materials/startup-latency-2026-10-28.json).

Root Python 3.2 trên BB10 cấm tham số `-c`. Kiểm tra trước biên dịch chỉ đọc đổi sang dùng tệp tập lệnh đã lưu tạm và cấp quyền, không thay đổi giới hạn này; mã cài đặt thực tế đều qua biên dịch trên điện thoại và đọc lại hàm băm.
