# Sửa lỗi giật giao diện Windows (2026-11-09, đưa vào r43)

Windows r42 có hiện tượng dừng vẽ giao diện, tái hiện được mà không cần kết nối điện thoại. Mở trang kết nối, chuyển sang trang Root lần đầu, kéo hoặc đổi kích thước cửa sổ thì đặc biệt rõ.

## Nguyên nhân và cách sửa

`tools/ui_theme.py` dùng ảnh PNG nhỏ bán trong suốt để vẽ bo góc cho nút, ô nhập, tab, thanh cuộn và thanh tiến độ. Phần tử ảnh của Tk sẽ lát (tile) vùng giữa thay vì kéo giãn một lần; ảnh gốc vùng giữa chỉ khoảng 2 pixel. Một lần vẽ lại trên control rộng tạo ra lượng lớn thao tác GDI Windows, làm nghẽn cùng một vòng lặp sự kiện UI. Luồng nền cũng không tránh được kiểu nghẽn vẽ gốc này.

Windows giờ dùng phần tử `clam` có sẵn của Tk để vẽ trực tiếp, giữ nguyên màu sắc, bố cục, tiêu điểm, trạng thái tắt và quy trình thao tác. Các hệ cửa sổ khác giữ nguyên theme bo góc cũ. Animation tiến độ đổi từ mỗi khung hình 12 mili giây sang mặc định của Tk là 50 mili giây mỗi khung hình, giảm vẽ lại vô ích. Các bước kiểm tra danh tính, firmware, Root, sao lưu và flash không bị nới lỏng vì bản sửa hiệu năng này.

Nguyên lý khớp với [tài liệu phần tử ảnh Tk 9.0](https://www.tcl-lang.org/man/tcl9.0/TkCmd/ttk_image.html). [TIP 754](https://core.tcl-lang.org/tips/doc/trunk/tip/754.md) của upstream cũng ghi nhận chi phí GDI khi lát ảnh trên Windows; đề xuất đó đang ở trạng thái Withdrawn, bản sửa này không giả định upstream đã giải quyết, cũng không thay hay hạ cấp runtime.

## Kết quả đối chiếu trên máy này

Windows, Python 3.14.9, Tk 9.0.4; cùng máy tính, cùng mã nguồn và cửa sổ không trong suốt bình thường, biến theme duy nhất là bản sửa trên. Không kết nối điện thoại hay chạy tải xuống. Cứ mỗi 10 mili giây ghi một nhịp tim vòng lặp sự kiện; con số là khoảng nhịp tim dài nhất, bao gồm thời gian lập lịch hệ thống và vẽ.

| Kịch bản | Trước khi sửa | Sau khi sửa |
| --- | ---: | ---: |
| Vẽ lần đầu cửa sổ chính | 873 ms | 43 ms |
| Kéo giãn liên tục cửa sổ chính | 644 ms | 23 ms |
| Vẽ lần đầu trang kết nối | 3693 ms | 58 ms |
| Kéo giãn liên tục trang kết nối | 1366 ms | 18 ms |
| Vẽ trang Root lần đầu | 1800 ms | 50 ms |
| Kéo giãn liên tục trang Root lần đầu | 1082 ms | 29 ms |

Đây là lần tái hiện ngắn trên máy này, không phải đảm bảo hiệu năng cho mọi máy; thời gian CPU của lần vẽ đầu không bằng công suất tiêu thụ khi rảnh ổn định. Chưa kiểm chứng lại cuộc gọi trên điện thoại, không suy ra điện thoại hay thời lượng pin có thay đổi.

## Ngăn tái phát

- `tests/test_ui_responsiveness.py` ánh xạ cửa sổ thật trên Windows, bao phủ ba tỷ lệ co giãn Tk, ô nhập lớn, nút, chuyển tab, thanh cuộn và animation tiến độ. Theme trước khi sửa đều trượt ở cả ba tỷ lệ, sau khi sửa thì đạt.
- `tests/test_scrolled_page.py` giữ kiểm tra phạm vi cuộn, bánh xe chuột, con trượt thanh cuộn và phần lấp đầy tiến độ, tương thích với tên của phần tử tích hợp.
- EXE `--self-test <báo cáo.json>` bổ sung đo nhịp tim khi co giãn cửa sổ chính, trang kết nối và chuyển tab Root; phép đo không kết nối điện thoại. Việc tự kiểm tra cũ chỉ tạo cửa sổ ẩn mà không vẽ thực sự thì không bắt được lỗi này.

Lần này, toàn bộ kiểm thử trong workspace chính gồm 1100 mục: 1032 đạt, 65 bỏ qua, 3 mục thất bại đã biết, gồm hai mục văn bản website rút gọn sau này không khớp assertion cũ, và hướng dẫn quay video chưa theo dõi có chứa đường dẫn cục bộ. Kiểm thử liên quan desktop đều đạt; không vì muốn đạt kiểm tra mà che các chỉnh sửa độc lập này. Gói thử nghiệm được build từ mã nguồn đóng băng theo danh sách rõ ràng, loại ba thư mục video chưa theo dõi không liên quan, và làm thêm kiểm chứng checksum trong gói cùng tự kiểm tra EXE offline. File phát hành gốc của r42 giữ nguyên.

Nhật ký tái hiện đầy đủ, mẫu trước và sau khi sửa cùng hàm băm gói thử nghiệm được giữ trong phiên làm việc lần này.
