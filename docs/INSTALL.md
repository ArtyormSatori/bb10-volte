# Các bước cài đặt đầy đủ

**Tiếng Việt** | [简体中文](INSTALL.zh.md) | [English](INSTALL.en.md)

**Phạm vi 0.3.3:** Quy trình cài đặt/khôi phục trong tài liệu này áp dụng cho thiết bị đã qua toàn bộ bước kiểm tra hiện tại. Thao tác tự động trên Passport tạm hoãn, không được dùng bản thử nghiệm để lách qua; dịch vụ hiện có giữ nguyên hiện trường và xuất báo cáo, xem [Nghiên cứu cộng đồng](COMMUNITY-RESEARCH.md). Mã nguồn hiện tại chưa được kiểm tra lại trên máy thật.

Tài liệu này dành cho Windows. Bản thường trú đã hoàn thành kiểm chứng khởi động lại bình thường khi dùng độc lập, rời máy tính và gọi ngắn hai chiều, nhưng vẫn là bản thử nghiệm; bằng chứng và giới hạn cụ thể lấy [VALIDATION.md](VALIDATION.md) làm chuẩn.

Người dùng Windows có thể hoàn thành việc chuẩn bị tự động theo mẫu máy và flash Q10 / Q20 / Q30 sau khi xác nhận trực tiếp từ "Lần đầu sử dụng" trong GUI mã nguồn hoặc EXE, xem chi tiết tại [Lần đầu sử dụng](FIRST-RUN.md). Dưới đây giữ lại các bước script thủ công để tiện bảo trì và đối chiếu.

## 1. Đối chiếu thiết bị và baseline

Tổ hợp kiểm thử là Q10 **SQN100-3 / BB10 10.3.3.3216 / China Unicom 460-01 USIM**. Trước tiên xác nhận thẻ này gọi HD được trên thiết bị hỗ trợ VoLTE, và xác nhận Q10 vốn kết nối được 4G Unicom bình thường. Giữ lại image khôi phục gốc đang dùng được.

Lần flash Root đầu tiên sẽ xóa dữ liệu người dùng trên điện thoại, hãy sao lưu trước. Giữ điện thoại đủ pin, dùng cáp dữ liệu USB ổn định. Khi đã Root và toàn bộ hàm băm file gốc của dự án đều khớp, bỏ qua tới mục 3.

Máy tính mới còn cần chuẩn bị và xác minh kết nối theo [Các bước driver USB Windows](WINDOWS-USB.md), rồi mới thực hiện Root lần đầu.

## 2. Root lần đầu và danh tính SSH riêng (dưới đây lấy Q10 làm ví dụ)

1. Vào thư mục dự án; tải file về `downloads/` theo [danh sách tài liệu](../materials/README.md).
2. Chạy kiểm tra tài liệu:

   ```powershell
   python tools/fetch_materials.py --variant SQN100-3 --verify-only
   ```

   Tài liệu thiếu có thể tải bằng `python tools/fetch_materials.py --variant SQN100-3`, hoặc dùng trình duyệt tải về đúng tên file trong danh sách rồi kiểm chứng lại.

3. Chuẩn bị thư mục làm việc Root độc lập và khóa riêng. Thao tác này chỉ xử lý file trên máy tính, không kết nối hay flash điện thoại:

   ```powershell
   python tools/prepare_root.py --variant SQN100-3 --seven-zip "C:\\Program Files\\7-Zip\\7z.exe"
   ```

   Thư mục tạo ra là `private/root-kit/`. Script sẽ giữ AppWorld, tắt ủy quyền toàn thư mục BerryCore, dùng khóa SSH/host cá nhân mới tạo, thay thế ủy quyền mặc định trong gói. Nếu file đầu vào và hàm băm phụ thuộc không khớp thì dừng lại.

4. Xây dựng image tại thư mục gốc dự án và kiểm tra phân vùng gốc:

   ```powershell
   python tools/build_root.py
   ```

   Lệnh tầng dưới là `bb10mt.exe batch -i EXE-gốc -s patch-owner.txt -o thư-mục-đầu-ra`, không gọi lệnh flash. Nhật ký đầy đủ và kết quả xác minh nằm trong `private/root-kit/`; image nằm trong `images/` của nó. IFS/RCFS/SIG2/MBR gốc và radio phải khớp [danh sách baseline](../materials/stock-partitions.json).

5. Theo hướng dẫn của tác giả Root, chạy trước `private/root-kit/images/Q10_10.3.03.3216_SQN100-1-2-3-4-5_os.exe`, rồi chạy `Q10_10.3.03.3216_SQN100-1-2-3-4-5_radio.exe` trong cùng thư mục. Cả hai phải từ cùng một lần build. Trong thực nghiệm của tài liệu này, giai đoạn radio trả về `Done` và khởi động bình thường. Giai đoạn OS từng xuất hiện thông báo lỗi; mọi lỗi đều cần đối chiếu nhật ký đầy đủ, kết quả radio sau đó và trạng thái khởi động để đánh giá, đừng bỏ qua tất cả.
6. Sau khi điện thoại khởi động bình thường, mở **BlackBerry World** một lần và chờ Root hoàn tất. Cửa hàng cứ loading mãi không ảnh hưởng bước kích hoạt này; Term49 xuất hiện chỉ là gợi ý, cuối cùng lấy việc xác minh UID 0 hợp lệ trong SSH làm chuẩn.
7. Địa chỉ USB phía máy tính phải là `169.254.0.2`, phía Q10 là `169.254.0.1`. Ủy quyền của script chuẩn bị chỉ cho phép đúng địa chỉ USB này. Kiểm thử:

   ```powershell
   ssh -F private/root-kit/ssh_config bb10-root "echo connected"
   ```

   Khóa host được kiểm chứng cố định bằng khóa công khai đã biết tạo ra khi tự chuẩn bị image. Nếu điện thoại đã được Root bằng một bộ khóa khác, dùng cấu hình đã kiểm chứng của bộ đó, đừng thay bản ghi tin cậy trên máy để che giấu sự không khớp.

## 3. Cài đặt dịch vụ VoLTE

Quay lại thư mục gốc dự án, giữ điện thoại bật, USB kết nối và thẻ gốc. Dùng đường dẫn cấu hình SSH của mình:

Cũng có thể nhấn đúp [Start-GUI.cmd](../Start-GUI.cmd), dùng cùng quy trình theo [Hướng dẫn GUI](GUI.md). Root lần đầu trên Windows Q10 có thể chuẩn bị trong "Lần đầu sử dụng" rồi flash sau khi xác nhận rõ ràng.

```powershell
python tools/bb10.py preflight --ssh-config private/root-kit/ssh_config
python tools/bb10.py setup --ssh-config private/root-kit/ssh_config
```

Trình cài đặt kiểm chứng file gốc, chính sách gốc `00`, IMS/VPN hiện có và software algorithm provider trước khi sửa cấu hình mạng. Nếu báo đã có tiến trình hoặc cấu hình thử nghiệm, hãy kết thúc thí nghiệm cũ trước, không được xóa đối tượng chưa biết để ép qua.

v0.3.0 hỗ trợ tự nhận diện mẫu máy, cấu hình nhà mạng và thử nghiệm rõ ràng, xem [Hướng dẫn cấu hình](PROFILES.md). Desktop chỉ kiểm chứng danh sách cố định; điện thoại kiểm tra trước lại trước khi ghi. `setup` cài đặt, đọc lại, khởi động và quan sát đăng ký; `install` chỉ cài đặt, `update` chỉ cập nhật, `check` tương đương `preflight`. Kiểm tra trước không đạt thì mã thoát 2, lỗi thực thi là 1. Việc chuẩn bị image Root hỗ trợ chọn firmware Q10 / Q20 / Q30 theo đúng mẫu máy, `SQN100-3` trong ví dụ phải thay bằng mẫu máy thực tế.

Trên điện thoại cài vào `/var/rootdata/q10_volte`. Điểm vào khởi động là `/var/addons/q10-unicom-volte/init/start.sh`, dùng cơ chế addon của AutoRoot v4 đã cài. File gốc `/radio/bin/ims_rrm` không bị ghi đè. Dịch vụ tự quản lý tiến trình, lệnh trên máy tính trả về xong vẫn tiếp tục chạy.

Lần khởi động đầu sẽ đổi chính sách thoại sang ưu tiên IMS qua RadioControl API gốc, có thể gây một lần tải lại sóng ngắn. Khi khởi động, dịch vụ chờ SIM/LTE/APN dữ liệu sẵn sàng theo cấu hình (mặc định 300 giây); nhà mạng hoặc tuyến SIM rõ ràng không khớp thì báo lỗi ngay. Khi đủ điều kiện sẽ thiết lập APN IMS độc lập và khởi động IMS gốc.

## 4. Xem trạng thái và nghiệm thu thực tế

`setup` / `start` quan sát đăng ký IMS theo cấu hình (mặc định 180 giây). Nếu trả về `registration=pending`, kiểm tra lại sau:

```powershell
python tools/bb10.py status --ssh-config private/root-kit/ssh_config
```

Phải thấy `registered=true` ở tầng cao nhất, `status.phase=running`, trình quản lý và tiến trình gốc còn sống, trong `status.current` có IMS connected / 200 OK / LTE. Sau khi đăng ký thành công vẫn phải hoàn thành [nghiệm thu cuộc gọi](VALIDATION.md): nghe gọi đến, gọi đi, âm thanh cả hai chiều mỗi lần, toàn trình 4G, và kiểm tra lại sau khởi động.

**Thời gian chờ khởi động lại sau khi cài đặt thành công:** Điểm vào khởi động chạy sau khi Root sẵn sàng. Thực nghiệm khởi động lại bình thường trên Q10 v0.3.2 ngày 2026-10-28, không cần mở BlackBerry World hay khởi động dịch vụ thủ công trên máy tính, từ lúc hệ thống khởi động tới khi đăng ký IMS tổng cộng khoảng **3 phút 48 giây**; trong đó BB10 và Root khởi động khoảng **3 phút**, từ lúc Root sẵn sàng tới khi đăng ký IMS khoảng **45 giây** (thực đo 44,7 giây). **45 giây không phải tổng thời gian bật máy.** Đây là bản ghi trên một máy ở Bắc Kinh dùng Unicom, thời gian thực tế tùy theo máy và trạng thái mạng.

USB, desktop, 4G, Root và IMS có thể sẵn sàng lần lượt; khi thấy thông báo desktop, 4G hoặc Root thành công, hãy tiếp tục chờ đăng ký IMS đạt rồi mới thử gọi. Nếu Root/SSH trên một thiết bị khác mãi không xuất hiện, sau khi xác minh giai đoạn khởi động có thể mở BlackBerry World một lần để chờ; vẫn phải hoàn thành nghiệm thu theo kết quả thực tế của máy đó.

## 5. Dừng, khôi phục và thu thập

Cúp máy trước. Các lệnh dưới đây chỉ dùng cho cấu hình và tiến trình của riêng dự án này:

```powershell
# Dừng bình thường và khôi phục chính sách thoại gốc, APN và VPN/software provider riêng
python tools/bb10.py stop --ssh-config private/root-kit/ssh_config
python tools/bb10.py status --ssh-config private/root-kit/ssh_config

# Dừng và cấm tự chạy ở lần khởi động Root sau
python tools/bb10.py disable --ssh-config private/root-kit/ssh_config

# Lưu nhật ký riêng để tự gỡ lỗi
python tools/bb10.py collect --ssh-config private/root-kit/ssh_config

# Gỡ điểm vào tự khởi động; giữ bản ghi khôi phục và chương trình để tiện đối chiếu
python tools/bb10.py uninstall --ssh-config private/root-kit/ssh_config
```

Việc dừng không xong ngay lập tức; lệnh chờ khôi phục xong rồi trả về `restored=true`. Kiểm tra `baseline` của `check` phải đạt, dữ liệu chẩn đoán phải hiện chính sách thoại gốc `0`, software provider `-1`, và không có IMS/VPN hay xung đột cấu hình ghi đè. `cleanup_required` nghĩa là khôi phục gặp xung đột, cần giữ hiện trường để điều tra; đừng cài đặt lại đè lên nhật ký.

Nếu IMS gốc tự thoát, `native_exited` sẽ giữ bản ghi khôi phục, không tải lại baseband trong quá trình có thể là tắt hệ thống. Sau khi thiết bị khởi động ổn định, thu thập trước, rồi dùng `stop` tường minh để khôi phục và đối chiếu. Khởi động lại bình thường thì addon sẽ tiếp nối.

Trước khi cập nhật script của dự án, hãy `stop` trước, chờ kiểm tra khôi phục trên đạt, rồi chạy `python tools/bb10.py update --ssh-config private/root-kit/ssh_config`, rồi `start`. Bản cập nhật kiểm chứng file cũ vẫn khớp danh sách cài đặt, và giữ bản ghi khôi phục cũ. Nếu chỉ mới cài mà chưa khởi động, trực tiếp dừng hoặc gỡ cài đặt cũng được.

Trong lúc cập nhật sẽ tắt tự khởi động, xong rồi đặt lại công tắc theo cấu hình đã chọn. Đổi tham số phải dừng khôi phục trước, rồi kiểm tra trước, cập nhật, nghiệm thu cuộc gọi; không được khởi động thẳng bản cài cũ có cấu hình không nhất quán. Thao tác bị gián đoạn sẽ giữ bản ghi giao dịch và chặn ghi đè, chưa có tự sửa ở điểm gián đoạn bất kỳ. Giữ kết nối USB, không cài đặt song song. Nghiệm thu cài đặt toàn trình trên máy thật của v0.3.0 vẫn chờ bổ sung; bằng chứng cuộc gọi cũ được giữ độc lập.

Sau `stop`, PPS có thể tạm giữ `register_status="200 OK"` của lần trước. Chỉ khi trình quản lý còn sống, tiến trình gốc tồn tại, IMS hiện tại là `connected` và đang ở LTE thì mới kết luận đang đăng ký trực tuyến.

Nội dung `collect` có thể chứa số điện thoại, định danh SIM và nhật ký liên quan xác thực, lưu trong `private/` mà Git bỏ qua, không đính trực tiếp vào issue công khai. Mẫu vấn đề công khai xem [Gửi vấn đề](ISSUES.md).
