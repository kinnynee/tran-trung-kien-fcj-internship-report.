---
title: "Blog 2 - AWS CloudFormation"
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Tự động hóa triển khai hạ tầng với AWS CloudFormation: Có thực sự cần thiết khi đã có AWS Console?

**Bài đăng gốc:** [Xem bài viết trên Facebook](https://www.facebook.com/share/p/1E9qifHNmv/).

Khi tìm hiểu về AWS, mình có một thắc mắc: AWS Console đã cho phép tạo và cấu hình tài nguyên khá trực quan, vậy tại sao vẫn cần học thêm Infrastructure as Code (IaC)?

Với một vài tài nguyên, thao tác trực tiếp trên Console có vẻ đơn giản hơn nhiều so với việc viết file YAML.

Nhưng nếu một nhóm có nhiều thành viên cùng triển khai môi trường AWS thì sao? Làm thế nào để đảm bảo mọi người tạo tài nguyên với cùng một cấu hình?

Đây là bài toán mình muốn tìm hiểu thông qua AWS CloudFormation.

## 1. AWS CloudFormation giải quyết vấn đề gì?

Giả sử một nhóm phát triển cần tạo Amazon S3 bucket để lưu trữ dữ liệu.

Một người có thể bật Block Public Access, người khác quên cấu hình encryption hoặc đặt tags không thống nhất. Khi cần tạo lại môi trường, nhóm phải nhớ những thiết lập đã thực hiện trước đó.

AWS CloudFormation cho phép mô tả tài nguyên bằng một template YAML hoặc JSON.

Thay vì cấu hình từng tài nguyên trên Console, chúng ta khai báo những gì cần tạo, còn CloudFormation sử dụng API của các dịch vụ AWS để triển khai theo template.

Tập hợp tài nguyên được CloudFormation quản lý gọi là **Stack**.

Một lợi ích của cách tiếp cận này là template có thể được lưu trên Git. Khi cần thay đổi cấu hình, các thành viên có thể xem lại nội dung trước khi triển khai.

## 2. CloudFormation hoạt động như thế nào?

Ví dụ với một S3 bucket riêng tư, template có thể khai báo:

- `AWS::S3::Bucket`: Tài nguyên cần tạo.
- `PublicAccessBlockConfiguration`: Cấu hình chặn truy cập công khai.
- `BucketEncryption`: Cấu hình mã hóa dữ liệu lưu trữ.
- `Outputs`: Trả về tên bucket và ARN sau khi triển khai.

Khi gửi yêu cầu tạo Stack, CloudFormation sẽ xử lý template và gọi API tương ứng để tạo tài nguyên.

Quá trình này được ghi nhận trong **Stack Events**.

Nếu triển khai thành công, trạng thái Stack có thể chuyển sang `CREATE_COMPLETE`. Nếu có lỗi, người quản trị có thể xem Events để xác định nguyên nhân.

Khi cập nhật template, CloudFormation còn hỗ trợ **Change Sets** để xem trước những thay đổi dự kiến trước khi thực thi.

Tuy nhiên, Change Set không đảm bảo việc cập nhật sẽ thành công. Một số thay đổi cũng có thể khiến tài nguyên phải được thay thế.

## 3. Ví dụ thực hành với Amazon S3

Mình xây dựng một bài lab minh họa việc quản lý S3 bucket bằng CloudFormation, sử dụng Region `ap-southeast-1` (Singapore).

![Sơ đồ triển khai S3 bằng AWS CloudFormation qua CLI hoặc Console, với quyền IAM và kết quả Stack Events, Resources, Outputs.](/images/3-BlogsPosted/cloudformation-s3.jpg)

*Thiết kế đề xuất và luồng điều khiển triển khai; không phải bằng chứng triển khai thực tế.*

Quy trình dự kiến gồm:

1. Viết template YAML khai báo một S3 bucket riêng tư.
2. Kiểm tra template bằng AWS CLI.
3. Tạo CloudFormation Stack.
4. Theo dõi Stack Events và kiểm tra cấu hình S3.
5. Thay đổi một tag, tạo Change Set và xem ảnh hưởng trước khi cập nhật.
6. Xóa Stack và kiểm tra tài nguyên còn lại.

Trong ví dụ này, S3 bucket được cấu hình Block Public Access và SSE-S3. Template không chỉ định tên bucket cố định để AWS tự tạo tên phù hợp.

## 4. Có phải cứ dùng CloudFormation là tốt hơn?

CloudFormation phù hợp khi cần quản lý cấu hình có thể tái sử dụng, theo dõi thay đổi hoặc triển khai hạ tầng theo quy trình nhóm.

Tuy nhiên, vẫn có những điểm cần chú ý.

Trước tiên là **IAM permissions**. CloudFormation cần đủ quyền để tạo hoặc thay đổi tài nguyên được khai báo. Việc template hợp lệ không có nghĩa quá trình triển khai chắc chắn thành công.

Tiếp theo là **quản lý vòng đời tài nguyên**. Ví dụ, nếu S3 bucket vẫn chứa object, CloudFormation có thể không xóa được bucket khi xóa Stack.

Ngoài ra, việc chỉnh sửa tài nguyên trực tiếp trên Console có thể khiến cấu hình thực tế khác với template, dẫn đến **configuration drift**.

Về chi phí, các tài nguyên được CloudFormation tạo ra vẫn chịu mức phí AWS tương ứng. Xóa Stack cũng cần được kiểm tra để tránh bỏ sót tài nguyên hoặc dữ liệu không còn sử dụng.

## Điều mình rút ra

Điểm mình thấy đáng học ở CloudFormation là cách đưa cấu hình hạ tầng vào một tệp có thể quản lý và kiểm tra.

Với project cá nhân nhỏ, AWS Console vẫn là công cụ hữu ích để làm quen dịch vụ. Nhưng khi cần triển khai lặp lại hoặc làm việc theo nhóm, Infrastructure as Code giúp việc quản lý cấu hình có hệ thống hơn.

Mình đang tìm hiểu CloudFormation thông qua một bài lab đơn giản với Amazon S3 trước khi áp dụng cho kiến trúc có nhiều dịch vụ hơn.

Mọi người khi làm project AWS thường tạo tài nguyên trực tiếp trên Console hay sử dụng CloudFormation, Terraform hoặc AWS CDK?

## Tài liệu tham khảo

- [AWS CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [Managing CloudFormation Stacks](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacks.html)
- [CloudFormation Change Sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html)
- [AWS::S3::Bucket](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3-bucket.html)
- [CloudFormation DeletionPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html)

\#AWS #CloudFormation #InfrastructureAsCode #DevOps #AmazonS3 #FCAJ

