# Xây dựng từ mã nguồn và kiểm tra

**Tiếng Việt** | [简体中文](BUILD.zh.md) | [English](BUILD.en.md)

Script trên thiết bị phụ thuộc Python 3.2 có sẵn của BB10 và thư viện gốc đã kiểm chứng; cài đặt không cần cài QNX SDK trên máy tính. Công cụ desktop và kiểm thử dùng Python 3.14 để xác minh.

## Chạy kiểm thử

```powershell
python -m pip install unicorn==2.1.4
python -m unittest discover -s tests -v
python -m compileall -q device tools tests
python tools/check_release.py
```

## Xây dựng lại module phụ trợ

Cài đặt hoặc giải nén Zig **0.13.0**, rồi chạy:

```powershell
python tools/build_helper.py --zig C:\\Tools\\zig-0.13.0\\zig.exe
```

Kết quả phải là 5.264 byte, SHA-256 là `504a6f5bdfb55f03aaf64b1a73f423e1a802e4786433f2621cd701c993224254`. Trình xây dựng kiểm tra từng byte bằng hàm băm; nếu không khớp sẽ không ghi đè module đã kiểm chứng trong kho.

Module không có thư viện ngoài `DT_NEEDED`, chỉ tham chiếu `swcr_id`, `swcryptoattach`, `crypto_unregister_all` vốn đã có trong io-pkt đích, ABI điểm vào là cấu trúc 12 byte. Đây không phải driver Linux dùng chung; bố cục ELF ARM, import và cách QNX tải thực tế đều phải khớp tổ hợp đã kiểm chứng ở đây.

## Trước khi phát hành

Sau khi cố ý sửa tải trọng trên điện thoại, dùng `python tools/bb10.py manifest` để cập nhật danh mục và kiểm tra khác biệt hàm băm. Trước khi commit, tạm đưa các file cần công khai vào staging, rồi chạy `--check-git` để xác nhận tập file Git theo dõi khớp hoàn toàn với danh sách trắng phát hành. Khi dùng ZIP đã giải nén thì bỏ qua tham số này.

```powershell
python tools/check_release.py --check-git
python tools/package_release.py
```

ZIP phát hành chỉ chứa mã nguồn, tài liệu, danh mục trong danh sách trắng và module phụ trợ của dự án này. Firmware tải xuống, bộ làm việc Root, khóa cá nhân, nhật ký điện thoại và sản phẩm trung gian của quá trình build vẫn ở trên máy.

GitHub Actions đã cấu hình kiểm thử hồi quy Windows và Linux, kiểm tra cú pháp, kiểm tra file công khai và đọc lại gói đóng gói; không thay thế nghiệm thu trên điện thoại. Sáng 2026-10-27, task đám mây trước đó không khởi động được do giới hạn ngân sách Actions của tài khoản; v0.2.0 đã đạt 43 kiểm thử trên máy, sáu file Python trên thiết bị biên dịch được trên Python 3.2.2 của Q10, GUI kiểm tra trước trên máy thật đạt. Phạm vi nghiệm thu trên máy thật của từng phiên bản xem [VALIDATION.md](VALIDATION.md). Kho dùng [PolyForm Noncommercial License 1.0.0](../LICENSE) để công khai mã nguồn (cá nhân phi thương mại miễn phí, mục đích thương mại phải liên hệ nhà phát triển để lấy giấy phép trả phí), gói phát hành tiếp tục giữ nhãn experimental / prerelease; công khai không có nghĩa các mẫu máy, nhà mạng khác hay độ ổn định lâu dài đã được kiểm chứng. Khi sửa mẫu máy được hỗ trợ hoặc hàm băm file gốc, cần kiểm tra lại ABI, thay đổi byte và cuộc gọi trên máy thật, không được chỉ bỏ qua bước kiểm tra.

Việc kiểm chứng v0.3.0 hiện tại xem [Bản ghi cấu hình và kiểm thử mẫu máy](../materials/profiles-device-validation-2026-10-27.json): 66 kiểm thử trên máy, biên dịch Python 3.2.2 cho 8 module trên điện thoại và kiểm tra trước GUI chỉ đọc trên Q10 thật đều đạt. Cổng kiểm tra Q20/Q30 và các nhà mạng khác là kiểm thử mô phỏng, chưa có kết quả cuộc gọi trên máy thật tương ứng.
