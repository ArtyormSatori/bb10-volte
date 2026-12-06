# Build, ký và phát hành trên điện thoại

Passport / Mobile và Q20 / Unicom của v12/r18 đều đã hoàn thành khôi phục đầy đủ, gỡ cài đặt, cài mới hoàn toàn, IMS, ba cuộc gọi dài, SMS và giữ bản ghi nghiệm thu; cuộc gọi, SMS và lưu nghiệm thu sau khi Q20 đổi sang thẻ di động cũng đã pass, phạm vi xem [bản ghi nghiệm thu](MOBILE-VALIDATION.md). Passport sau khi đổi sang thẻ Unicom đã hoàn tất khôi phục chính sách nhờ một lần khởi động lại bình thường thêm, cuộc gọi, SMS và lưu nghiệm thu cũng đã pass; v14 đã bổ sung lời nhắc khởi động lại rõ ràng và có giới hạn số lần, vẫn chờ nghiệm thu tương tác trên máy thật. Việc cài ứng dụng v13, khôi phục phiên bản cũ và cập nhật lên r18 trên Q10 đã pass; chủ máy báo cuộc gọi và SMS trên thẻ Telecom bình thường, bản ghi nghiệm thu cuộc gọi đã lưu. Q10 sau khi flash lại với v18/r18 đã có bản ghi cài đặt, bộ nhớ đệm, cuộc gọi và SMS, duyệt 4G vẫn lỗi; bản sửa proxy Telecom r21 trên Passport đã kiểm tra thực tế. Không ngoại suy thành cả ba máy, ba nhà mạng đều pass. Chủ máy đã chấp nhận lần khởi động lại do đánh thức đơn lẻ trước đây trên Passport, không tuyên bố đã sửa nguyên nhân gốc của nó. Gói nén review-only cũ là bản ghi lịch sử bất biến, không dùng kết luận mới ghi đè lên byte gốc của nó.

BAR v13 đã gồm bản sửa chờ chặn trên điện thoại và phản hồi lưu nghiệm thu cuộc gọi, và đã hoàn thành build SDK thật, đọc lại thành viên có chữ ký và kiểm tra gói bởi hai reviewer độc lập; desktop r19 thêm lối vào "cài ứng dụng điện thoại". Sản phẩm BAR v12 cũ / desktop r18 không gồm các sửa đổi này. Lần cài đồ họa đầu tiên trên Q10 lộ ra và sửa các vấn đề tương thích khởi động tiến trình QNX, loại file thông thường của ZIP và thông báo quyền ban đầu PPS. Nhiệm vụ đồ họa gốc hiện đã đạt biên nhận SUD success, phiên bản v13 thực tế và kiểm chứng 69 file pass, chủ máy đã mở ứng dụng; lần này dùng khôi phục thông báo có kiểm soát cho nhiệm vụ gốc, đường cài mới hoàn toàn của trợ lý mới vẫn cần kiểm chứng trên máy thật. v14 trên nền v13 thêm lời nhắc khôi phục với điều kiện giới hạn nghiêm ngặt, đã hoàn thành build SDK thật; gói đóng băng desktop cuối và tương tác điện thoại v14 cũng cần nghiệm thu riêng, không thể ghi đè lặng lẽ lên bản phát hành cũ cùng tên.

Quy trình này tạo candidate có thể kiểm tra lại của điện thoại **0.1.0.19 / desktop 0.5.0-r21 / service nền r21 / giao thức 2**, không tự động tải lên, tạo Release, sửa nội dung tải xuống online hay gửi thông báo. v18 khi mở bình thường hiển thị trạng thái bộ nhớ đệm đã ghi lần trước, kiểm tra thủ công khi cần; yêu cầu Root hết thời gian khi 150 giây không có tiến độ kiểm chứng thực tế, toàn bộ yêu cầu giới hạn 15 phút, timeout tầng dưới độc lập giữ nguyên giá trị. Phiên bản ứng dụng và thành phần quản lý, trạng thái phát hiện service nền hiển thị riêng; cập nhật online gắn metadata, phiên bản chữ ký và byte tải xuống. Desktop giữ kiểm tra máy có sẵn, thử nghiệm có kiểm soát, phản hồi và hướng dẫn. Cách cài xem [hướng dẫn tiếng Trung](MOBILE-INSTALL.md) và [hướng dẫn tiếng Anh](MOBILE-INSTALL.en.md).

v11 đã pass kiểm thử Windows 759 mục (2 mục bỏ qua theo nền tảng), hồi quy chuyên biệt điện thoại cuối 93 mục, build ARM BAR bằng SDK thật, đọc lại 59 thành viên có chữ ký và phiên bản đăng ký cài đặt. Hai reviewer kiểm tra lại ngôn ngữ, giao diện gốc và tương tác thành phần lần này pass. Cập nhật gốc Passport r17, khởi động lại chính sách, ba cuộc gọi ít nhất hai phút và SMS đã pass trên v10, tải trọng vô tuyến v11 giữ nhất quán. Kiểm tra tĩnh website 18 mục và kiểm tra trình duyệt 25 mục pass; Mac mã nguồn cuối, gói đóng băng, ký công chứng và các nghiệm thu thủ công còn lại ghi theo biên nhận độc lập của cùng phiên bản candidate, xem chi tiết [bản ghi nghiệm thu](MOBILE-VALIDATION.md).

## Dependency cố định và danh tính

- ARMv7/QNX, C++98, Qt 4.8/Cascades; Python 3.2 trên thiết bị.
- Image build: `ghcr.io/xiazy/blackberry10-toolchain@sha256:60ce49510a37ed92368cca010bbaabf97b12d209b9fab179e8491b266bb2578f`, nguồn [XIAZY/blackberry10-toolchain](https://github.com/XIAZY/blackberry10-toolchain). Container build không mạng, không capability thêm.
- ID ứng dụng `com.octolab.bb10volte`, tác giả `OctoLab`, ID tác giả `gYAOctoLabBB10VoLTE20261102`. Đừng thay đổi danh tính nâng cấp vì đổi tên hay tái cấu trúc.
- Khóa công khai cố định trong `materials/mobile-release-key.json`. Vân tay phát hành là `9e512df0eab3abcbe651a5bc30790c9412bb3fa74ffc8ddc9541e7b56a2fd6be`. Root dùng RSA-3072 / PKCS#1 v1.5 / SHA-256 kiểm chứng byte gốc của manifest đầy đủ.

Khóa riêng chỉ lưu trong `private/mobile-signing/` bị bỏ qua trên máy này, không được vào Git, BAR, ZIP, nhật ký hay bản sao lưu công khai. Nên sao lưu an toàn riêng; mất khóa riêng thì không thể dùng khóa riêng mới thay lặng lẽ danh tính phát hành của người dùng hiện có. Niềm tin vào BAR đầu tiên đến từ kênh phát hành đáng tin và vân tay công khai, không thể tự chứng minh bằng khóa công khai đi kèm trong gói.

## Tái tạo candidate

Lần tích hợp này sửa proxy CTNET của Telecom, tải trọng nền là r21; giữ danh sách r18 cho di chuyển có kiểm soát. Không được mô tả phiên bản mới thành byte gốc r18. Các lệnh build dưới đây nên chạy trong bản checkout sạch, cô lập, không ghi đè lên sản phẩm candidate cùng phiên bản đã kiểm chứng.

```powershell
python -m unittest discover -s tests -q
python -m compileall -q device tools tests mobile/runtime
python tools/check_release.py
python tools/build_mobile.py --key private/mobile-signing/release-private.pem --version 0.1.0.19
```

Khi đã có khóa riêng phát hành thì đừng chạy lệnh tạo khóa mới. Dự án mới lần đầu thiết lập danh tính phát hành có thể dùng `tools/package_mobile.py generate-key`, lệnh này từ chối ghi đè khóa riêng/khóa công khai đã có.

Build gốc đặt tường minh `BB10_ALLOW_INCOMPLETE_BUNDLE=OFF`, tránh bộ nhớ đệm kiểm thử UI-only làm nhiễm bản giao. Mỗi lần tạo hash biên dịch của điểm vào, và sau khi đóng gói đọc lại từng byte mọi thành phần có chữ ký trong BAR, đối chiếu với ZIP phát hành. Build UI-only không tính là BAR dùng được.

`mobile/bootstrap/INSTALL.txt` là đầu vào trong gói; sau khi sửa thì byte bootstrap và SHA-256 sẽ thay đổi. Tạo và đọc lại sản phẩm cuối sau khi hoàn tất mọi tài liệu, không dùng lại hash bootstrap cũ. Trình đóng gói thay thế lệnh và placeholder VERSION của phiên bản mục tiêu, trước khi phát hành kiểm tra tên file, phiên bản mục tiêu và tiêu chí phán định cài thành công trong hướng dẫn thực tế khớp nhau.

`dist/mobile/` gồm:

| File | Mục đích |
| --- | --- |
| `bb10-volte-<phiên-bản>.bar` | Cài lần đầu ứng dụng gốc và cập nhật giao diện |
| `bb10-volte-<phiên-bản>-bootstrap.zip` | Gói bootstrap trên máy cho người dùng terminal Root AutoRoot v4 hiện có, gồm `pkg.bar`, manifest gói và `INSTALL.txt` tương ứng phiên bản |
| `bb10-volte-<phiên-bản>-update.zip` | Cập nhật thành phần chạy đã ký offline/online cho ứng dụng đã cài; không thay C++/QML |
| `latest.json` | Metadata cập nhật online trên điện thoại |
| `SHA256SUMS.txt` | Hash từng file candidate |
| `package-validation.json` | Image build, đọc lại chữ ký và hash sản phẩm; không tự tuyên bố nghiệm thu phần cứng |

v17 trở đi, điểm vào tự gắn mình và phiên bản với nội dung cốt lõi của gói đã ký, không quay lại thành phần quản lý cũ thiếu bảo vệ kết quả nhiệm vụ hay bảo vệ chọn thành phần đang hoạt động; nhiệm vụ cũ cần nền tiếp tục chạy mà không kiểm chứng được năng lực an toàn thì giữ nhiệm vụ và xuất chẩn đoán. Khi rollback service cũ thì giữ thành phần quản lý phiên bản mới; chỉ rollback thành phần quản lý về phiên bản không có bảo vệ sẽ bị từ chối. Sau khi hạ cấp thủ công BAR cũ, bảo vệ của điểm vào mới không còn áp dụng.

v18 khi lần đầu tạo snapshot riêng của Root vẫn kiểm tra đầy đủ nguồn; các lần trúng cùng danh sách chữ ký sau đó chỉ kiểm tra đầy đủ snapshot thực thi thực tế, và khi xác định rollback thì không đọc phần thân của thành phần cũ bị loại bỏ. Vì vậy nội dung hỏng của bản sao chưa thực thi không nhất thiết bị phát hiện ngay; đừng mô tả tối ưu này thành mọi bản sao đều được kiểm chứng đầy đủ mỗi lần. Snapshot thực thi mỗi lần đều được ký kiểm chứng, băm và kiểm tra quyền cùng cấu trúc thư mục. Thời gian thực tế trên điện thoại của lần tạo đầu và sau khi nâng cấp cần nghiệm thu độc lập.

Phiên bản thành phần dùng bốn đoạn số. Phiên bản giao thức cao hơn phải đồng thời lập kế hoạch tương thích tối thiểu của client, không được phát hành phản hồi khiến client native cũ hiểu sai. Hạ cấp thông thường không thể vòng qua bằng "cập nhật"; rollback dùng bản lưu trữ riêng đã ghi.

Cài lần đầu bằng GUI desktop còn cần BAR đầy đủ cố định, chữ ký thành phần lớp trong không thay thế kiểm chứng đầy đủ gói của C++/QML. Sau khi BAR cuối được xem xét, maintainer chạy `python tools/mobile_app_install.py --pin-bar <BAR-cuối>`, cập nhật `materials/mobile-app-artifact.json`, rồi chạy `test_mobile_app_install.py` và `test_mobile_app_gui.py` rồi đóng gói desktop. Danh sách gắn với gói đầy đủ, toàn bộ thành viên cài thực tế, danh tính ứng dụng, phiên bản mục tiêu và trợ lý thiết bị cố định. Người dùng thông thường không thể import hay đóng gói lại danh sách đó. Installer phía điện thoại phải sao chép vào thư mục nhiệm vụ riêng của Root rồi kiểm chứng hash, PathTrust và thực thi; sau khi nhiệm vụ ghi xuống đĩa chỉ gửi một lần, hết thời gian giữ cùng nhiệm vụ, sau đó đối chiếu SUD và nội dung cài thực tế. QNX thật, khôi phục khi mất kết nối và gói đóng băng cuối vẫn là hạng mục nghiệm thu riêng.

v6 còn tạo và ký nhập 19 profile hậu tố chính xác và catalog từ định nghĩa variant_trials dùng chung; cùng 4 cấu hình cũ thành 23 tùy chọn gốc. Đọc lại cần xác nhận 13 nhóm thủ công có kiểm soát, 6 nhóm Passport chỉ đọc và tùy chọn UI thực tế nhất quán. Không được dùng tên mới thay cho ngưỡng hash/ABI/khôi phục gốc. Journal PPS của thử nghiệm thông thường, ranh giới cập nhật/gỡ cài đặt thử nghiệm cũ và biên nhận gốc của giao thức 2 tự động, rollback/gỡ cài đặt đầy đủ phát hành ghi chú riêng, không gộp thành một cam kết khả năng duy nhất.

## Nghiệm thu thủ công cùng lần trước khi phát hành

Sản phẩm cuối phải có bản ghi kiểm tra tự động và đọc lại gói cùng một bộ hash. Chủ máy đã miễn trừ rõ việc kiểm tra lại trên máy thật thêm trong vòng này; [danh sách kiểm tra nghiệm thu thủ công](MOBILE-MANUAL-ACCEPTANCE.md) giữ lại để dùng sau, kết quả thiết bị hiện có ghi theo phiên bản thực tế, mục chưa kiểm tra không mặc định pass.

Cài pass cần **SUD success cuối của nhiệm vụ tương ứng + phiên bản đăng ký thực tế 0.1.0.19 + toàn bộ file cài khớp**. Chỉ tiến trình installer tồn tại, trạng thái đang chờ, chữ completed hay biểu tượng nhìn thấy đều không tính là pass. Sự thật lịch sử v1 cài thành công, v2 nâng cấp chưa kiểm chứng, v5 chỉ sao chép và lần khởi động đầu dừng ở quyền hệ thống đều cần giữ lại. Khi di chuyển engine mới hay cuộc gọi thực tế chưa hoàn tất, không suy ra thành công từ kết quả thăm dò. Khi thiếu bằng chứng của một máy hay nhà mạng, không viết tổ hợp đó thành phần cứng mới đã nghiệm thu.

Sau khi pass mới phát hành BAR/ZIP và SHA256SUMS cùng byte, tải ZIP thành phần chạy lên đường dẫn phiên bản của `https://bb10-downloads.octoooo.com/mobile/`, triển khai `latest.json` đã kiểm chứng lên `https://bb10-volte.octoooo.com/mobile/latest.json`. Phải tải lên trước file phiên bản bất biến, rồi mới cập nhật latest; tránh người dùng tải về gói dở. Trước và sau khi phát hành đọc lại byte tải xuống và chữ ký. Candidate build hiện tại không tạo các file online này.

Đồng thời cung cấp gói desktop r21 tương ứng, để giao thức quản lý mới có thể quản lý chung từ hai đầu. Tải trọng nền kiểm chứng theo danh sách r21 thực tế, không được coi phiên bản vỏ desktop là phiên bản tải trọng vô tuyến. r14/r15 cũ có thể tiếp tục dùng bản cài gốc của chúng, nhưng không thể phụ trách thao tác ghi của giao thức mới. Giữ bản phát hành r15 hiện có, không dùng lại số phiên bản của nó hay thay lặng lẽ file phát hành cũ.

## Ranh giới cố định

Người dùng gốc chưa Root lần Root đầu vẫn cần quy trình desktop; sản phẩm này không cung cấp khai thác trên điện thoại. Lối vào cài trên máy của AutoRoot v2/v3 cần kiểm chứng độc lập. Tên phần cứng mới, kiểm thử mô phỏng hay bản ghi cuộc gọi phiên bản cũ không cấu thành nghiệm thu phiên bản mới. Hộp thoại quyền hệ thống lần đầu và khóa mật khẩu thiết bị cần thao tác người dùng bình thường; không được sửa cài đặt bảo mật hệ thống để bỏ qua kiểm thử.
