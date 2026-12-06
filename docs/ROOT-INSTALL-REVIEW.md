# Rà soát lại lộ trình cài đặt gốc sau khi Root

Ngày rà soát: 2026-11-02 (Asia/Shanghai). Đợt này đọc mã nguồn sản phẩm, tài liệu nghiệm thu hiện tại và phản hồi cuối cùng của chủ máy trong phiên nghiệm thu độc lập, không thao tác điện thoại, cài lại, khởi động lại hay sửa dịch vụ vô tuyến.

## Kết luận

Lộ trình khuyến nghị là **Root sẵn sàng → BAR gốc → đăng ký với dịch vụ cài đặt hệ thống BB10 → sao lưu, bật và khôi phục trong ứng dụng trên điện thoại**. Ứng dụng là ứng dụng gốc Cascades/C++/QML, dùng ID ứng dụng cố định `com.octolab.bb10volte` và danh tính tác giả cho việc nâng cấp. Nó không phải APK Android, shortcut trình duyệt hay việc chép tay một file thực thi để giả làm ứng dụng đã cài.

Đây là lộ trình cài đặt gốc phù hợp với môi trường AutoRoot đang dùng, thích hợp làm cách khuyến nghị của dự án này. "Chuẩn nhất" không mang nghĩa chứng nhận chính thức cho mọi phương án Root. Tác giả AutoRoot v4 ghi rõ: sau thông báo Root thành công thì cho phép BAR chưa ký, helper quyền local, định dạng gói gồm `MANIFEST` và `pkg.bar` tùy chọn. Nguồn: [tài liệu của tác giả AutoRoot v4](https://bb10.root.sx/blog/autoroot-v4). Thành phần trong ứng dụng còn kiểm tra thêm chữ ký của nhà phát hành dự án; điều này không tương đương với chữ ký của cửa hàng BlackBerry.

## Ranh giới cài đặt đã đối chiếu

- Nguồn đáng tin và kiểm tra BAR đầy đủ được thực hiện trước lần cài đầu tiên; khóa công khai trong gói không tự chứng minh được nguồn gốc của BAR ban đầu.
- Trợ lý cài đặt desktop chỉ đưa BAR đầy đủ cố định và manifest cho trình cài đặt AutoRoot hiện có, sao chép trước vào thư mục nhiệm vụ riêng của Root và kiểm tra hash. Việc cài đặt chỉ gửi một lần, khi kết quả chưa rõ thì truy vấn cùng nhiệm vụ đó.
- Tiêu chí thành công là **success cuối cùng của SUD trong cùng nhiệm vụ, phiên bản đăng ký thực tế và toàn bộ file cài đặt khớp nhau**. Dòng chữ `completed`, giải nén thành công, biểu tượng cũ hay tiến trình thoát đều không thay thế được.
- Cài ứng dụng và bật dịch vụ vô tuyến tách riêng; Root, sao lưu file gốc, điều kiện vào của thiết bị/hệ thống/SIM và thao tác dịch vụ giữ nguyên kiểm tra cũ. Trang hỗ trợ không gọi Root, dịch vụ vô tuyến hay trợ lý cài đặt.
- Có trình cài BAR tương thích trên máy thì cài từ lối vào trên máy; không có thì dùng trợ lý desktop phiên bản mới phù hợp một lần. Bản r15 công khai chưa có menu mới. Bootstrap qua terminal giữ lại làm lối vào thay thế cho người dùng có kinh nghiệm, không quảng cáo ZIP là trình cài đặt bấm được.
- Sau khi khởi động lại thì mở khóa trước, chờ thông báo Root thành công, rồi mới mở ứng dụng. Cài đặt gốc thành công, lần cài đầu tiên thuần trên điện thoại, dùng hằng ngày không cần nối máy tính là ba kết luận cần xác minh riêng.

## Bằng chứng hiện tại của ba điện thoại

| Thiết bị | Phạm vi phía điện thoại hiện có thể xác nhận | Vẫn cần phân biệt |
| --- | --- | --- |
| Q20 SQC100-2 | v12/r18: khôi phục thẻ Unicom, gỡ cài đặt, cài mới, gọi, SMS và giữ hồ sơ nghiệm thu; đổi sang thẻ Mobile gọi/SMS/giữ hồ sơ đã xác nhận | Bằng chứng cài biểu tượng có việc máy tính gọi trình cài trên điện thoại qua Root SSH, không bằng với lần cài đầu tiên thuần bằng thao tác chạm trên điện thoại đã nghiệm thu |
| Passport SQW100-4 | v12/r18: quy trình đầy đủ trên thẻ Mobile; đổi sang thẻ Unicom chuyển chính sách qua lần khởi động lại bình thường, chủ máy xác nhận gọi, SMS và giữ hồ sơ, hồ sơ chỉ-đọc cuối cùng là IMS 200/LTE/đã nghiệm thu | Nguyên nhân gốc của lần khởi động lại do đánh thức cô lập trong lịch sử chưa tuyên bố đã sửa; không suy rộng sang SIM, hậu tố khác hay độ ổn định dài hạn |
| Q10 SQN100-3 | Dịch vụ hiện có và nghiệm thu thoại được giữ; phiên khác đang xử lý lần cài đầu tiên của ứng dụng gốc | Việc khởi động tiến trình QNX, loại file ZIP và biên nhận của dịch vụ cài đặt hệ thống vẫn đang khép vòng, hiện chưa thể gắn nhãn là lần cài đầu tiên của bản mới đã qua |

Vấn đề đang chờ của Q10 thuộc về tương thích của cách triển khai cài đặt, không làm thay đổi lộ trình BAR/dịch vụ cài đặt hệ thống. Việc sửa và nghiệm thu thực tế trên điện thoại do phiên gốc tiếp tục, nhánh này không ghi đè file chưa commit của nó, không gửi nhiệm vụ cài đặt điện thoại mới.

## Ranh giới bàn giao đợt này

Trang chủ tiếng Trung và tiếng Anh của website đặt hướng dẫn cài đặt trên điện thoại làm lối vào chính, giữ phần tải desktop hiện có, tính tương thích chính xác theo model, hướng dẫn thử nghiệm và bài hướng dẫn. Trang điện thoại giải thích cách cài đặt gốc, điều kiện, đối chiếu kết quả và phạm vi phân biệt theo model nêu trên. Cập nhật giải thích trên website không có nghĩa phát hành BAR mới hay phiên bản desktop mới.

Trang hỗ trợ mới được mở chủ động từ nút "OctoLab" ở góc trên bên phải của trang chủ, xem [Giải thích lối vào hỗ trợ](SUPPORT.md). Bản build độc lập đợt này dùng `0.1.0.14` làm mã định danh gói xem trước của trang hỗ trợ tại local, dịch vụ chạy nền giữ r18. Không thay thế điện thoại v12 đang nghiệm thu hay ứng viên v13 của phiên gốc, không phát hành gói xem trước đó hay cập nhật latest trên mạng. Tương tác màn hình thật và lần cài bản mới vẫn cần kiểm tra cùng ứng viên cuối cùng của phiên gốc.
