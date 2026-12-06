# Các mẫu BB10, firmware và tham khảo runtime 3 nhà mạng được hỗ trợ

Danh mục chuẩn mà máy có thể đọc trong kho này:
- Nghiên cứu mẫu máy và phần cứng: [device-support.json](../../../../materials/device-support.json)
- Tương thích và bằng chứng lịch sử: [compatibility-matrix.json](../../../../materials/compatibility-matrix.json)
- Chính sách cho phép runtime: [carrier_policy.py](../../../../device/carrier_policy.py)
- Firmware và hàm băm công cụ đã xác minh: [sources.json](../../../../materials/sources.json) và [first-run-tools.json](../../../../materials/first-run-tools.json)

Truy vấn trực tiếp qua CLI: `python tools/ai_skill.py models` hoặc `python tools/ai_skill.py models --variant <SQX100-Y>`.

---

## 1. Ma trận phần cứng đầy đủ 16 mẫu máy (yêu cầu OS `10.3.3.3216`)

Cả **16 mẫu máy × 3 nhà mạng = 48 mục** đều **mở để kích hoạt** (`admission: true`). Trạng thái kiểm tra lịch sử trong [compatibility-matrix.json](../../../../materials/compatibility-matrix.json) cung cấp thông tin cho người dùng mà không chặn việc thử trên các hậu tố chưa kiểm tra hoặc bị giới hạn băng tần.

| Họ máy | Biến thể | `Board_Type` đã chốt | Băng tần FDD-LTE tại Trung Quốc | ID firmware `3216` gốc | Công thức Auto-Root | Ghi chú vận hành riêng theo mẫu máy |
| --- | --- | --- | --- | --- | --- | --- |
| **Q10** | `SQN100-1` | *(bất kỳ Q10 hợp lệ nào)* | B5 | `stock-q10` | Có | Dùng chung engine Q10; vùng phủ LTE tại chỗ phụ thuộc vào B5/khả năng có băng tần. |
| **Q10** | `SQN100-2` | *(bất kỳ Q10 hợp lệ nào)* | — | `stock-q10` | Có | Băng tần LTE Bắc Mỹ/khu vực; kiểm tra phần trùng FDD với nhà mạng địa phương. |
| **Q10** | `SQN100-3` | *(bất kỳ Q10 hợp lệ nào, ví dụ `R085`)* | B3, B8 | `stock-q10` | Có | Baseline phần cứng Q10 chính; đã kiểm tra thoại/SMS 3 nhà mạng. |
| **Q10** | `SQN100-4` | *(bất kỳ Q10 hợp lệ nào)* | — | `stock-q10` | Có | Dùng chung engine Q10; kiểm tra băng tần LTE có sẵn tại địa phương. |
| **Q10** | `SQN100-5` | *(bất kỳ Q10 hợp lệ nào)* | B5 | `stock-q10` | Có | Dùng chung engine Q10; B5 trùng với China Telecom ở nhiều khu vực. |
| **Classic (Q20)** | `SQC100-1` | `CLASSICROW` | B1, B3, B5, B8 | `stock-classic` | Có | Chủ máy đã xác nhận gọi thoại, SMS và dữ liệu 3 nhà mạng. |
| **Classic (Q20)** | `SQC100-2` | `CLASSICATT` | B1, B3, B5 | `stock-classic` | Có | Đã kiểm tra 3 nhà mạng; SMS MO Telecom r46 `telecom_mo_ack` đã xác minh trên SIM thật. |
| **Classic (Q20)** | `SQC100-3` | `CLASSICVZW` | B3 | `stock-classic` | Có | Chủ máy đã xác nhận gọi thoại cơ bản, SMS và dữ liệu 3 nhà mạng. |
| **Classic (Q20)** | `SQC100-4` | `CLASSICNA` | B1, B5 | `stock-classic` | Có | Bước chuẩn bị Root trên Windows thêm `UseDNS=no` vào `sshd_config` để tránh kẹt DNS di động. |
| **Classic (Q20)** | `SQC100-5` | *(chưa chốt; đã thấy `CLASSICVZWNC`)* | — | `stock-classic` | Có | Đã xác minh preflight trên máy mới (`r44+`); kiểm tra vùng phủ LTE tại địa phương. |
| **Passport (Q30)** | `SQW100-1` | `WINDERMEREEMEA` | B1, B3, B8 | `stock-passport` | Có | Đã kiểm tra Mobile (gồm `460-07`), Unicom, Telecom; cần khởi động lại thêm khi chuyển Unicom ↔ Mobile/Telecom. |
| **Passport (Q30)** | `SQW100-2` | *(chưa xác nhận)* | — | `stock-passport` | Có | Danh tính sản xuất chưa được xác nhận trong hồ sơ công khai; mục này vẫn mở. |
| **Passport (Q30)** | `SQW100-3` | *(chưa chốt; đã thấy `WINDERMERENA`)* | — | `stock-passport` | Có | Đã xác minh nâng cấp `3216` gốc, AutoRoot v4 và cài đặt `0.1.0.44+` trên phần cứng. |
| **Passport (Q30)** | `SQW100-4` | `WINDERMERE4ROW` | B1, B3, B8 | `stock-passport` | Có | Đã kiểm tra Mobile, Unicom, Telecom; cần khởi động lại thêm khi chuyển Unicom ↔ Mobile/Telecom. |
| **P'9983** | `SQK100-1` | `KHANE` | B3 | `stock-q10` | Có | Dùng chung firmware `stock-q10`; chủ máy đã xác nhận gọi thoại, SMS và dữ liệu 3 nhà mạng. |
| **P'9983** | `SQK100-2` | *(chưa chốt)* | B5 | *(không kèm theo)* | **Không** | Mở cho VoLTE và ứng dụng di động **khi đã Root trên `10.3.3.3216`** với hàm băm gốc khớp; **không** thử flash firmware lần đầu bằng loader chưa xác minh. |

---

## 2. Gói firmware gốc `10.3.3.3216`

Được xác minh bằng SHA-256 trong [sources.json](../../../../materials/sources.json) trước khi giải nén hoặc build image Root:

- **`stock-q10`** (`SQN100-1..5`, `SQK100-1`):
  - Archive: `Q10_10.3.03.3216_SQN100-1-2-3-4-5.7z` (`sha256: 1cd4d70fe2fd0ebc7155d54deeb6cc4b45cc74b75dca76305a6fe6ffd7cec1e4`)
  - Đã giải nén: `Q10_10.3.03.3216_SQN100-1-2-3-4-5.exe` (`sha256: 18ab9ab0da25ad4dfb0f2a885aad81ddf2119c484d5b9b0b392a3472eedfa207`)
- **`stock-classic`** (`SQC100-1..5`):
  - File: `Q20_10.3.03.3216_STA100-1-2-3-4-5-6.exe` (`sha256: d83b04dc9bb3e12b9b6a29b05d2aeb6350cabb6fca85866c231609ba575821e2`)
- **`stock-passport`** (`SQW100-1..4`):
  - Archive: `Passport_10.3.03.3216.7z` (`sha256: bddf3c0df422f2b594619dc436296dc1210b184a8841f3492dd0dd5fbb3931a7`)
  - Đã giải nén: `Passport_10.3.03.3216_SQW100-1-2-3-4.exe` (`sha256: 2c5b7759ba83e50cad96217a285fbfb2cc14f60438903757c9067e1571a03ed4`)

---

## 3. Chọn nhà mạng và kiến trúc runtime (`r65` / Mobile `0.2.7.0`)

1. **Tự động chọn theo PLMN gốc**:
   - Đọc PLMN gốc của USIM đang hoạt động (`MCC=460`, không yêu cầu ISIM; `kind` của SIM phải có bit USIM `2` được đặt và bit ISIM `16` đã xóa; China Broadnet `460-15` được báo rõ là `china_broadnet_unsupported`):
     - `460-00`, `02`, `04`, `07`, `08` → `mobile` (China Mobile, APN `cmnet` / `cmwap`, fallback gốc đã chốt SHA-256 là `404.xml` + bootstrap APN rỗng/mặc định đã chuẩn hóa OI khi BB10 ánh xạ HPLMN mới hơn sang `0.xml`)
     - `460-01`, `06`, `09` → `unicom` (China Unicom, APN `3gnet` / `wonet` / `uninet`, fallback gốc đã chốt SHA-256 là `36.xml`)
     - `460-03`, `05`, `11`, `12` → `telecom` (China Telecom, APN `ctnet` / `ctlte`, fallback gốc đã chốt SHA-256 là `446.xml` với proxy CTWAP `10.0.0.200:80` đã chết bị loại bỏ)
   - Từ r55 trở đi có thể thử China Mobile `460-13` và các PLMN gốc khác khi USIM hiện tại và XML nhà mạng gốc khớp. Từ r59/r60, các profile nhà mạng Schema 2 nước ngoài/tùy chỉnh theo yêu cầu rõ ràng (`/var/bb10_volte-exp-trial.json`, dựa trên danh mục tham khảo ngoại tuyến Apache-2.0 của AOSP `materials/overseas-carriers.json`) cho phép thử SIM ngoài 460, bao gồm `allow_isim` tùy chọn (giữ nguyên `EF_IMPU`/`EF_IMPI` của ISIM gốc trên thẻ USIM+ISIM), `allow_stock_default_xml` (bootstrap `0.xml`), các núm IR.92/IMS PPS tùy chọn (`UsePreconditions` boolean, `SIP_Timer_CSFB` tính bằng giây, `IPsec`, `SIP_transport`, `RegExpiration`) và tự động đồng bộ route host P-CSCF trên các interface di động `msm*` đang hoạt động đã xác minh. Từ r64 / mobile `0.2.6.0`, các thử nghiệm nước ngoài (`operator == 'other'`) mặc định giữ chế độ đa RAT gốc của baseband (gọi `restore_lte_mode()` thay vì ép `LTE-only`, giữ CSFB và khả năng tương thích modem toàn cầu/Verizon), với `lte_only: true` theo yêu cầu rõ ràng trong Schema 2 nếu nhà mạng yêu cầu ép chỉ dùng LTE; hành vi với `460-*` ở Trung Quốc đại lục không đổi. Mọi mục trong danh mục nước ngoài vẫn là `untested` trên phần cứng BB10. Xem [hướng dẫn PLMN và chẩn đoán](../../../../docs/NETWORK-DIAGNOSTICS.md).
   - Đồng thời áp dụng lớp phủ tên nhà mạng SE.13 dạng volatile và hiển thị `current_ons` dạng số dự phòng (`中国移动` / `中国联通` / `中国电信`) trên cả 12 MNC được chấp nhận mà không chạm vào file chỉ đọc `/base/etc/network/BBSE-se13-network-override-list.txt`.
2. **Toàn vẹn file nhị phân gốc chỉ đọc**:
   - `/radio/bin/ims_rrm` và 5 file nhị phân radio/hệ thống QNX gốc còn lại **không bao giờ bị sửa trên `/radio` hay `/base`**.
   - Dịch vụ xác minh cả 6 mã SHA-256 gốc và chạy bản sao runtime đã xác minh được quản lý dưới `/var/bb10_volte` với:
     - **`mt_voice_binary`** (`r47+`, cả 3 nhà mạng): Đặt `MediaDialog.EarlySdp=0` trong khi giữ `MediaDialog.Omit200OkSdp=1` để các cuộc gọi MT có precondition được trả lời trong `183 Session Progress` đáng tin cậy sẽ bỏ SDP trùng lặp bất hợp pháp trong `200 OK (INVITE)` (sửa lỗi mất tiếng), trong khi các cuộc gọi MT không có precondition vẫn đính kèm câu trả lời SDP bắt buộc theo RFC 3261.
     - **`sms_ack`** (cả 3 nhà mạng): Xử lý việc chêm RP-ACK cho SIP `MESSAGE` đến.
     - **`telecom_mo_ack`** (`r46+`, China Telecom `460-03`/`05`/`11`/`12`): Tổng hợp `RP-ACK` 3GPP cục bộ (`03 <RP-MR>`) sau SIP `202 Accepted` + IPC `0x1014` để `qct_rrm` giải phóng slot SMS MO thay vì để SMS Telecom đã gửi xong kẹt ở trạng thái `"Sending..."`.
     - **Chỉ báo 7 chấm trên thanh trạng thái BlackBerry của Classic** (`r46+`): Phát lên `/pps/system/navigator/status/bb_service?critical` khi VoLTE đang đăng ký chủ động trên LTE trong lần bật máy hiện tại, và xóa ngay khi mất LTE/IMS, bật chế độ máy bay, tắt, khôi phục hay thoát, trong khi vẫn giữ nguyên mọi trạng thái BlackBerry Infrastructure thật.
