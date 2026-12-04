---
title: "Worklog Tuần 8"
date: 2026-11-30
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Hoàn thành module **5.12 Tracing với X-Ray** bằng tiếng Việt và tiếng Anh, kể cả phần sử dụng X-Ray trên console và xử lý sự cố.
* Chỉnh sửa module 5.7 theo góp ý của nhóm, hợp nhất phần workshop của mình vào nhánh chính và xử lý xung đột.
* Fork workshop của nhóm thành trang cá nhân `buildrathon-workshop-ridenow` và deploy lên GitHub Pages.
* Viết worklog 8 tuần bằng tiếng Việt và tiếng Anh.
* Kiểm thử end-to-end lần cuối, dọn dẹp tài nguyên AWS và tổng kết project cùng nhóm.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Viết Phần B của module 5.12 - Sử dụng X-Ray trên console: <br>&emsp; + Đọc service map, trace list và timeline của một trace <br>&emsp; + Lọc trace bằng filter expression, tạo X-Ray group <br>&emsp; + Theo dõi luồng thanh toán qua SNS và SQS <br>&emsp; + Mô phỏng lỗi bằng cách tắt payment-service <br>&emsp; + Tìm log của một trace trên CloudWatch Logs <br> - Viết phần "Giá trị cần ghi lại", "Kiểm tra kết quả" và "Xử lý sự cố". <br> - Chụp ảnh màn hình và đặt tên ảnh theo tiền tố `5.12`. | 30/11/2026 | 30/11/2026 | - [X-Ray service map](https://docs.aws.amazon.com/xray/latest/devguide/xray-console-servicemap.html) <br> - [X-Ray groups](https://docs.aws.amazon.com/xray/latest/devguide/xray-console-groups.html) |
| 3 | - Dịch module 5.12 sang tiếng Anh, giữ nguyên cấu trúc và ảnh. <br> - Chỉnh sửa module 5.7 theo góp ý review của nhóm. <br> - Hợp nhất nhánh `workshop/x-ray` với `main`: <br>&emsp; + Pull `main` về và xử lý xung đột ở module 5.8 EKS và 5.13 Cleanup <br>&emsp; + Mở pull request và merge vào nhánh chính | 01/12/2026 | 01/12/2026 | |
| 4 | - Fork workshop của nhóm thành repository `buildrathon-workshop-ridenow`: <br>&emsp; + Đổi `baseURL` và toàn bộ đường dẫn ảnh theo tên repository mới <br>&emsp; + Bật GitHub Pages với nguồn GitHub Actions, workflow build Hugo và deploy <br>&emsp; + Cập nhật thông tin cá nhân trên trang | 02/12/2026 | 02/12/2026 | |
| 5 | - Sửa lỗi build Hugo: theme cũ dùng `.Site.Languages` và `.Site.Data` đã bị xóa ở Hugo mới, ghi đè `layouts/partials/menu.html` và `layouts/404.html` trong project thay vì sửa theme. <br> - Viết phần tổng quan worklog 8 tuần và worklog tuần 1 bằng tiếng Việt và tiếng Anh. | 03/12/2026 | 03/12/2026 | |
| 6 | - Viết worklog tuần 2 đến tuần 8 bằng tiếng Việt và tiếng Anh. <br> - **Thực hành:** <br>&emsp; + Kiểm thử end-to-end lần cuối: đặt chuyến, hoàn thành chuyến, kiểm tra sự kiện qua SNS/SQS và trace trên X-Ray <br>&emsp; + Dọn dẹp tài nguyên AWS theo module 5.13 Cleanup <br> - Họp nhóm tổng kết project. | 04/12/2026 | 04/12/2026 | |

### Kết quả đạt được tuần 8:

* Hoàn thành module **5.12 Tracing với X-Ray** bằng cả tiếng Việt và tiếng Anh:
  * Phần A: triển khai IAM policy, IAM role, ADOT Collector và tìm trace đầu tiên
  * Phần B: đọc service map, trace list, timeline, lọc trace, tạo group, theo dõi luồng SNS/SQS, mô phỏng lỗi và tìm log theo trace
  * Có phần kiểm tra kết quả và xử lý sự cố cho các lỗi thường gặp
* Chỉnh sửa xong module 5.7 theo góp ý và hợp nhất thành công phần workshop của mình vào nhánh chính sau khi xử lý xung đột.
* Deploy thành công trang workshop cá nhân lên GitHub Pages tại `https://thienthuan25.github.io/buildrathon-workshop-ridenow/`, tự động build mỗi khi push lên `main`.
* Sửa được lỗi build do theme không tương thích với Hugo mới mà không cần sửa trực tiếp vào theme.
* Hoàn thành worklog 8 tuần bằng cả tiếng Việt và tiếng Anh.
* Kiểm thử end-to-end lần cuối thành công và dọn dẹp toàn bộ tài nguyên AWS để không phát sinh chi phí.
* Cùng nhóm tổng kết project RideNow. Qua project, mình nắm vững cách xây dựng hệ thống hướng sự kiện với SNS/SQS và cách quan sát hệ thống microservices bằng distributed tracing với OpenTelemetry và AWS X-Ray.
