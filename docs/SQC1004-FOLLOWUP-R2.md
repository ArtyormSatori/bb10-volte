# SQC100-4 Danh sách bổ sung thống nhất vòng hai · 2026-11-01

Cảm ơn, gói lần này đã xem đầy đủ. 3 tập tin XML và 5 tập tin init bạn gửi đều khớp với tập tin tương ứng trong volte.zip hiện trên trang web, 8 tập tin này không cần gửi lại.

Đoạn lệnh thu thập dài trước đó không phù hợp với môi trường hiện tại của bạn: có lệnh bị thiếu, và awk đọc trực tiếp PPS thì bộ đệm không đủ. Vấn đề này thuộc về phía phương án thu thập, không có nghĩa là điện thoại chắc chắn không có Root. Dưới đây đổi sang lệnh ngắn, và liệt kê một lần mọi điều cần làm rõ.

## Một, trả lời một lần 6 mục này

Không biết thì viết "không chắc", chưa lưu thì viết "chưa lưu", không cần vì trả lời câu hỏi mà flash lại gói hay rút SIM.

1. **Tập tin từ đâu, lúc thu thập ở trạng thái nào?** 3 tập tin XML và init lần này tải từ đường dẫn đầy đủ nào trên điện thoại, hay giải nén từ volte.zip trong máy tính? Khi chạy lệnh lần trước, là vừa flash gói xong thì dùng được, hay sau khi rút SIM thì mất hiệu lực, sau khi gỡ cài đặt, sau khi flash lại hệ thống, hay trạng thái khác? Hai việc này trả lời riêng.
2. **Kết nối và môi trường Root.** Phiên bản hệ thống điện thoại, phương án/phiên bản Root; lệnh chạy trong SSH trên máy tính, terminal gốc trên điện thoại hay terminal Android? Tên client và người dùng đăng nhập là gì? Lệnh/nhật ký đã dán lần trước có bị AI viết lại, chuyển đổi định dạng trang web hay sắp xếp thủ công không? Đừng gửi mật khẩu đăng nhập.
3. **"Flash gói VoLTE" cụ thể đã làm gì?** Tên tập tin ZIP đã dùng lúc đó, ngày tải, và lệnh cài đặt/khởi động thực tế đã chạy thành công cùng thứ tự. Là chỉ cài addon, hay còn flash lại hệ thống, Root lại, chạy script khác? Thành công hay thất bại đều dán lệnh gốc và lỗi; lỗi cụ thể của "không đủ quyền" cũng giữ lại. Trong gói không có 446 tự viết, nếu nó đúng là không có tác dụng thì không cần làm lại.
4. **Phạm vi kiểm chứng lúc "dùng được".** Gọi đi chủ động, nghe cuộc gọi đến có nối máy và hai bên đều có tiếng không? Có bản ghi cuộc gọi vẫn ở LTE, hay chỉ thấy biểu tượng 4G/VoLTE? Khi APN hiển thị cmnet hay internet, dữ liệu di động thông thường có thực sự lên mạng không, có loại trừ Wi-Fi/mạng USB không? Chỉ viết hạng mục thực tế đã đo lúc đó.
5. **Thứ tự mất hiệu lực.** Là cùng một SIM China Telecom rút ra cắm lại, hay đổi sang SIM khác? Rút/cắm khi đang bật máy hay tắt máy đổi SIM? Liệt kê theo thời gian trước và sau lần mất hiệu lực đầu tiên: rút SIM, cắm SIM, khởi động lại, Root lại, cài đặt/khởi động lại, v.v. Nói rõ riêng "không rút SIM, chỉ khởi động lại" trước đây đã thử chưa, có mất hiệu lực không. Bây giờ không cần thêm các thử nghiệm này.
6. **Hiện tượng SMS.** Điện thoại thông thường gửi đến máy này, máy này gửi đến điện thoại thông thường, lần lượt là không nhận được, không gửi được, trễ hay trùng? Bất thường tồn tại từ khi điện thoại vẫn dùng được, hay chỉ xảy ra sau khi rút SIM mất hiệu lực? SMS nghiệp vụ/mã xác minh trùng, trễ có ghi thời gian khoảng chừng không? Không cần số điện thoại, mã xác minh hay nội dung SMS.

## Hai, bổ sung thu thập chỉ đọc: thực thi từng dòng trong SSH/terminal hiện có của điện thoại

Giữ nguyên trạng thái hiện tại. Đừng vì thu thập mà cài lại, rút SIM, khởi động lại hay đổi APN. Nếu hiện tại đã dùng được, ghi "hiện dùng được"; nếu mất hiệu lực, ghi "hiện mất hiệu lực". Nhật ký cũ của trạng thái còn lại có thể gửi kèm, không yêu cầu tạo ra trạng thái còn lại ngay bây giờ.

Sao chép nguyên vẹn một dòng từ tệp đính kèm văn bản thuần, giữ dấu ngoặc kép tiếng Anh. Đừng để AI viết lại lệnh, cũng đừng tự thêm dấu gạch chéo ngược hay sao chép dấu nhắc terminal vào. Lưu kết quả ở phía máy tính; lệnh không có ghi vào tập tin trên điện thoại như of=, chuyển hướng kết quả hay thao tác cài đặt.

### Chạy dòng này trước, kiểm tra công cụ đọc

```sh
dd if=/etc/os.version bs=262144 count=1
```

Thấy số phiên bản hệ thống là có thể tiếp tục. `records in/out` phía sau là thông tin thống kê bình thường của dd, giữ lại là được. Nếu dd báo không tìm thấy/không thể thực thi, thử dòng đọc cơ bản hơn dưới đây mà đã biết, giữ lại kết quả cả hai dòng, rồi bỏ qua phần bổ sung thu thập PPS, tiếp tục kiểm tra tập tin/tiến trình ở mục ba; đừng cài dd hay sửa quyền.

```sh
cat /etc/os.version
```

### Khi dd dùng được thì chạy các lần đọc PPS này

Mỗi dòng là một lần đọc, trường chưa báo cáo là chưa biết. awk trong pipeline chỉ xử lý văn bản dd đọc ra, không mở trực tiếp PPS. Nếu xuất hiện Message too long, Permission denied, lỗi cú pháp hay không có kết quả kỳ vọng, giữ nguyên lỗi gốc, đừng diễn giải thành OFF/0/không tồn tại, cũng đừng mở rộng sang xuất toàn bộ trạng thái riêng tư.

```sh
echo BB10_R2_RADIO
dd if=/pps/services/cellular/radioctrl/status_public bs=262144 count=1 | awk -F: '$1 ~ /power_status|network_technology|network_service|active_bands|band_capability/ {print}'
echo BB10_R2_DATA
dd if=/pps/services/cds/cnice/status bs=262144 count=1 | awk -F: '$1 ~ /data_services_status|internet|ims|xmlfile_path|carrierid/ {print}'
echo BB10_R2_DATA_SETTINGS
dd if=/pps/services/cds/cnice/status_persistent bs=262144 count=1 | awk -F: '$1 ~ /data_service_mode|cdsc_xml/ {print}'
echo BB10_R2_IMS
dd if=/pps/services/ims/status_public bs=262144 count=1 | awk -F: '$1 ~ /status|default_ran|default_sys|allowVoLteProvisioning/ {print}'
echo BB10_R2_IR92
dd if=/pps/services/carrier_config/ims/ir92 bs=262144 count=1 | awk -F: '$1 ~ /UsePreconditions|SMS_Format/ {print}'
echo BB10_R2_IMS_CONFIG
dd if=/pps/services/carrier_config/ims/ims bs=262144 count=1 | awk -F: '$1 ~ /IMS_services|IMS_profilesV2|supported_networks|PCSCF_discoveryV2|SDK_Config|IMS_always_on/ {print}'
echo BB10_R2_VOICE_POLICY
dd if=/pps/services/carrier_config/radio_common/cellular_protocol_configuration bs=262144 count=1 | awk -F: '$1 ~ /voice_domain_preference_EUTRAN|ue_usage_setting|wcdma_to_lte_ps_ho_support/ {print}'
echo BB10_R2_ENGINEERING
dd if=/pps/services/escreens/config bs=262144 count=1 | awk -F: '$1 ~ /voice_domain_preference_EUTRAN_override/ {print}'
```

internet/ims trong kết quả DATA là thông tin dịch vụ, có thể kèm địa chỉ hay tài khoản; trước khi chia sẻ thì làm mờ theo mục bốn. Ở đây không đọc đối tượng UICC/SIM riêng tư, cũng không xuất tập tin danh tính IMS lúc chạy. APN, đường dẫn nạp và giá trị chính sách trong kết quả vẫn phải giữ, để tiện định vị.

## Ba, tập tin, tiến trình và nhật ký đã có

Các thao tác dưới đây chỉ xem, không chạy check/probe/enable của ims_manager, không thực thi start.sh.

```sh
echo BB10_R2_ENV
echo "$PATH"
pwd
echo BB10_R2_LOCATIONS
ls -ld /var/rootdata /var/addons /tmp/root.done
ls -l /var/addons/volte
ls -l /var/addons/volte/init
ls -l /var/addons/volte/data
echo BB10_R2_PROCESSES
/bin/pidin -p ims_manager arguments
/bin/pidin -p ims_rrm arguments
echo BB10_R2_LOG_FILES
ls -l /var/log/installer.log /var/tmp/bb10-volte /var/run/bb10_volte_stats.txt
echo BB10_R2_STATS
cat /var/run/bb10_volte_stats.txt
echo BB10_R2_MANAGER_EVENTS
grep BBE /var/log/installer.log | tail -n 160
echo BB10_R2_END
```

Nếu các thư mục trên không tồn tại mà tập tin của bạn ở vị trí khác, chỉ cần cung cấp đường dẫn gốc thực tế. Đừng tạo thư mục hay sao chép gói vào để khớp các đường dẫn này. Nhật ký không tồn tại hay lệnh không hỗ trợ cũng giữ lại lỗi. Nếu terminal chỉ lưu lỗi mà không lưu kết quả bình thường, bật ghi terminal ở phía máy tính và lưu toàn bộ phiên, đừng sắp xếp thủ công thành một bản "kết luận".

Nếu các **tập tin hiện có** dưới đây có thể tải từ điện thoại qua SFTP, chỉ tải về máy tính, và giữ nguyên quan hệ thư mục gốc:

- `/var/tmp/bb10-volte/provider.log`, `dca-enable.log`: kết quả thực thi của provider và DCA.
- Đoạn liên quan trong `/var/log/installer.log` về thao tác VoLTE lần này và trước/sau khi lỗi. Nếu ở trên đã lấy được sự kiện BBE liên quan đầy đủ, không cần gửi lại nhật ký cài đặt không liên quan.
- `/var/dca/sources/ims/services/carrier_config/ims/ims`, `ir92`: cấu hình IMS/SMS thực tế đã ghi xuống đĩa.
- `/var/dca/sources/ims/services/carrier_config/radio_common/cellular_protocol_configuration`.
- `/var/dca/sources/ims_defaults/services/carrier_config/radio_common/cellular_protocol_configuration`.
- `/var/dca/sources/omadm/services/carrier_config/radio_common/cellular_protocol_configuration`.
- `/var/dca/sources/test/services/carrier_config/radio_common/cellular_protocol_configuration`.
- `/etc/carrier/config/446.xml`, và XML nhà mạng thực tế mà kết quả DATA/DATA_SETTINGS lần này trỏ tới. Nếu nó là cùng một tập tin với XML trong gói đã gửi, chỉ cần nói rõ đường dẫn gốc trên điện thoại; nếu đã sửa, gửi bản sao hiện tại.

Mục không tồn tại hay không lưu thì ghi rõ. Đừng gửi toàn bộ runtime, toàn bộ ims-start.log, nhật ký SIP/AKA xác thực hay tập tin danh tính imsconfig lúc chạy.

## Bốn, nội dung gửi về một lần

1. Câu trả lời bằng chữ cho 6 mục trên.
2. Kết quả đầy đủ của lệnh vòng này, ghi rõ điện thoại lúc đó "dùng được/mất hiệu lực", thời gian thu thập và múi giờ, gồm cả lỗi.
3. Tập tin/nhật ký hiện có lấy được ở mục ba, cùng hồ sơ gốc đã lưu của trạng thái thành công, trạng thái thất bại (nếu có).

Trong bản sao chia sẻ trên máy tính, ẩn số điện thoại, định danh SIM/thiết bị, tài khoản mật khẩu, khóa riêng, nội dung xác thực và địa chỉ IP cá nhân; tên trường, APN, carrier ID, đường dẫn hệ thống, giá trị chính sách, trạng thái và thời gian phải giữ. Bản gốc tự giữ, không sửa tập tin trên điện thoại. Đừng gửi nội dung SMS và mã xác minh.

Vòng này chủ yếu xác nhận "gói cài đặt rốt cuộc đã thực thi những bước nào, thực tế đã nạp XML nào, sau khi rút SIM thì bước nào không khôi phục". Không cần tiếp tục thử xóa XML, viết bổ sung 446 hay flash gói lặp lại. Lệnh sửa đổi đã đối chiếu theo tài liệu QNX và kiểm tra lọc pipeline offline, vẫn chưa thử thực tế trên điện thoại của bạn; lỗi vẫn cần giữ đúng như thật.

Tham khảo cho người duy trì: [ngữ nghĩa đọc PPS của QNX](https://www.qnx.com/developers/docs/6.5.0SP1.update/com.qnx.doc.neutrino_pps/subscribe.html), [tham số dd](https://www.qnx.com/developers/docs/6.5.0SP1.update/com.qnx.doc.neutrino_utilities/d/dd.html).
