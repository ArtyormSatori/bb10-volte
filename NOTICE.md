# Nguồn gốc và tài liệu bên thứ ba

Mã Python, shell và C gốc, tài liệu và kiểm tra trong kho này được cấp phép theo **Giấy phép phi thương mại PolyForm 1.0.0** ([LICENSE](LICENSE)): miễn phí cho cá nhân và mục đích phi thương mại, còn mọi mục đích thương mại (bao gồm dịch vụ flash/cài đặt thu phí, bán thiết bị cài sẵn, hoặc phân phối lại có thu phí) cần giấy phép thương mại trả phí riêng từ OctoLab (`octoooo@octoooo.com`). Helper đi kèm được build từ mã nguồn đầy đủ trong `driver/volte_swcrypto.c`.

## Nghiên cứu cộng đồng

[imqinyu/BB10DeviceVoLTEResearch](https://github.com/imqinyu/BB10DeviceVoLTEResearch), chốt ở commit `376f492ade10efad371dca64d49fe39549820844`, được ghi nhận là nguồn quan sát thiết bị và gợi ý nghiên cứu. NOTICE của dự án đó không cấp giấy phép cho toàn bộ dự án này; tác giả sau đó đã cho phép tái sử dụng một cách rõ ràng trong một [phản hồi issue](https://github.com/Octo-o-o-o/bb10-volte/issues/1#issuecomment-6472554806). Phần tích hợp này gồm mã viết độc lập, tóm tắt sự kiện và liên kết; không phân phối lại bản chụp mã nguồn, file nhị phân, gói phát hành hay XML nhà mạng của phía trên. Quyền của các đóng góp viên khác chưa được xác nhận riêng; các câu hỏi về nguồn gốc vẫn còn trong [yêu cầu xác nhận ở issue #1](https://github.com/Octo-o-o-o/bb10-volte/issues/1#issuecomment-6472384217). Xem [phạm vi tích hợp](docs/COMMUNITY-RESEARCH.en.md).

Cảm ơn imqinyu và các đóng góp viên của dự án đó đã cung cấp bản ghi thử nghiệm trên các mẫu máy khác, hướng xử lý sự cố cuộc gọi đến và giới hạn khi chuyển sang máy khác. Lần thu thập này tự tổng hợp sự kiện và nguồn gốc, đồng thời tự viết mã chẩn đoán và kiểm tra; không sao chép mã nguồn, file nhị phân, gói phát hành hay XML nhà mạng của họ, cũng không tuyên bố tài liệu bên thứ ba là của giấy phép dự án này. Tác giả đã cho phép tái sử dụng tài liệu của mình một cách rõ ràng trong [phản hồi issue](https://github.com/Octo-o-o-o/bb10-volte/issues/1#issuecomment-6472554806); phạm vi cho phép riêng đối với tài liệu của các đóng góp viên khác vẫn đang được xác nhận, xem [thuyết minh tích hợp](docs/COMMUNITY-RESEARCH.md).

Firmware BlackBerry/QNX, file nhị phân IMS gốc và XML nhà mạng do chủ sở hữu/thiết bị cung cấp, không được phân phối trong kho này. Bộ công cụ kiểm tra hàm băm của chúng và tạo bản sao riêng trên điện thoại. AutoRoot v4 và bb10mt thuộc về các tác giả gốc; hãy lấy chúng từ [trang phát hành của tác giả](https://bb10.root.sx/blog/autoroot-v4) và [kho bb10mt](https://github.com/bb10root/bb10mt) theo điều khoản tương ứng. Giấy phép của bộ công cụ này không cấp phép lại cho tài liệu bên thứ ba.

libusb, LZO, OpenSSL, Git for Windows, Zig và 7-Zip giữ nguyên giấy phép của từng bên. Script chuẩn bị dùng nguồn đã chốt hoặc file đã cài đặt và đã xác minh, đồng thời giữ lại file giấy phép địa phương đi kèm ở những nơi đã triển khai. [Ghi chú thiết kế](docs/DESIGN.md) nêu các tiêu chuẩn công khai và tài liệu tham khảo về cách triển khai đã dùng trong quá trình nghiên cứu; độ lệch (offset) và chi tiết ABI đã được kiểm chứng với file thực tế trên thiết bị.

## Danh mục APN của nhà mạng nước ngoài (Apache-2.0)

[materials/overseas-carriers.json](materials/overseas-carriers.json) là bản trích JSON đã lọc và chuyển đổi, được tạo ra lúc build bởi `tools/build_overseas_catalog.py` từ hai file của Android Open Source Project (AOSP) (`device/sample/etc/apns-full-conf.xml` commit `73f904fbeb872f5675cb5f18cd9dfb15856425a6` và `platform/packages/providers/TelephonyProvider/assets/latest_carrier_id/carrier_list.textpb` commit `bca387f553a4493c88e24455172225fd1049c91f`; URL chính xác và mã SHA-256 được chốt trong [materials/carrier-data-sources.json](materials/carrier-data-sources.json)). Bản quyền (C) The Android Open Source Project. Dữ liệu phái sinh từ AOSP này vẫn giữ giấy phép **Apache License 2.0** ([licenses/APACHE-2.0.txt](licenses/APACHE-2.0.txt)) và không được cấp phép lại theo Giấy phép phi thương mại PolyForm 1.0.0. Các mục chỉ cung cấp gợi ý công khai về APN và tên nhà mạng, không hàm ý đã chứng nhận VoLTE trên BB10.

## Thuyết minh

Mã Python, shell, module phụ trợ C, tài liệu và kiểm tra gốc của kho này được cung cấp theo **Giấy phép phi thương mại PolyForm 1.0.0** ([LICENSE](LICENSE)): cá nhân tự dùng, học tập nghiên cứu và mục đích phi thương mại được miễn phí; mọi mục đích thương mại (bao gồm nhưng không giới hạn dịch vụ flash/cài đặt thu phí, bán thiết bị cài sẵn hoặc đóng gói kèm theo, phân phối có thu phí) đều phải liên hệ trước với `octoooo@octoooo.com` để xin phép thương mại trả phí. Mã nguồn đầy đủ của module phụ trợ nằm tại `driver/volte_swcrypto.c`; module sau khi build cũng được tạo từ mã nguồn của dự án này.

Firmware gốc BlackBerry/QNX, chương trình IMS gốc và XML nhà mạng do thiết bị hoặc người dùng tự cung cấp. Dự án này đọc và kiểm tra hàm băm trên thiết bị, tạo bản sao riêng; file nhị phân gốc không đi kèm gói mã nguồn công khai.

AutoRoot v4 / bb10mt thuộc về dự án của tác giả gốc, vui lòng tuân thủ điều kiện phát hành của họ: [trang phát hành của tác giả](https://bb10.root.sx/blog/autoroot-v4), [bb10mt](https://github.com/bb10root/bb10mt). Dự án này không tuyên bố gói Root bên thứ ba là của giấy phép dự án này.

libusb, LZO, OpenSSL, Git for Windows, Zig và 7-Zip được phân phối theo giấy phép của từng bên. Script chuẩn bị vật liệu lấy file từ nguồn đã chỉ định hoặc thư mục cài đặt đã xác minh, giấy phép liên quan được giữ cùng vật liệu địa phương. Giấy phép của dự án này không thay thế các giấy phép bên thứ ba đó.

Quá trình xử lý sự cố đã tham khảo tài liệu công khai của 3GPP/ETSI, Qualcomm, libqmi và AOSP, link cụ thể và mục đích xem tại [thuyết minh thiết kế](docs/DESIGN.md). Độ lệch của bản vá cuối cùng và ABI lấy theo kiểm chứng trên file gốc của chính thiết bị này.

## Gói ứng dụng desktop

File EXE Windows nhúng CPython, Tcl/Tk, bootloader PyInstaller và file nhị phân client/crypto Microsoft Win32-OpenSSH. Toàn bộ giấy phép và thông báo của phía trên, bao gồm ngoại lệ bootloader của PyInstaller, đều có sẵn ngoại tuyến trong ứng dụng. Mã nguồn và hàm băm được chốt trong [windows-runtime.json](materials/windows-runtime.json). Không nhúng bộ Root bên thứ ba, firmware gốc, driver USB hay thông tin xác thực SSH cá nhân. Biểu tượng dự án tạo ra theo thiết kế phong cách BlackBerry do chủ sở hữu yêu cầu; điều đó không hàm ý được chứng thực. Xem [thương hiệu](docs/BRANDING.md).

## Tài nguyên hỗ trợ tự nguyện

Chủ sở hữu đã cung cấp mã biên nhận công khai và yêu cầu dùng favicon OctoLab. Chỉ phân phối ảnh QR trình bày đã xác minh; ảnh chụp màn hình thanh toán gốc, tên và ảnh đại diện cá nhân không được đưa vào. Mã vẫn giữ nguyên nơi nhận tiền của chủ sở hữu. Tên dịch vụ thanh toán và hình minh họa thiết bị BlackBerry nhằm nêu tính tương thích, không hàm ý được chứng thực. Dùng cá nhân phi thương mại và truy cập mã nguồn không cần thanh toán hay ủng hộ; ủng hộ cà phê tự nguyện không cấp giấy phép thương mại.
