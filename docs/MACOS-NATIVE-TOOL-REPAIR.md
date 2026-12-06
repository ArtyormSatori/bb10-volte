# Sửa công cụ Mac gốc đã ghim phiên bản

Công cụ bb10mt gốc đã ghim phiên bản có thể ghi xong image đã ký, gửi chữ ký, in `Done`, yêu cầu khởi động lại bình thường, rồi thất bại với lỗi `Init: LIBUSB_ERROR_OTHER`. Trên thiết bị kiểm tra Q20, mạng USB đã trở lại và chủ máy thấy màn hình chọn ngôn ngữ. Biên nhận giai đoạn thất bại gốc vẫn là thất bại; bản sửa này không diễn giải lại nó thành flash thành công.

Trong commit upstream
[`d45b66b`](https://github.com/bb10root/bb10mt/blob/d45b66ba9594a2912dd005e3607da1d4825fb06e/ramloader.pas#L896-L923),
`TRamLoader.RebootPhone` đóng các kết nối hiện có sau khi yêu cầu khởi động lại, rồi tạo một USB context mới bên ngoài trình xử lý ngoại lệ. Việc mở kết nối mới đó là thừa. Hàm tạo của nó có thể ném lỗi sau khi điện thoại đã khởi động lại. Thay đổi tương đương về mã nguồn là:

```diff
--- a/ramloader.pas
+++ b/ramloader.pas
@@ -915,10 +915,3 @@
     SafeCloseAndFree(fBB);
   end;
-
-  fBB := TBBUSB.Create;
-  try
-    fBB.Open([1, $8001]);
-  except
-  end;
-  SafeCloseAndFree(fBB);
 end;
```

Mã nguồn upstream được cung cấp theo
[giấy phép GNU GPL phiên bản 3](https://github.com/bb10root/bb10mt/blob/d45b66ba9594a2912dd005e3607da1d4825fb06e/LICENSE).
Mã nguồn gốc và thay đổi này mô tả hàm đã sửa. Ghi công gốc vẫn thuộc về các tác giả của bb10mt.

`materials/macos-root-tools.json` ghim hash đầy đủ của file thực thi gốc, từng byte đã thay, và hash đầy đủ của file thực thi sau khi sửa. Bước chuẩn bị áp dụng các chỉnh sửa tại local lên artifact upstream đã xác minh. Không khớp thì thất bại trước khi kết quả được dùng. Bản sửa ARM64 cập nhật hash của trang đã đổi trong CodeDirectory ad-hoc hiện có; `codesign --verify --strict` đã qua trên file thực thi suy ra. Đầu vào Intel không được ký.

Thân hàm gốc và thân hàm suy ra trên ARM64 và Intel đã được mô phỏng cho cả tám tổ hợp trạng thái đối tượng loader/USB hiện có và trạng thái trả về của ngoại lệ trên mỗi kiến trúc. Cả 16 phép so sánh đều giữ nguyên trình tự gọi khởi động lại và dọn dẹp gốc và khôi phục ngăn xếp; chỉ phần đuôi tạo/mở/dọn dẹp thừa bị lược bỏ. Các lệnh gọi USB bên ngoài là stub, nên kiểm tra này không phải nghiệm thu phần cứng. Ghi image, kiểm tra chữ ký, xử lý mật khẩu và bộ phân loại thành công của giai đoạn không đổi. Kết quả trên thiết bị thật được theo dõi trong [hồ sơ nghiệm thu](SMS-ROOT-ACCEPTANCE-2026-11-01.md).
