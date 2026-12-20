# SRS – Module Đăng nhập (Login)

| Mục | Nội dung |
|---|---|
| Hệ thống | ANHTESTER Courses LMS – https://anhtester.com |
| Module | Đăng nhập tài khoản |
| URL | https://anhtester.com/login |
| Phiên bản | 1.0 (draft) |
| Ngày | 2026-12-20 |
| Nguồn | Khảo sát giao diện trang đăng nhập (reverse-engineering từ UI/DOM). Hành vi sau submit **chưa được xác minh** – xem mục 9 |

---

## 1. Giới thiệu

### 1.1 Mục đích
Mô tả yêu cầu chức năng và phi chức năng của module Đăng nhập, làm cơ sở cho thiết kế test case và kiểm thử.

### 1.2 Phạm vi
Bao gồm: đăng nhập bằng Email/Mật khẩu, ghi nhớ đăng nhập, hiện/ẩn mật khẩu, reCAPTCHA, đăng nhập qua Google/GitHub, liên kết Quên mật khẩu, Đăng ký, Về trang chủ.
Không bao gồm: chi tiết luồng Đăng ký, Quên mật khẩu, trang sau đăng nhập.

### 1.3 Thuật ngữ
| Từ | Nghĩa |
|---|---|
| LMS | Learning Management System |
| SSO/OAuth | Đăng nhập qua nhà cung cấp bên thứ ba (Google, GitHub) |
| CSRF | Cross-Site Request Forgery |

### 1.4 Đối tượng người dùng
Học viên và quản trị viên có tài khoản trên hệ thống; khách chưa có tài khoản (được dẫn sang Đăng ký).

---

## 2. Mô tả tổng quan

- Trang chia 2 vùng: vùng giới thiệu ("Welcome to ANHTESTER Courses. LMS – Nền tảng học Test Automation chuyên nghiệp, ứng dụng AI trong Testing.") và vùng form "Đăng nhập tài khoản".
- Form gửi `POST https://anhtester.com/custom-login`, có token CSRF ẩn (`_token`, dấu hiệu framework Laravel).
- Ràng buộc: người dùng cần kết nối Internet và trình duyệt bật JavaScript (reCAPTCHA).

---

## 3. Các thành phần giao diện

| # | Thành phần | Loại | Name/Thuộc tính quan sát được | Bắt buộc |
|---|---|---|---|---|
| 1 | Logo, liên kết "Về trang chủ" | Link | → `/index` | – |
| 2 | Email | input type=email | name=`email`, required, không có placeholder, không giới hạn độ dài ở client | Có |
| 3 | Mật khẩu | input type=password | name=`password`, required, không placeholder | Có |
| 4 | Nút "Hiện mật khẩu" | button (type=button) | Chuyển hiển thị mật khẩu | – |
| 5 | Ghi nhớ đăng nhập | checkbox | name=`remember`, mặc định không chọn | Không |
| 6 | Quên mật khẩu? | Link | → `/forgot-password` | – |
| 7 | reCAPTCHA | Widget Google | Có sitekey, nằm trước nút Đăng nhập | Có (suy luận) |
| 8 | Đăng nhập | button submit | POST `/custom-login` | – |
| 9 | Đăng nhập Google | Link | → `/auth/google/redirect` | – |
| 10 | Đăng nhập GitHub | Link | → `/auth/github/redirect` | – |
| 11 | Đăng ký | Link | → `/register` | – |

---

## 4. Yêu cầu chức năng

### FR-LOGIN-01 – Đăng nhập bằng Email và Mật khẩu
- Người dùng nhập Email + Mật khẩu hợp lệ, hoàn thành reCAPTCHA, bấm **Đăng nhập**.
- Hệ thống xác thực; thành công → tạo phiên và chuyển tới trang sau đăng nhập; thất bại → ở lại trang login và hiển thị thông báo lỗi.
- Ưu tiên: Cao.

### FR-LOGIN-02 – Kiểm tra dữ liệu đầu vào (client-side)
- Email và Mật khẩu để trống → trình duyệt chặn submit, báo trường bắt buộc (thuộc tính `required`).
- Email sai định dạng (không có `@`, v.v.) → trình duyệt chặn submit (type=email).
- Ưu tiên: Cao.

### FR-LOGIN-03 – Hiện/ẩn mật khẩu
- Mặc định mật khẩu bị che. Bấm "Hiện mật khẩu" → hiển thị rõ; bấm lại → che lại. Không làm mất nội dung đã nhập, không submit form.
- Ưu tiên: Trung bình.

### FR-LOGIN-04 – Ghi nhớ đăng nhập
- Checkbox mặc định không chọn. Khi chọn, gửi `remember` lên server và phiên được duy trì lâu hơn (theo cấu hình server).
- Ưu tiên: Trung bình.

### FR-LOGIN-05 – reCAPTCHA
- Hiển thị widget reCAPTCHA trên form. Chưa vượt reCAPTCHA thì không đăng nhập được (hành vi cụ thể cần xác nhận – xem mục 9).
- Ưu tiên: Cao.

### FR-LOGIN-06 – Đăng nhập qua Google / GitHub
- Bấm Google/GitHub → chuyển hướng tới trang OAuth của nhà cung cấp; sau khi đồng ý, quay lại hệ thống và đăng nhập; từ chối/hủy → quay lại trang login.
- Ưu tiên: Trung bình.

### FR-LOGIN-07 – Điều hướng
- "Quên mật khẩu?" → `/forgot-password`; "Đăng ký" → `/register`; "Về trang chủ" → `/index`.
- Ưu tiên: Thấp.

### FR-LOGIN-08 – Thông báo lỗi
- Sai thông tin đăng nhập: thông báo chung, không tiết lộ email có tồn tại hay không (khuyến nghị).
- Lỗi reCAPTCHA, lỗi hệ thống/mạng: có thông báo rõ ràng và giữ nguyên email đã nhập (khuyến nghị).
- Ưu tiên: Cao.

---

## 5. Quy tắc nghiệp vụ

| ID | Quy tắc |
|---|---|
| BR-01 | Email dùng làm định danh đăng nhập. |
| BR-02 | Mật khẩu hiển thị dạng che theo mặc định. |
| BR-03 | Cần vượt reCAPTCHA trước khi gửi xác thực. |
| BR-04 | Mỗi lần submit phải kèm token CSRF hợp lệ. |
| BR-05 | Người dùng đã đăng nhập truy cập `/login` nên được chuyển hướng (cần xác nhận). |

---

## 6. Yêu cầu phi chức năng

| ID | Loại | Yêu cầu |
|---|---|---|
| NFR-01 | Bảo mật | Truyền qua HTTPS; mật khẩu không xuất hiện trong URL/log; chống CSRF; giới hạn số lần đăng nhập sai / chống brute-force (qua reCAPTCHA + rate limit – cần xác nhận). |
| NFR-02 | Bảo mật | Mật khẩu lưu dạng băm phía server; thông báo lỗi không lộ thông tin tài khoản. |
| NFR-03 | Hiệu năng | Trang tải ≤ 3 giây trên mạng thông thường; xác thực phản hồi ≤ 3 giây. |
| NFR-04 | Tương thích | Chrome, Firefox, Edge, Safari bản mới; responsive desktop/tablet/mobile. |
| NFR-05 | Khả dụng | Có label cho từng trường; thao tác bằng bàn phím (Tab/Enter); Enter trong form thực hiện submit. |
| NFR-06 | Ngôn ngữ | Giao diện tiếng Việt. |

---

## 7. Luồng chính / luồng thay thế

**Luồng chính (đăng nhập thành công)**
1. Mở `/login`.
2. Nhập Email, Mật khẩu (tùy chọn: chọn Ghi nhớ).
3. Hoàn thành reCAPTCHA.
4. Bấm Đăng nhập.
5. Hệ thống xác thực thành công → chuyển tới trang sau đăng nhập.

**Luồng thay thế / ngoại lệ**
- A1: Bỏ trống trường → chặn submit, báo bắt buộc.
- A2: Email sai định dạng → chặn submit.
- A3: Sai email/mật khẩu → báo lỗi, ở lại trang.
- A4: Chưa tick reCAPTCHA → báo lỗi / không đăng nhập.
- A5: Chọn Google/GitHub → luồng OAuth.
- A6: Bấm Quên mật khẩu / Đăng ký → chuyển trang tương ứng.

---

## 8. Dữ liệu kiểm thử đề xuất

| Case | Email | Mật khẩu | Kỳ vọng |
|---|---|---|---|
| Hợp lệ | `admin@example.com` | `123456` | Đăng nhập thành công *(do người dùng cung cấp; chưa được thực thi trong tài liệu này)* |
| Sai mật khẩu | `admin@example.com` | `wrong` | Báo lỗi |
| Email không tồn tại | `none@example.com` | `123456` | Báo lỗi chung |
| Trống cả hai | (rỗng) | (rỗng) | Chặn submit |
| Email sai định dạng | `admin.example.com` | `123456` | Chặn submit |
| Ký tự đặc biệt / SQLi / XSS | `' OR 1=1 --` | `<script>` | Không đăng nhập, không lỗi hệ thống |
| Khoảng trắng đầu/cuối | ` admin@example.com ` | `123456` | Cần xác nhận hành vi |

> Lưu ý: tài khoản `admin@example.com / 123456` chỉ nên dùng trên môi trường được phép kiểm thử; mật khẩu yếu là rủi ro bảo mật nếu dùng trên môi trường thật.

---

## 9. Điểm chưa rõ / giả định cần xác nhận với PO

1. Thông báo lỗi chính xác khi sai thông tin, khi thiếu reCAPTCHA.
2. Trang đích sau đăng nhập (học viên vs admin có khác nhau không).
3. Chính sách khóa tài khoản / rate limit sau N lần sai.
4. Độ dài tối đa / tối thiểu của email và mật khẩu; quy tắc độ mạnh mật khẩu.
5. Thời hạn phiên khi bật/tắt "Ghi nhớ đăng nhập".
6. Hành vi khi tài khoản OAuth trùng email với tài khoản thường.
7. Hành vi khi người dùng đã đăng nhập vào lại `/login`.
8. Có hỗ trợ 2FA không.
9. Khoảng trắng đầu/cuối email có được tự cắt không; email có phân biệt hoa/thường không.

---

## 10. Ma trận truy vết

| Yêu cầu | Thành phần UI | Loại test chính |
|---|---|---|
| FR-01 | #2,#3,#8 | Functional |
| FR-02 | #2,#3 | Validation |
| FR-03 | #4 | UI |
| FR-04 | #5 | Functional |
| FR-05 | #7 | Functional/Security |
| FR-06 | #9,#10 | Integration |
| FR-07 | #1,#6,#11 | Navigation |
| FR-08 | – | Negative |
| NFR-01..06 | – | Security/Perf/Compat/Usability |
