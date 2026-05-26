# Phần 1 - Phân tích logic: Tối ưu và Kiểm soát API Quản lý Kho hàng

## 1. Vai trò của HTTP Status Codes trong việc xây dựng API vững chắc (Robust API)

HTTP Status Codes (Mã trạng thái HTTP) đóng vai trò như một "ngôn ngữ chung" chuẩn mực để giao tiếp giữa Server (API) và Client (ứng dụng web, mobile, hệ thống khác). Việc sử dụng mã trạng thái chính xác mang lại những lợi ích thiết yếu cho một API vững chắc:

- **Tính rõ ràng và dễ hiểu:** Mỗi nhóm mã lỗi (2xx cho thành công, 4xx cho lỗi từ phía client, 5xx cho lỗi máy chủ) giúp client ngay lập tức hiểu được kết quả của request mà không cần phải phân tích hay parse phần body (nội dung) của response.
- **Dễ dàng tự động hóa và xử lý lỗi:** Client có thể sử dụng các interceptors hoặc bộ lọc (filters) ở tầng network để tự động bắt và xử lý lỗi (ví dụ: tự động chuyển hướng khi gặp 401 Unauthorized, hoặc hiển thị popup báo lỗi chung cho 500 Internal Server Error) mà không cần viết logic if-else phức tạp cho từng API cụ thể.
- **Tuân thủ chuẩn RESTful:** Một RESTful API đúng nghĩa phải tận dụng triệt để các tính năng của giao thức HTTP, và Status Code là một trong số đó. Điều này giúp hệ thống dễ dàng tích hợp với các công cụ giám sát (monitoring tools), proxy, hoặc cache.

## 2. Ảnh hưởng của việc trả về `null` thay vì `ResponseEntity` với `HttpStatus.NOT_FOUND`

Nếu một API GET theo ID (ví dụ `/api/items/99`) không tìm thấy dữ liệu mà trả về `null` thay vì mã lỗi `404 Not Found`, hệ thống sẽ gặp phải những vấn đề nghiêm trọng sau:

- **Mã trạng thái sai lệch (False Positive):** Khi Spring Boot trả về `null` cho một request thành công về mặt kết nối, framework thường mặc định thiết lập HTTP Status là `200 OK`. Client nhận được `200 OK` sẽ đinh ninh rằng request đã thành công và cố gắng parse một body rỗng hoặc null, dẫn đến lỗi như `NullPointerException` (trong Java/Android) hoặc `Cannot read properties of null` (trong JavaScript).
- **Phá vỡ quy tắc giao tiếp:** Client phải tự tạo ra các quy ước riêng (ví dụ: "nếu status 200 mà body rỗng thì tức là không tìm thấy") thay vì dựa vào chuẩn chung của HTTP là `404`. Điều này làm tăng độ phức tạp (coupling) giữa client và server.
- **Khó khăn cho ứng dụng quét mã/đặt hàng:** Các ứng dụng client (như máy quét mã vạch) thường dựa vào mã 404 để biết mã vạch không hợp lệ và phát ra tiếng bíp cảnh báo. Nếu trả về 200 OK + null, máy quét có thể báo thành công ảo, gây sai lệch dữ liệu kho.

Giải pháp sử dụng `ResponseEntity.status(HttpStatus.NOT_FOUND).build()` đảm bảo server giao tiếp minh bạch và chuẩn xác tình trạng "không tìm thấy dữ liệu".

## 3. Tại sao Jackson Dataformat XML là cần thiết cho Content Negotiation với XML?

Content Negotiation là cơ chế cho phép Client và Server thỏa thuận định dạng dữ liệu trả về thông qua HTTP Header `Accept` (ví dụ: `Accept: application/json` hoặc `Accept: application/xml`).

Mặc định, Spring Boot đi kèm với thư viện **Jackson JSON** để chuyển đổi (serialize/deserialize) các object Java thành JSON và ngược lại. Tuy nhiên, Spring Boot **không tự động hỗ trợ XML** một cách mặc định. 

- Để hỗ trợ XML, chúng ta phải bổ sung dependency **`jackson-dataformat-xml`**. 
- Dependency này cung cấp các công cụ cần thiết (như `XmlMapper`) để chuyển đổi các Java object thành cấu trúc XML. 
- Khi dependency này xuất hiện trong classpath, Spring Boot sẽ tự động cấu hình `HttpMessageConverter` tương ứng cho XML.
- Kết hợp với annotation `@JacksonXmlRootElement` trên model, chúng ta có thể định nghĩa tên thẻ gốc (root tag) cho chuỗi XML đầu ra, giúp cho định dạng XML trả về đúng chuẩn và client có thể đọc được một cách hoàn hảo. 
- Từ đó, chỉ với một endpoint API duy nhất, server có thể linh hoạt trả về cả JSON và XML hoàn toàn dựa vào request header của client, phục vụ tốt cho cả các hệ thống cũ (thích dùng XML) và mới (ưa chuộng JSON).
