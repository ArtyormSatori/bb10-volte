# Phản hồi kiểm thử và báo cáo vấn đề / Test results and issues

Chào mừng phản hồi kiểm thử của Q10, Classic (Q20), Passport (Q30) và các thiết bị BB10 khác, theo khu vực và nhà mạng, **dùng được hay không dùng được đều chào mừng**. Hiện tổ hợp gọi trên máy thật duy nhất là Q10 SQN100-3 / BB10 OS 10.3.3.3216 / China Unicom Bắc Kinh 460-01. Gửi qua [Issues](https://github.com/Octo-o-o-o/bb10-volte/issues) công khai, tiếng Trung hay tiếng Anh đều được.

Ngoài ra: nếu điện thoại mất ứng dụng hay dữ liệu sau khi khởi động lại bình thường, sáng đèn LED xanh, thường là vấn đề lịch sử của phân vùng hệ thống/dữ liệu trên điện thoại, không phải bản thân tính năng VoLTE. Công cụ sửa, giá trị kiểm chứng và bản ghi thực nghiệm trên hai chiếc Q10 xem [bb10-blue-led-recovery](https://github.com/Octo-o-o-o/bb10-blue-led-recovery); khi gửi phản hồi hãy ghi rõ đã kiểm chứng giữ được qua các lần khởi động lại theo hướng dẫn đó hay chưa.

Hãy sao chép và điền các mục dưới đây; thông tin không lấy được thì ghi "không biết", không cần cài thêm công cụ chẩn đoán chỉ để gửi phản hồi.

```text
Kết quả: dùng được / không dùng được / dùng được một phần
Mẫu máy và biến thể phần cứng:
Phiên bản BB10 đầy đủ:
Nhà mạng và MCC/MNC (nếu có):
Vùng của số thuê bao / vùng sử dụng thực tế (không cần số điện thoại):
Chuyển vùng / chuyển mạng giữ số:
Phiên bản dự án hoặc số commit:
Cách dùng: mã nguồn / Windows EXE / macOS DMG
Hệ điều hành máy tính (người dùng mã nguồn ghi thêm phiên bản Python):
Bước đã xong / giai đoạn lỗi / thông báo lỗi:
Gọi đến và gọi đi:
Âm thanh hai chiều và cuộc gọi có giữ 4G không:
Kết quả gọi sau khi rút USB:
Kết quả sau khi khởi động lại bình thường từ menu điện thoại:
```

Có thể đính kèm JSON kiểm tra trước đã khử nhạy cảm do GUI xuất, JSON cấu hình đã chọn và có bật thử nghiệm hay không. Báo cáo gồm mẫu máy, biến thể phần cứng, OS và vân tay file gốc được nhận diện tự động. Tên tùy chỉnh đừng điền thông tin cá nhân. Chỉ đăng ký thành công không có nghĩa gọi thực tế dùng được, hãy phân biệt "chưa kiểm thử" và "thất bại".

Hãy xem lại nội dung rồi mới gửi issue công khai. Đừng tải lên `private/`, image Root, khóa SSH, nhật ký SIP gốc, IMSI/ICCID/IMEI/PIN, số điện thoại hay trường xác thực. Hàm băm firmware, giai đoạn, mã trạng thái SIP, trình tự giao dịch đã ẩn danh thường đủ để đánh giá ban đầu.

Hỗ trợ mẫu máy mới cần kiểm chứng riêng file gốc và ABI, không được chỉ xóa bước kiểm tra hàm băm. Khi đề xuất hỗ trợ, hãy nêu trước phiên bản firmware và file nào có hàm băm khác.

## English

Both working and non-working device/carrier combinations are welcome in [Issues](https://github.com/Octo-o-o-o/bb10-volte/issues). Only Q10 SQN100-3 / BB10 OS 10.3.3.3216 / Beijing China Unicom 460-01 has hardware calling evidence so far.

Include the result, phone model/variant, full BB10 version, carrier and region, MCC/MNC if available, roaming/number-porting status, project version, source/EXE/DMG method and desktop OS. Source users should include the Python version. Describe the completed steps or failure stage/error, incoming/outgoing calls, audio in both directions, continued 4G, USB-disconnected use and recovery after a normal phone-menu reboot. Mark checks you have not performed as untested. Registration alone does not prove calling works.

Also: if the phone loses apps or data and shows a blue LED after a normal restart, that is usually a historical phone OS/data-partition problem rather than VoLTE itself. The repair utility, hashes and observed results are documented at [bb10-blue-led-recovery](https://github.com/Octo-o-o-o/bb10-blue-led-recovery); when reporting, note whether you verified persistence across restarts as described there.

Optionally attach the GUI's redacted preflight report and selected profile. Do not publish private directories, Root images, SSH keys, raw SIP logs, phone numbers, SIM/device identifiers or authentication material. Unknown fields may be left as unknown; no extra diagnostic tools are required to report a result.
