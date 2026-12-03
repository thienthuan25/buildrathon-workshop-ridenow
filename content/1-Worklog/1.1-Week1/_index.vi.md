---
title: "Worklog Tuần 1"
date: 2026-10-12
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:

* Họp nhóm đầu tiên, thống nhất cách làm việc chung (kênh trao đổi, repository, lịch họp) và rà lại thể lệ, lịch trình, tiêu chí đánh giá của chương trình Buildrathon.
* Brainstorm và chốt ý tưởng dự án có thể hoàn thành trong 8 tuần và tận dụng được nhiều dịch vụ AWS.
* Phác thảo phạm vi và các tính năng chính của dự án đã chọn.
* Chuẩn bị môi trường làm việc chung: tài khoản AWS của nhóm, quyền truy cập và các công cụ phát triển.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Họp nhóm đầu tiên của năm thành viên (Phương Anh, Thuận, Đào, Hào, Nhi): <br>&emsp; + Rà lại thể lệ, lịch trình 8 tuần và các mốc báo cáo <br>&emsp; + Tìm hiểu tiêu chí đánh giá sản phẩm và tài liệu cần nộp (proposal, workshop, demo) <br> - Tạo nhóm chat và thống nhất lịch họp nhóm hằng tuần. | 12/10/2026 | 12/10/2026 | |
| 3 | - Họp nhóm brainstorm ý tưởng: <br>&emsp; + Mỗi thành viên đưa ra hai, ba ý tưởng <br>&emsp; + Phân tích ưu, nhược điểm của từng ý tưởng <br> - Tham khảo các kiến trúc tham chiếu trên AWS cho ứng dụng microservices và hệ thống hướng sự kiện. | 13/10/2026 | 13/10/2026 | - [AWS Architecture Center](https://aws.amazon.com/architecture/) |
| 4 | - Chấm điểm các ý tưởng theo tiêu chí: <br>&emsp; + Có hoàn thành được trong 8 tuần không <br>&emsp; + Có áp dụng được nhiều dịch vụ AWS một cách hợp lý không <br>&emsp; + Có thể demo trực quan không <br> - Chốt ý tưởng nền tảng gọi xe và đặt tên **RideNow**. | 14/10/2026 | 14/10/2026 | |
| 5 | - Phác thảo phạm vi của RideNow: <br>&emsp; + Các vai trò người dùng: hành khách, tài xế <br>&emsp; + Luồng chính: đặt chuyến, ghép tài xế, theo dõi chuyến đi theo thời gian thực, thanh toán, thông báo <br> - Liệt kê sơ bộ các nhóm dịch vụ AWS có thể dùng: container (EKS), cơ sở dữ liệu, messaging, giám sát. | 15/10/2026 | 15/10/2026 | - [Microservices on AWS](https://docs.aws.amazon.com/whitepapers/latest/microservices-on-aws/microservices-on-aws.html) |
| 6 | - Chuẩn bị môi trường làm việc chung: <br>&emsp; + Tham gia repository chung trên GitHub <br>&emsp; + Nhận quyền truy cập vào tài khoản AWS của nhóm, cấu hình AWS CLI với profile riêng <br>&emsp; + Cài đặt các công cụ: Docker, kubectl, Java, Node.js <br> - Họp nhóm tổng kết tuần 1 và thống nhất việc cần làm ở tuần 2. | 16/10/2026 | 16/10/2026 | - [AWS CLI User Guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html) |

### Kết quả đạt được tuần 1:

* Nắm được thể lệ, lịch trình 8 tuần, các mốc báo cáo và tiêu chí đánh giá của chương trình Buildrathon.
* Thống nhất kênh trao đổi, repository chung và lịch họp hằng tuần của nhóm năm thành viên.
* Cùng nhóm chốt ý tưởng dự án **RideNow**, một nền tảng gọi xe theo kiến trúc microservices:
  * Có nhiều service giao tiếp với nhau, phù hợp để áp dụng messaging và tracing
  * Có luồng nghiệp vụ rõ ràng, dễ demo trực quan
  * Đủ quy mô để dùng nhiều dịch vụ AWS nhưng vẫn hoàn thành được trong 8 tuần
* Phác thảo được phạm vi dự án: các vai trò người dùng, các luồng chính (đặt chuyến, ghép tài xế, theo dõi thời gian thực, thanh toán, thông báo) và các nhóm dịch vụ AWS dự kiến sử dụng.
* Chuẩn bị xong môi trường làm việc: có quyền truy cập repository và tài khoản AWS của nhóm, cấu hình AWS CLI và cài đặt đủ công cụ phát triển.
