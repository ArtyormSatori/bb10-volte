# Website BB10 VoLTE

Một website tĩnh, song ngữ. Website giải thích về công cụ; nó không thay đổi ngôn ngữ giao diện của ứng dụng desktop.

## Trang và ngôn ngữ

- Tiếng Trung: `/index.html`, `/guide.html`, `/trials.html`, `/404.html`
- Tiếng Anh: `/en/index.html`, `/en/guide.html`, `/en/trials.html`, `/en/404.html`
- Mở `/` sẽ chọn tiếng Trung hoặc tiếng Anh theo ngôn ngữ đầu tiên của trình duyệt. Ngôn ngữ trình duyệt không được hỗ trợ sẽ dùng tiếng Anh dự phòng. URL ngôn ngữ tường minh không bao giờ bị chuyển hướng tự động.
- Link chuyển ngôn ngữ giữ nguyên tham số truy vấn và section hiện tại. Chuyển đổi vẫn hoạt động ngay cả khi bộ nhớ bị chặn.
- Trang, bản tải và link ngôn ngữ vẫn dùng được khi không có JavaScript. Tùy chọn giao diện dùng local storage khi có sẵn.

Cả hai ngôn ngữ dùng chung CSS và script, nhưng mỗi ngôn ngữ có nội dung HTML đầy đủ và metadata đã bản địa hóa riêng. Giữ ID section và thuộc tính dữ liệu phát hành giống hệt nhau giữa các bản dịch. Khi thay đổi yêu cầu hay cảnh báo an toàn, hãy cập nhật cả hai phiên bản ngôn ngữ. Đừng mô tả một điện thoại, nhà mạng, gói desktop hay quy trình flash chưa kiểm tra là đã xác minh.

## Phát triển

Cần Node.js 20+ và npm.

```sh
npm ci
npm run check
npm test
npm run test:browser
npm run dev
```

`npm test` build website và kiểm tra tham chiếu tĩnh, link section, lựa chọn bản phát hành, metadata ngôn ngữ và nội dung an toàn. Kiểm tra trình duyệt dùng Microsoft Edge và kiểm tra cả hai ngôn ngữ, bố cục hẹp, tùy chọn ngôn ngữ, deep link, theme, dự phòng API ngoại tuyến và nội dung không JavaScript. Chúng khởi động bản preview riêng biệt trên cổng 4174 để máy chủ phát triển đang chạy không phục vụ mã định tuyến cũ. Ghi đè cổng đó bằng `BB10_TEST_PORT` nếu cần.

`npm run dev` phục vụ thư mục `dist` đã build tại `http://127.0.0.1:4173`; chạy lại `npm run build` sau khi sửa mã nguồn. Có thể chọn cổng cục bộ khác bằng `PORT`.

## Tiến độ theo biến thể chính xác và hướng dẫn cho tester

`src/compatibility.json` ghi lại trạng thái cho phép ở r43 và bằng chứng có ngày cho 16 hậu tố trong danh mục, bao gồm mục SQW100-2 chưa xác nhận. `tests/test_website_variant_matrix.py` so sánh cả 48 quyết định nhà mạng với chính sách desktop thực tế. `materials/compatibility-matrix.json` dùng chung phân biệt kết quả đã kiểm tra, chưa kiểm tra và đã lỗi trong lịch sử. Tất cả các loại này đều có mục kích hoạt; các điều kiện tiên quyết về Root, image gốc, SIM và khôi phục vẫn áp dụng. Cho phép kích hoạt không phải là nghiệm thu phần cứng.

`scripts/compatibility.mjs` render ma trận trang chủ tĩnh và cả hai trang thử nghiệm trong lúc build. Nó cũng tạo 16 hướng dẫn độc lập cho mỗi ngôn ngữ, cộng thêm hai bản tải TXT tổng hợp, dưới `dist/trials/`. Mỗi nút sao chép dùng cùng văn bản với bản tải của nó; không có backend hay tải lên phản hồi tự động. Hãy sửa dữ liệu nguồn/trình render, đừng sửa file `dist` đã tạo. Bảng và bản tải hoạt động được khi không có JavaScript.

Kiểm tra trình duyệt bao quát 320–3840 px, cả hai theme, việc giữ lại ghi chú bằng chứng SMS, cuộn bảng bằng bàn phím, tính tương đương sao chép/tải về, từ chối clipboard và chuyển tiếp khi không có script. Ký tự xuống dòng của clipboard trên Windows được chuẩn hóa để so sánh.

## Phát hành

Chạy `npm run build` và phát hành `dist` lên dự án Cloudflare Pages hiện có `bb10-volte`, nhánh production là `main`. Tên miền chính thức là https://bb10-volte.octoooo.com/; tên miền Pages vẫn dùng được. Output gồm cả hai ngôn ngữ, header bảo mật, sitemap và `acceptance.json` đã che bớt.

Link Windows, mã nguồn và checksum được chốt ở `v0.5.0-r65` trong HTML tĩnh và `src/site.js`. Bản tải chính dùng bucket R2 riêng `bb10-volte-releases` qua https://bb10-downloads.octoooo.com/, kèm bản thay thế trên GitHub tương ứng. Tải lên và xác minh ẩn danh mọi file và checksum trước khi triển khai bản cập nhật. GitHub API không được hạ cấp phiên bản đã tuyển chọn hay thay URL R2 tương ứng của nó. Cập nhật cả hai bản dịch, `RELEASE_TAG`, tên file và checksum cùng lúc cho các nền tảng đang bảo trì. Bảo trì macOS đã kết thúc ngày 2026-11-09 do hạn chế nhân lực: `MACOS_RELEASE_TAG` giữ ở `v0.5.0-r43`. Giữ link tĩnh, DMG, checksum từng file và lệnh xác minh của nó chốt ở r43 khi Windows tiến lên; bản phát hành mới hơn không cần chứa tài nguyên Mac. Giữ lại bản phát hành đã ký cuối cùng và mã nguồn đã đóng băng của nó.

Không có thông tin xác thực Cloudflare hay bằng chứng điện thoại gốc trong thư mục này. Build cục bộ và kiểm tra trình duyệt không phát hành website hay thiết lập tính tương thích gọi thoại trên điện thoại thật.

## Minh họa nghiệm thu

[Hình minh họa nghiệm thu nhà mạng](src/assets/carrier-acceptance.png) dùng chung giữ lại bằng chứng trước đó cho ba biến thể gốc; nó không phải danh sách mẫu máy đầy đủ của r43. Nó là hình minh họa, không phải ảnh chụp phiên kiểm tra. Các revision lịch sử chính xác vẫn còn trong `src/acceptance.json`; ma trận 16 mẫu máy có thể truy cập và link bằng chứng cho ra trạng thái cho phép hiện tại và phạm vi kiểm tra đã ghi. Ảnh mở ở kích thước đầy đủ trên màn hình nhỏ. [Hình minh họa Windows](src/assets/windows-setup.jpg) là ảnh chụp màn hình ứng dụng thật với trạng thái demo tổng hợp, không chứa mã định danh.

Được tạo bằng công cụ image_gen tích hợp. [Đặc tả chỉnh sửa](src/assets/carrier-acceptance.prompt.txt) được đính kèm. Cập nhật hình ảnh và văn bản cùng nhau nếu phạm vi nghiệm thu thay đổi.

## Cài đặt trên điện thoại đã Root

Trang chủ song ngữ dẫn tới `mobile.html`, với tuyến BAR/cài đặt hệ thống gốc là cách được khuyên. Trang di động vẫn tĩnh cho BB10 WebKit và tách riêng việc cài đặt gói gốc, cài đặt lần đầu chỉ trên điện thoại, dùng độc lập hằng ngày và nghiệm thu theo từng thiết bị. Gói Windows r64 kèm mobile 0.2.6.0. Bản tải macOS vẫn là DMG r43 đã đóng băng. `guides.html` tách tài liệu desktop và di động; `mobile-installer.html` và `mobile-manual.html` cung cấp hai lối vào cài đặt di động. Tải lên và xác minh mọi artifact ứng dụng R2 không thể thay đổi trước khi phát hành `mobile/latest.json` hay triển khai website. Giữ firmware trên các link chia sẻ Baidu Netdisk và ZSpace hiện có. Mọi hậu tố Q10, Q20, Passport và P’9983 trong danh mục đều có mục kích hoạt. Bằng chứng lịch sử vẫn gắn với từng phiên bản; bản phát hành này không có nghiệm thu điện thoại mới và không bịa công thức flash lần đầu cho phần cứng chưa xác minh.
