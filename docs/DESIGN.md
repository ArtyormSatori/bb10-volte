# Phương án hiệu quả và giao diện gốc

## Vì sao đã có dữ liệu 4G vẫn không gọi được

Trong cấu hình Unicom gốc, service `ims` chỉ là bí danh của `internet/3gnet`. Dù bổ sung đăng ký IMS, bộ chọn giọng thường gốc vẫn đọc VoPS: `IMS Voice Support=false` của NAS trên máy khiến VoPS=0. Cuộc gọi đến thực tế tới nơi, Q10 do domain selection trả 488; gọi đi thì chọn CS, rơi về mạng cũ rồi báo `NO_SRV`.

`LTE Voice Support=true` và `IMS Voice Support=true` là hai trường khác nhau. TLV IMS Voice của truy vấn 0x4d trên NAS máy là 0x29, TLV tương ứng của thông báo 0x4e là 0x2a. Đã kiểm chứng bố cục bằng đầu vào tổng hợp của bộ giải mã gốc trên máy. Số hiệu truy vấn, thông báo không được dùng lẫn.

## Sáu phần cần thiết

| Phần | Triển khai | Bằng chứng và ranh giới |
| --- | --- | --- |
| Kết nối dữ liệu IMS | Bí danh IMS của XML CID36 gốc thay bằng APN `ims` độc lập, IPv4v6, LTE, yêu cầu P-CSCF qua PCO | Máy lấy được IPv6/P-CSCF/QCI5; không chép địa chỉ Android |
| Danh tính và xác thực | Suy IMPI/IMPU ban đầu từ IMSI/HPLMN của USIM hiện tại; AKA vẫn do SIM trên máy hoàn tất | Theo 3GPP TS23.003/23.228; danh tính liên quan do mạng trả về được IMS gốc dùng |
| Lối vào nền tảng IMS | Bản sao IMS chỉ đọc PPS `/pps/volte_probe/ims` độc lập, nền tảng của nó là `common` | PPS carrier gốc của qct_rrm giữ nguyên |
| Thuật toán IPsec | Kích hoạt software provider kèm theo của io-pkt, hỗ trợ bộ mật mã NULL đã thương lượng | Sửa PF_KEY SA add errno22; không sửa khóa phiên và triển khai thuật toán |
| Ưu tiên giọng | Cài đặt RadioControl gốc 20 byte by-value, mask2, chỉ đặt ưu tiên giọng; PPS đồng bộ thành 3 | Giá trị API 1→NV03, giá trị API 4→NV00; enum PPS không thể truyền trực tiếp cho API |
| Định tuyến giọng thường | Sau các kiểm tra đã đăng ký, IR92, RAT hỗ trợ, dịch vụ không bị hạn chế, bỏ qua phủ quyết giọng di động thường của VoPS | Kiểm tra thực tế đổi chọn PS2, xuất hiện INVITE 200/ACK thật; báo cáo VoPS của mạng vẫn là 0 |

## Phạm vi sửa chính xác

SHA-256 của IMS gốc: `043d38b0f08cf6a9696ef405f3976679e32ff9ad943ec35294c3d3da69a12b67`.

1. Offset file `0x366bed`: trong vùng giữ chỗ đường PPS 43 byte, đổi `/pps/services/carrier_config/radio_qct/ims` thành `/pps/volte_probe/ims` và đệm 0.
2. Offset file / Thumb VA `0x62c54`: `c7 b9` (`cbnz r7,0x62c88`) đổi thành `18 e0` (`b 0x62c88`). Nằm trong `selectDomainVoice`.

SHA-256 của bản sao cơ sở giọng trên: `f388a23900d13d92c0390c662fc53e2de6d628bba2174973c0320416022a4438`. Hàm build kiểm chứng bản gốc, phạm vi, độ dài và hash giai đoạn này. Code chọn cuộc gọi khẩn cấp độc lập bắt đầu từ `0x62e2c` không đổi; điều này không bằng chức năng gọi khẩn cấp đã kiểm tra thực tế.

IMS gốc vẫn chạy với `453:31,80,387,427,521,1001`, giữ trình quay số hệ thống và đường âm thanh. Chương trình chính chỉ làm khởi tạo, ghi trạng thái, quản lý tiến trình và khôi phục; không tự quay số, cũng không ghi SIM.

## Thường trú và khôi phục

Nhật ký chạy và sổ khôi phục chỉ lưu trong thư mục trạng thái riêng của root trên điện thoại. Dịch vụ xử lý Root sẵn sàng, SIM/LTE sẵn sàng, loại trừ lẫn nhau giữa các tiến trình, sao lưu chính sách gốc và hash file tự có. Kết nối USB không gánh vòng đời dịch vụ. LTE rớt tạm giao cho máy trạng thái IMS gốc xử lý.

Để tránh chạy lâu tích lũy nhật ký vô hạn, bản ghi sự kiện và đầu ra gốc giữ nội dung gần đây có giới hạn theo kích thước. Quyền sở hữu UID của VPN ghi vào sổ khôi phục trước rồi mới xoay nhật ký. Sau kiểm thử quan trọng dùng `collect` kịp thời để lưu lại; bản ghi thu thập vẫn xử lý như dữ liệu liên lạc riêng.

`stop` bình thường dừng IMS tự có, dọn VPN theo bằng chứng UID của tiến trình tự có, rồi khôi phục APN, trường carrier, software provider thuật toán và NV00. VPN do ứng dụng khác tạo không bị xóa. Khi phát hiện thay đổi cấu hình khác thì giữ hiện trường và báo xung đột.

Khi hệ thống tắt không kích lặp tải lại chính sách giọng; sổ khôi phục gốc giữ lại để lần khởi động sau đối chiếu. Triển khai thường trú sửa đổi đã hoàn tất một lần tự khôi phục sau khởi động lại bình thường và nghiệm thu gọi ngắn hai chiều; mất điện đột ngột và ổn định lâu dài vẫn cần kiểm chứng, xem [bản ghi nghiệm thu](VALIDATION.md).

## Kiểm tra trước trên desktop và quy trình cài

`tools/gui.py` và `tools/bb10.py` đều gọi `tools/workflow.py`. Hồ sơ tương thích, tập file và phán đoán nằm trong `device/compatibility.py` có thể chạy trên điện thoại, tránh CLI, GUI và installer mỗi bên duy trì phán đoán nhà mạng khác nhau.

Desktop chỉ kiểm chứng danh sách tải trọng phát hành theo phiên bản. Sửa danh sách là thao tác tường minh của maintainer, bản cài thông thường không tự phê duyệt file đã sửa. Probe đọc thuộc tính điện thoại, SIM, LTE/APN và bản cài hiện có; danh tính SIM đầy đủ không rời điện thoại. File tạm ủy quyền từng file, sau khi thành công chỉ xóa đúng danh sách file của lần này; khi bất thường thì giữ lại, tránh sau timeout SSH lại gỡ đầu vào điện thoại đang dùng.

Installer trước khi ghi kiểm tra lại thiết bị thực tế, không tin kết quả pass vài phút trước của desktop. Trước khi cập nhật yêu cầu file cũ đầy đủ, trình quản lý đã dừng, khôi phục hoàn tất. Khi ghi giữ bản ghi giao dịch cài, và tắt tự khởi động cũ; chỉ sau khi file và lối vào ghi hết mới khôi phục công tắc và gỡ bản ghi. Gián đoạn chưa biết không tự thử lại hay ghi đè.

Lúc khởi động giới hạn chờ SIM/LTE/3gnet sẵn sàng trong 300 giây, SIM/nhà mạng chưa thích ứng đã biết thoát ngay. Quan sát đăng ký trên desktop giới hạn 180 giây, chỉ khi trình quản lý và tiến trình gốc hiện tại còn sống, phase là running, IMS connected / 200 OK / LTE mới báo đăng ký pass. Gọi thực tế và mở nhà mạng vẫn cần nghiệm thu thủ công; GUI không quay số, flash máy hay đưa dependency xác thực trả phí.

## Gia cố khôi phục khởi động (0.3.1)

Hiện trường 2026-10-27 từng xảy ra APN IMS độc lập không kết nối trong 45 giây chờ ban đầu, dịch vụ khôi phục cấu hình gốc rồi thoát. Trước khi dọn ứng dụng đã chọn đã có một REGISTER 500; hash file lõi nhất quán, không thể chỉ dựa vào thứ tự trước sau mà quy cho việc gỡ. Sau khi xóa trạng thái lỗi và khởi động lại bình thường, bản cài gốc đã đăng ký lại và pass kiểm tra lại gọi đến, gọi đi, âm thanh hai chiều và 4G suốt quá trình của chủ máy.

Lần này gia cố đường khởi động đã lộ thực tế:

- Sau khi chờ IMS gốc thoát thì kiểm tra lại SIM/LTE, tránh dùng trạng thái sẵn sàng vài phút trước.
- APN IMS độc lập chờ tối đa ba vòng, mỗi vòng dùng `ims_apn_wait_seconds` trong cấu hình, mặc định tổng khoảng 135 giây. Kết nối AlwaysOn gốc phụ trách kết nối lại, trình quản lý không ghi lại cấu hình hay chuyển radio; ba vòng vẫn lỗi mới vào quy trình khôi phục gốc.
- Trong lúc chờ tiếp tục đối chiếu SIM hiện tại, nhà mạng, file APN tự có và ghi đè PPS. Danh tính hay cấu hình thay đổi lập tức xử lý như xung đột, không che bằng thử lại.
- Báo cáo riêng `waiting_for_native_ims`, `configuring`, `waiting_for_ims_apn`, `registering`, `running`, kèm số vòng thử lại hiện tại. Root thành công và IMS gọi được là hai giai đoạn khác nhau.
- Trạng thái gắn với dấu lần khởi động hiện tại, lỗi của lần khởi động trước và PID dùng lại không làm bằng chứng dịch vụ hiện tại. Trường đăng ký hệ thống đọc được trước khi IMS tự có khởi động ghi là `system_status_only`.

Đây không phải cơ chế khôi phục vô hạn hay tự khởi động lại điện thoại. Gián đoạn chạy của IMS đã khởi động vẫn giữ sổ khôi phục; không chỉ dựa vào 500 cũ hay một trường trạng thái mà ngắt cuộc gọi.

Hiện trường còn phát hiện Q10 không có lệnh shell `rmdir`. Kiểm tra trước/cài đã hoàn tất đổi sang dùng trình dọn Python 3.2 tải lên kèm thư mục tạm lần này: trước khi xóa đối chiếu thư mục gốc, toàn bộ tên file và loại file, rồi unlink từng mục và os.rmdir; phát hiện file thêm, thư mục cache hay symlink thì giữ hiện trường. Kết quả thực thi từ xa chưa biết vẫn không tự dọn.

## Bàn giao khởi động của IMS gốc rảnh (0.3.2)

Trong kiểm tra thực tế 0.3.1, từ Root sẵn sàng tới đăng ký tổng 282,291 giây, trong đó khoảng 250 giây chờ IMS gốc tự thoát. Nhật ký lần này của instance đó ghi rõ không có IMS profile: chờ trước khoảng 300 giây, rồi chờ ACL thoát khoảng 60 giây. Cấu hình tiếp theo và đăng ký thật chỉ dùng khoảng 32 giây.

Tối ưu chỉ dùng cho baseline Q10 SQN100-3 / firmware đã kiểm chứng / Unicom 460-01 của bản cài hiện có sau khi khởi động lại. Hai lần quan sát độc lập phải xác nhận image thực tế và tham số đầy đủ của tiến trình duy nhất là IMS gốc, nhật ký PID lần này vẫn không có profile và không có REGISTER/INVITE, nhà mạng chưa cung cấp profile, LTE/SIM sẵn sàng, IMS disconnected, hai bộ thư mục gọi trống và không có VPN hoạt động. REGISTER 200 toàn cục cũ có thể còn sót qua khởi động lại, không thể thay bằng chứng của PID hiện tại.

Khi đủ điều kiện, ghi trước bản ghi thử của lần khởi động này, rồi chỉ gửi một SIGTERM tới PID đó. Đường dừng của script khởi động gốc cũng dùng tín hiệu này; triển khai này không gọi bước ép dừng mà nó có thể chạy sau đó, cũng không dừng hàng loạt theo tên tiến trình. Khi tiến trình vẫn còn, bằng chứng không đủ hay xuất hiện tiến trình mới, tiếp tục chờ bị động tối đa 330 giây như trước, không gửi thêm tín hiệu. Sau khi mọi tiến trình IMS biến mất và giữ liên tục 3 giây, kiểm chứng lại mạng, rồi chạy bước cấu hình và đăng ký hiện có. Dịch vụ đã đăng ký đang chạy không đi đường này.

Đặt file `conservative-start` trong thư mục gốc dịch vụ là tắt bàn giao sớm, giữ chiến lược chờ gốc; không cần rút ngắn timeout APN hay đăng ký. `state/stock-handoff.json` và `startup_timing` trong trạng thái ghi lựa chọn và thời gian thực tế. 107 mục kiểm thử local, biên dịch Python 3.2 trên điện thoại và đọc lại cập nhật pass. Khởi động lại bình thường qua menu điện thoại từ Root sẵn sàng tới đăng ký là 44,698 giây, gọi ngắn hai chiều khi ngắt USB và âm thanh hai chiều pass; khởi động lại bất thường bằng máy tính và ranh giới thời lượng ghi cùng trong [nghiệm thu trên máy thật](../materials/startup-latency-2026-10-28.json).

## Nguồn tài liệu

- [Giải thích của tác giả AutoRoot v4](https://bb10.root.sx/blog/autoroot-v4): môi trường Root và cơ chế addon; lối vào thực tế kiểm đối riêng bằng chuỗi btool trên máy.
- [3GPP TS23.003](https://www.etsi.org/deliver/etsi_ts/123000_123099/123003/13.10.00_60/ts_123003v131000p.pdf): định dạng danh tính và tên miền.
- [3GPP TS23.228](https://www.etsi.org/deliver/etsi_TS/123200_123299/123228/16.06.00_60/ts_123228v160600p.pdf): danh tính đăng ký USIM không ISIM.
- [Qualcomm QMI decoder API](https://github.com/qualcomm/qmi-framework/blob/main/include/qmi_idl_lib.h): ABI giải mã dùng để kiểm chứng bố cục gốc.
- [Định nghĩa libqmi 1.34 NAS](https://github.com/linux-mobile-broadband/libqmi/blob/1.34.0/data/qmi-service-nas.json): đối chiếu chéo với định nghĩa gốc trên máy; lúc chạy dự án này không phụ thuộc libqmi.
- [QNX 6.5 slay](https://qnx.com/developers/docs/6.5.0SP1.update/com.qnx.doc.neutrino_utilities/s/slay.html) và [pidin](https://qnx.com/developers/docs/6.5.0SP1.update/com.qnx.doc.neutrino_utilities/p/pidin.html): giao diện tín hiệu và nhận diện tiến trình; hành vi dừng cụ thể của BB10 vẫn lấy script trên máy và kiểm tra thực tế làm chuẩn.
