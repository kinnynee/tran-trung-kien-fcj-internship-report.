---
title: "Blog 3 - Amazon Cognito"
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Xác thực và phân quyền ứng dụng trên AWS với Amazon Cognito

**Bài đăng gốc:** [Xem bài viết và sơ đồ kiến trúc trên Facebook](https://www.facebook.com/photo/?fbid=2238787560388999&set=gm.2324981181600174&idorvanity=660548818043427).

Một ứng dụng Web hoặc Mobile thường cần nhiều hơn chức năng đăng ký và đăng nhập. Khi có dữ liệu riêng của từng người dùng, hệ thống phải xác định ai đang gọi API, người đó được phép làm gì và có thể truy cập những tệp nào. MFA và đăng nhập qua Google hoặc Apple cũng cần được tích hợp vào luồng xác thực.

Amazon Cognito cung cấp dịch vụ quản lý danh tính cho các nhu cầu này. Dịch vụ hỗ trợ quản lý tài khoản, phát hành token và liên kết với các nhà cung cấp danh tính. Phía ứng dụng vẫn cần cấu hình quyền, bảo vệ token và kiểm tra quyền truy cập dữ liệu trong backend.

## 1. Các thành phần trong kiến trúc

| Thành phần | Vai trò |
| --- | --- |
| Amazon Cognito User Pool | Quản lý người dùng, đăng ký, đăng nhập và MFA; phát hành ID token, access token và refresh token theo luồng xác thực được sử dụng. |
| Amazon Cognito Identity Pool | Liên kết danh tính đã xác thực với IAM role để ứng dụng nhận thông tin xác thực AWS tạm thời. |
| Amazon API Gateway | Tiếp nhận yêu cầu API và kiểm tra token bằng authorizer trước khi chuyển yêu cầu đến backend. |
| AWS Lambda | Xử lý nghiệp vụ; Lambda triggers có thể tùy chỉnh một số bước trong vòng đời xác thực của User Pool. |
| Amazon DynamoDB | Lưu hồ sơ chi tiết và dữ liệu nghiệp vụ. |
| Amazon S3 | Lưu tài liệu, hình ảnh; cho phép client truy cập trực tiếp khi được cấp quyền phù hợp. |
| AWS STS và IAM | Cung cấp thông tin xác thực tạm thời và xác định quyền truy cập tài nguyên AWS. |

AWS WAF có thể được bổ sung cho User Pool để lọc yêu cầu theo các rule đã cấu hình. WAF hỗ trợ giảm các yêu cầu không mong muốn, nhưng không thay thế MFA, chính sách mật khẩu hay kiểm soát quyền trong ứng dụng.

User Pool và Identity Pool giải quyết hai nhu cầu khác nhau. User Pool xác thực người dùng ứng dụng và phát hành token. Identity Pool cấp thông tin xác thực AWS tạm thời dựa trên danh tính; quyền thực tế phụ thuộc vào IAM role và các policy liên quan. Nếu client chỉ gọi backend qua API Gateway, ứng dụng có thể không cần Identity Pool.

## 2. Luồng hoạt động

### Đăng nhập và nhận token

Client gửi yêu cầu đăng nhập đến Cognito User Pool. Sau khi xác thực và hoàn thành MFA nếu được cấu hình, client nhận token theo luồng đăng nhập. ID token chứa thông tin danh tính; access token dùng để truy cập các tài nguyên được bảo vệ theo scope; refresh token dùng để lấy token mới khi phiên còn hợp lệ.

### Gọi API nghiệp vụ

Client gửi access token trong header `Authorization` đến API Gateway. Với REST API dùng Cognito User Pool Authorizer, cần cấu hình OAuth scope trên method để kiểm tra access token. Với HTTP API, có thể dùng JWT authorizer và cấu hình issuer, audience cùng scope phù hợp.

API Gateway xác minh token trước khi chuyển yêu cầu hợp lệ đến Lambda. Lambda xử lý nghiệp vụ và đọc hoặc ghi dữ liệu trong DynamoDB. Backend vẫn cần kiểm tra quyền ở mức dữ liệu, chẳng hạn người dùng có được phép xem đơn hàng đang yêu cầu hay không.

### Tải tệp trực tiếp lên S3

Client có thể gửi ID token của User Pool đến Identity Pool để nhận thông tin xác thực AWS tạm thời thông qua IAM role được cấu hình. AWS SDK dùng bộ thông tin này để ký yêu cầu bằng SigV4 và tải tệp trực tiếp lên S3.

Luồng này tránh chuyển nội dung tệp qua API Gateway và Lambda. Quyền truy cập phải được giới hạn trong IAM policy; việc tách dữ liệu theo prefix chỉ có tác dụng khi policy và đường dẫn object được cấu hình nhất quán.

## 3. Những điểm cần chú ý khi triển khai

### Quản lý vòng đời token

Có thể đặt thời hạn ID token và access token trong khoảng 15–60 phút tùy nhu cầu ứng dụng. Refresh token thường có thời hạn dài hơn, nhưng cần cân nhắc cách lưu trữ, thu hồi và xoay vòng token. Ứng dụng Mobile nên sử dụng cơ chế lưu trữ an toàn của hệ điều hành; ứng dụng Web cần lựa chọn cách quản lý phiên phù hợp và tránh để token bị lộ qua mã phía client hoặc log.

### Giới hạn quyền S3 theo người dùng

Không nhất thiết phải tạo một bucket riêng cho mỗi tài khoản. Có thể dùng prefix riêng và biến ngữ cảnh của Cognito Identity Pool trong IAM policy, chẳng hạn:

```text
arn:aws:s3:::my-bucket/users/${cognito-identity.amazonaws.com:sub}/*
```

Ở đây, `${cognito-identity.amazonaws.com:sub}` là Identity ID do Identity Pool cấp, không phải claim `sub` của người dùng trong User Pool. Client phải dùng đúng Identity ID để tạo đường dẫn object.

Chỉ cấp các action cần thiết, như `s3:GetObject` hoặc `s3:PutObject`, trên prefix này. Nếu cần liệt kê object, quyền `s3:ListBucket` phải được cấu hình riêng trên bucket ARN với điều kiện `s3:prefix` phù hợp. Với ứng dụng Web tải tệp trực tiếp, cần cấu hình thêm CORS cho bucket.

### Chọn authorizer phù hợp

Authorizer tích hợp sẵn giúp giảm phần mã xác minh token phải tự duy trì. Lambda authorizer phù hợp khi có yêu cầu xác thực riêng mà cơ chế tích hợp không đáp ứng. Không nên mặc định việc kiểm tra token luôn chạy tại Edge, có độ trễ dưới 2 ms hoặc toàn bộ API không phát sinh chi phí.

## 4. Giám sát và chi phí

CloudWatch hỗ trợ theo dõi các metric Cognito được cung cấp, kết hợp log của Lambda triggers và API Gateway để tìm lỗi đăng nhập hoặc lỗi xử lý API. Cần tránh ghi token, mật khẩu và thông tin nhạy cảm vào log.

Các tính năng bảo vệ trước mối đe dọa của Cognito có thể hỗ trợ phát hiện thông tin đăng nhập bị lộ hoặc dấu hiệu đăng nhập rủi ro. Khả năng sử dụng và cách tính phí phụ thuộc vào gói tính năng cùng cấu hình đang áp dụng.

Chi phí User Pool phụ thuộc vào số người dùng hoạt động hàng tháng (MAU), phương thức đăng nhập và gói dịch vụ. Không nên mặc định mọi tài khoản đều được miễn phí 50.000 MAU; cần kiểm tra điều kiện và mức Free Tier trên trang giá tại thời điểm triển khai. Identity Pool không tính phí riêng cho việc xác thực và cấp danh tính, nhưng các tài nguyên AWS được truy cập vẫn có thể phát sinh chi phí.

API Gateway, Lambda, S3, DynamoDB và CloudWatch có cơ chế tính phí riêng. AWS WAF còn tính phí theo Web ACL, rule và số yêu cầu xử lý; một số tính năng có phí bổ sung. Khi làm lab, nên đặt AWS Budgets, theo dõi Billing và xóa tài nguyên không còn sử dụng.

## 5. Tổng kết

Cognito User Pool quản lý đăng nhập và token, còn Identity Pool hỗ trợ client nhận quyền truy cập AWS tạm thời. API Gateway kiểm tra token trước khi gọi backend; Lambda xử lý nghiệp vụ và S3 lưu tệp người dùng. Để triển khai đúng, cần kiểm tra cả scope của API, quyền truy cập dữ liệu và IAM policy cho từng prefix S3.

## Tài liệu tham khảo

- [Amazon Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)
- [Amazon Cognito User Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html)
- [IAM roles và quyền trong Identity Pool](https://docs.aws.amazon.com/cognito/latest/developerguide/iam-roles.html)
- [Cognito User Pool Authorizer cho REST API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html)
- [JWT authorizer cho HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)
- [Amazon Cognito pricing](https://aws.amazon.com/cognito/pricing/)
