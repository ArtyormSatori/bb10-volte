# Kiểm tra cô lập controller gốc

Bài kiểm tra này biên dịch controller dùng trong thực tế với Qt rồi chạy vòng lặp sự kiện thật, xử lý tiến trình và cài đặt của nó. Nó kiểm tra khởi động lạnh, quan sát đã lưu trong bộ nhớ đệm, thao tác đang chờ, lỗi yêu cầu và đối chiếu xác nhận cuộc gọi. Nó cũng kiểm tra chuyển đổi chế độ rảnh màn hình nền trước/nền sau bằng cửa sổ Cascades giả. Nó không vẽ control Cascades hay thay thế việc nghiệm thu trên QNX và thiết bị vật lý.

Build image dùng một lần từ thư mục này, rồi chạy nó với kho này được mount chỉ đọc tại `/work` và hệ thống file tạm có thể thực thi:

```sh
docker build -t bb10-controller-qt-harness tests/native_controller
docker run --rm --network none --cap-drop ALL --security-opt no-new-privileges \
  --read-only --tmpfs /tmp:rw,exec,nosuid,nodev,size=128m --user 65534:65534 \
  --mount type=bind,source="$PWD",target=/work,readonly -w /tmp \
  --mount type=bind,source="$PWD/tests/native_controller/fake-root.sh",target=/bin/__root,readonly \
  --entrypoint sh bb10-controller-qt-harness /work/tests/native_controller/run.sh
```

Image cài một `/bin/__root` giả trơ chỉ bên trong container dùng một lần. Không bao giờ cài file giả đó trên host hay điện thoại. Image bắt đầu từ base image đã chốt, trong khi kho gói Debian của nó không phải snapshot đã chốt. Mount helper tường minh giữ bài kiểm tra đồng bộ với checkout ngay cả khi image cục bộ hiện có được build bằng helper giả cũ hơn.

Bài kiểm tra tiến trình riêng sau đây dùng khóa job và bản ghi quản lý thật với các file `/tmp` dùng một lần. Nó cần UID 0 bên trong container đã cô lập vì khóa quản lý trong thực tế kiểm tra chủ sở hữu của nó:

```sh
docker run --rm --network none --cap-drop ALL --security-opt no-new-privileges \
  --read-only --tmpfs /tmp:rw,exec,nosuid,nodev,size=64m \
  --mount type=bind,source="$PWD",target=/work,readonly \
  --entrypoint python3 bb10-controller-qt-harness \
  /work/tests/native_controller/context_race.py --after
```

Chạy `tests/native_controller/job_observation_race.py` trong cùng container UID 0 đó để kiểm tra quan sát job đã hoàn tất và chuyển đổi khi khởi động lại với một lần submit đồng thời, dùng khóa job POSIX thật và journal tạm.
