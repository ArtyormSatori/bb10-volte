# Sửa proxy trình duyệt CTNET của Telecom

Ngày 2026-11-03, hiện trường Passport SQW100-4, OS 10.3.3.3216, Telecom 460-11 cho thấy: APN dữ liệu thường là `ctnet`, LTE, kết nối dữ liệu và IMS đều trực tuyến. Điện thoại truy cập trực tiếp địa chỉ kiểm tra HTTP thành công; proxy `10.0.0.200:80` do hệ thống công bố bị từ chối kết nối, trình duyệt không mở được trang web. Sau khi xóa trạng thái proxy của lần kết nối này, chủ máy xác nhận trình duyệt có thể mở trang web.

Điện thoại dùng file gốc `/etc/carrier/config/446.xml`, SHA-256 là `d94f9b7eaa664a9ac496475e706bb837c364635400dd1af9a79608337d57f407`. File này ghi proxy đó vào cấu hình internet của `ctnet` thường. Tính năng tự động thích ứng vốn giữ nguyên cấu hình dữ liệu thường gốc, nên trong XML nhà mạng đã tạo cũng giữ proxy đó.

Payload dùng chung, với tổ hợp `460-11`, đường dẫn gốc nêu trên và hash đó, khi tạo bản sao cấu hình nhà mạng IMS chỉ loại bỏ trường proxy này khỏi mục internet `ctnet`. File gốc, APN thường, IMS, MMS và các trường khác đều không sửa. Khi cấu trúc của file đã biết không như kỳ vọng thì dừng lại; nhà mạng, MNC, file cấu hình, hash hay proxy khác giữ nguyên.

Trong kiểm tra ngoại tuyến, mục internet thường của `cmnet` di động gốc, `3gnet` Unicom gốc không có proxy này; proxy đặt riêng trong mục `cmwap`, `3gwap` tương ứng được giữ. Ba mẫu máy được hỗ trợ và ba nhà mạng đều đã qua kiểm tra tự động của logic cấu hình dùng chung; điều này không tương đương với nghiệm thu thực máy mới trên chín nhóm thiết bị và SIM. Khu vực khác, loại thẻ và file nhà mạng có hash khác vẫn cần kiểm chứng riêng.

Sau đó đã cài payload mới theo quy trình dừng, khởi động lại, cập nhật và bật sẵn có. Sau khi Passport khởi động lại lần nữa, kiểm tra chỉ đọc xác nhận cấu hình gốc giữ nguyên, mục CTNET đã tạo và proxy hệ thống đều đã xóa proxy đó; chủ máy trong điều kiện tắt Wi-Fi xác nhận trang web HTTP, HTTPS, cuộc gọi và SMS đều bình thường. 18 file của payload chờ tích hợp khớp với biên nhận cập nhật Passport lần này. Kết quả này chỉ giới hạn ở Passport／Telecom, không thay thế nghiệm thu của mẫu máy khác.

Q10／Telecom sau khi flash lại dùng v18/r18 cũng xuất hiện lỗi duyệt 4G; hash cấu hình gốc, cấu hình CTNET lúc chạy và proxy hệ thống của nó khớp với sự cố nêu trên. Q10 chưa cài payload sửa này, cần khởi động lại theo quy trình cập nhật bình thường rồi thực đo lại trang web, cuộc gọi và SMS. Đừng tự sửa payload đang chạy hay nhật ký khôi phục của nó.
