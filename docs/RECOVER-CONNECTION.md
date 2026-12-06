# Khôi phục kết nối cho điện thoại đã Root

**Tiếng Việt** | [简体中文](RECOVER-CONNECTION.zh.md) | [English](RECOVER-CONNECTION.en.md) · [Lần đầu sử dụng](FIRST-RUN.md)

Windows và Mac đều có thể mở trực tiếp **Trợ giúp kết nối**. Có thể chọn toàn bộ thư mục đã flash trước đây, hoặc chọn "Không có file cũ, ủy quyền lại từ điện thoại". Người dùng nâng cao vẫn có thể tự chỉ định cấu hình hoặc khóa. Tính năng này không yêu cầu phải biết trước người dùng đã flash gói nào, không flash lại, không xóa dữ liệu điện thoại. Chương trình tiến hành theo tài liệu sẵn có của người dùng và kết quả kết nối thực tế; không thể chỉ dựa vào gợi ý Root, biểu tượng Term49 hay chế độ phát triển để kết luận SSH đã dùng được. Xem [toàn bộ kịch bản sử dụng](CONNECTION-FLOW.md).

## Có tài liệu kết nối

- Có thư mục flash gốc: trong "Trợ giúp kết nối" chọn toàn bộ thư mục, chương trình nhận diện khóa riêng đăng nhập thường gặp và bản ghi danh tính điện thoại đáng tin. Chỉ khi tìm được duy nhất một bộ mới cung cấp xác nhận và kiểm tra; khi có nhiều bộ tài liệu thì cần chọn thư mục con của điện thoại hiện tại. Chương trình tái tạo lại đường dẫn cho máy này, áp dụng cho trường hợp lấy lại tài liệu của chính mình giữa Windows/Mac.
- Máy này có `ssh_config` đầy đủ và hợp lệ: dùng "Thêm → Cài đặt kết nối nâng cao", hoặc trong "Trợ giúp kết nối → Cách kết nối khác" chọn file cấu hình. Khóa và bản ghi host đáng tin mà cấu hình tham chiếu cũng phải đọc được trên máy này; cấu hình nâng cao giữ nguyên đường dẫn gốc.
- Chọn thủ công khóa riêng đăng nhập: vào "Trợ giúp kết nối → Cách kết nối khác → Nâng cao: chọn thủ công khóa và danh tính điện thoại", chọn khóa riêng cùng khóa công khai host RSA `ssh_host_rsa_key.pub` của điện thoại, cũng có thể dùng `known_hosts` đáng tin có chứa bản ghi RSA `169.254.0.1`. Sau khi đối chiếu nguồn và fingerprint, chương trình sao chép khóa riêng vào thư mục cá nhân được bảo vệ, tạo bổ sung cấu hình và kiểm tra Root. File gốc không bị thay đổi.
- File `.ppk` của PuTTY cần dùng PuTTYgen xuất ra khóa riêng OpenSSH trước. Quy trình nhập hiện tại hỗ trợ khóa riêng RSA không có mật khẩu; khóa có mật khẩu sẽ không được truyền mật khẩu qua dòng lệnh. Cũng có thể đi theo quy trình ủy quyền mới dưới đây.

Khóa `ssh_host_rsa_key` của điện thoại là khóa riêng phía máy chủ, không thể dùng làm khóa riêng đăng nhập của máy tính. Khi không có khóa công khai host đáng tin của điện thoại, hãy dùng kết quả ủy quyền từ phía điện thoại; chương trình sẽ không kết nối bằng cách tắt kiểm tra host.

## Không có file kết nối

`0.5.0-r12` xuất đồng thời file `.py` và file `-instructions.txt` cùng số hiệu. Trước hết vào terminal do công cụ Root gốc cung cấp: trước `__root` là **hai dấu gạch dưới**, một số công cụ dùng `u_root`; chạy `id -u` phải trả về `0`. Sau đó sao chép toàn bộ khối lệnh mà ứng dụng cung cấp. Nó kiểm tra quyền và sự tồn tại của script trước, sau khi `pathtrust` thành công mới khởi động Python. `PAIR` phải nhập khi script nhắc, không phải nhập lệnh shell sau dấu nhắc `$`.

`ROOT_CHECK_FAILED` nghĩa là `id -u` chạy thất bại, không có đầu ra hoặc đầu ra không hợp lệ, quyền hiện tại chưa được xác nhận; hãy giữ lại lỗi thực tế, đối chiếu terminal Root gốc và môi trường lệnh. Chỉ khi đọc được UID khác 0 mới hiển thị `ROOT_REQUIRED`. Cả hai trường hợp đều dừng trước bước ủy quyền đường dẫn và ghép đôi; dù lệnh thất bại có in ra `0` cũng không tiếp tục. `PAIR_FILE_NOT_FOUND` nghĩa là trong Downloads nội bộ không có file cùng tên; khi gặp `Permission denied` thì dừng lại và đối chiếu Root sẵn có với đường dẫn lệnh. Đừng chạy tiếp các dòng sau, cũng đừng đoán cách sửa bằng cách viết lại đường dẫn hay flash lại. Đóng rồi mở lại sẽ giữ nguyên số hiệu ủy quyền, tiêu đề bước và lựa chọn trong danh sách thả xuống được cập nhật đồng bộ.

Thông báo "Root thành công" của công cụ khác, mở khóa mạng hay flash xong không chứng minh terminal hiện tại trên điện thoại có UID 0, cũng không chứng minh kết quả ghép đôi đã được tạo. Khi khắc phục sự cố, hãy cung cấp mẫu máy chính xác, số build BB10, phiên bản công cụ của cả hai bên, các bước đã thực hiện và văn bản lỗi đã khử nhạy cảm; không cung cấp khóa riêng hay toàn bộ file ghép đôi.

Đường này không cần máy Windows cũ hay file cũ, nhưng yêu cầu trên điện thoại đã có terminal Root có thể lấy được UID 0 hợp lệ, ví dụ Term49 với `__root` / `u_root` do gói Root gốc cung cấp, cùng cấu hình SSH sẵn có mà script hỗ trợ. Máy tính không thể thay người dùng vượt qua quyền trên điện thoại; chỉ có biểu tượng terminal hay bật chế độ phát triển thì chưa đủ.

1. Nhấn "Lưu file ủy quyền". Yêu cầu đầu tiên tạo khóa RSA độc lập trong thư mục cá nhân của máy tính này; khi tiếp tục yêu cầu cũ thì tái sử dụng số hiệu và khóa gốc. Script `bb10-pair-số hiệu.py` đã xuất chỉ chứa khóa công khai và script cố định. Sao chép script này vào Downloads trong bộ nhớ trong của điện thoại. Không sao chép hay gửi khóa riêng `identity` của máy tính.
2. Trong terminal trên điện thoại, theo lệnh ứng dụng hiển thị để vào shell Root sẵn có, kiểm tra UID, ủy quyền đường dẫn của script này rồi chạy nó. Lệnh dùng `/accounts/1000/shared/downloads/`; nếu file đặt ở vị trí khác thì xử lý theo vị trí thực tế; nên đặt vào Downloads nội bộ theo hướng dẫn.
3. Script xác nhận Root hợp lệ, cấu hình SSH sẵn có và bố cục file ủy quyền rồi mới nhập `PAIR`. Nó giữ lại bản sao lưu của file gốc trước, rồi thêm khóa công khai của máy tính này, giữ nguyên mọi ủy quyền cũ và tránh thêm trùng. Không sửa khóa riêng của điện thoại, firmware Root, cấu hình cuộc gọi hay cờ khởi động.
4. Script tạo file `bb10-pair-số hiệu-result.json` cùng số hiệu, chỉ chứa khóa công khai của máy tính này, khóa công khai host của điện thoại và trạng thái ghép đôi. Nếu SSH chưa chạy, có thể nhập riêng `START` để khởi động dịch vụ SSH sẵn có và giới hạn ở địa chỉ USB; SSH đã có thì không cần khởi động lại. Bước này không đảm bảo SSH vẫn bật sau khi khởi động lại, muốn khởi động bền vững phải dùng công cụ Root gốc.
5. Sao chép kết quả về đúng máy tính đã tạo script, nhấn "Nhập kết quả ủy quyền từ điện thoại". Ứng dụng kiểm tra số hiệu và khóa công khai của máy tính này, yêu cầu xác nhận nguồn kết quả, sau đó cố định danh tính điện thoại và kiểm tra SSH có UID 0 hợp lệ. Chỉ sau khi thành công mới ghi nhớ kết nối và cho phép quay lại giao diện chính.

Đóng chương trình không xóa khóa ghép đôi đang chờ; mở lại có thể chọn "Tiếp tục lần ủy quyền trên điện thoại chưa hoàn tất", khôi phục số hiệu, khóa và bước gốc, cũng có thể nhập trực tiếp kết quả cùng số hiệu. Nhiều bản ghi chưa hoàn tất thì chọn theo số hiệu file trên điện thoại. Mỗi máy tính tạo ủy quyền riêng, không thể lấy kết quả của máy khác thay thế. Bản ghi danh tính điện thoại đã có sẽ không bị kết quả khác ghi đè một cách lặng lẽ.

## Mac không có file cũ thì truyền script ủy quyền và kết quả như thế nào

Khi mạng USB chưa thiết lập hoặc Mac không duyệt được bộ nhớ trong của điện thoại, có thể dùng thẻ microSD đã đọc/ghi được, đầu đọc thẻ tương ứng của Mac và trình quản lý file trên điện thoại. Phương án này không phụ thuộc vào BlackBerry Link cũ, cũng không yêu cầu Finder gắn trực tiếp bộ nhớ trong của điện thoại; đừng vì việc này mà định dạng hay xóa thẻ.

1. Trên máy Mac này, trong "Khôi phục kết nối → Không có file kết nối", tạo và xuất `bb10-pair-số hiệu.py` ra thẻ. Chỉ truyền script công khai này, khóa riêng `identity` bên trong Mac giữ nguyên tại chỗ.
2. Tháo thẻ an toàn trên Mac, gắn lại vào điện thoại. Dùng trình quản lý file trên điện thoại sao chép script từ thẻ nhớ vào **Downloads trong bộ nhớ trong của thiết bị**, giữ nguyên tên file và số hiệu.
3. Mở terminal Root hợp lệ đã có trên điện thoại, theo đường dẫn chính xác tới Downloads nội bộ mà ứng dụng hiển thị để ủy quyền và chạy script. Script tự kiểm tra UID 0 hợp lệ; khi quyền không đủ sẽ dừng trước khi ghi ủy quyền. Chỉ sau khi chính người dùng quyết định cho phép **thêm bền vững khóa công khai SSH của máy Mac này** mới nhập `PAIR`. Nó sao lưu file ủy quyền và giữ khóa cũ, không sửa firmware hay cấu hình cuộc gọi.
4. Nếu thực sự cần tạm thời bật SSH sẵn có, có thể chọn riêng `START`; SSH đã có thì không cần khởi động lại. Ủy quyền mới không tự cài Root hay tạo cấu hình SSH chung, khi gặp bố cục không hỗ trợ sẽ dừng lại.
5. Kết quả được ghi cố định vào `bb10-pair-số hiệu-result.json` trong Downloads nội bộ của điện thoại. Dùng trình quản lý file trên điện thoại sao chép nó ra thẻ, tháo ra an toàn, rồi qua đầu đọc thẻ nhập vào **đúng máy Mac đã tạo yêu cầu ban đầu**. Sau khi xác nhận kết quả đến từ điện thoại hiện tại, ứng dụng cố định danh tính host và kiểm tra nghiêm ngặt SSH/UID 0 hợp lệ.

Việc này chỉ giải quyết việc truyền file công khai; sau đó vẫn cần mạng USB khả dụng. Mỗi máy tính ủy quyền độc lập, không thể mượn kết quả của máy khác. Khi không có đầu đọc thẻ/thẻ khả dụng thì cần một kênh truyền file khác mà người dùng có thể dùng; khi không có tài liệu, không có terminal Root hợp lệ thì phải dùng công cụ Root gốc để khôi phục quyền truy cập trước.

Lần nghiệm thu Mac này tái sử dụng tài liệu kết nối sẵn có của người dùng, không thực hiện thực tế quy trình truyền file bằng thẻ, ghi bền vững `PAIR` hay quy trình `START`; không thể liệt kê nó là Mac mới ủy quyền một chạm đã qua thực máy. Vấn đề đã biết về phát hiện Root của gói r5 đã phát hành và phạm vi sửa trong mã nguồn kho xem [hướng dẫn Mac](MACOS.md#gói-phát-hành-hiện-tại-và-phạm-vi-kiểm-chứng).

## Các trường hợp không tự giải quyết được

- Điện thoại không có terminal Root hợp lệ, cũng không có bất kỳ tài liệu đăng nhập khả dụng nào: cần khôi phục quyền truy cập trong công cụ Root gốc trước, trình hướng dẫn sẽ không hứa "không có quyền vẫn kết nối được".
- Cổng SSH tùy chỉnh, địa chỉ không phải USB, khóa host không phải RSA, cấu hình có điều kiện hay thư mục ủy quyền khác: giữ cấu hình gốc để nhập thủ công; script ủy quyền mới sẽ dừng, không đoán đường dẫn.
- Script khôi phục của vòng này chỉ hoàn thành mô phỏng thư mục, kiểm tra khóa và kiểm tra trên desktop; chưa nghiệm thu bằng cách ghi thật trên điện thoại Root của bên thứ ba. Không được coi kiểm tra trên desktop là cam kết tương thích với mọi gói Root một chạm.

Tham khảo: [AutoRoot v4](https://bb10.root.sx/blog/autoroot-v4) về Root helper, cờ khởi động SSH và đường dẫn ủy quyền, cùng [giải thích v3](https://bb10.root.sx/blog/pre-rooted-autoloaders-v3) về trường hợp SSH mặc định tắt. Bố cục thực tế vẫn do script kiểm tra.
