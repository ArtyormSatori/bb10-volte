# Dùng một thiết bị khác làm đối chiếu IMS

Phương án này do chính thiết bị BB10 lấy tham số mạng và hoàn thành xác thực SIM (hiện kiểm chứng trên Q10); việc cài đặt không cần cắm điện thoại Android bên cạnh. Giá trị của việc đối chiếu bằng Android là xác nhận thẻ và gói cước có cung cấp được thoại IMS bình thường hay không, đồng thời phân biệt trạng thái của thẻ, kết nối dữ liệu và điện thoại. Lần đối chiếu thực tế này dùng Lenovo TB350XC / Android 12, với thẻ còn lại trong cặp thẻ chính/phụ cùng nhà mạng.

Thẻ chính/phụ dù cùng một gói cước vẫn có định danh SIM riêng, không được sao chép IMSI, IMPI, IMPU hay kết quả xác thực của thẻ kia. Dự án này suy ra định danh từ USIM đang cắm trong thiết bị BB10.

## Phương pháp chỉ đọc trên Android

1. Dùng thiết bị do chính mình cho phép gỡ lỗi, bật USB debugging và xác nhận ủy quyền máy tính trên điện thoại. Dùng ADB trong [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) chính thức.
2. Chạy `adb devices -l`, chọn đúng thiết bị. `$deviceSerial` dưới đây phải thay bằng số serial thiết bị hiển thị trên máy này.
3. Tạo thư mục riêng, đọc danh sách dịch vụ; tên dịch vụ mỗi hãng công bố khác nhau.

   ```powershell
   $deviceSerial = 'Thay bằng số serial thiết bị của bạn'
   New-Item -ItemType Directory -Force private/android-control
   adb -s $deviceSerial shell dumpsys -l > private/android-control/services.txt
   adb -s $deviceSerial shell getprop ro.product.model
   adb -s $deviceSerial shell getprop ro.build.version.release
   ```

4. Các dịch vụ đọc được thực tế trên chiếc Lenovo lần này gồm những mục sau. Mục nào không tồn tại hoặc bị từ chối truy cập thì ghi lại kết quả, không vì thế mà thay baseband hay flash cấu hình.

   ```powershell
   adb -s $deviceSerial shell dumpsys -t 12 mtkIms > private/android-control/mtkIms.txt
   adb -s $deviceSerial shell dumpsys -t 12 telephony_ims > private/android-control/telephony_ims.txt
   adb -s $deviceSerial shell dumpsys -t 12 phone > private/android-control/phone.txt
   adb -s $deviceSerial shell dumpsys -t 12 telephony.registry > private/android-control/telephony.registry.txt
   adb -s $deviceSerial shell dumpsys -t 12 carrier_config > private/android-control/carrier_config.txt
   adb -s $deviceSerial shell dumpsys -t 12 connectivity > private/android-control/connectivity.txt
   ```

5. Trong đầu ra riêng, đối chiếu lần lượt: IMS đã đăng ký chưa, khả năng thoại MMTEL có dùng được không, kết nối dữ liệu IMS đã thiết lập chưa, loại IP và P-CSCF mà mạng trả về. Cuối cùng dùng trình quay số hệ thống kiểm tra thực tế âm thanh hai chiều; công tắc cấu hình và trạng thái đăng ký mỗi thứ chỉ chứng minh được một tầng.

`mtkIms` là tên triển khai của riêng chiếc Lenovo này, không áp dụng được cho mọi thiết bị Android. Nền tảng Qualcomm có một bộ dịch vụ QMI/nhà cung cấp khác; thiết bị HarmonyOS cũng không thể giả định mở cùng giao diện ADB hay system dump. Ưu tiên dùng chẩn đoán chỉ đọc mà chính thiết bị đó đã cho phép.

## Cách dùng kết quả đối chiếu cho thiết bị BB10

| Quan sát | Dùng để đánh giá | Không được sao chép trực tiếp |
| --- | --- | --- |
| Thẻ cùng nhà mạng đăng ký được và gọi HD được | Phía nhà mạng có dịch vụ IMS dùng được | Định danh riêng hay thông tin xác thực phiên của thẻ khác |
| IMS APN, loại IP | Hướng cấu hình kết nối dữ liệu | Địa chỉ động của thiết bị khác tại thời điểm đó |
| P-CSCF, tuyến, QCI | Kết nối chuyên dụng IMS đã thiết lập | Ghi cứng P-CSCF tạm thời thành cấu hình lâu dài |
| Khả năng thoại MMTEL | Thiết bị này hiện cung cấp được thoại IMS | Cho rằng bộ chọn thoại thông thường của thiết bị BB10 đã cho phép |
| Quay số hệ thống thành công và âm thanh hai chiều | Cuộc gọi đầu cuối hiện tại thành công | Chỉ dựa vào biểu tượng thanh trạng thái để kết luận tương đương |

Nhật ký đối chiếu có thể chứa số điện thoại, IMEI, định danh SIM và tài liệu xác thực, giữ trong `private/`. Đối ngoại chỉ tổng hợp trạng thái, thời gian và kết luận đã ẩn danh.

## Tài liệu gốc

- [Kiến trúc IMS của AOSP](https://source.android.com/docs/core/connect/ims): quan hệ giữa framework và triển khai IMS của nhà cung cấp.
- [Mã đọc ISIM của AOSP](https://android.googlesource.com/platform/frameworks/opt/telephony/+/81ddb88/src/java/com/android/internal/telephony/ims/IsimUiccRecords.java): việc đọc file IMPI, IMPU, DOMAIN của ISIM; đây không phải thuộc tính thông thường mà ứng dụng bất kỳ cũng đọc được.
- [Định nghĩa UIM của libqmi](https://github.com/linux-mobile-broadband/libqmi/blob/main/data/qmi-service-uim.json): định nghĩa công khai để truy vấn trạng thái thẻ và ứng dụng. Lần này Q10 được thư viện gốc kiểm chứng chỉ đọc USIM READY, không có ISIM.
- [Tài liệu tác giả qmicli](https://www.freedesktop.org/software/libqmi/man/latest/qmicli.1.html): cổng chẩn đoán để phân biệt trạng thái thẻ, kết nối dữ liệu và trạng thái IMS; thiết bị BB10 không phụ thuộc trực tiếp công cụ này.
- Việc suy ra định danh và triển khai thực tế trên BB10 xem [Giải thích thiết kế](DESIGN.md).
