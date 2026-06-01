1. Sự khác biệt giữa CSRF trong Web truyền thống và REST API
   A. Ứng dụng Web truyền thống (Session-Based)

Ứng dụng web truyền thống hoạt động theo cơ chế:

User đăng nhập
Server tạo session
Session ID được lưu trong cookie
Trình duyệt tự động gửi cookie ở mọi request

Ví dụ:

Cookie: JSESSIONID=abc123
Vấn đề CSRF xảy ra như thế nào?

Giả sử user đã đăng nhập vào:

https://bank.com

Sau đó user truy cập website độc hại:

<form action="https://bank.com/transfer" method="POST">
    <input type="hidden" name="money" value="10000">
</form>

<script>
    document.forms[0].submit();
</script>

Trình duyệt sẽ tự động gửi cookie session của bank.com kèm request.

=> Server tưởng đây là request hợp lệ từ user thật.

Đó chính là CSRF (Cross Site Request Forgery).

Cách Spring Security chống CSRF cho Web

Spring Security tạo CSRF token:

_csrf=xyz789

Form hợp lệ phải gửi token này:

<input type="hidden" name="_csrf" value="xyz789">

Nếu token sai hoặc thiếu:

403 Forbidden
B. REST API Stateless / Token-Based

REST API hiện đại thường:

Không dùng session
Không dùng cookie tự động
Dùng JWT/Bearer Token
Client tự gửi token qua header

Ví dụ:

Authorization: Bearer eyJhbGciOi...

Token KHÔNG được browser tự động gửi.

Kẻ tấn công không thể ép trình duyệt gửi Authorization header tùy ý.

=> REST API token-based gần như miễn nhiễm với CSRF truyền thống.

2. Vì sao không được tắt CSRF một cách mù quáng?

Nếu bạn disable CSRF cho ứng dụng web session-based:

http.csrf(csrf -> csrf.disable());

thì toàn bộ form POST/PUT/DELETE sẽ không còn lớp bảo vệ chống giả mạo request.

Hậu quả:

Chuyển tiền trái phép
Đổi mật khẩu
Xóa dữ liệu
Thực hiện hành động với quyền user mà không cần biết password

Đây là lỗ hổng bảo mật cực kỳ nghiêm trọng.
