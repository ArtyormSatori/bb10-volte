# Tương thích Telecom và phạm vi Q10 / Q20 / Q30

**Tiếng Việt** | [简体中文](TELECOM-PORT.zh.md) | [English](TELECOM-PORT.en.md)

Bản candidate nội bộ **0.4.0-r6** lưu lại thành quả trên máy thật của Q20, và chuyển các bước vào mạng Telecom của nó sang Q10. Q10 đã hoàn thành nghiệm thu tự đăng ký sau khởi động lại bình thường và gọi hai chiều có tiếng / LTE sau khi rút USB khi khởi động lại; sau khi sửa tên cổng trong r6 và khởi động lại bình thường lần nữa, cũng đã kiểm chứng "China Telecom" và IMS tự khôi phục. Chưa phát hành phiên bản chính thức mới; build Mac và nghiệm thu trên máy thật cũng chưa làm trong lần này.

| Tổ hợp | Bằng chứng lần này | Hành vi của App |
| --- | --- | --- |
| Q20 SQC100-2 / CLASSICATT / 10.3.3.3216 / Root v2 cũ / Telecom 460-11 | Dữ liệu LTE bình thường, IMS độc lập, gọi hai chiều có tiếng và gọi ngắn LTE, tự khôi phục sau khởi động từ menu, gọi hai chiều lại sau khi rút USB khi khởi động lại | Kiểm chứng bản tương thích độc lập đã cài, truy vấn, khởi động thủ công, dừng khôi phục; giữ điểm vào khởi động hiện có |
| Cùng Q20 / Unicom 460-01 | Gọi ngắn hai chiều, tự khôi phục sau khởi động từ menu và gọi sau khi rút USB đã đạt | Thư mục nghiên cứu lưu bản tái hiện đầy đủ; danh sách quản lý của App hiện tại cố định cho phiên bản Telecom lần này, trước khi chuyển cấu hình cần người bảo trì cập nhật danh sách |
| Q10 SQN100-3 / 10.3.3.3216 / AutoRoot v4 / Telecom 460-11 | Cùng thẻ LTE/IMS, gọi hai chiều có tiếng và gọi ngắn, tự đăng ký sau khởi động bình thường, gọi sau khi rút USB và tên "China Telecom" tự khôi phục đã đạt | r6 đã triển khai và đạt sau khởi động lại bình thường; giữ bản khôi phục đã bật, bật lặp lại không khởi động lại IMS. Các tổ hợp khác vẫn thử thủ công |
| Passport / Q30 / Telecom | Lần này không thao tác, không đổi thẻ, không nghiệm thu | Giữ giới hạn vòng đời provider; kiểm tra trước chỉ đọc và báo cáo dùng được, cài đặt/khởi động/khôi phục vẫn tạm dừng |
| Q20 SQC100-4 / Telecom 460-11 | Người dùng cung cấp bản ghi thành công của bạn mình, nói dữ liệu, gọi hai chiều, nhận SMS bình thường; thiếu đường dẫn tải cuối cùng và số đọc chính sách gốc | Lưu làm bản ghi bên ngoài độc lập, không mở rộng phạm vi cho phép trên máy thật của dự án |

Cuộc gọi Q20 lần này là gọi ngắn khoảng 4–10 giây sau khi nghe máy, chưa hoàn thành nghiệm thu gọi liên tục 20 giây hay ổn định lâu dài. Sau khi khởi động lại, Telecom từ lúc trình quản lý khởi động tới khi đăng ký khoảng 73,333 giây, không phải tổng thời gian bật hệ thống. Thẻ Telecom đầu tiên chưa kiểm tra lại bằng tham số thành công; thẻ Mobile vẫn đang trong Passport của một phiên khác, chưa kiểm thử. Dự án lần này chưa kiểm chứng riêng SMS/MMS của Telecom.

## Thông số làm việc của Q20

SIM Telecom thực tế là 460-11, XML gốc 446, hàm băm `d94f9b7eaa664a9ac496475e706bb837c364635400dd1af9a79608337d57f407`. Dữ liệu thông thường giữ `ctnet` gốc, IMS là `ims`, IPv4v6, miền `ims.mnc011.mcc460.3gppnetwork.org`. Qua DCA gốc đặt `ue_usage_setting::data_centric`, đọc lại EFS bằng 1, rồi gọi giao diện RadioControl IMS ưu tiên gốc đã kiểm chứng, làm chính sách thoại EFS thành 3 và tải lại modem. Việc chỉ sửa tùy chọn NAS tạm thời, chỉ đặt miền thoại hay chỉ ghi UE1 mà không tải lại đều chưa khôi phục được dữ liệu trong lần này.

Điện thoại dùng `/var/q20_volte` với trạng thái, nhật ký, bản sao tạm gốc và điểm vào khởi động độc lập. Root cũ không có `/tmp/root.done`; dùng định danh ngẫu nhiên trong `/dev/shmem` để phân biệt chu kỳ khởi động. Điểm vào khởi động nằm trước lúc chờ cài đặt Term49 cũ. Khi dừng, khôi phục cấu hình của công cụ này và chính sách UE/thoại gốc, giữ software provider cho tới khi khởi động lại bình thường từ menu hoàn tất, không gỡ provider khi đang online.

App phát hiện thư mục đó rồi kiểm chứng danh sách cố định và từng file trước, rồi mới gọi bản tương thích Root cũ. Nó không ghi đè dịch vụ đang chạy của máy này, cũng không lấy việc thay Root làm điều kiện tiên quyết cho bảo trì. Danh sách hiện tại giới hạn cho bản tương thích Telecom lần này; khi file gốc, tải trọng hay profile thay đổi cần kiểm chứng lại phiên bản.

## Chuyển thủ công sang Q10

Hồ sơ mới [china-telecom-46011.json](../profiles/china-telecom-46011.json) chọn rõ `lte_attach=telecom_data_centric_v1`. Template Telecom 03/11 cũ và byte đã chuẩn hóa của hồ sơ cũ giữ nguyên; quy trình mới này không áp dụng cho 460-03 hay APN khác.

1. Vẫn kiểm tra mẫu máy chính xác, OS/ABI, toàn bộ hàm băm gốc, USIM hiện tại, cấu hình dữ liệu gốc của nhà mạng, không có IMS/VPN song song, chính sách thoại gốc và không có cấu hình ghi đè.
2. Kiểm tra thêm qct_rrm, hàm băm cố định DCA, giá trị gốc UE là 0, bốn văn bản DCA gốc phải trống hoặc chỉ có object header đã biết. Văn bản chưa biết thì giữ lại và từ chối áp dụng.
3. Giai đoạn cài đặt chỉ lưu file gốc, inode/quyền/chủ sở hữu và kế hoạch. Máy tính sao chép và kiểm chứng từng văn bản gốc và kế hoạch, chỉ sau khi trả về biên nhận sao lưu boolean nghiêm ngặt mới được phép khởi động.
4. Khởi động thủ công phía điện thoại áp dụng UE1 và IMS ưu tiên trước, quan sát modem tải lại, cùng SIM và dữ liệu LTE bình thường. Cổng cấu hình IMS lõi gốc tiếp tục yêu cầu LTE/dữ liệu sẵn sàng; quá hạn hay đổi thẻ thì quay lại trước, không được lấy dịch vụ khẩn cấp làm thành công.
5. Khi dừng hay thất bại, khôi phục từng văn bản gốc, và phát hành tường minh voice_centric để UE gốc trở về 0, rồi khôi phục trạng thái trường thiếu ban đầu. Một lần phát hành thất bại vẫn tiếp tục kiểm chứng khôi phục file nguồn và chính sách. Giữ bản sao lưu trên điện thoại và máy tính; thay đổi chưa biết/đồng thời cần kiểm tra thủ công.

Cổng này đã hoàn thành gọi ngắn hai chiều trên Telecom Q10, mỗi lượt nghe thủ công lần lượt 5,012/4,217 giây. Sau khi khởi động lại bình thường từ menu, đã xác nhận định danh khởi động mới, trình quản lý mới và tiến trình IMS gốc, kết nối hiện tại là 200 OK/LTE, lệnh khởi động phía máy tính bằng không. Từ lúc trình quản lý khởi động tới khi đăng ký khoảng 311,549 giây, trong đó chủ yếu chờ IMS hệ thống; đây không phải tổng thời gian bật hệ thống.

Sau khi khởi động lại và rút USB, việc gọi qua lại đã được chủ máy xác nhận âm thanh hai chiều bình thường, toàn trình 4G; dịch vụ điện thoại hệ thống cũng ghi hai kết nối `ims_cellular` / `ir_92` và trạng thái kết nối/ngắt đầy đủ. Khoảng sự kiện hệ thống lần lượt là 7,475/6,710 giây, gồm độ trễ truyền sự kiện, không tương đương thời lượng cuộc gọi SIP chính xác. Cửa sổ ghi có giới hạn của lần này kết thúc trước khi quay số, nhật ký vòng tròn gốc chỉ giữ một phần SIP của cuộc gọi đến, không tuyên bố giữ đầy đủ SIP hai chiều. Gọi liên tục 20 giây vẫn chưa nghiệm thu.

Quá trình khôi phục khởi động của r5 đọc biên nhận nghiệm thu trên máy thật do người bảo trì ghi, đồng thời đối chiếu SIM hiện tại, profile, bản sao lưu gốc và 12 file vận hành then chốt. Biên nhận phân biệt rõ SIP đầy đủ của lượt thủ công với sự kiện gọi IMS sau khởi động lại. Không có biên nhận, đổi thẻ, thay đổi tham số hay file vận hành then chốt thì không mở tính năng này; cài đặt đã dừng cũng sẽ không bị bản cập nhật bật lại. Template chung vẫn là `autostart=false`; thao tác quay số, vào mạng, xử lý gốc và script khởi động gốc của r5 giống từng byte với phiên bản nghiệm thu r3 của lần này. Không được lấy cùng hàm băm làm bằng chứng vòng đời Q30 đã đạt.

## Tên nhà mạng trên Q10

Thẻ này không có tên SPN/PNN/OPL dùng được, bảng SE13 gốc tra 460-11 trả về tên trống, hệ thống do đó hiển thị dự phòng `460-11`. Bảng ghi đè gốc chỉ có mục Telecom 460-03, không có 460-11. Lần này giữ nguyên văn bản gốc đầy đủ, chỉ thêm `中国电信|中国电信|460|11` vào bản sao, rồi qua đường dẫn liên kết QNX để hệ thống đọc bản sao; file gốc chỉ đọc không bị ghi đè. ONS, RUM và navigator của hệ thống đã đọc lại "中国电信", tiến trình IMS và 200 OK/LTE vẫn bình thường.

Việc bổ sung chỉ thông báo trường tên trên máy này, SIM đã nghiệm thu, 460-11 đang có dịch vụ LTE tại nhà và không chuyển vùng, không sửa MCC/MNC, trạng thái mạng, APN, IMS, file SIM hay danh tính cuộc gọi. Khi đổi thẻ, dừng hay điều kiện không khớp thì gỡ ánh xạ riêng; bảng chưa biết hay liên kết chưa biết thì giữ lại và từ chối tiếp quản. Đường dẫn liên kết của QNX [mất hiệu lực sau khi khởi động lại](https://qnx.com/developers/docs/6.6.0_anm11_wf10/com.qnx.doc.neutrino.lib_ref/topic/p/pathmgr_symlink.html), vì vậy addon Root độc lập chờ hệ thống và SIM sẵn sàng rồi mới khôi phục tên.

Trong lần khởi động lại thực tế của r5, IMS lại tự đăng ký thành công (từ lúc trình quản lý tới khi đăng ký 299,582 giây, phía máy tính không cần khởi động), nhưng cổng tên khởi động trước khi `/tmp/root.done` tạo ra và thoát sớm. r6 chỉ thêm thời gian chờ có giới hạn giống cổng IMS gốc cho script khởi động tên độc lập, 16 file tải trọng khác và 12 file vận hành lõi giữ nguyên từng byte. Kiểm thử shell thật tách riêng đã kiểm chứng việc chờ và thoát có giới hạn; sau đó khởi động lại bình thường từ menu, đã kiểm chứng định danh khởi động mới, tiến trình tên mới, trình quản lý mới và IMS gốc, ONS/RUM/navigator đều là "中国电信", IMS 200 OK/LTE, chủ máy cũng xác nhận tên ở phía trên. Khởi động lõi, khởi động tên, enable phía máy tính đều bằng không. Từ lúc trình quản lý tới khi đăng ký 305,564 giây, không phải tổng thời gian bật máy. Lần này không gọi qua lại nữa; nghiệm thu cuộc gọi dùng bằng chứng của lượt trước trên cùng thẻ và 12 file vận hành lõi có byte giống hệt.

## Cải tiến từ bản ghi của bạn bè

Manh mối then chốt trong bản ghi của bạn là: khi Carrier ID là 446, `cdsc_xml` từng trỏ tới `carrier-339-volte.xml` cũ. Sau khi đổi tên để tắt file 339/36 cũ và khởi động lại, người đó báo nghiệp vụ khôi phục; bản ghi cũng nói rõ chưa lấy được đường dẫn tải cuối cùng, quan hệ nhân quả cụ thể vẫn chờ bổ sung chứng cứ.

Việc rà soát chỉ đọc trên máy này xác nhận, `/var/q20_volte/runtime/carrier/36-ims.xml` được chọn có CarrierID bên trong là 446, APN dữ liệu thông thường là ctnet; số 36 trong tên file là tên lịch sử. App đồng thời đối chiếu đường dẫn đã chọn, nội dung dự kiến tạo từ template gốc hiện tại và hàm băm sở hữu của journal, không được chỉ nhìn Carrier ID hay tên file. Bước kiểm tra trước khi cài đặt hiện có cũng tiếp tục chặn cấu hình dữ liệu ghi đè do công cụ khác để lại, không thay người dùng đổi tên hay xóa hàng loạt.

Cấu hình IMS của bạn là AlwaysOn=false, DisableDAD=true, RequestSignallingBearerViaPCO=true; cấu hình thành công hiện tại là AlwaysOn=true, hai mục sau chưa đặt. Cả hai đều có báo cáo thành công, chưa có bằng chứng đối chiếu từng mục để ủng hộ việc thay giá trị hiện tại. Kết quả SMS của bạn được lưu độc lập, không tính vào nghiệm thu trên máy này.

Bằng chứng công khai xem [Nghiệm thu Q20](../materials/q20-device-validation-2026-10-30.json), [Nghiên cứu Telecom](../materials/q20-telecom-research-2026-10-30.json), [Đối chiếu bản ghi bạn bè](../materials/q20-peer-telecom-comparison-2026-10-31.json) và [Công cụ tái hiện Root-v2](../experiments/q20_autoroot_v2/README.md). SIP gốc, định danh suy ra từ SIM, tài liệu SSH và bản sao lưu đầy đủ của điện thoại chỉ ở trong thư mục riêng.
