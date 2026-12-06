> Chỉ để nghiên cứu lịch sử. Không được cài bởi bản desktop hay bản di động r20. Dịch vụ hiện tại dùng payload thống nhất r18 đã rà soát.

# Sửa tên nhà mạng Telecom trên Passport

Áp dụng cho Passport SQW100-4 / WINDERMERE4ROW / BB10 10.3.3.3216 đã xác minh trong lần này. Chủ máy xác nhận tên ở phía trên đã đổi từ `460-11` thành “中国电信”. Bản ghi xem tại [nghiệm thu tại chỗ](../../materials/passport-operator-name-validation-2026-10-31.json).

Bảng gốc `BBSE-se13-network-override-list.txt` trên điện thoại có 9.231 byte, SHA-256 `bddd9ab02035490838c39c2ca33668d920753083153ffcd209a640d28febf810`, thiếu 460-11. Lưu toàn bộ văn bản gốc vào bản sao lưu riêng, rồi nối thêm một dòng UTF-8 duy nhất `中国电信|中国电信|460|11` vào cuối bản sao, SHA-256 của bản sao là `48cf1cf31f55f5fe5c0632ae70283a2a282724270180a5ae9905f8ec562c9f59`.

`name.py` dùng `pathmgr_symlink` của QNX để trỏ đường dẫn bảng tên sang bản sao, rồi chỉ cập nhật tên dài/ngắn của `current_ons` trong UICC. RUM của hệ thống và navigator theo đó tự hiển thị “中国电信”, không ghi vào các đối tượng hạ nguồn này. Bảng gốc không bị ghi đè byte nào; [tài liệu QNX](https://www.qnx.com/developers/docs/6.5.0SP1.update/com.qnx.doc.neutrino_lib_ref/p/pathmgr_symlink.html) nói rõ link trong bộ nhớ này sẽ biến mất khi khởi động lại.

Thư mục triển khai `/var/rootdata/passport_operator_name` độc lập với thư mục thử nghiệm Telecom hiện có, gồm `name.py`, `start.sh` của thư mục này, cùng `device/native.py`, `device/device_info.py` sao chép từ mã nguồn có hàm băm cố định (khi triển khai đổi tên thành `native.py`, `device_info.py`). Hàm băm của bốn file được ghi vào manifest riêng của thư mục này, trước khi chạy sẽ đọc lại từng mục; máy này chỉ cấp PathTrust cho đúng nhóm file đó.

`name.py install` tạo `/var/addons/passport-operator-name/init/start.sh` và cờ enabled riêng. Script khởi động chờ Root hoàn tất tối đa 120 giây, rồi tiến trình tên kiểm tra lại mỗi 10 giây. Khi cùng SIM đang ở LTE thuộc 460-11, không chuyển vùng và dịch vụ bình thường thì bổ sung tên; không ghi đè tên thương hiệu không phải số đã có, khi chuyển sang mạng khác thì gỡ lớp phủ của mình. Khi tắt, trước tiên gỡ cờ enabled của thành phần này, chờ tiến trình làm việc thoát; nó sẽ dọn link trong bộ nhớ của mình. Link lạ, nội dung bảng lạ đều được giữ nguyên và từ chối ghi đè.

Lần này đã xác minh hàm băm file cổng, chạy thủ công cổng thực tế, chạy lặp lại dùng chung một tiến trình làm việc và tên hiển thị trên đầu điện thoại. **Chưa nghiệm thu khởi động lại bình thường bằng menu**, không được coi việc chạy cổng thủ công tương đương với vượt qua kiểm tra khởi động lại trên máy thật.

Trước khi thao tác lần này, hạn 1.800 giây của dịch vụ thử Telecom gốc đã hết, chương trình gốc tự hoàn tất khôi phục cấu hình, tiến trình IMS trống; `200 OK` còn sót lại không phải bằng chứng đăng ký hiện tại. Bản vá này chỉ sửa tên, không khởi động, dừng hay viết lại dịch vụ VoLTE Telecom gốc, cũng không sửa giấy phép tự khởi động của nó. Cuộc gọi và vào mạng sau khởi động lại của Telecom nên được nghiệm thu riêng theo quy trình gốc.

Kiểm tra tại chỗ:

```powershell
python -m unittest discover -s tests -p test_passport_operator_name.py -v
```

7 bài kiểm tra bao quát nhiều trạng thái dịch vụ trên Passport, thẻ gán lỗi sai, chuyển vùng, dịch vụ khẩn cấp, lớp phủ tên khác, giữ nguyên bảng gốc, giữ nguyên tên thương hiệu thật, cô lập khôi phục sau khi đổi thẻ, giữ các trường không phải tên mới, và trường hợp thiếu thư mục cha addons khi cài đặt.
