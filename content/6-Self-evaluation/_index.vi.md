---
title: "Tự đánh giá"
date: 2026-11-26
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Tham gia chương trình First Cloud AI Journey (FCAJ) - Workforce Bootcamp tại Công ty TNHH Amazon Web Services Viet Nam từ ngày 21/09/2026, với thời gian thực tập dự kiến đến 21/12/2026.

Trong những tuần đầu, tập trung tìm hiểu AWS CLI, EC2, Systems Manager, VPC, IAM và S3. Sau đó, chuyển sang học về API Gateway gọi Lambda, cách chọn RDS hoặc DynamoDB, CloudWatch và Infrastructure as Code. Qua việc đọc tài liệu và ghi nhật ký, đã hiểu rõ hơn mỗi dịch vụ dùng để làm gì và cần xem những cấu hình nào khi ghép chúng vào một ứng dụng.

Qua ba sự kiện ngày 26/09, 29/09 và 08/10, có thêm hướng tìm hiểu về AI Agent, dữ liệu và vận hành ứng dụng. Đã viết bài thu hoạch và lưu ảnh tham dự. Những nội dung trong các phiên workshop được ghi lại để học tiếp; chưa hoàn thành tất cả bài thực hành được giới thiệu tại sự kiện.

### Tự đánh giá theo tiêu chí

Dưới đây là mức tự đánh giá trong giai đoạn hiện tại.

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| --- | --- | --- | :---: | :---: | :---: |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Hiểu biết về ngành, áp dụng kiến thức vào thực tế, kỹ năng sử dụng công cụ, chất lượng công việc | ✅ | ☐ | ☐ |
| 2 | **Khả năng học hỏi** | Tiếp thu kiến thức mới, học hỏi nhanh | ✅ | ☐ | ☐ |
| 3 | **Chủ động** | Tự tìm hiểu, nhận nhiệm vụ không chờ chỉ dẫn | ☐ | ✅ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Hoàn thành công việc đúng hạn, đảm bảo chất lượng | ☐ | ✅ | ☐ |
| 5 | **Kỷ luật** | Tuân thủ giờ giấc, nội quy, quy trình làm việc | ☐ | ✅ | ☐ |
| 6 | **Tính cầu tiến** | Sẵn sàng nhận feedback và cải thiện bản thân | ✅ | ☐ | ☐ |
| 7 | **Giao tiếp** | Trình bày ý tưởng, báo cáo công việc rõ ràng | ☐ | ✅ | ☐ |
| 8 | **Hợp tác nhóm** | Làm việc hiệu quả với đồng nghiệp, tham gia nhóm | ☐ | ✅ | ☐ |
| 9 | **Ứng xử chuyên nghiệp** | Tôn trọng đồng nghiệp, đối tác, môi trường làm việc | ✅ | ☐ | ☐ |
| 10 | **Tư duy giải quyết vấn đề** | Nhận diện vấn đề, đề xuất giải pháp, sáng tạo | ☐ | ✅ | ☐ |
| 11 | **Đóng góp vào dự án/tổ chức** | Hiệu quả công việc, sáng kiến cải tiến, ghi nhận từ team | ☐ | ✅ | ☐ |
| 12 | **Tổng thể** | Đánh giá chung về toàn bộ quá trình thực tập | ✅ | ☐ | ☐ |

### Điểm mạnh

- Duy trì việc đọc tài liệu AWS và ghi lại nội dung theo tuần. Khi học CloudWatch hay IaC, đã biết đặt câu hỏi cụ thể hơn về log, cấu hình và cách kiểm tra kết quả.
- Có thể so sánh các lựa chọn dịch vụ ở mức nền tảng, chẳng hạn EC2 với serverless hoặc RDS với DynamoDB, dựa trên yêu cầu ứng dụng.
- Ghi lại bài học sau các sự kiện và liên hệ với việc đang học. Các chủ đề về dữ liệu, quyền truy cập và test case là cơ sở để chuẩn bị bài thực hành tiếp theo.

### Cần cải thiện

Cần dành thêm thời gian thực hành để tự triển khai và kiểm tra một ứng dụng đầy đủ. Phần lớn kết quả hiện tại vẫn là ghi chép, phân tích và phác thảo cấu hình. Với bài CloudFormation, đã có quy trình lab dự kiến nhưng chưa có kết quả xác nhận stack chạy thành công.

Việc cập nhật nhật ký cũng cần đều hơn. Ngày thực hiện một số việc ở tuần 4–7 và các nhiệm vụ workshop theo ngày vẫn cần đối chiếu. Cần ghi kết quả ngay sau buổi thực hành, kèm cấu hình, ảnh và lỗi gặp phải, thay vì để đến lúc tổng hợp báo cáo mới rà lại.

Khi trao đổi kỹ thuật, cần luyện cách trình bày ngắn gọn hơn: đang làm gì, kết quả mong đợi là gì và vướng ở bước nào. Trong phần việc nhóm, cần ghi rõ việc trực tiếp thực hiện, phần được hỗ trợ và phần còn chờ kiểm tra để có căn cứ cho đánh giá đóng góp cá nhân.

### Bài học kinh nghiệm

Qua bài mô phỏng IAM, đã phân biệt được Allow, Implicit Deny và Explicit Deny. Khi một thao tác bị từ chối, cần xem cả Action, Resource và các statement Deny. Ảnh ca 5 vẫn cần bổ sung. Kết quả từ Policy Simulator chỉ phản ánh logic đã nhập, chưa chứng minh truy cập thành công một bucket S3 thật.

Qua CloudWatch và các nội dung về AI Agent tại sự kiện, đã chú ý hơn đến cách tìm nguyên nhân khi hệ thống hoạt động sai. Cần biết xem log ở đâu và viết trước những trường hợp muốn kiểm tra. Một lần demo chạy được chưa cho biết ứng dụng sẽ xử lý thế nào khi dữ liệu thiếu, yêu cầu bị lặp hoặc người dùng không đủ quyền.

Khi chuẩn bị FLASHRUSH, cần tách rõ từng loại kết quả. Ảnh cấu hình cho biết trạng thái của một thành phần; để đánh giá cả luồng đặt hàng, còn cần kết quả kiểm thử tương ứng. Thói quen này giúp việc ghi báo cáo sát với phần đã làm và xác định được những việc còn thiếu.

### Định hướng phát triển

Mục tiêu nghề nghiệp là trở thành DevOps Engineer. Để chuẩn bị cho công việc này, cần tiếp tục củng cố kiến thức về AWS và hạ tầng Cloud, đồng thời rèn luyện kỹ năng giao tiếp, làm việc nhóm và quản lý thời gian.

Hướng thực hành tiếp theo tập trung vào tự động hóa, xây dựng quy trình CI/CD và quản lý hạ tầng bằng Infrastructure as Code. Bên cạnh việc triển khai ứng dụng, cần tích lũy kinh nghiệm về monitoring và Cloud security để biết cách theo dõi hệ thống, phát hiện lỗi và kiểm soát quyền truy cập khi vận hành.
