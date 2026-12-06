# Giao diện cuộc gọi đến xuất hiện lặp lại sau khi từ chối: bản ghi kiểm tra ngoại tuyến

Mô tả nhận được ngày 2026-11-17 là: sau cuộc gọi đến, lần cúp máy đầu tiên, giao diện cuộc gọi đến xuất hiện lặp lại, sau đó nhận máy, cúp máy đều vô hiệu, chỉ khởi động lại mới khôi phục. Không có model đầy đủ, nhà mạng, phiên bản ứng dụng, cách bấm phím hay nhật ký tại chỗ tương ứng. Bản ghi này kiểm chứng hai giả thuyết mã gốc đã đề xuất; **chưa tái hiện được lỗi, nguyên nhân gốc và trạng thái sửa vẫn là chưa rõ**.

Đường cơ sở kiểm tra là logic build IMS của sản phẩm `v0.5.0-r48` và image gốc 10.3.3.3216 local. Không thể từ đó suy ra người phản hồi dùng r48, cũng không loại trừ phiên bản khác, sự kiện mạng, tiến trình thoát hay trạng thái giao diện gây ra cùng triệu chứng. Lần này không sửa bản vá nhị phân runtime, số phiên bản hay file đính kèm phát hành, không kết nối điện thoại thử nghiệm.

## Hai đường đã kiểm chứng

1. **Cuộc gọi đến bình thường không bị bỏ qua bước từ chối vì vị từ trạng thái.** Bảng nhảy tên trạng thái `0x16b3aa` của `ims_rrm` trả về `-1=null`, `0=early`, `1=completed`, `2=confirmed`, `3=cancelling`, `4=terminated`. `0x16b30a` phán đoán `early`. Điểm gọi khởi tạo cuộc gọi đến truyền hướng `1` và trạng thái ban đầu `0`, chỉ cuộc gọi đi mới truyền trạng thái ban đầu `-1`. Sau khi thực thi lệnh gốc `MediaDialog::reject`, trạng thái early của cuộc gọi đến trong trạng thái SDP đã bao phủ sẽ tới lệnh từ chối của UA, và truyền 486／603. Bản vá vị từ đề xuất trước đó do nhầm null với early là không có căn cứ.
2. **Bỏ qua thông báo lý do chi tiết không đồng nghĩa mất thông báo trạng thái kết thúc.** Trong fixture chèn trạng thái busy phái sinh `2`, không còn busy call ID sót lại, cuộc gọi đến hoặc dialog đã gỡ sẽ đi qua bước nhảy `0xd4af6`; đoạn sau vẫn qua `0xd5276` gọi `0xcc2c4`, yêu cầu gửi thông điệp `0xa01`, trong đó `0xa02` là call ID mô phỏng, `0xa03=0` là trạng thái kết thúc. Cuộc gọi đi busy thì giữ lại một thông báo lý do chi tiết `0xa03` khác và đường ngắt kết nối trì hoãn. Bản vá nhảy ép buộc đề xuất trước đó chỉ vì kiểm tra đoạn nhánh đầu là không có căn cứ.

Các kết luận này áp dụng cho các đường và trạng thái tiền đề trên. Mục kiểm tra thứ hai bắt đầu từ đoạn cuối của quá trình xử lý trạng thái đã phái sinh, chưa kiểm chứng phản hồi SIP thực tế tạo trạng thái như thế nào, cũng chưa chứng minh qct, dịch vụ di động và giao diện cuộc gọi đến nhất định nhận và xử lý đúng thông báo.

## Kiểm chứng có thể lặp lại

[Kiểm tra hồi quy gốc](../tests/test_call_rejection.py) bao phủ tên trạng thái, tham số khởi tạo cuộc gọi đến, từ chối 486／603, bảo vệ trạng thái kết thúc, thông báo đoạn sau cho cuộc gọi đến busy／thiếu dialog, và đường busy của cuộc gọi đi. Kiểm tra chạy trên image gốc, IMS chung hiện tại và IMS Telecom với bốn địa chỉ nạp, và dùng vị từ lỗi chỉ tồn tại trong mô phỏng làm đối chứng ngược.

Cần image `ims_rrm` gốc cố định lấy được hợp pháp ở local và phụ thuộc tùy chọn Unicorn. Có thể chỉ định image qua biến môi trường `BB10_STOCK_IMS_RRM`; khi thiếu image hoặc Unicorn thì kiểm tra gốc sẽ bỏ qua, không được coi bỏ qua là đạt. Kho không chứa image gốc.

```text
python -m unittest discover -s tests -p "test_call_rejection*.py" -v
python -m unittest discover -s tests -p "test_mt_call_signaling.py" -v
```

SHA-256 của IMS gốc cố định là `043d38b0f08cf6a9696ef405f3976679e32ff9ad943ec35294c3d3da69a12b67`. SHA-256 của image qct dùng khi kiểm tra chuỗi nhật ký là `71835f701affcb9254eadb4ee299e8f7d07547543b3e0f61519456b8241dcb3b`.

Mô phỏng thực thi nhánh ARM thật, nhưng thay quyền sở hữu C++, nhật ký, mutex, truy vấn dialog, tuần tự hóa TLV và interface truyền tải bằng fixture. Nó không khởi động tiến trình QNX hay hoàn tất cuộc gọi của nhà mạng, không được dùng làm nghiệm thu âm thanh, giao diện từ chối hay độ ổn định máy thật.

## Phân tích khử nhạy cảm nhật ký hiện có

[Công cụ phân tích ngoại tuyến](../tools/analyze_call_rejection.py) chỉ xử lý văn bản đã có, xuất số lượng sự kiện cố định, mã trạng thái SIP hợp lệ và giới hạn bằng chứng. Nó không kết nối điện thoại, cũng không xuất dòng gốc, số điện thoại, mã định danh cuộc gọi, mã định danh thiết bị hay đường dẫn local. Nhật ký gốc nên giữ trong thư mục riêng.

```text
python tools/analyze_call_rejection.py --input private/call.log --output private/call-summary.json
```

Công cụ từ chối ghi đè đầu vào và đầu ra đã có, đọc tối đa 8 Mi ký tự, 100000 dòng, mỗi dòng tối đa 16384 ký tự; chạm giới hạn sẽ đánh dấu `input.truncated=true`. `root_cause` luôn là `not_determined`, `call_acceptance` luôn là `not_assessed`. Sự kiện của các cuộc gọi khác nhau chưa liên kết, nhật ký có thể không đầy đủ, thiếu một sự kiện không có nghĩa sự kiện đó không xảy ra; số lượng và mã trạng thái không chứng minh tính xác thực của nhật ký tại chỗ hay hiệu quả sửa chữa.

Về sau nếu lấy được điều kiện tái hiện hay nhật ký lúc lỗi, nên định vị từng đoạn dọc theo lệnh từ chối, giá trị trả về khi IMS từ chối, callback kết thúc, thông báo ngắt kết nối qct và dọn dẹp giao diện. Hiện không nên áp dụng hai bản vá nhị phân chưa chứng thực trên, cũng không nên ghi bản ghi này thành kết quả nghiệm thu đã đạt của model／nhà mạng.
