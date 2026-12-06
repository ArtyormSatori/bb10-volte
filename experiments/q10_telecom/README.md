# Bản ghi chuyển sang máy thật Q10 Telecom

Thư mục này lưu trữ công cụ bảo trì và lấy bằng chứng ngày 2026-10-31 cho Q10 SQN100-3 / 10.3.3.3216 / AutoRoot v4. Bản ghi xem tại [bằng chứng máy thật](../../materials/q10-telecom-validation-2026-10-31.json). Chức năng vào mạng cốt lõi đã nối vào payload chung; nó vẫn yêu cầu kết nối dữ liệu LTE bình thường trước khi cấu hình IMS.

Hiện đã tái hiện trên cùng một SIM Telecom 460-11 như Q20 việc vào mạng sau UE EFS 1, voice EFS 3 và tải lại modem, IMS 200/LTE độc lập, gọi thoại hai chiều ngắn và âm thanh. Gọi đi 5,012 giây và gọi đến 4,217 giây sau khi bắt máy thủ công theo lượt; cuộc gọi liên tục 20 giây chưa nghiệm thu. Sau khi khởi động lại bình thường bằng menu đã xác nhận máy mới bật, trình quản lý mới và IMS gốc, tự khôi phục 200 OK/LTE, số lệnh máy tính khởi động bằng 0. Thời gian từ trình quản lý tới đăng ký là 311,549 giây. Sau khi khởi động lại và rút USB, âm thanh hai chiều/LTE đã được chủ máy xác nhận, nhật ký hệ thống ghi hai lần kết nối và ngắt IMS/IR92; khoảng cách sự kiện là 7,475/6,710 giây. SIP hai chiều đầy đủ của lần này chưa được giữ lại, không ghi chung với SIP đầy đủ của lượt thủ công. Tham số hiện tại và log gốc ở thư mục riêng, bằng chứng công khai không chứa số, IMSI, ICCID, IMEI hay khóa.

## Duy trì kết nối

Khi máy tính còn kết nối Passport thì không thể chỉ dựa vào `169.254.0.1` mặc định để chọn thiết bị. Dùng phiên SSH riêng của Q10 đã có, giữ nguyên host key và ủy quyền gốc của nó, và ghi rõ số hiệu interface USB đã nhận diện trong `session.json`. Socket phải dùng IP_UNICAST_IF để cố định interface đó, không gắn thêm địa chỉ nguồn cục bộ trùng lặp. Mỗi lệnh từ xa kiểm tra lại SQN100-3.

```powershell
$env:BB10_Q10_REPO = '<đường dẫn tuyệt đối của kho này>'
$env:BB10_Q10_SESSION = '<thư mục phiên riêng của Q10 đã chuẩn bị>'
$env:BB10_Q10_REPORTS = '<thư mục báo cáo cục bộ>'
python experiments/q10_telecom/q10_telecom_control.py refresh
python experiments/q10_telecom/q10_telecom_control.py telecom-preflight
```

`refresh` chỉ đọc địa chỉ /30 hiện có trên interface đã chỉ định và truy vấn discovery, sau khi xác nhận SQN100-3 thì cập nhật mục tiêu phiên riêng. Địa chỉ USB có thể khác nhau trước và sau khi Root khởi động. Sau lần đổi SIM đầu tiên, SSH lần này không tự xuất hiện, chủ máy mở BlackBerry World một lần mới khôi phục; bước này không tính là nghiệm thu tự khởi động lại của Telecom. Các lần khởi động lại sau đó phải giữ nguyên việc không mở chương trình hỗ trợ, rồi kiểm chứng độc lập dấu hiệu bật máy mới, trình quản lý/tiến trình gốc, IMS hiện tại và tuyên bố máy tính không có lệnh khởi động.

## Trách nhiệm từng file

- `q10_readonly_archive_phone.py`: Đóng băng 78 file và trạng thái riêng cần thiết khi dịch vụ Unicom gốc đang trực tuyến, đồng thời xác nhận trạng thái dịch vụ không bị thay đổi. Máy tính kiểm tra hàm băm từng file.
- `q10_stop_owned_phone.py`: Chỉ xử lý bản cài Unicom 0.3.2 cũ đúng hàm băm và hồ sơ của lần đó, gọi trình cài gốc dừng lại khi đã rỗi; phiên bản khác được giữ nguyên và từ chối xử lý.
- `q10_call_recorder_phone.py`: Chỉ ghi mẫu SIP và LTE của lần bật máy hiện tại, IMS gốc thuộc sở hữu, không gọi điện, không sửa dịch vụ hay mạng; finish chỉ kết thúc trình ghi.
- `q10_enable_controlled_reboot_phone.py`: Chỉ bật khởi động lại có kiểm soát trong lần này sau khi đối chiếu chặt chẽ âm thanh hai chiều/LTE do người kiểm tra thủ công, SIP đầy đủ, profile/lần bật máy/PID hiện tại, cùng SIM, bản sao lưu gốc, UE1/voice3 đã có và cổng bật máy. Nó không đồng nghĩa với việc trình cài chung đã mở tự khởi động cho mọi mẫu máy Telecom.
- `q10_accept_autostart_phone.py`: Chỉ dành cho người bảo trì ghi biên nhận sau khi hoàn tất khởi động lại bình thường và nghiệm thu âm thanh hai chiều/LTE khi rút USB. Đối chiếu SIP đầy đủ của lượt thủ công, sự kiện gọi thoại IMS sau khởi động lại, bản ghi bật máy có kiểm soát, lần bật máy/PID/SIM hiện tại, tuyên bố máy tính không có lệnh khởi động và toàn bộ file then chốt, ghi xong thì đọc lại; không sửa mạng hay dịch vụ khởi động. Biên nhận của lần này đã ghi, nêu rõ SIP đầy đủ sau khởi động lại chưa được giữ lại.
- `q10_install_phase_probe_phone.py`, `q10_finish_prepared_install_phone.py`: Lưu trữ quá trình điều tra và kết thúc lỗi chuẩn bị cài đặt của lần đó. File sau chỉ chấp nhận hàm băm chính xác của payload đã biết, file đầy đủ, giao dịch chính xác, không có instance đang chạy và chính sách gốc; máy tính chỉ hoàn tất giao dịch đó sau khi xác minh biên nhận sao lưu văn bản gốc. Nó không phải bộ sửa tự động cho bất kỳ điểm gián đoạn nào.

Lần này đã sửa hai vấn đề tích hợp thực tế: khi cài đặt dữ liệu BẬT mà dịch vụ thực tế TẮT thì nên cho phép chạy quy trình tiền kiểm để khôi phục vào mạng; phần chuẩn bị cài đặt trong Python trên điện thoại nên import service từ thư mục cài đặt đã kiểm tra và được cấp PathTrust theo phạm vi. Sau khi sửa, cập nhật và đọc lại bình thường đã đạt.

Q20 giữ cấu hình thành công của riêng nó, sau khi rút SIM Telecom thì giữ tắt máy. Passport thuộc một phiên hoạt động khác, lần này không gửi lệnh nào tới nó. Giới hạn vòng đời provider của Q30 tiếp tục giữ nguyên.

`device/operator_name.py` cùng `operator-name-start.sh` độc lập quản lý việc bổ sung tên 460-11 trên máy này: giữ nguyên bảng gốc, chỉ nối thêm một dòng ánh xạ còn thiếu; dùng link đường dẫn QNX có thể thu hồi và thông báo tên ONS để hiển thị “中国电信”. Không thay đổi 12 file then chốt về gọi thoại/vào mạng/khởi động hiện có. Kiểm tra thực tế ở r5 phát hiện cổng thiếu bước chờ Root hoàn tất; r6 bổ sung xong, lần khởi động lại bình thường thực tế đã kiểm chứng máy mới bật và toàn bộ tiến trình mới, IMS 200/LTE, tên tự khôi phục và xác nhận trên đầu máy của chủ máy, máy tính khởi động/enable đều bằng 0.

`q10_accept_final_name_boot_phone.py` là bộ kiểm chứng cuối: máy tính đối chiếu trước nhật ký khởi động lần này và xác nhận của chủ máy, rồi tạo `state/final-name-boot-request.json`. Bộ kiểm chứng kiểm tra hàm băm của payload đầy đủ và hai addon, lần bật máy và danh tính tiến trình mới, bản ghi nghiệm thu cùng SIM, tên ở ba vị trí đọc lại của hệ thống, UE1/voice3 và thuộc quyền provider, chỉ lưu metadata nghiệm thu, không khởi động dịch vụ hay sửa mạng. Xác nhận của chủ máy và tuyên bố không khởi động trong yêu cầu phải lấy từ bằng chứng thật.
