# Quy trình, trường hợp biên và cẩm nang xử lý sự cố

Các hướng dẫn tham khảo chi tiết trong `docs/`:
- Thiết lập thống nhất 3 nhà mạng và đổi SIM: [AUTO-CARRIERS.md](../../../../docs/AUTO-CARRIERS.md)
- Chờ mạng ở r49, thử lại an toàn và hỗ trợ PLMN rõ ràng: [NETWORK-RESILIENCE.en.md](../../../../docs/NETWORK-RESILIENCE.en.md)
- Chuẩn bị Root lần đầu và flash theo từng giai đoạn: [FIRST-RUN.md](../../../../docs/FIRST-RUN.md)
- Nâng cấp gốc cho OS cũ (`< 10.3.3.3216`): [FIRMWARE-UPGRADE.md](../../../../docs/FIRMWARE-UPGRADE.md)
- Ghép nối điện thoại đã Root: [COMPUTER-PAIRING.md](../../../../docs/COMPUTER-PAIRING.md)
- Khôi phục tài liệu kết nối SSH đã mất: [RECOVER-CONNECTION.md](../../../../docs/RECOVER-CONNECTION.md)
- Vị trí bộ nhớ đệm trên đĩa và dọn dẹp: [DISK-CLEANUP.md](../../../../docs/DISK-CLEANUP.md)

---

## 1. Khám phá qua USB và cô lập nhiều thiết bị

- Điện thoại BlackBerry 10 liệt kê với USB Vendor ID `0x0FCA` và tạo interface mạng USB link-local `/30` (thường là host `169.254.0.2` ↔ điện thoại `169.254.0.1`, hoặc lease DHCP `/30` gốc trước AutoRoot).
- **Nhiều điện thoại cắm cùng lúc (`usb.usb_count > 1`)**:
  - Hai điện thoại BB10 cắm đồng thời có thể cùng nhận `169.254.0.1` trên các NIC USB riêng.
  - [ai_skill.py](../../../../tools/ai_skill.py) từ chối khám phá và flash mơ hồ khi `usb_count > 1`. Hướng dẫn người dùng rút các thiết bị BB10 thừa để chỉ còn điện thoại mục tiêu đang kết nối.
- **Có phần cứng USB nhưng không có mạng USB (`usb_present == true`, `usb_network == false`)**:
  - Trước tiên nhờ người dùng mở khóa màn hình điện thoại và kiểm tra cáp USB truyền được dữ liệu.
  - Trên Windows, nếu thiếu driver (`driver_ready == false`), chạy:
    ```bash
    python tools/ai_skill.py firmware prepare-driver
    python tools/ai_skill.py firmware install-driver --kit <DRIVER_KIT_NAME>
    ```

---

## 2. Thiết lập ban đầu (`OobeCompleted=0`) và chế độ nhà phát triển

- Sau khi nâng cấp lên `10.3.3.3216` gốc mới hoặc wipe về gốc, `/cgi-bin/discovery.cgi` báo `OobeCompleted=0`.
- Khi `OobeCompleted=0`, BB10 chặn các phiên quản lý ứng dụng/phát triển bình thường ngay cả khi mật khẩu thiết bị đúng.
- **Nếu người dùng kẹt ở màn hình thiết lập ban đầu của BB10** (vì máy chủ BlackBerry ID / cập nhật phần mềm đã ngừng hoạt động):
  1. Trên màn hình thiết lập **Mạng di động**, nhấn ba lần nút **Nguồn** để bật Trình đọc màn hình của BB10 rồi dùng thao tác bỏ qua nếu bước thiết lập Wi-Fi chặn nút "Tiếp" khi không có internet/BBID.
  2. Nếu xuất hiện lời nhắc **BlackBerry ID**, hãy bỏ qua BBID.
  3. Trên màn hình **Cập nhật khu vực** / **Cập nhật phần mềm**, nhấn phím vật lý `N` (hoặc chạm Tiếp), chờ lời nhắc lỗi kiểm tra cập nhật, rồi vuốt sang trái như hướng dẫn để hoàn tất thiết lập (`OobeCompleted=1`).
  4. Bật **Cài đặt → Bảo mật và riêng tư → Chế độ nhà phát triển**.

---

## 3. Mã thoát `73` dự kiến của AutoRoot v4 so với lỗi flash thật

- Trong quá trình `firmware flash-root`, AutoRoot v4 ghi image OS đã sửa tới `100%` rồi bootloader của BB10 in ra:
  - `Error: Failed to load images.`
  - `Error: Security error.`
  - Mã thoát tiến trình là `73`.
- [root_flash.py](../../../../tools/root_flash.py) kiểm tra rõ ràng `writing_complete == True` + `exit_code == 73` + các dòng bảo mật dự kiến (`expected_v4_os_security_result == True`) rồi tự chuyển sang flash image `radio` đã ký khớp (`Done.` + `exit_code == 0`).
- **Flash không chắc chắn / bị gián đoạn (`flash_state_unknown`)**:
  - Nếu một giai đoạn flash lỗi giữa chừng hoặc hết thời gian, `root-flash.lock` và nhật ký bộ kit vẫn khóa có chủ đích. **Đừng bao giờ xóa khóa rồi chạy lại một cách mù quáng** — trước tiên hãy kiểm tra trạng thái bật máy/USB thực tế của điện thoại bằng `python tools/ai_skill.py detect --skip-ssh`.

---

## 4. Ứng dụng biến mất và đèn LED thông báo xanh sau khi khởi động lại bình thường (`KB36747`)

- **Triệu chứng**: Mọi thứ cài đặt và xác minh đều sạch (`83`/`65` file ứng dụng, payload `/var/bb10_volte`, `EUID == 0`), nhưng sau khi khởi động lại bình thường, `/apps/com.octolab.bb10volte.*` và `/var/bb10_volte` biến mất (thường kèm đèn LED **xanh** đặc trong/sau khi bật máy).
- **Nguyên nhân gốc**: Vấn đề rollback eMMC/hệ thống file lịch sử đã biết của BB10 (`KB36747`) trên các máy bị ảnh hưởng, khi `/var` và dữ liệu người dùng quay lại trạng thái cũ sau mỗi lần khởi động lại — **không** do `bb10-volte` gây ra, và flash lại `3216` gốc + AutoRoot cũng **không** xóa được.
- **Cách xử lý**:
  - Chỉ người dùng tới hướng dẫn khôi phục chuyên biệt và ghi chú tiện ích lịch sử đã xác minh hàm băm tại `https://github.com/Octo-o-o-o/bb10-blue-led-recovery`.
  - Sau khi chạy `BlackBerryFix`, **đừng chỉ tin vào `"Fixed"`**: hãy xác minh rằng một file kiểm tra nhỏ được tạo và `fsync` trên phân vùng dữ liệu vẫn còn sau hai lần khởi động lại bình thường rồi mới cài lại `bb10-volte`.

---

## 5. Kiểm tra của maintainer trước khi commit thay đổi

Mỗi khi sửa mã, tài liệu hay file skill trong kho này, hãy chạy cổng phát hành công khai đầy đủ và kiểm tra hồi quy trước khi push lên GitHub:

```bash
python -m unittest discover -s tests -v
python -m compileall -q device tools tests mobile/runtime .agents/skills
python tools/check_release.py --check-git
git status -sb
```

- Lưu ý: `python tools/package_release.py` (chạy tự động trên checkout sạch trong CI) ghi ra `dist/bb10-volte-<version>-experimental.zip`; trên máy của maintainer vẫn giữ artifact phát hành đã đóng băng trong `dist/`, hãy tăng `desktop_revision` trước hoặc chạy trong checkout riêng biệt trước khi gọi `package_release.py`.

- [check_release.py](../../../../tools/check_release.py) bắt buộc khớp song hướng chính xác giữa `git ls-files` và allowlist công khai đã kiểm toán (`TOP` + `PATTERNS`), xác minh mọi manifest SHA-256 của payload/helper/BAR, kiểm tra mọi link Markdown tương đối, từ chối symlink, và quét mọi file văn bản để phát hiện token, khóa, IMSI/ICCID, số điện thoại và đường dẫn người dùng cục bộ vô tình lọt vào.
- Không bao giờ ghi đè tag phát hành đã công bố không thể thay đổi hay tài nguyên nhị phân (`v0.5.0-r42`–`v0.5.0-r63`, `0.1.0.43`–`0.2.5.0`, hoặc macOS `v0.5.0-r43` đã đóng băng) trừ khi được maintainer ủy quyền rõ ràng để cắt revision phát hành mới.
