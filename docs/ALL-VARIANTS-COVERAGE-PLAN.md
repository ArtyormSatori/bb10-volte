> Lịch sử: r42 đã mở toàn bộ các model trong thư mục, các giới hạn lối vào của phiên bản cũ đã bị chính sách mới thay thế. Phạm vi hiện tại lấy [bảng tương thích](COMPATIBILITY.md) làm chuẩn, kết quả thử nghiệm cũ vẫn được giữ nguyên theo phiên bản gốc.

# Phương án tương thích toàn bộ hậu tố Q10, Classic / Q20, Passport

Ngày khảo sát: 2026-11-02. Baseline phát hành: `v0.5.0-r14`, mã nguồn `6ca9147732575617dfeb2019ae4fdd680f014734`. Tài liệu này phân biệt hiện trạng phát hành, các bản sửa đã triển khai trên nhánh hiện tại, và phần tương thích còn cần máy thật; r15 sẽ tích hợp bước kiểm tra tiền điều kiện và các lối vào ứng viên tại đây vào cùng bản Windows EXE và Mac DMG, bằng chứng phát hành xem [đánh giá r15](RELEASE-REVIEW-R15-2026-11-02.md); các hậu tố mới thêm vẫn chưa được nghiệm thu trên máy thật.

## 1. Mục tiêu và kết luận

Mục tiêu là mỗi hậu tố khi vào quy trình đều có kết quả rõ ràng: hậu tố nào bật được thì đi quy trình đầy đủ; hậu tố nào có điều kiện mới tương thích được thì chỉ rõ phần còn thiếu; hậu tố nào phần cứng hoặc mạng không khớp thì nói rõ trước khi tải xuống, flash, xóa dữ liệu. Phạm vi hiện tại là Q10, Classic, Passport, China Mobile/Unicom/Telecom, Windows x64, macOS 14+ Apple Silicon / Intel. Nhà mạng các nước khác và bản desktop Linux cần kế hoạch riêng.

Không được diễn đạt "mọi hậu tố đều có đường xử lý" thành "mọi hậu tố đều gọi được trên cả ba mạng". Thư mục phần mềm có 14 mục, tài liệu chứng nhận của nhà sản xuất xác nhận được 13 mục; `SQW100-2` vẫn chờ xác minh. VoLTE tự động hiện tại chỉ chấp nhận `SQN100-3`, `SQC100-2`, `SQW100-4`, ba mạng là `460-00 / 460-01 / 460-11`, và yêu cầu OS `10.3.3.3216`, USIM không có ISIM, dấu vân tay file gốc và trạng thái chạy khớp nhau. Căn cứ mã nguồn: [carrier_policy.py](../device/carrier_policy.py), [unified_service.py](../device/unified_service.py).

Ảnh chụp khảo sát đầy đủ, máy đọc được, xem [variant-coverage-research-2026-11-02.json](../materials/variant-coverage-research-2026-11-02.json). Thư mục dùng cho phần giải thích tiền điều kiện trên desktop là [device-support.json](../materials/device-support.json), nó không thay thế điều kiện ủy quyền trên điện thoại.

## 2. Ranh giới thực tế của từng hậu tố

Cột băng tần trong bảng dưới chỉ liệt kê B1/B3/B5/B8 liên quan đến nghiên cứu FDD trong nước lần này, **không phải thông số radio đầy đủ trên toàn cầu**. Căn cứ [OS 10.3.3 Security Target của BlackBerry, bảng 1, trang giấy 3–5](https://www.commoncriteriaportal.org/nfs/ccpfiles/files/epfiles/383-4-391%20ST%20v1.10.pdf). Ngày của tài liệu nhà sản xuất là 2017-01-09, ngày công cụ tìm kiếm thu thập không được coi là ngày phát hành sản phẩm mới.

| Dòng | Hậu tố phần cứng | Băng tần liên quan đến nghiên cứu trong nước | Nhà mạng có thể tiếp tục tương thích xét theo radio | VoLTE tự động r14 | Ghi nhận máy thật Root mới |
|---|---|---|---|---|---|
| Q10 | SQN100-1 | B5 | Telecom, phụ thuộc B5 tại địa phương | Chưa đưa vào | Không có |
| Q10 | SQN100-2 | Không có băng tần nêu trên | Không giao nhau với phạm vi trong nước hiện tại | Chưa đưa vào | Không có |
| Q10 | SQN100-3 | B3, B8 | Mobile, Unicom, Telecom | Ba PLMN đã liệt kê | Chưa có nghiệm thu flash lần đầu trong đợt này |
| Q10 | SQN100-4 | Không có băng tần nêu trên | Không giao nhau với phạm vi trong nước hiện tại | Chưa đưa vào | Không có |
| Q10 | SQN100-5 | B5 | Telecom, phụ thuộc B5 tại địa phương | Chưa đưa vào | Không có |
| Classic | SQC100-1 | B1, B3, B5, B8 | Mobile, Unicom, Telecom | Chờ tương thích | Không có |
| Classic | SQC100-2 | B1, B3, B5 | Mobile, Unicom, Telecom | Ba PLMN đã liệt kê | Apple Silicon Mac |
| Classic | SQC100-3 | B3 | Cả ba mạng đều cần B3 khả dụng tại địa phương | Chờ tương thích; Hình 3 là hậu tố này | Không có |
| Classic | SQC100-4 | B1, B5 | Unicom, Telecom | Chờ tương thích; băng tần Mobile bị hạn chế | Không có |
| Classic | SQC100-5 | B3 | Cả ba mạng đều cần B3 khả dụng tại địa phương | Chờ tương thích | Không có |
| Passport | SQW100-1 | B1, B3, B5, B8 | Mobile, Unicom, Telecom | Chờ tương thích | Không có |
| Passport | SQW100-2 | Chưa xác minh | Chưa xác minh | Chưa đưa vào | Không có |
| Passport | SQW100-3 | B1, B3, B5, B8 | Mobile, Unicom, Telecom | Chờ tương thích | Không có |
| Passport | SQW100-4 | B1, B3, B5, B8 | Mobile, Unicom, Telecom | Ba PLMN đã liệt kê | Windows |

Ứng viên radio là suy luận: đối chiếu tài liệu phần cứng của nhà sản xuất với [giấy phép băng tần của nhà mạng](https://wap.miit.gov.cn/jgsj/wgj/kpzs/art/2021/art_9105abf8095d49bd9065c1b6ebb06d2a.html) trên trang của Bộ Công nghiệp và Công nghệ thông tin tính đến 2024-04, [định nghĩa băng tần LTE của ETSI](https://www.etsi.org/deliver/etsi_ts/136100_136199/136101/13.20.00_60/ts_136101v132000p.pdf). Giấy phép không đồng nghĩa với vùng phủ sóng hiện tại tại địa phương; giao nhau về băng tần không chứng minh được baseband đã vào mạng, SIM đã mở khóa, IMS đã bật hay thoại hai chiều. Tổ hợp 1700/2100 MHz của B4 không được coi là B3/B1; 2600 MHz của TDD cũng không được coi là FDD B7.

Lọc theo các tài liệu công khai này, trong 42 ô của 14 × 3, có 28 ô giao nhau về băng tần, 11 ô không giao nhau, 3 ô chưa rõ do danh tính SQW100-2 đang chờ xác minh. 28 ô bao gồm 9 tổ hợp tự động hiện tại, còn 19 ô có thể tiếp tục tương thích về mặt kỹ thuật. Con số này là số ứng viên khảo sát, không phải số tổ hợp dùng được.

Năm hậu tố của Classic và model quản lý có thể đối chiếu xác nhận qua [Quick Start Guide](https://static.telus.com/common/cms/files/get-help/downloads/BlackBerry_Classic_QuickStart_Guide_EN.pdf) của nhà sản xuất. [Tài liệu an toàn và sản phẩm](https://device.report/m/fbe5c9940c9ad88dc77dfc85c16b8f6d2946b1a804fb5ca772141625fa1f5e43) của nhà sản xuất cho SQC100-4 không liệt kê LTE 1800/900 MHz, phù hợp với giới hạn mạng Mobile của nó. Các tài liệu khác nhau có sự khác biệt trong danh sách băng tần đầy đủ, ví dụ [bảng dữ liệu SQC100-1](https://one.nz/MEDIA_ProductCatalog/m630071_Product_Datasheet_1_14_-_BlackBerry_Classic.pdf) của nhà mạng còn liệt kê LTE 800 MHz; không được lấy một bảng cũ làm dấu vân tay phần cứng đầy đủ cho mọi khu vực, mọi bản sửa đổi.

## 3. Image, bộ nạp và cấu hình đã đầy đủ chưa

### 3.1 Những tài liệu đã có

- Firmware gốc của ba dòng máy, AutoRoot v4 đã được tìm thấy tại local và xác minh lại SHA-256 đầy đủ; cả 14 mục thư mục đều phân giải được tới công thức image.
- Q10 và Passport dùng gói lưu trữ, Classic dùng EXE đặt tên STA100/Z30; căn cứ đối sánh phải là danh sách tài liệu, nội dung và phần cứng đích, không chỉ nhìn tên file.
- Mỗi dòng máy đều cố định phân vùng hệ thống gốc, dấu vân tay radio; khóa cá nhân được tạo trên máy tính của người dùng. EXE / DMG không chứa firmware gốc đầy đủ hay ảnh Root cá nhân có thể chia sẻ.
- Bốn JSON nhà mạng đã qua kiểm tra cấu trúc, nhưng "mẫu tồn tại" không đồng nghĩa với tự động bật hay nghiệm thu trên máy thật. Các MNC bổ sung 02/07/09/03 hiện vẫn chưa thể coi là tương đương với 00/01/11 của quy trình tự động.

Danh sách xem [sources.json](../materials/sources.json), [stock-partitions.json](../materials/stock-partitions.json), [first-run-tools.json](../materials/first-run-tools.json). Các danh sách này có `manufacturer_signature_verified` là false; hash tại local khớp nhau chỉ chứng minh khớp với tài liệu đã cố định, không chứng minh nhà sản xuất đã xác minh cho từng hậu tố.

### 3.2 Bộ nạp là một khoảng trống độc lập

Lần này chỉ phân tích chỉ-đọc `loaders.dat` và `cap.exe` trong gói AutoRoot đã cố định, không chạy firmware, không kết nối điện thoại:

- Trong 82 bộ nạp lưu trữ, 81 bộ có CRC của luồng nén khớp với độ dài giải nén.
- LDR_00 có offset là 10, nằm trong header của gói lưu trữ, CRC không khớp; r14 đã trích xuất bộ nạp đầy đủ cho `9400270a` từ cap.exe đã cố định, giữ lại CRC gzip, kiểm tra SHA của file, đã có ghi nhận máy thật SQC100-2 / ARM64.
- cap.exe có 213 mục mô tả, trong đó 96 bộ nạp nhúng qua được CRC gzip; điều này không có nghĩa cả 213 model phần cứng đều dùng được.
- Ánh xạ đã cố định và các bản sửa có định hướng không có `9500270a / 9600270a / 9700270a / 9c00270a`. Nếu máy đích thực tế báo các ID này, đường tra cứu hiện tại trên Mac không thể tự động thành công chỉ vì hộp chọn model có hậu tố đó. ID và hậu tố phải được bổ sung chứng cứ bằng danh tính chỉ-đọc của máy đích, phương án này không coi quan hệ tương ứng trên diễn đàn là ủy quyền.

Đã đối chiếu commit mới nhất của upstream, vẫn là `d45b66b` cố định. Căn cứ là [ánh xạ bộ nạp](https://github.com/bb10root/bb10mt/blob/d45b66ba9594a2912dd005e3607da1d4825fb06e/bb10mt.ini), [logic chọn ID chính xác](https://github.com/bb10root/bb10mt/blob/d45b66ba9594a2912dd005e3607da1d4825fb06e/ramloader.pas), [cách triển khai CRC của gói lưu trữ](https://github.com/bb10root/bb10mt/blob/d45b66ba9594a2912dd005e3607da1d4825fb06e/uarchive.pas). Kết luận tra cứu trên Mac không thể suy rộng trực tiếp sang autoloader tự chứa của Windows.

Hướng sửa là lập hồ sơ `ID phần cứng → nguồn cố định → bộ nạp chính xác → SHA/CRC → nền tảng máy chủ → nghiệm thu trên máy thật`, kiểm tra trước rồi mới nạp. Không được tùy tiện ánh xạ ID chưa biết sang bộ nạp của SQC100-2, cũng không được tắt CRC hay thử từng bộ nạp để cầu may.

### 3.3 Cấu hình không thể sao chép đơn giản theo hậu tố

Ngoài bốn file kiểm tra trước cũ, engine tự động còn kiểm tra qct_rrm và dca, tổng cộng sáu file gốc; ngoài ra còn có dấu vân tay helper. Mỗi model mới cần đối chiếu xem các byte này có giống nhau trên cùng OS hay không. Giống nhau mới đánh giá việc tái dùng bản vá, khác nhau thì cần engine gốc mới và xác minh mới, không được thêm một hash rồi cho qua.

SIM phải được gắn với HPLMN thực tế, đường dẫn USIM/ISIM, mẫu stock carrier hiện tại và APN. Không được chọn cấu hình theo chữ hiển thị của nhà mạng, đầu số điện thoại hay mạng truy cập khi roaming. Bảng tổng hợp ITU lịch sử trong đợt này không đưa ra được bằng chứng đủ mới về phân bổ MNC đầy đủ trong nước, vì vậy các MNC bổ sung nên được đăng ký từng mục kết hợp tài liệu nhà mạng hiện tại và báo cáo đã khử nhạy cảm từ thẻ thật, không khẳng định bảy MNC của mẫu hiện có đã bao phủ toàn bộ thẻ.

[VoLTE Addon](https://bb10.root.sx/blog/volte) của upstream và dự án này không phải cùng một trình cài đặt; ba mẫu nhà mạng mà upstream cung cấp gồm Vodafone Ukraine, Unicom, Mobile, không có Telecom. Mẫu của upstream và cấu trúc gói của [AutoRoot v4](https://bb10.root.sx/blog/autoroot-v4) có thể dùng để hiểu Hình 2, nhưng không chứng minh dự án này hay mọi hậu tố đã được sửa.

## 4. Các xử lý tiền điều kiện mà nhánh này đang triển khai

Các thay đổi hiện tại triển khai theo nguyên tắc "khả năng nào đã có bằng chứng thì đưa hết vào; chưa tương thích thì nói rõ ngay từ đầu":

1. Cả 14 mục thư mục đều có phân loại rõ ràng; ba hậu tố đã tương thích trước đó tiếp tục dùng quy trình gốc. Các hậu tố còn lại hiển thị lý do theo dạng "có thể nghiên cứu", "đã biết băng tần không khớp", "danh tính chờ xác minh", không trả về một lỗi kết nối chung chung.
2. Trang lần đầu sử dụng và trang kết nối hiển thị phạm vi hỗ trợ chính xác theo hậu tố. Trang Root có thể chọn nhà mạng dự định dùng; phần giải thích nằm ngoài vùng thao tác có thể cuộn, không cần cuộn xuống cuối mới thấy.
3. Mục tiêu mặc định là bật VoLTE. Model chưa tương thích sẽ dừng trước bước tải xuống, tải qua trình duyệt, nhập firmware, xây dựng ảnh Root và flash; gọi trực tiếp hàm xử lý của nút cũng sẽ kiểm tra, không chỉ dựa vào việc làm mờ nút.
4. Nếu người dùng thực sự chỉ muốn khôi phục gốc hoặc Root độc lập, có thể chọn rõ "chỉ chuẩn bị hoặc khôi phục hệ thống / Root, không bật VoLTE". Lựa chọn này không tăng thêm quyền VoLTE, vẫn giữ ràng buộc theo model, phiên bản hệ thống, dấu vân tay image, kết nối và xác nhận xóa dữ liệu. Các mục danh tính chưa xác minh như SQW100-2 không được cho qua bằng lựa chọn này.
5. Lối vào nâng cấp hệ thống dùng cùng giới hạn, tránh đường vòng vào tải file lớn hay xóa dữ liệu. Việc đọc hồ sơ hiện có và đọc lại phiên bản sau khi đã ghi vẫn được giữ, không được phá hỏng công việc khôi phục vì thêm thông báo mới.
6. Kiểm tra tương thích tự động trên máy đã Root trả về lý do có cấu trúc khi model, OS, xung đột bo mạch chủ và file gốc không khớp; khi SIM không được hỗ trợ thì hủy tư cách cài đặt lần đầu.
7. Trình cài đặt desktop kiểm tra lại `can_install` và `sim_supported` trước khi tạo bản sao lưu gốc, thay thế dịch vụ cũ. SIM thực tế thay đổi sau khi kiểm tra thì phía điện thoại vẫn kiểm tra lại, kết quả kiểm tra cũ không được dùng làm ủy quyền cài đặt.
8. Các bản sửa ảnh chụp màn hình trước đó vẫn được giữ: lối vào phát hiện lại trên trang Root; khi tạm thời không đọc được model thì giữ image đã tạo; khi thực sự đổi sang điện thoại khác thì vẫn xóa lựa chọn hiện tại và yêu cầu xác nhận lại.

Đợt này không mở rộng `carrier_policy.MODELS` hay `CARRIERS`. 19 ứng viên radio bổ sung thiếu dấu vân tay gốc theo từng hậu tố, bộ nạp, vòng đời và hồ sơ máy thật; đưa thẳng chúng vào khởi động tự động sẽ che giấu phần tương thích chưa xong thành đã hỗ trợ, không đáp ứng được yêu cầu "đừng để thất bại ở phút cuối".

## 5. Các bước triển khai để tăng thêm tương thích

### A. Hoàn thành thu thập ứng viên chỉ-đọc trước

Mỗi hậu tố mới chỉ thu thập ở chế độ chỉ-đọc: model hệ thống đầy đủ, model quản lý (nếu đọc được), Board_Type, hardware ID của BootROM (chỉ lấy khi có đường đọc không ghi), phiên bản OS / radio đầy đủ, SHA của sáu file gốc, phương án Root và UID hiệu lực, loại USIM/ISIM, HPLMN, ID/hash mẫu stock, khả năng LTE và kết nối dữ liệu hiện tại, chủ sở hữu dịch vụ cũ và trạng thái khởi động hiện tại.

Tái dùng khả năng đọc PPS có giới hạn và lọc riêng tư hiện có. Bitmap băng tần giữ nguyên giá trị gốc và phiên bản phân tích, không được coi một số nguyên nào đó là số Band khi chưa có định nghĩa; giá trị thiếu đánh dấu là chưa biết, không điền 0. Báo cáo không chứa IMSI/IMEI/ICCID đầy đủ, khóa riêng, tài liệu xác thực hay nội dung tin nhắn. Bổ sung trước khả năng quan sát có giới hạn cho Board_Type chưa biết, rồi mới duy trì ánh xạ đã đối chiếu; không được vì tên chưa nằm trong danh sách cho phép mà vứt bỏ toàn bộ thông tin nghiên cứu.

Đầu ra: mỗi hậu tố một hồ sơ bằng chứng có thể kiểm chứng lại, nêu rõ "bằng chứng tài liệu", "báo cáo người dùng", "xác minh ngoại tuyến", "nghiệm thu trên máy thật của dự án này", kèm phiên bản công cụ, commit ứng viên và ngày tháng.

### B. Đóng từng mục image và Root

File: `materials/sources.json`, `materials/stock-partitions.json`, `materials/macos-root-tools.json`, `tools/root_images.py`, `tools/macos_root.py`, `tools/root_flash.py`.

- Xác minh mục tiêu thiết bị, phiên bản OS và radio của container gốc, đối chiếu chéo với hardware ID thực tế; nội dung dùng chung theo dòng máy có thể lưu trữ khử trùng lặp, nhưng mục nghiệm thu không được gộp.
- Mỗi hậu tố giữ trạng thái độc lập cho khôi phục stock, xây dựng Root, ghi OS, ghi radio, đọc lại sau khi khởi động, Root hiệu lực với khóa mới.
- Không sao chép khóa của người khác; điều kiện kích hoạt AppWorld hiển thị rõ ràng. Bộ nạp phải khớp ID thực tế và được kiểm tra đầy đủ.
- Giữ nguyên phân loại kết quả flash nghiêm ngặt hiện tại; mã thoát 0, dòng cuối thành công hay câu "bỏ qua lỗi" chung chung của upstream đều không thay thế được bằng chứng ghi đầy đủ.
- Root là mục tiêu độc lập: model nào Root được nhưng không gọi VoLTE được trên mạng đã chọn cũng phải nói rõ ngay từ đầu.

### C. Tái dùng engine và tương thích model mới

File: `device/device_info.py`, `device/carrier_policy.py`, `device/unified_service.py`, `device/unified_dca.py`, `device/unified_migrate.py`.

- Hậu tố nào có danh tính, file gốc và trạng thái đã nghiên cứu hoàn toàn giống nhau thì ưu tiên tái dùng engine hiện có, bổ sung hồ sơ variant/board chính xác; khác biệt phải trở thành nhánh độc lập.
- `unified_migrate.BASES` chỉ có ba thư mục cài đặt cũ. Máy mới không có bản cài cũ thì phải nêu rõ là đi theo đường cài sạch; khi phát hiện công cụ khác thì trả về giải thích xung đột, không được sập vì thiếu mục trong từ điển, cũng không được đoán rồi xóa `/var/addons/volte`.
- DCA, chính sách thoại, tuổi thọ provider của Q10 / Classic / Passport với từng nhà mạng cần đối chiếu riêng. Chính sách giữ provider của Passport tới khi khởi động lại bình thường không được một công tắc "thử nghiệm" nào lách qua.
- Lần thử nghiệm trên máy thật ban đầu không bật tự khởi động; chỉ sau khi hoàn thành khởi động, dừng, khôi phục và khởi động lại bình thường mới nâng cấp bậc năng lực. Lối vào thử nghiệm thủ công cũ và dịch vụ tự động thống nhất cần phân biệt trong văn bản và hồ sơ năng lực.
- Bất kỳ file payload mới nào trên điện thoại cũng cần nâng cấp `PAYLOAD_FILES`, danh sách gói và giao thức cập nhật. Bản cập nhật hiện tại chỉ cho phép tập file cố định, không được nới lỏng việc ghi đè file tùy ý chỉ để tương thích gói cũ. Kiểm tra r14 → ứng viên, từng điểm ngắt của cập nhật, xử lý tiếp và khôi phục.

### D. Nhà mạng và tin nhắn

- Hoàn thành ba PLMN hiện tại trước, rồi mở rộng từng mục 02/07/09/03 của mẫu đã có; mỗi loại thẻ thực tế ghi sổ riêng. ISIM là đường xác thực độc lập, không được bỏ đơn giản điều kiện từ chối.
- Trình bày riêng các lỗi: lỗi vào mạng, băng tần LTE / vùng phủ không đủ, APN dữ liệu chưa thiết lập, xác thực IMS thất bại, cuộc gọi thất bại, lỗi liên kết SMS ACK.
- IMS 200 OK chỉ chứng minh đã đăng ký; còn cần ít nhất gọi đến, gọi đi, âm thanh hai chiều, cuộc gọi giữ trên LTE, cúp máy, khởi động lại bình thường và nghiệm thu tin nhắn.
- Tin nhắn ngắn, tin nhắn dài chia đoạn, hai tin nhắn có nội dung hoàn toàn giống nhau nhưng gửi độc lập phải được xác minh riêng; không được dùng khử trùng lặp theo nội dung để che giấu việc gửi trùng.

### E. Tài liệu sản phẩm và tính nhất quán của bản phát hành

Để thư mục tiền điều kiện, chính sách tự động và hồ sơ nghiệm thu có kiểm tra nhất quán, tạo bảng hỗ trợ và ghi chú phát hành. Phạm vi cũ trong `COMPATIBILITY.md`, `AUTO-CARRIERS.md`, `ISSUES.md` lịch sử cần ghi rõ thời gian và lối vào cũ, không tiếp tục dùng làm bản giải thích tổng thể cho dịch vụ thống nhất hiện tại. Trang web chính thức và trợ giúp trong gói phải dùng cùng ảnh chụp phát hành; sửa mã nguồn không đồng nghĩa với việc người dùng đã tải r14 được tự động cập nhật.

## 6. Thứ tự ưu tiên triển khai và điều kiện hoàn thành

| Giai đoạn | Công việc | Điều kiện hoàn thành |
|---|---|---|
| P0 | Giải thích tiền điều kiện đợt này, chặn lối vào tải xuống/flash, sửa tư cách cài đặt SIM, sửa hướng dẫn ảnh chụp màn hình | Ba hậu tố hiện tại không thoái lui; các hậu tố khác nhận được kết luận đọc được trước khi chuẩn bị; unit test và kiểm tra đóng gói đạt |
| P1 | Ưu tiên thu thập SQC100-3 trong Hình 3, và SQC100-4 đã có phản hồi | Danh tính thật, file gốc, vào mạng LTE, trạng thái cài đặt cũ, khoảng trống bộ nạp đều phán đoán được; SQC100-4 ưu tiên Unicom/Telecom |
| P2 | Ứng viên tái dùng SQC100-1/-5, SQW100-1/-3 | Với tiền đề dấu vân tay nhất quán, hoàn thành từng cái bằng xác minh thủ công có kiểm soát, rồi bật từng cái cho dịch vụ tự động |
| P3 | Kịch bản Telecom B5 của SQN100-1/-5 | LTE B5 thực tế tại địa phương, SIM và engine gốc đều đạt; không quảng cáo ba mạng |
| P4 | SQN100-2/-4, SQW100-2 | Hai cái đầu giữ giải thích Root độc lập / khu vực khác; cái sau xác minh danh tính trước, chưa xác minh thì không flash |

Đừng dùng lịch trình thay cho nghiệm thu. Mã có thể hoàn thành trước, thời điểm công bố hỗ trợ hậu tố mới phụ thuộc vào bằng chứng từ thiết bị và SIM tương ứng, chứ không phải "cùng dòng máy thì chắc cũng tương tự".

Ma trận nghiệm thu:

- Ngoại tuyến: 14 mục × 3 nhà mạng đều có kết quả rõ ràng; model chưa biết, bo mạch chủ sai, OS chưa biết/sai, ISIM, thiếu SIM, MNC chưa biết, file gốc bị sửa, thiếu mẫu, hai điện thoại USB đều dừng ở giai đoạn tương ứng.
- Root: nếu quảng cáo 13 hậu tố đã xác nhận đều flash lần đầu được trên Windows x64, Mac ARM64, Mac Intel thì cần bổ sung 39 ô bằng chứng flash lần đầu thật. Kiểm tra trên số ít máy đại diện chỉ chứng minh được ô tương ứng, không được khẳng định mọi tổ hợp chéo đều đạt.
- Thoại/SMS: 28 ứng viên radio nghiệm thu từng ô; 11 ô không giao nhau ghi "không áp dụng", 3 ô của SQW100-2 ghi "danh tính chờ xác minh", không được tính thành đạt hay tính thành lỗi đã sửa.
- Đổi thẻ: mỗi thiết bị hỗ trợ nhiều nhà mạng bao phủ mọi đường đổi thẻ có hướng áp dụng, khởi động lại bình thường, cuộc gọi đến khi chờ, tắt/bật dịch vụ; mất kết nối, thoát bất thường, lỗi kiểm tra sao lưu và trạng thái cập nhật chưa biết đều xác minh được khả năng khôi phục.
- Độ ổn định: nên gọi hai chiều mỗi chiều ít nhất 2 phút, khởi động lại bình thường ít nhất 3 lần, quan sát ít nhất 24 giờ; đây là mục tiêu nghiệm thu mới, không phải kết quả r14 hiện có đã hoàn thành.
- Nền tảng: EXE / DMG thực tế, thư mục người dùng sạch, không có Python bên ngoài, đường dẫn tiếng Trung, tải qua proxy, nhập ngoại tuyến, dung lượng đĩa thấp, tỉ lệ hệ thống, chạy gốc trên Intel và ARM64 đều ghi sổ riêng.

Bằng chứng lịch sử của r14 hiện có là 9 tổ hợp thoại/đổi thẻ/hiển thị; bằng chứng SMS mới trong đợt này chỉ có SQC100-2/Unicom và SQW100-4/Mobile. Cuộc gọi ngắn khoảng 7–10 giây, phần cuối tin nhắn quan sát ít nhất 180 giây, không được coi trực tiếp là mục tiêu ổn định mới nêu trên. Bằng chứng xem [unified-carrier-acceptance.json](../materials/unified-carrier-acceptance.json), [sms-device-validation-2026-11-01.json](../materials/sms-device-validation-2026-11-01.json), mục follow_up_acceptance của [Hồ sơ xác minh Root](../materials/root-workflow-validation-2026-11-01.json).

## 7. Bốn hình ảnh, mỗi hình cần xác nhận vấn đề gì

Các câu hỏi dưới đây có thể chuyển riêng cho từng người dùng tương ứng, không cần flash hay cài lại trước.

**Hình 1: Kẹt ở quy trình liên kết.** Hệ thống máy tính, tên file đầy đủ của chương trình, model đầy đủ và OS của điện thoại, đã Root hay chưa; cụ thể dừng ở bước nào, chữ lỗi sau khi phát hiện lại và trạng thái USB/SSH/Root từng mục. Chỉ ảnh chụp màn hình trò chuyện không thể xác định được tầng nào trong driver, mạng, ủy quyền hay nhận dạng model đã lỗi.

**Hình 2: Lỗi thư mục cài đặt trong terminal điện thoại.** Nguồn của volte.zip và hướng dẫn, phiên bản Root, tên terminal, lúc đó có Root hiệu lực hay không; đường dẫn thực tế của gói nén, cùng trạng thái tồn tại/quyền của `/var/addons` và `/var/addons/volte`. Bản thân lỗi "không tìm thấy lệnh" không chứng minh chưa Root. In ra thành công sau lỗi không được coi là bằng chứng thành công; thư mục của dự án này là `/var/addons/bb10-unified-volte`, không được nhầm lẫn. Ưu tiên thông tin chỉ-đọc, tạm thời không chạy lại trình cài đặt.

**Hình 3: Đối chiếu model SQC100-3 thất bại.** Xác nhận hậu tố đầy đủ và OS, image đã chuẩn bị ngoại tuyến trước hay chưa, lúc đó chỉ kết nối một điện thoại hay không, phát hiện lại có đọc được model không; xác nhận thêm nhà mạng dự định dùng và tình hình dữ liệu LTE thực tế trước khi Root. Ngay cả khi sửa xong việc phát hiện model, r14 vẫn không có VoLTE tự động cho hậu tố này; phần giải thích tiền điều kiện mới đã bao phủ điểm này.

**Hình 4: Passport nhập thành công nhưng nút xám.** Hậu tố SQW100 đầy đủ, phiên bản chương trình, có phải chỉ nhập firmware gốc mà chưa xây dựng image cá nhân hay không, trạng thái Root/SSH hiện tại; xác định rõ khâu nào chưa xong trong "nhập → xây dựng → đối chiếu kết nối và phiên bản → xác nhận xóa dữ liệu → flash theo từng giai đoạn". Dãy 1-2-3-4 trong tên file firmware không thay thế được model thật.

## 8. Hợp nhất và quay lui

Nhánh này dựa trên r14, giữ commit sửa ảnh chụp màn hình `7788443`. Công việc hỗ trợ tiền điều kiện mới chỉ sửa quy trình desktop, kết quả trả về của probe chỉ-đọc và kiểm tra tư cách trước lần cài đầu tiên; không thêm bản vá gốc, không thay đổi danh sách cho phép hỗ trợ, không chạm vào điện thoại của người dùng.

Trước khi phát hành, so sánh mã nguồn đóng băng cuối cùng với các module và danh sách tài liệu bên trong EXE / DMG. Ứng viên cập nhật đã đăng ký dấu vân tay payload của điện thoại r14, tiếp tục dùng tập cập nhật cố định và sao lưu; không được sao chép toàn bộ thư mục nghiên cứu vào gói phát hành. Firmware gốc và khóa riêng không đưa vào Git. Khi quay lui desktop thì giữ image, kết nối và hồ sơ nâng cấp của người dùng; payload đã ghi trên điện thoại xử lý theo quy trình dừng, khởi động lại bình thường, đối chiếu sao lưu hiện có, không được dùng việc quay lui desktop thay cho khôi phục điện thoại.

## 9. Mối quan hệ với bản mobile gốc và những đánh đổi trong đợt này

Ngày 2026-11-02 người dùng xác nhận tạm thời chưa có máy thật của hậu tố mới để phối hợp, yêu cầu hoàn thành phần chuẩn bị càng nhiều càng tốt trước. Sau đó đợt này chỉ xem ở chế độ chỉ-đọc phương án của phiên "xác nhận dự án có chạy độc lập được trên BB10 hay không", vùng làm việc của nhánh `feat/native-mobile-20261102` và mã đang được viết. Nó dựa trên cùng r14, đang triển khai ứng dụng gốc Cascades, hướng dẫn ngay trên máy, giao dịch cài đặt / biên nhận sao lưu dùng chung và báo cáo tương thích chỉ-đọc; **vẫn đang triển khai, chưa phải bản phát hành điện thoại đã qua nghiệm thu**. Không sửa vùng làm việc đó hay thao tác trên điện thoại mà nó đang dùng.

Bản mobile đáng làm, nhưng không thay thế việc tương thích phần cứng. Nó giảm sự phụ thuộc vào máy tính/USB/SSH của người dùng đã Root, thay đổi lối vào cài đặt và quản lý; băng tần, SIM, file gốc của hệ thống, IMS và vòng đời provider vẫn đến từ cùng một chiếc điện thoại. Người dùng chưa Root khi flash lần đầu, khôi phục khi hệ thống không khởi động được vẫn cần công cụ desktop.

| Công việc | Giá trị sau khi bản mobile xong | Phân công hiện tại |
|---|---|---|
| Ma trận ứng viên đầy đủ theo hậu tố, radio và nhà mạng | Cả hai đầu đều phải giải thích trước khi bật | Nhánh này hoàn thành tài liệu và thư mục tiền điều kiện, bản mobile tái dùng |
| Kiểm tra image gốc, SIM, OS, bo mạch chủ và khôi phục | Hai đầu dùng chung, không được bỏ qua vì cài trên điện thoại | Nhánh này sửa probe / kiểm tra trước cài hiện có; hợp nhất cùng giao dịch của bản mobile |
| Flash lần đầu Root, kiểm tra firmware/bộ nạp | Người dùng gốc và cứu hộ vẫn cần | Giữ bản sửa desktop và bằng chứng tài liệu, bổ sung nghiệm thu máy thật theo từng hậu tố |
| Cài đặt/cập nhật sau khi người dùng đã Root kết nối máy tính | Điện thoại có thể giảm việc dùng đường này | Duy trì tương thích và sửa chữa cần thiết, không phát triển trùng chức năng quản lý trên điện thoại |
| Cài đặt, nâng cấp, loại trừ lẫn nhau, sao lưu, khôi phục và xuất ngay trên máy | Lối vào riêng của điện thoại nhưng dùng chung tầng dưới | Nhánh bản mobile triển khai, nhánh này không sao chép một bộ khác |
| Thu thập chỉ-đọc hậu tố mới và lối vào thử nghiệm thủ công | Thuận tiện cho việc tìm người thử nghiệm sau này | Tái dùng báo cáo mà bản mobile đang triển khai; điều kiện của lối vào thủ công cũ không tương đương với hỗ trợ tự động |

### 9.1 Hợp đồng tích hợp

1. `materials/device-support.json` là tài liệu phần cứng dùng chung được cho frontend, đã có 14 mục; `tools/device_support.py` là lớp tương thích desktop, phụ thuộc vào đường dẫn desktop và module dịch, **không được mang thẳng module này sang môi trường Python 3.2 trên điện thoại**. Phía điện thoại đọc cùng JSON từ gói đáng tin của nó, dùng `device/carrier_policy.py` để quyết định tư cách cài đặt thực tế, không được viết thêm danh sách cho phép lỏng lẻo trong QML/C++.
2. Phân loại ở frontend là `model_required`, `model_unconfirmed`, `radio_no_overlap`, `adaptation_pending`, `supported`. `supported` ở đây chỉ có nghĩa model và nhà mạng dự định đã nằm trong phạm vi chính sách tự động; Root, SIM thật, hash gốc, sao lưu, giao dịch và trạng thái cuộc gọi vẫn cần kiểm tra thực tế. Nhà mạng dự định chọn không được phủ lên HPLMN thật.
3. Kết quả từ chối mới của `probe()` trên điện thoại giữ schema 1, chứa `scope_error`, `can_install=false`, `can_update=false`, `sim_supported=false`. Đường từ chối hiện tại không kiểm tra trạng thái đã cài, `installed=false` không được dùng để hiển thị "đã xác nhận không có bản cài cũ" hay quyết định xóa thư mục cũ. Nên hiển thị lý do bị chặn trước; báo cáo độc lập của bản mobile sẽ thu thập từng mục ở chế độ chỉ-đọc.
4. Lần cài đầu tiên phải đồng thời qua `can_install` và `sim_supported is True`; lối vào điều khiển trên điện thoại cũng phải chạy lại kiểm tra thực tế. Việc dừng, khôi phục payload đã cài và cập nhật chấp nhận được có điều kiện độc lập, không được biến lỗi chặn SIM thành cấm khôi phục.
5. Đưa cùng JSON vào danh sách thành viên và hash của gói ký của bản mobile. Trong kiểm tra đọc lại gói, đối chiếu nội dung khớp với desktop, tái dùng bộ khẳng định ma trận 42 ô (9 tổ hợp tự động hiện tại, 19 tổ hợp chờ tương thích, 11 ô không có giao nhau băng tần trong nước đã đối chiếu, 3 ô danh tính chưa biết). Chế độ thử nghiệm phải giải thích riêng điều kiện của nó, không được tính vào 9 tổ hợp tự động chính thức.

### 9.2 Hành vi phải giữ khi hợp nhất

Cả hai nhánh đều sửa `device/unified_install.py`; bản mobile đang mở rộng biên nhận sao lưu, giao dịch và khôi phục sau gián đoạn, không được dùng toàn bộ file của nhánh này ghi đè lên nó. Khi hợp nhất cần giữ theo hành vi: từ chối có cấu trúc theo model/OS/file gốc, hủy tư cách cài đặt khi SIM bị từ chối, khóa và giao dịch bền vững mới của điện thoại, tương thích sao lưu cũ. `tools/auto_carrier.py` sau này cũng có thể trùng với phần cải tạo dùng chung cho mobile và desktop, phải chạy lại kiểm tra cài đặt/cập nhật và tiêm lỗi trên phiên bản cuối cùng.

`materials/unified-payload.json` cần tạo lại trên file đã hợp nhất, không được chọn tay hash cũ của một nhánh nào. Dấu vân tay payload chính xác của r14 đã phát hành có thể giữ làm căn cứ di chuyển; payload trung gian chưa phát hành trong đợt này không được tuyên bố thành phiên bản chính thức chỉ để tiện cập nhật. Ràng buộc của việc nâng cấp giao thức bản mobile đối với desktop cũ lấy giao thức dùng chung cuối cùng làm chuẩn, không được vì nhánh này vẫn kiểm tra được r14 mà hứa hẹn r14 cũ quản lý được bản cài mới của bản mobile.

Lợi ích của bốn hình ảnh cũng khác nhau: bước kết nối máy tính trong Hình 1 có thể được bản mobile bỏ qua đối với người dùng đã có Root hiệu lực / lối vào trên máy; lỗi hướng dẫn trên máy trong Hình 2 cần bộ hướng dẫn mới giải thích theo quyền, đường dẫn, kết quả cài đặt thật; giới hạn tương thích SQC100-3 trong Hình 3 tồn tại ở cả hai đầu; việc chuẩn bị Root lần đầu và flash trong Hình 4 vẫn thuộc quy trình desktop. Vì vậy việc giữ bước kiểm tra tiền điều kiện và bản sửa Root trong đợt này có giá trị trực tiếp.

### 9.3 Ranh giới hoàn thành khi không có máy thật mới

Hiện tại có thể hoàn thành xác minh tài liệu, kiểm toán nội dung/dấu vân tay tài liệu, xử lý tiền điều kiện 42 ô, từ chối trước khi cài, giải thích lỗi, hồi quy mô phỏng và giải thích hợp nhất. Đợt này đã hoàn thành các công việc đó. Dạng bo mạch thực tế, ID BootROM, lối vào quyền, âm thanh hai chiều/SMS, hành vi dừng/khôi phục gốc và khởi động lại của hậu tố mới cần thiết bị thật bổ sung chứng cứ; hiện không có các đầu vào này, không được bịa ánh xạ, bỏ kiểm tra hash hay gắn nhãn thành công cho mục chưa xác minh.

Người thử nghiệm tiếp theo dùng báo cáo tương thích chỉ-đọc độc lập của bản mobile hoặc báo cáo desktop cùng hợp đồng để thu thập trước, không yêu cầu xóa và flash lại trước. Nên tìm SQC100-3, SQC100-4 (Unicom/Telecom), SQW100-1/-3 trước, rồi đi từng ô theo Mục 6. Như vậy khi máy thật mới đến, chỉ cần bổ sung phần khác biệt và nghiệm thu tương ứng, không phải thiết kế lại giao diện hai đầu.

## 10. Xác minh ngoại tuyến giai đoạn sửa tiền điều kiện (trước lối vào thử nghiệm)

Ứng viên cuối cùng chạy 643 test trên Windows / Python 3.14.9: 641 đạt, 2 bỏ qua, 0 lỗi, 0 thất bại, tốn 55.366 giây. Các mục bỏ qua lần lượt yêu cầu khả năng tạo symbolic link mà môi trường Windows hiện tại không có và terminal POSIX gốc; không tính là đạt.

Hồi quy mới bao phủ phân loại 42 ô model/nhà mạng, tải độc lập tài nguyên gói đã đóng băng, từ chối trước khi cài với model/OS/bo mạch chủ/hash gốc sai, dừng đồng bộ giao diện và trình cài khi SIM không hỗ trợ, khôi phục lối vào kiểm tra lại, lựa chọn mục đích Root và ràng buộc model chính xác. Ngoài ra đã kiểm tra ảnh chụp màn hình trên cửa sổ Tk thật, xác nhận phần giải thích hỗ trợ nằm ngoài vùng cuộn, lý do của SQC100-4/Mobile hiển thị được và nút tải xuống bị làm mờ. Không kết nối hay sửa điện thoại, các kết quả này không đại diện cho nghiệm thu phần cứng của hậu tố mới.

Tập tài nguyên dùng chung của script build Windows và Mac đã đưa `materials/device-support.json` vào; kiểm tra module sau khi đóng gói Windows cũng yêu cầu có `device_support`. Giai đoạn sửa tiền điều kiện này không build hay phát hành EXE / DMG mới, gói phát hành hợp nhất cuối cùng vẫn cần đối chiếu byte và phiên bản thực tế theo Mục 8.

## 11. Triển khai tiếp theo cho người dùng thử nghiệm ứng viên tại local

Sau đó người dùng ủy quyền triển khai sớm nhất có thể các ứng viên có cơ sở lý thuyết, rồi người dùng tìm người thử nghiệm tại địa phương. Đã thêm [quy trình thử nghiệm tại local](VARIANT-LOCAL-TRIALS.md) và hướng dẫn thao tác tiếng Trung và tiếng Anh, tái dùng engine thủ công hiện có, không sửa bản vá gốc hay danh sách cho phép model tự động.

- 13 tổ hợp Q10/Classic tạo cấu hình thủ công gắn chính xác theo hậu tố và nhà mạng; cần máy thật qua toàn bộ kiểm tra rồi mới chọn rõ việc thử nghiệm.
- 6 tổ hợp SQW100-1/-3 tạo cấu hình kiểm tra chỉ-đọc; ngưỡng dừng/khôi phục gốc của Passport vẫn chặn cài đặt.
- Model, sáu hash gốc, SIM thật và trạng thái mạng được đối chiếu lại trên điện thoại, lần kiểm tra đầu tiên không tự động đồng ý thử nghiệm. Khi thiếu hoặc thay đổi điều kiện thì dừng, không lấy kết quả kiểm tra cũ làm giấy phép cài đặt.
- Thử cài và khởi động thủ công tách riêng, cấu hình cấm tự khởi động và thay đổi chính sách vào mạng của baseband. Dừng và khôi phục vẫn dùng kiểm tra hiện có; trạng thái khôi phục chưa biết không được coi là thành công.
- Dạng bo mạch chưa biết chỉ đưa vào báo cáo dưới dạng giá trị quan sát đã qua kiểm tra ký tự và độ dài, không được dùng làm ánh xạ ủy quyền mới. Cung cấp bảng phạm vi 42 ô, 19 cấu hình và bảng kết quả trống.
- Gói xem trước ban đầu được đánh dấu bằng `preview_id` độc lập; r15 đưa lối vào vào menu "thêm", không bật thử nghiệm mặc định, không mở rộng danh sách cho phép tự động. Kết quả kiểm tra của mã nguồn và gói build thực tế được lưu cùng tài liệu phát hành.

Giao diện điện thoại có thể tái dùng cùng cấu hình và kiểm tra phía thiết bị, yêu cầu tích hợp xem hướng dẫn thử nghiệm. Cách triển khai mã nguồn và kiểm tra mô phỏng hiện tại chỉ chứng minh "khi đủ điều kiện thì có thể vào thử nghiệm có kiểm soát", không chứng minh thiết bị mới đã gọi được. Tiếp theo vẫn lấy báo cáo thật và kết quả khôi phục của từng hậu tố, từng SIM để quyết định có nâng lên hỗ trợ tự động hay không.
