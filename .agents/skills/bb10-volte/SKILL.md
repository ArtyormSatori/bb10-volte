---
name: bb10-volte
description: >-
  Nhận diện các biến thể phần cứng BlackBerry 10 (QNX OS 10.3.3.3216) và vận
  hành VoLTE thống nhất cho 3 nhà mạng Trung Quốc (China Mobile, Unicom,
  Telecom), cài đặt ứng dụng điện thoại BB10 gốc, ghép nối SSH, nâng cấp
  firmware gốc 10.3.3.3216, chuẩn bị/flash AutoRoot v4 và khôi phục cấu hình
  trên cả 16 mẫu máy được hỗ trợ (Q10 SQN100-1..5, Classic/Q20 SQC100-1..5,
  Passport/Q30 SQW100-1..4, Porsche Design P'9983 SQK100-1..2). Dùng mỗi khi
  người dùng yêu cầu phát hiện, root, ghép nối, cài đặt, cập nhật, xử lý sự
  cố hoặc khôi phục VoLTE trên thiết bị BlackBerry 10 trong kho này.
---

# Skill Agent VoLTE cho BB10 (`bb10-volte`)

Vận hành `bb10-volte` một cách an toàn và xác định trên cả **16 biến thể phần cứng BlackBerry 10 được hỗ trợ** (`SQN100-1..5`, `SQC100-1..5`, `SQW100-1..4`, `SQK100-1..2`), **3 nhà mạng Trung Quốc đại lục** (`460-00/02/04/07/08` China Mobile, `460-01/06/09` China Unicom, `460-03/05/11/12` China Telecom) và **các nhà mạng thử nghiệm nước ngoài/tùy chỉnh theo yêu cầu rõ ràng** (danh mục tham khảo ngoại tuyến Apache-2.0 của AOSP + cấu hình Schema 2 thuộc quyền root + tự động đồng bộ route host P-CSCF) bằng CLI JSON không giao diện [ai_skill.py](../../../tools/ai_skill.py) (cũng có thể gọi qua [bb10_skill.py](./scripts/bb10_skill.py)).

## 0. Phạm vi và quy tắc an toàn không thể thỏa hiệp

1. **Chỉ dùng BB10 gốc (QNX `10.3.3.3216`)**:
   - Dự án này nhắm tới **BlackBerry 10 OS `10.3.3.3216` (QNX ARM 32-bit)** dùng bản sao runtime `/radio/bin/ims_rrm` đã xác minh và provisioning qua SSH/BAR.
   - Nếu BlackBerry Passport của người dùng đã được flash sang **Android 11 (LineageOS 18.1)**, dừng ngay và chỉ họ sang dự án chị em: `https://github.com/Octo-o-o-o/qcom32-volte` (`https://qcom32-volte.octoooo.com/`).
2. **Dùng `tools/ai_skill.py`, không dùng `tools/bb10.py` cũ**:
   - [ai_skill.py](../../../tools/ai_skill.py) điều khiển engine thống nhất 3 nhà mạng cho 16 mẫu máy hiện tại (`AutoClient`), trình cài đặt ứng dụng di động gốc (`MobileAppInstaller`), trợ giúp ghép nối và quy trình firmware/Root.
   - **Không** chạy `tools/bb10.py` cũ chỉ hỗ trợ một nhà mạng cho các thiết lập thông thường của người dùng.
3. **Không lưu trữ thông tin xác thực và PII**:
   - **Không bao giờ** hỏi hay truyền mật khẩu khóa máy/thiết bị qua cờ CLI, script, log, commit hay báo cáo. Công cụ flash gốc sẽ hỏi trực tiếp trong cửa sổ console riêng của nó khi cần.
   - **Không bao giờ** in hay commit khóa riêng SSH, nội dung `private/`, IMSI, ICCID, PIN hay số điện thoại.
4. **Lỗi SSH không chứng minh được máy “chưa Root”**:
   - `connection_refused`, `authentication_failed` hay `connection_setup_required` chỉ có nghĩa là SSH hiện chưa kết nối — điện thoại có thể đã Root rồi (ví dụ SSH AutoRoot chưa kịp kích hoạt sau khi bật máy, hoặc máy tính này chưa được ghép nối). Luôn hỏi chủ máy hoặc ghép nối trước khi gợi ý flash lại có tính phá hủy.
5. **Thao tác phá hủy cần xác nhận rõ ràng của người dùng**:
   - Nâng cấp lên `10.3.3.3216` gốc (`firmware flash-upgrade`) và flash AutoRoot lần đầu (`firmware flash-root`) **xóa toàn bộ dữ liệu người dùng trên điện thoại**. Không bao giờ truyền `--confirm-erase-device` nếu chưa có xác nhận rõ ràng của người dùng trong cuộc trò chuyện hiện tại.
6. **Không bao giờ ép dừng daemon radio và không bao giờ giả mạo việc bắt máy**:
   - Không bao giờ chạy `kill`/`slay` lên `ims_rrm`, `qct_rrm` hay `io-pkt`. Hãy làm theo hướng dẫn khởi động lại bình thường bằng menu nguồn.
   - Đăng ký IMS `200 OK` là cần thiết nhưng **không** phải là chấp nhận cuối cùng: luôn nhờ người dùng tự xác minh cuộc gọi đi + gọi đến bằng trình quay số gốc (`>= 00:35` âm thanh đã kết nối), LTE được giữ và SMS.
7. **Ranh giới giấy phép**:
   - Được cấp phép theo [Giấy phép phi thương mại PolyForm 1.0.0](../../../LICENSE): miễn phí cho cá nhân/phi thương mại; dịch vụ flash/cài đặt thu phí, bán điện thoại cài sẵn hay phân phối lại thương mại cần xin phép thương mại trả phí trước qua `octoooo@octoooo.com`.
   - Bản desktop macOS bị đóng băng ở `v0.5.0-r43`; bản desktop Windows (`r65`) và ứng dụng di động BB10 gốc (`0.2.7.0`) vẫn tiếp tục nhận cập nhật. Bản phát hành r64 / `0.2.6.0` mặc định giữ chế độ di động đa RAT gốc cho các thử nghiệm nước ngoài (`operator == 'other'`) (giải phóng mọi ghi đè `LTE-only` cũ từ `r60`–`r63`), bổ sung nút bật Schema 2 `lte_only` theo yêu cầu trên Desktop/CLI/Mobile (mặc định tắt), giữ nguyên hành vi với `460-*` ở Trung Quốc đại lục, và đăng ký `0.2.5.0` trong `PREVIOUS_PAYLOADS` để nâng cấp tại chỗ trơn tru.
   - Metadata tham khảo nhà mạng nước ngoài ngoại tuyến (`materials/overseas-carriers.json`) phái sinh từ AOSP (Apache-2.0); `licenses/APACHE-2.0.txt` và `NOTICE.md` đi kèm trong gói mã nguồn và EXE Windows, còn `materials/APACHE-2.0.txt` và `materials/NOTICE.md` đi kèm trong gói cập nhật/BAR trên điện thoại. Mọi mục trong danh mục nước ngoài đều là `untested` trên phần cứng BB10 và không bao giờ tuyên bố đã kiểm chứng phần cứng.

---

## 1. Luôn bắt đầu tại đây: nhận diện thiết bị và mẫu máy

Chạy trình phát hiện chỉ đọc trước (không ghi gì lên điện thoại):

```bash
python tools/ai_skill.py detect
```

- Ưu tiên môi trường Python 3.14 của workspace khi có sẵn (ví dụ `.venv/Scripts/python.exe` trên Windows); `detect`, `models`, `pair`, `mobile-app` và `volte` cũng chạy được trên Python 3.10+, còn giải nén archive Root ngoại tuyến `.tar.zst` trên Windows cần **Python 3.14**.
- Để xem hỗ trợ mẫu máy, băng tần LTE, SHA-256 firmware gốc yêu cầu và ghi chú nhà mạng cho bất kỳ biến thể nào (hoặc bí danh họ máy `q10`, `q20`, `classic`, `passport`, `q30`, `p9983`, `9983`) ngay cả khi chưa cắm điện thoại:

```bash
python tools/ai_skill.py models
python tools/ai_skill.py models --variant SQC100-1
python tools/ai_skill.py models --variant passport
```

Đọc `recommended_next_step.code` từ output JSON của `detect` và làm theo quy trình tương ứng bên dưới. Để xem ma trận phần cứng/bảng mạch/băng tần/firmware đầy đủ của 16 mẫu máy, đọc [models-and-carriers.md](./references/models-and-carriers.md).

---

## 2. Vận hành mọi mẫu máy được hỗ trợ theo trạng thái

### Nhánh A — Điện thoại đã Root (`ssh_root.verified_uid0 == true`)

Khi Root SSH (`EUID == 0`), OS `10.3.3.3216` và 6 hàm băm file nhị phân QNX gốc đã được xác minh:

1. **Cài đặt hoặc cập nhật ứng dụng điện thoại BB10 gốc độc lập (`0.2.7.0`)** *(Khuyên dùng cho mọi người dùng đã Root để họ có thể quản lý, sao lưu, kích hoạt, cấu hình nhà mạng nước ngoài và đổi SIM trực tiếp trên điện thoại mà không cần máy tính)*:
   ```bash
   python tools/ai_skill.py mobile-app inspect
   python tools/ai_skill.py mobile-app install
   ```
2. **Cài đặt và kích hoạt VoLTE thống nhất 3 nhà mạng trực tiếp từ máy tính** *(Các nhà mạng Trung Quốc đại lục `460-00/02/04/07/08`, `460-01/06/09`, `460-03/05/11/12` chạy không cần cấu hình; với SIM nước ngoài không thuộc 460, cấu hình tham số theo yêu cầu trước qua `overseas`)*:
   ```bash
   python tools/ai_skill.py volte probe
   python tools/ai_skill.py volte install
   ```
   - `volte install` tự động sao lưu và xác minh các file cấu hình gốc trên cả điện thoại và máy tính trước khi kích hoạt.
   - **Thử nghiệm nước ngoài / ngoài 460 theo yêu cầu**:
     ```bash
     python tools/ai_skill.py overseas catalog --plmn 450-08
     python tools/ai_skill.py overseas set --plmn 450-08 --allow-isim   # chỉ thêm --lte-only khi cần; mặc định giữ đa RAT gốc
     python tools/ai_skill.py overseas get
     python tools/ai_skill.py overseas clear
     ```
     - Luôn dừng trình quản lý VoLTE đang hoạt động (`volte disable`) trước khi sửa cấu hình thử nghiệm nước ngoài (`service_active` bị bắt buộc theo `management_lock`).
     - Nếu `probe.lte_bands_disabled == true`, radio di động đang BẬT nhưng không ở LTE, và baseband báo mặt nạ khả năng băng tần LTE bằng `0` (chẩn đoán chỉ đọc; không bao giờ ghi lại NV của baseband).
     - `volte status` báo cáo `pcscf_route_status` / `pcscf_route_family` / `pcscf_route_count` khi trình quản lý thực thi các route host P-CSCF mà `ims_rrm` không có quyền root bị từ chối trên các gateway di động `msm*` đang hoạt động đã xác minh (được dọn khi dừng/thoát).
3. **Khởi động lại bình thường và xác minh sau khi bật máy**:
   - Nhờ người dùng **khởi động lại bình thường bằng menu nguồn của điện thoại**, mở khóa điện thoại và chờ **3–5 phút**, rồi kiểm tra:
   ```bash
   python tools/ai_skill.py volte status
   ```
   - **Quy tắc chuyển đổi chính sách gắn mạng trên Passport (`SQW100-1..4`)**: Khi `status_view.check_code` là `unified_carrier_reboot_required` (`phase == "carrier_reboot_required"`), việc chuyển đổi giữa China Unicom (`ue_usage=0`) và China Mobile hoặc Telecom (`ue_usage=1`) đã lưu chính sách gắn mạng mới và baseband của Passport cần **khởi động lại bình thường thêm một lần bằng menu nguồn** (chế độ máy bay không thay thế được).
   - Khi `registration_ready == true` (`ims == "connected"`, `register_status == "200 OK"`, `ran == "LTE"`), hướng dẫn người dùng rút cáp USB và kiểm tra cuộc gọi đi + gọi đến (mỗi chiều `>= 00:35`) và SMS.

### Nhánh B — Điện thoại đã Root, máy tính chưa được ghép nối (`ssh_root.verified_uid0 == false`)

**Không** flash lại điện thoại đã Root! Hãy thiết lập tin cậy SSH thay vào đó:

- **Trường hợp B1 (`ssh_error == "connection_refused"` trên AutoRoot v4)**:
  Trước tiên hãy nhờ người dùng mở khóa và chờ dịch vụ Root, đặc biệt khi khám phá qua HTTP vẫn hoạt động. Nếu cần, mở **BlackBerry World** một lần và chờ khoảng 30 giây, rồi chạy lại `python tools/ai_skill.py detect`. Chỉ riêng việc bị từ chối không chứng minh được máy thiếu Root hay do màn hình khóa. Một link USB `/30` động duy nhất có thể dùng lại tin cậy host-key hiện có; các giới hạn địa chỉ nguồn cũ vẫn có thể từ chối xác thực.
- **Trường hợp B2 (Người dùng còn thư mục bộ Root trước đó trên máy tính này)**:
  ```bash
  python tools/ai_skill.py pair import-ssh --folder <PATH_TO_KIT>
  # Xác minh phone_host_key_fingerprint với người dùng, rồi xác nhận:
  python tools/ai_skill.py pair import-ssh --folder <PATH_TO_KIT> --confirm-host-key
  ```
- **Trường hợp B3 (Ủy quyền máy tính này từ điện thoại)**:
  ```bash
  python tools/ai_skill.py pair prepare --export-dir ./private/pair-export
  ```
  1. Nhờ người dùng sao chép `bb10-pair-<id>-request.json` (hoặc `.py` nếu ứng dụng BB10 VoLTE chưa được cài) vào thư mục Downloads trên điện thoại (`/accounts/1000/shared/downloads`).
  2. Ủy quyền qua **ứng dụng BB10 VoLTE → Quản lý & Khôi phục → Kết nối máy tính**, hoặc chạy đoạn mã có bảo vệ trong `-instructions.txt` ở terminal `__root` / `u_root` hiện có.
  3. Sao chép `bb10-pair-<id>-result.json` về máy tính và hoàn tất:
     ```bash
     python tools/ai_skill.py pair finish --result <PATH_TO_RESULT_JSON>
     python tools/ai_skill.py pair finish --result <PATH_TO_RESULT_JSON> --confirm-host-key
     ```

### Nhánh C — Điện thoại chưa Root nhưng đã ở OS `10.3.3.3216`

Được hỗ trợ cho **15 biến thể công thức AutoRoot** (`SQN100-1..5`, `SQC100-1..5`, `SQW100-1..4`, `SQK100-1`). Lưu ý: `SQK100-2` chưa có công thức flash lần đầu đã xác minh tại chỗ. Cần ít nhất **15 GB** dung lượng đĩa trống và **Python 3.14** trên Windows (hoặc macOS 14+ nếu dùng thiết lập mã nguồn trên Mac):

1. Kiểm tra bộ nhớ đệm firmware và nhập archive gốc do người dùng tải về nếu cần:
   ```bash
   python tools/ai_skill.py firmware status --variant <SQX100-Y>
   # Tùy chọn nếu đã tải qua trình duyệt (ZSpace / Baidu / Archive.org):
   python tools/ai_skill.py firmware import-stock --variant <SQX100-Y> --file <ARCHIVE_PATH>
   ```
2. Chuẩn bị và xác minh hàm băm cho bộ Root gắn với mẫu máy ngoại tuyến (không chạm vào điện thoại):
   ```bash
   python tools/ai_skill.py firmware prepare-root --variant <SQX100-Y>
   ```
3. **Hỏi người dùng xác nhận rõ ràng việc xóa dữ liệu**, đảm bảo chỉ có **1** điện thoại khớp đang cắm qua USB, rồi khởi chạy flash gốc theo từng giai đoạn:
   ```bash
   python tools/ai_skill.py firmware flash-root --kit <KIT_NAME> --confirm-erase-device
   ```
   - Trong giai đoạn `os` trên AutoRoot v4, `writing 100%` rồi mã thoát `73` (`Failed to load images` / `Security error`) là **bình thường như dự kiến**; `flash-root` tự xác minh điều này và chuyển sang giai đoạn `radio` khớp (mã thoát `0`).
4. Sau khi bật máy: nhờ người dùng hoàn tất thiết lập BB10 ban đầu (`OobeCompleted=1`), bật chế độ nhà phát triển, chờ thông báo Root, rồi chạy `python tools/ai_skill.py detect` và chuyển sang **Nhánh A**.

### Nhánh D — Điện thoại đang ở OS cũ hơn (`< 10.3.3.3216`, ví dụ `10.3.1` / `10.3.2` / `10.3.3.2xxx`)

Không bao giờ flash trực tiếp phân vùng Root `3216` lên OS cũ hơn. Hãy nâng cấp lên `10.3.3.3216` gốc trước (cần **24 GB** dung lượng trống và xác nhận xóa dữ liệu rõ ràng của người dùng):

```bash
python tools/ai_skill.py firmware prepare-upgrade --variant <SQX100-Y>
# Sau khi người dùng xác nhận rõ ràng việc xóa dữ liệu:
python tools/ai_skill.py firmware flash-upgrade --kit <KIT_NAME> --current-os <OBSERVED_OS> --confirm-erase-device
# Chờ điện thoại bật máy, rồi xác minh discovery đọc lại được 10.3.3.3216:
python tools/ai_skill.py firmware verify-upgrade-boot --kit <KIT_NAME>
```

Sau đó nhờ người dùng hoàn tất thiết lập ban đầu / bật chế độ nhà phát triển và chạy `firmware flash-root --kit <KIT_NAME> --confirm-erase-device`.

---

## 3. Vòng đời: nâng cấp, đổi SIM, tắt, khôi phục và gỡ cài đặt

Đối với các thay đổi về khả năng chịu lỗi mạng ở r49, đọc [hướng dẫn mạng](../../../docs/NETWORK-RESILIENCE.en.md). Khi trình quản lý đã bật đang chờ LTE, hãy để nó tiếp tục; đừng xóa biên nhận lần thử gốc. `pre_native_retry_available=true` cho phép `volte start` rõ ràng trên cùng SIM hoặc thao tác Retry trên giao diện sau khi đã xác minh khôi phục. `volte lock-network` / `volte unlock-network` là hỗ trợ tùy chọn theo yêu cầu của chủ máy, không phải bước khôi phục tự động; chúng cần tài nguyên gốc chưa dùng và giữ nguyên lựa chọn MANUAL hiện có của hệ thống. Yêu cầu khởi động lại sau khi đổi cấu hình gốc hoặc đổi chính sách trên Passport vẫn áp dụng.

- **Cập nhật payload tại chỗ (`r42`–`r64` → `r65`)**:
  - Nếu `probe.update_available == true` và `probe.can_update == false`, dừng VoLTE trước (`python tools/ai_skill.py volte disable`), nhờ người dùng **khởi động lại bình thường bằng menu nguồn**, rồi chạy `python tools/ai_skill.py volte install` và khởi động lại bình thường thêm một lần.
- **Đổi SIM**:
  - Tắt nguồn trước khi đổi SIM (không hỗ trợ cắm nóng SIM). Bật máy bình thường; dịch vụ thống nhất tự chọn China Mobile / Unicom / Telecom theo PLMN gốc (`460-00/02/04/07/08`, `460-01/06/09`, `460-03/05/11/12`). Passport chuyển đổi giữa Unicom (`ue_usage=0`) và Mobile/Telecom (`ue_usage=1`) cần chờ khoảng 5 phút sau khi bật máy và khởi động lại bình thường thêm một lần.
- **Tạm tắt / bật lại**:
  ```bash
  python tools/ai_skill.py volte disable
  python tools/ai_skill.py volte enable
  ```
- **Khôi phục toàn bộ cấu hình hoặc gỡ cài đặt sạch**:
  ```bash
  python tools/ai_skill.py volte rollback
  python tools/ai_skill.py volte uninstall
  ```

Với các trường hợp biên (xung đột nhiều USB, kẹt thiết lập `OobeCompleted=0`, mất dữ liệu sau khởi động lại kèm đèn LED xanh `KB36747` / `bb10-blue-led-recovery`, driver USB trên Windows và kiểm tra phát hành của maintainer), đọc [workflows-and-troubleshooting.md](./references/workflows-and-troubleshooting.md).
