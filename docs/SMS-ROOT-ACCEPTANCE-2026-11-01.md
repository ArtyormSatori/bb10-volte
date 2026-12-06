# Tiến độ nghiệm thu SMS và lần Root đầu tiên (2026-11-01)

Đường cơ sở phát hành là `v0.5.0-r13`, commit `983fea1897bde45b6fe739855386ed849a50e836`.
r14 đã hoàn thành lần Root đầu tiên trên Mac／Q20 và Windows／Passport, sau khi khởi động lại bằng menu bình thường đều tự khôi phục Root, dịch vụ và LTE IMS.
SMS ngắn gốc hai chiều, SMS dài hai đoạn, hai tin nhắn độc lập cùng nội dung đều bình thường; sau lần gửi cuối cùng hơn 180 giây không thấy gửi thêm.
Bộ đếm gốc chỉ đọc hai đầu đều là captured 5／correlated 5, số lỗi bằng 0; công tắc nhật ký chẩn đoán đã khôi phục.
Người dùng xác nhận âm thanh hai chiều và LTE bình thường, SIP hiển thị hai lần bắt máy và cúp máy đầy đủ. Cuộc gọi lần này khoảng 7–10 giây, không thay thế được kiểm tra 35 giây trong lịch sử hay kiểm tra dài hạn.
Phạm vi và hash bằng chứng gốc xem [nghiệm thu SMS đã khử nhạy cảm](../materials/sms-device-validation-2026-11-01.json).

Đã đối chiếu lại 11 workspace nguồn: tài liệu đối chiếu dữ liệu trả về mới thêm của SQC100-4, commit `675fbe3`, đã hợp nhất vào ứng cử viên vòng này;
các commit nguồn còn lại đã nằm trong lịch sử tích hợp, hoặc hash file khớp với ảnh chụp gốc đã xem xét của r13.
File chưa nộp còn giữ trong workspace lịch sử không bị dọn hay ghi đè, ứng cử viên không đưa lại code cũ đã bị triển khai thống nhất thay thế.

## Đã sửa

- Nâng cấp firmware gốc trên Windows trước đây chỉ nhận diện `Writing 100%`, không nhận diện được định dạng thật của autoloader là
  `[ Writing 0x0092C044 ] [############## 100 ##############]`.
  Giờ cả hai định dạng đều nhận diện được, đồng thời từ chối `Writing 100 bytes`, số `100` trong địa chỉ hex và tiến độ chưa hoàn tất.
  Dùng nhật ký flash thực máy Passport sẵn có để phát lại kiểm chứng, không chứa định danh thiết bị trong nhật ký.
- Root trên Windows trước đây có thể chấp nhận kết quả chỉ có ghi xong, chỉ có `Done.`, hoặc mã thoát bằng 0 nhưng có lỗi bảo mật.
  Giờ thành công thông thường yêu cầu ghi xong, sau đó có `Done.`, mã thoát bằng 0 và không có lỗi.
  Chỉ khi giai đoạn OS sau khi ghi đầy đủ xuất hiện hai lỗi bảo mật rõ ràng của AutoRoot v4, mã thoát 73 và không có lỗi khác,
  mới giữ điều kiện tiếp tục theo công thức đã biết. Ngoại lệ này không áp dụng cho radio hay nâng cấp firmware gốc.
- Root trên Windows trước đây khởi động tiến trình con flash trước, rồi mới kiểm tra nhật ký đã tồn tại hay chưa; việc mở lại cùng cửa sổ giai đoạn có thể kích hoạt lần flash thứ hai trước.
  Giờ tạo độc quyền nhật ký trước khi khởi động tiến trình con, giai đoạn đã có sẽ không khởi động lại.
- Root trên Windows giờ xử lý đầu ra cuối không có dòng mới, tránh bỏ sót lỗi cuối cùng; file kết quả ghi nguyên tử,
  yêu cầu mật khẩu và định danh thiết bị dùng quy tắc khử nhạy cảm sẵn có, tiến trình con nhận trực tiếp đầu vào console đã mở.
- Lần khởi động đầu tiên của hệ thống gốc sẽ được DHCP cấp địa chỉ USB `/30` mới; việc truy vấn cố định `169.254.0.1`
  sẽ bỏ sót điện thoại chưa Root. Giờ chỉ suy ra đối tác từ giao diện USB đang hoạt động của BlackBerry duy nhất, gắn với địa chỉ máy này,
  trên Windows còn gắn thêm số hiệu giao diện. Từ chối nhiều giao diện ứng cử viên, APIPA `/16` thông thường, địa chỉ không phải link-local,
  chuyển hướng HTTP và phản hồi phát hiện quá lớn; Mac đồng thời đọc và kiểm tra mặt nạ mạng thực.
  Kiểm tra SSH tiền Root cũng gắn với đối tác thực tế, giữ kiểm tra khóa host nghiêm ngặt,
  không coi lỗi kết nối địa chỉ cũ hay không có cấu hình đã lưu là bằng chứng điện thoại hiện tại chưa Root.
- Nhật ký của Passport lâu chỉ hiển thị `Resetting Device`, sau khi kết thúc mới ghi một dòng định danh thiết bị đã khử nhạy cảm hoặc yêu cầu mật khẩu,
  yêu cầu gốc không được giữ, không thể chỉ dựa vào dòng đó để xác định nguyên nhân chờ. Đã tái hiện vấn đề yêu cầu mật khẩu chưa có dòng mới bị đệm;
  giờ khi nhận diện được yêu cầu mật khẩu đầy đủ sẽ ghi ngay trạng thái chờ không chứa mật khẩu hay văn bản gốc, không cần đợi tiến trình thoát.
  Lần thử đầu tiên đã kết thúc không quan sát thấy ghi image; nhật ký, kết quả và trạng thái khóa gốc được giữ đầy đủ, không ghi là Root thành công.
- Sau khi cài đặt lần đầu ứng cử viên SMS riêng trên Q20, IMS kích hoạt SIGSEGV trong trình tải động QNX.
  Bản sửa giữ hai header LOAD gốc; liệt kê phụ thuộc trên cùng máy qua, bản cũ thì có thể tái hiện ổn định lỗi trình tải.
  Sau đó bản sửa đã thực sự khởi động, code trong ánh xạ gốc là RX, bộ đệm là RW; lần đăng ký đó bị timeout, chưa có nghiệm thu SMS hay cuộc gọi.
- Điện thoại mới flash AutoRoot v4 có thể chưa có `/var/addons`; kiểm tra trước chỉ đọc không còn yêu cầu nó phải tồn tại trước,
  chỉ tạo thư mục thiếu khi kích hoạt. File hay symlink giữ chỗ vẫn bị từ chối. Sửa này đã hoàn tất cài đặt trên Passport mới flash.
- Root-v2 không có `/var/rootdata`, chẩn đoán quyền chung đổi sang dùng thư mục chuyên dụng ngẫu nhiên dưới `/var`,
  trình dọn chỉ chấp nhận đúng ba file của chẩn đoán, không thể nhờ đó dọn payload hay file khác.
- Đầu ra qua pipe của công cụ gốc trên Mac sẽ đệm yêu cầu mật khẩu; giờ đầu ra đi qua terminal, đầu vào vẫn nối trực tiếp tới terminal gốc đã tắt echo,
  mật khẩu không đi qua chuyển tiếp nhật ký. Hồi quy terminal thật và yêu cầu gốc trên Q20 đều đã kiểm chứng.
- Tài nguyên đầu tiên LDR_00 của `loaders.dat` trong gói upstream đã ghi đè header của archive, thực máy Q20 báo CRC không khớp.
  Đổi sang trích loader có chữ ký đầy đủ tương ứng từ `cap.exe` cùng hash cố định, kiểm tra file nguồn, đoạn nén, hash kết quả giải nén và gzip CRC.
  Không sửa CRC của dữ liệu hỏng, cũng không chấp nhận loader tùy ý; Q20 đã tải thành công tài nguyên đã sửa.
- Chạy bằng mã nguồn Mac và gói ứng dụng dùng chung khóa flash trong thư mục người dùng, tránh đổi thư mục mã nguồn rồi không thấy giai đoạn đang chạy.
- Sau khi công cụ gốc trên Mac ghi và nộp chữ ký xong, lần kết nối lại USB thừa từng gây `LIBUSB_ERROR_OTHER`.
  Bản vá theo hash cố định và từng byte chỉ bỏ qua lần kết nối lại thừa cuối cùng, giữ nguyên khởi động lại, đóng và dọn dẹp gốc.
  Tổng cộng 16 nhóm mô phỏng hàm trên ARM64/Intel qua; kiểm tra chữ ký ARM64, đọc phiên bản Q20, firmware vô tuyến và hai giai đoạn Root đều kết thúc bình thường trên thực máy.
  Biên nhận thất bại của OS gốc được giữ nguyên, đồng thời ghi riêng lần đọc lại sau khởi động và lần ghi bù firmware vô tuyến, không đổi phán đoán thành công.
  Xem [phạm vi sửa và thay đổi mã nguồn tương đương](MACOS-NATIVE-TOOL-REPAIR.md).
- Môi trường chạy Python hiện tại trên Mac đọc siêu dữ liệu USB trả về `EHOSTUNREACH`, cùng đối tác đó qua curl hệ thống trả về XML bình thường.
  Yêu cầu phát hiện trên Mac đổi sang dùng HTTP client của hệ thống, giới hạn đối tác USB `/30` duy nhất và địa chỉ nguồn, tắt proxy và curlrc,
  không theo chuyển hướng, không truyền thông tin đăng nhập, đồng thời giới hạn thời gian và kích thước phản hồi. Mẫu máy, phiên bản và trạng thái thiết lập lần đầu của hệ thống gốc Q20 đã thực sự đọc về.

## Kiểm tra đã hoàn thành

| Kiểm tra | Kết quả | Ranh giới |
| --- | --- | --- |
| Toàn bộ kiểm tra đơn vị và hồi quy trên Windows | 624 mục, 622 qua, 2 bỏ qua | Kiểm tra symlink quyền thông thường và kiểm tra terminal chỉ dùng cho POSIX |
| Kiểm tra bổ sung symlink trên Windows | Chạy qua cầu nối quản trị viên | Chỉ chạy kiểm tra chọn file trong thư mục tạm, không liên quan tới điện thoại |
| Toàn bộ kiểm tra đơn vị và hồi quy trên macOS | 624 mục đều qua | Gồm Tk, yêu cầu terminal thật, quy trình Root và mô phỏng SMS ARM/Thumb |
| Hồi quy khóa flash toàn cục sau đó | Windows, Mac mỗi bên 19 mục qua | Gồm kiểm tra khóa mới xuyên thư mục mã nguồn |
| Biên dịch mã nguồn và kiểm tra riêng tư file công khai | Qua | Không gồm cấu hình SSH riêng, SIP gốc hay số điện thoại |
| DMG Mac r13 đã phát hành kiểm tra trước trên Q20 đã kết nối | Qua | SQC100-2, 10.3.3.3216, Root, hash file gốc, payload thống nhất hợp lệ |
| Trạng thái Q20 trước và sau lần kiểm tra trước đầu tiên | Unicom Trung Quốc, LTE, IMS `200 OK` | Thuộc đường cơ sở payload cũ; không phải bằng chứng cuộc gọi của ứng cử viên hiện tại |
| Thu thập chỉ đọc nhật ký IMS cơ sở của Q20 | Thành công | Trong lần bắt đó không có SMS MESSAGE, không thể dựa vào đó phán SMS gửi nhận bình thường |
| Image so sánh thoại và image SMS chính thức | Chế độ thoại vẫn khớp r13; dịch vụ chính thức bật sửa SMS | Image chạy thực máy hai đầu khớp từng byte với kết quả tạo của r14 |
| Lần khởi động đầu tiên của ứng cử viên SMS riêng trên Q20 | Thất bại: SIGSEGV của trình tải QNX | Đã dừng và khôi phục cấu hình bình thường, chưa gửi SMS kiểm tra |
| Liệt kê phụ thuộc của bản sửa Q20 | Qua | Chỉ kiểm chứng trình tải có thể liệt kê phụ thuộc, không chạy chương trình chính IMS |
| Khởi động thực tế và ánh xạ của bản sửa Q20 | Qua | IMS còn sống, code RX, bộ đệm RW; đăng ký timeout, chưa chứng minh mạng khả dụng |
| Khôi phục gốc và lần Root đầu tiên trên Passport | Ghi đầy đủ bản gốc rồi hoàn tất Root OS và radio; UID 0 hợp lệ | Giai đoạn gốc chạy qua lối vào nghiệm thu riêng, không thay thế nghiệm thu thao tác GUI đầy đủ |
| Khởi động lại bằng menu bình thường trên Passport | Root và dịch vụ thống nhất tự khôi phục, LTE, IMS `200 OK` | Sau đó SMS và thoại hai chiều ngắn hạn qua, xem bản ghi đã khử nhạy cảm |
| Khôi phục hệ thống gốc trên Mac của Q20 | Sau khi ghi xong OS, công cụ cũ báo lỗi kết nối lại, sau đó giao diện đọc gốc và phát hiện đều xác nhận hệ thống mục tiêu; radio qua đầy đủ | Giữ biên nhận thất bại và bản ghi khôi phục riêng, không gọi giai đoạn cũ là thành công |
| Lần Root đầu tiên trên Mac của Q20 | OS, radio đều hoàn tất 100%, ký, Done, kết thúc thành công và mã thoát 0; sau lần khởi động đầu tiên khóa mới có UID 0 hợp lệ | Sau đó khởi động lại bằng menu bình thường, Root và ứng cử viên SMS tự khởi động, LTE IMS 200 OK; không phải nghiệm thu lần đầu dùng GUI đầy đủ |
| Khởi động lại bằng menu bình thường với ứng cử viên SMS riêng trên hai máy | Không cần mở lại BlackBerry World, Root, dịch vụ và LTE IMS `200 OK` tự khôi phục | Nghiệm thu nhận tin và cuộc gọi thực tế ghi riêng |
| Khởi động Rosetta của công cụ gốc Intel | Khởi động trực tiếp theo cùng cách của sản phẩm, mã thoát 0, đầu trợ giúp hợp lệ | Không gồm flash khi kết nối điện thoại Intel; nhật ký thất bại môi trường DYLD của trình bao bọc arch ban đầu được giữ lại |

Gói Mac dùng file đã phát hành, SHA-256 là
`0a251d01c327c776d912920a26c7ee0f86f8b12be97e9e91623f77f52397082c`.
Trạng thái thiết bị gốc và nhật ký SIP chỉ lưu trong thư mục nghiệm thu riêng của vòng này, bản ghi công khai không chứa nội dung liên lạc hay dữ liệu danh tính.

## Nghiệm thu cuối cùng và phạm vi phát hành

- Q20 SQC100-2／Unicom 460-01, Passport SQW100-4／di động 460-00, đều là OS 10.3.3.3216.
- Mỗi đầu gửi nhận một SMS ngắn, một SMS dài hai đoạn, hai SMS độc lập cùng nội dung. Mỗi đầu bốn tin nhắn Hub, năm đoạn MT, không nhầm tin cùng nội dung thành trùng lặp.
- Tin nhắn Q20 cuối cùng hiển thị trên Passport lúc 23:51; kiểm tra lại lúc 23:59 vẫn chỉ có hai tin SAME, SMS dài không gửi thêm. Số đếm hai đầu ổn định ở 5/5.
- RP-ACK gốc có header In-Reply-To và gateway trả về 200. Nhật ký ẩn giá trị liên kết và số tham chiếu RP, không có bản bắt gói dạng text đầy đủ; không nói trường chưa quan sát của trình phân tích là khớp từng trường trên đường.
- Cuộc gọi hai chiều đều có INVITE 200, ACK, BYE 200, người dùng xác nhận âm thanh hai bên và LTE. Lần lặp đường cơ sở đầu tiên và một lần không bắt máy được không tính là qua sau khi sửa.
- Hai đầu sau khi khởi động lại bằng menu bình thường không mở lại BlackBerry World, Root, dịch vụ, LTE IMS đều tự khôi phục; giai đoạn gốc của lần Root đầu tiên đã xong, lần đầu dùng GUI đầy đủ vẫn chưa bao phủ.
- Giữ lại lần Root-v2 cũ thất bại, lần kết nối lại OS Mac cũ thất bại, màn hình đen khi khởi động lại trực tiếp riêng trên Windows và bản ghi khôi phục, không viết lại biên nhận thất bại.
- Dịch vụ chính thức lần này bật image SMS gốc giống hệt thực máy; ims_rrm gốc, đường lệnh cuộc gọi và cơ chế dừng khôi phục sẵn có được giữ.
- Kiểm tra gói phát hành, ký công chứng, đóng băng mã nguồn và kiểm tra tải xuống kèm theo trong release-validation.json. SMS trên Q10, tổ hợp mẫu máy／nhà mạng khác, flash USB Intel, nâng cấp GUI đầy đủ trên hệ thống cũ và độ ổn định dài hạn không nằm trong phạm vi qua thực máy lần này.
