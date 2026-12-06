# Bản thử nghiệm ISIM + KT (450-08) VoLTE

> **Bản thử nghiệm cho Issue #10 (`SQC100-5` / OS `10.3.3.3216` / KT M Mobile `450-08` dùng ISIM).**
> File `/radio/bin/ims_rrm`, `/etc/carrier/config/0.xml` và `/base` gốc vẫn **100% chỉ đọc**.
> Vẫn giữ đầy đủ bản sao lưu 4 file trên desktop + điện thoại và lệnh `restore` một bước.

## Bản thử nghiệm này bổ sung gì (trên nền `v0.5.0-r52`)

1. **Cổng thử ISIM theo yêu cầu (`allow_isim: true`)**: Chỉ được kiểm soát chặt chẽ bởi file `/var/bb10_volte-exp-trial.json` (chỉ root mới có). Không có file đó thì hành vi của `r52` gốc không đổi.
2. **Bản sao runtime đã xác minh của `0.xml` gốc (`allow_stock_default_xml: true`)**: BB10 `10.3.3.3216` gốc không kèm XML KT `450-08` (chỉ có XML SKT `450-05` / `175.xml`), nên SIM KT sẽ dùng dự phòng `0.xml`. Bản này xác minh SHA-256 chính xác của `0.xml` và tạo bản sao runtime được quản lý với các cài đặt `data_apns` và `ims` của bạn mà không sửa file gốc.
3. **Tham số JSON chỉnh được (`kt-45008-trial.json`)**: Bạn có thể đổi `ims.apn`, `ims.ip_family`, `ims.home_domain`, `data_apns` hoặc `ims.sms` mà không cần chờ bản build mới.
4. **Trace chẩn đoán đã ẩn thông tin nhạy cảm**: Ghi lại `isim_status`, `preloaded_carrier_config`, `observed_data_apn` và các sự kiện đăng ký `ims_rrm` đã che bớt (`UICCRequired`, `ISIM`, `P-CSCF`, mã trạng thái `REGISTER`) mà không để lộ IMSI, IMEI, IMPI, IMPU, số điện thoại hay IP.

## Hướng dẫn từng bước

Giữ Classic kết nối qua USB với Root SSH đang hoạt động (cùng cặp ghép mà ứng dụng desktop dùng).

### Bước 1 — Chạy probe chỉ đọc trước

```bash
python tools/kt_isim_trial.py probe
```

Kiểm tra `observed_data_apn`, `isim_status`, `preloaded_carrier_config` và `downloaded_carrier_config_present`.
- Nếu `observed_data_apn` khác `lte.ktfwing.com`, hãy cập nhật `data_apns` trong `kt-45008-trial.json` trước.

### Bước 2 — Áp cấu hình thử nghiệm và cài đặt

```bash
python tools/kt_isim_trial.py apply --config kt-45008-trial.json
```

Lệnh này sao lưu 4 file nhà mạng gốc của bạn (điện thoại + máy tính), cài đặt backend thử nghiệm và đẩy `kt-45008-trial.json` lên.

### Bước 3 — Khởi động lại bình thường và kiểm tra trạng thái

1. Dùng **menu nguồn** của điện thoại để khởi động lại bình thường.
2. Mở khóa điện thoại, chờ 2–3 phút trên LTE, rồi chạy:

```bash
python tools/kt_isim_trial.py status
```

- **Nếu `ims == "connected"` và `register_status == "200 OK"`**: rút cáp USB và thử gọi đi, gọi đến (kiểm tra xem 4G có ở trên LTE thay vì rớt xuống 3G CSFB không, và kiểm tra âm thanh hai chiều), và SMS!

### Bước 4 — Nếu lần đầu thử không đăng ký được

Trước khi báo lại, bạn có thể thử hai tinh chỉnh tham số KT phổ biến nhất bằng cách sửa `kt-45008-trial.json` rồi chạy lại `apply` → khởi động lại bình thường → `status`:
1. Đổi `"apn": "ims.ktfwing.com"` → `"apn": "ims"` (nếu `status` vẫn kẹt ở `waiting_for_ims_apn`).
2. Đổi `"ip_family": "IPv4v6"` → `"ip_family": "IPv6"` (hoặc `"home_domain": "auto"` → `"ims.kt.com"`).

Nếu vẫn lỗi, vui lòng dán trực tiếp output JSON đã ẩn thông tin nhạy cảm của `probe` và `status` vào Issue #10 (không cần IMSI/IMEI/số điện thoại/log gốc).

### Bước 5 — Khôi phục sạch về gốc bất cứ lúc nào

```bash
python tools/kt_isim_trial.py restore
```

Sau đó khởi động lại điện thoại bình thường từ menu nguồn.
