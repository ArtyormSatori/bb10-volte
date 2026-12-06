# Dung lượng đĩa máy tính và dọn dẹp thủ công

**Dọn dẹp thủ công áp dụng cho r42 trở lên; EXE / DMG r43 đã gồm các thay đổi tự dùng lại và dọn dẹp bên dưới.**

## Vị trí lưu

| Cách dùng | Thư mục gốc tài liệu cá nhân | Bộ nhớ đệm tải xuống |
| --- | --- | --- |
| Windows EXE | `%LOCALAPPDATA%\bb10-volte\private` | `%LOCALAPPDATA%\bb10-volte\private\downloads` |
| Ứng dụng macOS | `~/Library/Application Support/bb10-volte/private` | `~/Library/Application Support/bb10-volte/private/downloads` |
| Chạy từ mã nguồn | `private/` trong thư mục dự án | `downloads/` trong thư mục dự án |

Trên Windows nhấn **Win + R**, dán đường dẫn rồi Enter là mở, lấy vị trí `%LOCALAPPDATA%` triển khai thực tế làm chuẩn. Trên Mac nhấn **Shift + Command + G** trong Finder rồi dán đường dẫn.

Bản desktop có thể chọn một thư mục khác ở "Thêm → Vị trí lưu trữ & dọn dẹp đĩa", cũng như nút cùng tên trong lần đầu sử dụng và nâng cấp hệ thống. Các lượt tải tự động bắt đầu sau đó ghi vào `downloads` trong thư mục đó, lần chuẩn bị Root / nâng cấp hệ thống mới ghi vào `root-kit-<số hiệu>` trong thư mục đó. Không chọn thì vẫn dùng vị trí trong bảng trên. File hiện có không bị chuyển đi, lượt tải, chuẩn bị hay flash đang chạy cũng không bị đổi hướng. Khi thư mục đã chọn không tồn tại, là liên kết hoặc không ghi được, các thao tác này tiếp tục dùng vị trí ban đầu, kết nối, cài đặt và xem trạng thái không bị ảnh hưởng. Danh sách dọn dẹp cho chọn từng mục theo mục đích và kích thước, mặc định không chọn mục nào; khóa, kết nối, nhật ký và bản ghi flash không xuất hiện trong danh sách. Khi flash Root hoàn tất, và khi việc ghi hệ thống gốc hoàn tất và đang chờ khởi động, sẽ mở cùng cửa sổ và chỉ liệt kê nội dung của lần đó, nút mặc định là "Không dọn dẹp".

## Nội dung nào được xóa

Đóng hết mọi chương trình bb10-volte, cửa sổ cài driver và cửa sổ flash trước. **Khi đang flash, flash bị gián đoạn, điện thoại chưa bật bình thường hay kết quả chưa rõ, hãy giữ tài liệu Root và nâng cấp, xử lý khôi phục trước.**

Nếu xác nhận được **chỉ là tải xuống, giải nén hay build phía máy tính thất bại, chưa từng bắt đầu flash điện thoại**, có thể xóa các thư mục con `stock`, `images`, `stock-upgrade` của gói thất bại đó rồi chuẩn bị lại, vẫn giữ khóa và nhật ký ở thư mục gốc. Khi không xác nhận được đã flash hay chưa, giữ tài liệu theo yêu cầu khôi phục ở trên.

Các đường dẫn dưới đây đều tương đối so với thư mục gốc tài liệu cá nhân trong bảng trên; ngoài điều kiện hoàn thành của gói Root trong bảng, cũng áp dụng cho trường hợp chuẩn bị thất bại "xác nhận chưa từng bắt đầu flash" ở trên:

| Đường dẫn | Điều kiện xóa và ảnh hưởng |
| --- | --- |
| `downloads/` | Bộ nhớ đệm tải xuống, có thể xóa nội dung hoặc cả thư mục con. Gồm gói firmware, gói công cụ, `.partial`, `.invalid-*` cũ và `.importing`; khi cần sẽ tải lại, tiến độ tải chưa xong sẽ mất. Vị trí cache của người dùng mã nguồn xem bảng trên. |
| `root-kit/stock/`, `root-kit-*/stock/` | Firmware gốc đã giải nén. Điện thoại đã bật bình thường, Root và kết nối đã xác nhận, không cần nâng cấp hay khôi phục tiếp thì có thể xóa; lần chuẩn bị sau cần giải nén lại. |
| `root-kit/images/`, `root-kit-*/images/` | Image Root và file trung gian của quá trình build, thường là phần chiếm nhiều dung lượng nhất. Áp dụng cùng điều kiện trên; sau khi xóa không thể dùng image này để flash tiếp. |
| `root-kit/stock-upgrade/`, `root-kit-*/stock-upgrade/` | Phân vùng đã ký dùng cho nâng cấp trên Mac, cũng chỉ xóa sau khi nâng cấp, Root, bật máy và kết nối đều xong và không cần khôi phục. |
| `windows-usb/`, `windows-usb-*` | Tài liệu cài driver đã giải nén. Có thể xóa sau khi cài driver xong và không cần tra nhật ký cài đặt; không gỡ driver đã cài vào Windows. Lần cài sau cần chuẩn bị lại. |

`*` trong `root-kit-*` và `windows-usb-*` nghĩa là hậu tố ngẫu nhiên, ví dụ `root-kit-a1b2c3d4e5f6`. **Hãy mở các thư mục này, chỉ xóa thư mục con tương ứng theo bảng trên, đừng xóa hàng loạt cả gói Root theo ký tự đại diện.**

**Phải giữ** `q10_root_rsa`, `q10_host_rsa` và file `.pub` tương ứng, `ssh_config`, `known_hosts`, cấu hình kết nối, bản sao lưu gốc, `setup-state.json`, `firmware-upgrade.json`, nhật ký build/flash và các bản ghi khác. Đừng xóa toàn bộ `private` hay `root-kit*`, cũng đừng xóa `root-flash.lock` để gỡ trạng thái flash chưa xác nhận. Các file này rất nhỏ, mất khóa có thể làm máy tính không kết nối được nữa với điện thoại đã Root.

EXE Windows một file khi chạy còn giải nén vào `%TEMP%\_MEI...`, thoát bình thường sẽ tự dọn. Thoát bất thường có thể để lại; `_MEI` cũng được phần mềm khác dùng, không được xóa tất cả. Chỉ xử lý thư mục đã xác nhận thuộc về bb10-volte và mọi tiến trình liên quan đã thoát, ví dụ `project.json` trong đó có `name` là `bb10-volte`. Firmware tải bằng trình duyệt, EXE/DMG trùng lặp thì nằm ở vị trí do người dùng tự chọn, thường là thư mục "Tải xuống" của hệ thống, không nằm trong phạm vi quản lý tự động của bộ nhớ đệm chương trình.

## Thay đổi trong mã nguồn sau này

- Trước khi chuẩn bị lặp lại, đối chiếu đầy đủ mẫu máy, nền tảng, công thức, hai image thành phẩm, firmware gốc và khóa cá nhân; nếu khớp thì dùng lại thư mục hiện có, bước kiểm tra dùng lại chạy trước yêu cầu dung lượng trống còn lại của lần build mới. Bản ghi cũ đầy đủ và công thức khớp cũng có thể tiếp nối; gói cũ không chứng minh được khớp thì không tự xóa. Bản ghi đã bắt đầu flash, đã flash hay trạng thái chưa rõ thì không đặt lại.
- Một thư mục tài liệu chỉ cho phép một nhiệm vụ chuẩn bị; tải xuống và nhập tiếp tục dùng khóa file. Sau khi crash, khóa được hệ thống giải phóng.
- Lần build mới thất bại sẽ dọn các file lớn `stock`, `images`, `autoroot` của lần đó, giữ khóa, file kết nối và nhật ký lỗi ở thư mục gốc. Lần chuẩn bị sau cũng kiểm tra bản build dở có dấu quản lý của chương trình này; thư mục bản cũ không có dấu thì để người dùng dọn theo bảng trên.
- Sau khi thành công, xóa file trung gian của phân vùng đã kiểm chứng xong, giữ firmware gốc và hai image thành phẩm. Gói Q10 cũ điển hình chỉ riêng file trung gian đã khoảng 9 GB; lượng giải phóng thực tế tùy mẫu máy, không có nghĩa lần build mới không cần không gian tạm.
- Khi đã có firmware đầy đủ, lần nhập lặp lại chỉ kiểm chứng, không tạo thêm bản sao nhập đầy đủ. Sau khi nhập/tải thành công, dọn tiến độ tiếp tục dư thừa của file tương ứng; kiểm chứng thất bại chỉ giữ bản ghi nhỏ, không tích nhiều firmware hỏng. Tiến độ tải còn dùng được vẫn giữ.
- EXE gốc Windows Q20 và cache giống nhau mà filesystem hỗ trợ thì dùng hard link, chia sẻ một bản dữ liệu; không hỗ trợ thì sao chép. Xóa một tên không ảnh hưởng tên còn lại, dung lượng chỉ giải phóng khi hard link cuối cùng bị xóa.
- Việc chuẩn bị driver kiểm chứng và dùng lại tài liệu cài đặt đã có trước; đầu ra thất bại của lần chuẩn bị mới và file trung gian giải nén sau khi thành công sẽ được dọn. Khi cài đặt vẫn thực hiện kiểm tra hàm băm và chữ ký như cũ.
- "Lần đầu sử dụng & trợ giúp kết nối" và "Nâng cấp hệ thống điện thoại" thêm mục "Vị trí lưu trữ & dọn dẹp đĩa", hiển thị thư mục thực tế trên máy.

Đây là các thay đổi chuẩn bị offline phía máy tính, không có nghĩa có thêm nghiệm thu trên máy thật hay thay đổi kết quả nghiệm thu của bất kỳ mẫu máy, nhà mạng nào.
