# SQC100-4 China Telecom: cấu hình thành công bản cũ và gửi về trạng thái hiện tại

Hiện trường áp dụng: cùng một máy SQC100-4, cùng một SIM China Telecom, từng dùng bản cũ của dự án này phối hợp với thao tác AI để lên mạng và gọi điện thành công, hiện không dùng được dữ liệu di động bình thường. Mục tiêu là đối chiếu hai trạng thái, tìm ra cấu hình thực tế có hiệu lực và thay đổi ở giữa.

## 1. Giữ nguyên hiện trường trước đã

Giữ SIM, cài đặt mạng và trạng thái công cụ hiện tại, thu thập trước, rồi mới bàn sửa. Lần này không cần cài lại, khôi phục bản cũ, khởi động lại, bật/tắt chế độ máy bay, đổi APN, đổi tên hay xóa XML, kết thúc tiến trình, cũng đừng chạy lại lệnh sửa trong lịch sử trò chuyện.

Lệnh thu thập bản đầu đã rút xuống, lối vào thực thi và lệnh sửa đổi xem liên kết ở mục hai. Quy tắc sắp xếp tài liệu tiếp tục giữ để tra cứu.

Đừng gửi về toàn bộ đối tượng riêng tư của nhà mạng/SIM. Tham số tiến trình, tên tập tin và tập tin tải riêng vẫn cần kiểm tra theo mục 5.

## 2. Lệnh bản đầu đã rút xuống, dùng bản sửa đổi

Máy của người phản hồi chạy lệnh bản đầu gặp lỗi thiếu printf/id, awk đọc trực tiếp PPS báo Message too long, tiếng vọng còn xuất hiện escape hay định dạng chuyển tiếp bị hỏng. Bản đầu chỉ kiểm tra offline trên tập tin thông thường, không bao phủ giới hạn đọc PPS của máy BB10 này, không thể tiếp tục làm hướng dẫn thu thập có thể thực thi.

Dùng [danh sách bổ sung thống nhất vòng hai](SQC1004-FOLLOWUP-R2.md). Bản sửa đổi kiểm tra dd có dùng được trước, rồi dùng một lần đọc 256 KiB và lọc qua pipeline; dùng lệnh ngắn độc lập, giữ lại lỗi, không thực thi lối vào trong gói. Bản đầu gốc giữ trong lịch sử Git để người duy trì đối chiếu.

Người dùng đã gửi tài liệu không cần thu thập lại toàn bộ tập tin dưới đây, lấy các mục còn thiếu trong danh sách vòng hai làm chuẩn.

## 3. Tập tin cần tải trên điện thoại hiện tại

Dùng chức năng tải tập tin SFTP của SSH client hiện có, **chỉ tải từ điện thoại về máy tính**, đừng tải lên, di chuyển, nén hay ghi đè tập tin trên điện thoại. Đường dẫn dưới đây không tồn tại thì đánh dấu "không tồn tại", không đủ quyền thì đánh dấu "không đọc được", không cần tạo mới hay sửa nó.

| Ưu tiên | Đường dẫn/Tập tin | Mục đích gửi về |
| --- | --- | --- |
| Bắt buộc, có thì cung cấp | Toàn bộ tập tin `carrier-*-volte.xml*` trong `/var/addons/volte/data/` | Gồm 446, 339, 36, số khác và bản sao `.disabled`, `.bak` đã có; giữ tên tập tin thật. Chỉ gửi 446 thì không điều tra được việc chọn nhầm XML khác. |
| Bắt buộc, có thì cung cấp | `/etc/carrier/config/446.xml`; XML `/etc/carrier/config/số.xml` khác mà kết quả thu thập thực tế đã chọn | Đối chiếu APN dữ liệu gốc, đoạn IMS và carrier ID. Đừng đóng gói toàn bộ thư mục gốc. |
| Bắt buộc, có thì cung cấp | XML nhà mạng trong `/var/radio/cdsc/`; XML trong `runtime/carrier/` của ba thư mục dự án | Ba thư mục là `/var/rootdata/q10_volte`, `/var/q20_volte`, `/var/bb10_volte`. Giữ đường dẫn nguồn; đừng gộp ghi đè tập tin trùng tên. |
| Bắt buộc, có thì cung cấp | `installation.json`, `payload-manifest.json`, `payload.json`, `carrier-profile.json`, `profile-request.json` ở thư mục gốc của ba thư mục dự án trên | Xác định phiên bản, payload và mẫu đã chọn cụ thể. Đối chiếu từng trường nhạy cảm rồi mới gửi. Không yêu cầu cung cấp toàn bộ thư mục. |
| Bắt buộc, có thì cung cấp | Script khởi động trong `/var/addons/volte/init/`, `/var/addons/q10-unicom-volte/init/`, `/var/addons/bb10-unified-volte/init/` | Chỉ tải văn bản, không thực thi. Để đối chiếu đang khởi động phiên bản nào, đường dẫn nào. |
| Bắt buộc, nếu từng bị AI sửa | Script khởi động, script dịch vụ, XML, JSON, cấu hình DCA thực tế đã sửa; `446.json` và cấu hình tùy chỉnh khác đã tạo trên máy tính lúc đó | Cung cấp đường dẫn gốc, ngày sửa, lúc đó có thực sự chạy không; nếu không nhớ, viết "không chắc", đừng viết bổ sung theo phỏng đoán. |
| Bổ sung, có thì cung cấp | Bốn tập tin `/var/dca/sources/{ims,ims_defaults,omadm,test}/services/carrier_config/radio_common/cellular_protocol_configuration` | Lệnh trên đã trích trường quan trọng; tải các tập tin hiện có này có thể đối chiếu hạng mục chính sách khác. Đừng đóng gói toàn bộ thư mục DCA. |
| Bổ sung, nếu lúc đó đã sửa | Dòng liên quan đến dự án này trong `/var/etc/autostart.conf`, và script khởi động mà các dòng đó trỏ tới | Dòng dịch vụ không liên quan không cần gửi, ghi rõ đã bỏ nội dung không liên quan. |

Nếu `cdsc_xml` / `xmlfile_path` / `preloadedConfigFile` trong kết quả trỏ tới đường dẫn ngoài bảng, bổ sung **đường dẫn và tập tin cấu hình nhà mạng tương ứng sau khi làm mờ**; nếu đường dẫn hiển thị `other_path_not_exported`, nghĩa là kết quả tự động đã ẩn đường dẫn lạ. Đối chiếu trường đó ở máy cục bộ rồi bổ sung, đừng gửi về toàn bộ `status_private`.

`/var/ims/carrier/imsconfig_user.xml` vòng này chỉ cần xác nhận có tồn tại, đừng gửi nguyên văn lúc chạy; nó có thể chứa danh tính phái sinh từ SIM. Đừng gửi về `state.json`, toàn bộ `runtime/`, toàn bộ sao lưu điện thoại, khóa riêng, ảnh Root, toàn bộ trạng thái SIM riêng tư hay nhật ký xác thực SIP/AKA.

## 4. Tài liệu lúc bản cũ thành công: phần này quan trọng nhất

Lập riêng thư mục trên máy tính `03-old-working/`, tách khỏi `02-current-files/` tải từ điện thoại hiện tại. Tập tin trên điện thoại hiện tại, dù tên giống nhau, cũng không thể ghi thẳng thành "phiên bản lúc thành công".

1. **Gói dự án thực tế đã dùng lúc đó**: tên tập tin ZIP/gói cài đặt gốc, số phiên bản/số sửa đổi desktop, địa chỉ tải hay commit Git; nếu còn giữ gói phát hành gốc thì cung cấp cùng. Nếu là thư mục project tự đóng gói, chỉ lấy code, cấu hình liên quan và loại bỏ tài liệu riêng tư theo mục 5. Nếu chỉ còn liên kết, cung cấp liên kết và ngày tải khoảng chừng. Đừng tải lại bản mới nhất để thay thế bản cũ. Nếu còn dùng volte.zip của upstream, cung cấp riêng nguồn và gói gốc của nó.
2. **Hồ sơ thực thi thực tế của AI**: xuất trò chuyện liên quan hay nhật ký terminal, ít nhất gồm lệnh thực tế đã chạy, nội dung đầy đủ của tập tin đã tạo/sửa và kết quả sau khi chạy. Phân biệt "đề xuất nhưng không chạy", "chạy thất bại", "đã chạy thành công"; đặc biệt giữ thứ tự các bước cài đặt, dừng, xóa/đổi tên, sửa DCA/voice domain, khởi động và khởi động lại. Chỉ cần đoạn liên quan đến thao tác lần này, không cần gửi toàn bộ lịch sử trò chuyện.
3. **Bản sao cấu hình đã lưu lúc thành công**: XML nhà mạng 446 lúc đó, JSON tùy chỉnh, script khởi động/dịch vụ và tập tin DCA đã sửa; vừa cần phiên bản sau khi thành công, vừa cần bản sao lưu trước khi sửa còn giữ. Mỗi tập tin ghi rõ "đã lưu sau khi thành công", "sao lưu trước khi sửa" hay "nguồn không chắc".
4. **Bằng chứng thành công**: báo cáo kiểm tra lúc đó, đường dẫn XML đã nạp, kết quả terminal và hồ sơ thử cuộc gọi/dữ liệu đã có. Có ảnh chụp màn hình thì đính kèm; không có thì nhớ lại theo mẫu dưới đây, không yêu cầu thao tác lại ngay bây giờ.

Không tìm được gói cũ, nhật ký hay ảnh chụp thành công thì viết thẳng "chưa lưu". Bản tóm tắt sau sự việc do AI tạo có thể đính kèm, nhưng ghi rõ đó là tóm tắt, không thay thế lệnh gốc và tập tin.

## 5. Kiểm tra nội dung nhạy cảm trên máy tính trước khi gửi về

Vòng này chỉ cần cấu hình kỹ thuật. Trong **bản sao chia sẻ trên máy tính**, che số điện thoại, IMSI, ICCID, IMEI, PIN thiết bị, tài khoản/mật khẩu, khóa riêng SSH, SIP URI mang danh tính (IMPI/IMPU), khóa xác thực và token. Ảnh chụp màn hình cũng kiểm tra. Bản gốc tự giữ, đừng sửa tập tin gốc trên điện thoại.

Giữ tên trường và cấu trúc, dùng `[REDACTED]` thay giá trị nhạy cảm; ghi rõ tập tin nào đã làm mờ. Giữ model, phiên bản hệ thống, MCC/MNC nhà mạng, carrier ID, APN, tên miền nhà mạng không mang danh tính cá nhân, liệt kê chính sách, trạng thái dịch vụ, đường dẫn tập tin và hash, đây là thông tin cần cho đối chiếu. Nếu đường dẫn chứa tên thư mục cá nhân, chỉ che phần cá nhân. Hash lấy từ tập tin gốc, sau khi làm mờ nội dung tập tin thay đổi là bình thường.

## 6. Điền bản giải thích này, gửi kèm

Lưu thành `04-timeline.txt`, không biết thì viết "không chắc", đừng phỏng đoán:

```text
Thời gian thu thập hiện tại (giờ địa phương, múi giờ):
Giờ trên điện thoại có chính xác không:
Cùng một máy SQC100-4, cùng một SIM China Telecom: có / không / không chắc
OS / phương án và phiên bản Root hiện tại:
OS / phương án và phiên bản Root lúc bản cũ thành công (có giống hiện tại không):
Phiên bản đầy đủ của công cụ máy tính hiện tại / số sửa đổi desktop:
Tên tập tin / phiên bản / nguồn của gói dự án lúc bản cũ thành công:
Hồ sơ thao tác của AI: đã đính kèm / chưa lưu / chỉ còn tóm tắt sau sự việc

Lần cuối xác nhận bình thường vào khoảng thời gian:
Lúc đó dữ liệu di động thực sự lên mạng được: có / không / chưa đo
Lúc đó khi kiểm chứng lên mạng có loại trừ Wi-Fi, mạng USB không: có / không / không chắc
Lúc đó gọi đi chủ động: nối máy và hai chiều có tiếng / chỉ quay số / chưa đo
Lúc đó nghe cuộc gọi đến: đến được, nghe được và hai chiều có tiếng / khác / chưa đo
Lúc đó cuộc gọi có giữ LTE toàn bộ không: có bản ghi / không có bản ghi / không chắc
Lúc đó có kiểm chứng sau khi khởi động lại vẫn bình thường không: có / không / không chắc
Đường dẫn XML thực tế đã nạp lúc thành công: đã đính kèm bản ghi / chưa lưu
Có từng điều chỉnh carrier-339, carrier-36, carrier-446 (đổi tên/thêm xóa/chuyển đường dẫn nạp) không:

Từ lần thành công cuối đến khi lỗi hiện tại, liệt kê thao tác đã xảy ra theo thứ tự:
1. Thời gian — thao tác (cập nhật/gỡ cài đặt/dừng/flash lại/đổi SIM/đổi APN/đổi tên hay xóa cấu hình, v.v.) — phiên bản đã dùng — hiện tượng sau thao tác
2.
Lần đầu phát hiện lỗi là sau bước nào ở trên:
Hiện tại có còn thỉnh thoảng lên mạng hay gọi được không (chỉ viết quan sát đã có):
Trạng thái Wi-Fi / kết nối USB lúc thu thập, gần đây có vừa bật máy hay chuyển mạng không:
Tập tin yêu cầu nào không tồn tại, không đọc được hay chưa lưu:
Tập tin chia sẻ nào đã làm mờ:
```

Gửi một lần cuối cùng:

- `01-current-state.txt`: kết quả thực tế đầy đủ của lệnh lần này.
- `02-current-files/`: tập tin hiện tại, giữ thư mục con theo đường dẫn gốc.
- `03-old-working/`: gói cũ, hồ sơ thao tác thực tế của AI, cấu hình lúc thành công và bằng chứng đã có.
- `04-timeline.txt`: bản giải thích đã điền.
- `05-preflight/`: `bb10-volte-preflight.json`, tóm tắt điều tra và ảnh chụp giao diện đã lưu, ghi rõ thời gian thu thập và phiên bản công cụ của từng thứ. Không cần vì vòng này mà tải hay khởi động một phiên bản công cụ khác.

Các tài liệu này đóng gói **trên máy tính** rồi gửi về là được. Chúng tôi sẽ so sánh trước phiên bản, đường dẫn nạp thực tế, nội dung XML, chuỗi khởi động và nguồn DCA, rồi mới quyết định có cần vòng thao tác thiết bị tiếp theo không; vòng này không cam kết chỉ dựa vào ảnh chụp là xác định được nguyên nhân baseband từ chối.

Căn cứ cho người duy trì: lệnh tiến trình dùng giao diện truy vấn [`pidin arguments`](https://www.qnx.com/developers/docs/6.5.0SP1.update/com.qnx.doc.neutrino_utilities/p/pidin.html) của QNX. Đường dẫn và trường cấu hình dựa trên chẩn đoán đã có của dự án này và phản hồi của thiết bị đó; trạng thái cài đặt hiện tại không chứng minh được nguồn cấu hình cũ hay kết quả cuộc gọi lịch sử.
