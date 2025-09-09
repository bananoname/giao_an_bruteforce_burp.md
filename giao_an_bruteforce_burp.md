# Giáo Án: Brute Forcing WordPress Login với Burp Suite

## 1. Giới thiệu

-   **Brute Force Attack**: là kỹ thuật thử nhiều username/password cho
    đến khi tìm được thông tin đăng nhập hợp lệ.
-   Trong WordPress, điểm yếu thường bị khai thác là **trang đăng nhập
    mặc định `/wp-login.php`**.
-   Thay vì dùng công cụ CLI như Hydra (khó debug), chúng ta sẽ sử dụng
    **Burp Suite Intruder** để brute force.
-   Burp Suite giúp trực quan hóa request/response, dễ dàng nhận diện sự
    khác biệt giữa login thành công và thất bại.

## 2. Mục tiêu bài học

Sau buổi học, học viên có thể: 
1. Phân tích request login của WordPress.
2. Cấu hình brute force bằng Burp Suite Intruder.
3. Phân biệt kết quả login thành công/thất bại dựa vào response.
4. Hiểu cách phát hiện brute force trong log.
5. Thực hành các biện pháp phòng thủ: Limit Login Attempts, Fail2Ban.

## 3. Nội dung chi tiết

### 3.1. Phân tích Request WordPress Login

-   Request `POST /wp-login.php` chứa các tham số:

    -   `log` → Username.\
    -   `pwd` → Password.\
    -   `wp-submit=Log+In`.\

-   Response khi login thất bại:

    ``` html
    <div id="login_error">
      <strong>ERROR</strong>: Invalid username. <br>
    </div>
    ```

    hoặc:

    ``` html
    <div id="login_error">
      <strong>ERROR</strong>: Incorrect password.
    </div>
    ```

-   Response khi login thành công:

    -   Redirect (`302 Found`) đến `/wp-admin/` hoặc `/wp-dashboard/`.\
    -   Không có `login_error` trong body.

### 3.2. Cấu hình Brute Force với Burp Suite Intruder

#### Bước 1: Bắt request login

-   Mở **Burp Suite → Proxy → HTTP history**.\
-   Đăng nhập sai username/password bất kỳ.\
-   Chuột phải request login → **Send to Intruder**.

#### Bước 2: Cấu hình vị trí brute force

-   Tab **Intruder → Positions**:
    -   Xóa tất cả dấu `§`.\
    -   Chọn phần `log=` (username) và/hoặc `pwd=` (password).\
    -   Nhấn **Add §** để đánh dấu payload.\
-   Nếu brute force 1 user nhiều mật khẩu → chỉ chọn `pwd`.\
-   Nếu brute force cả username + password → chọn cả `log` và `pwd`.

#### Bước 3: Chọn Attack type

-   **Sniper**: brute force một trường (thường là password).\
-   **Cluster Bomb**: brute force nhiều trường (username + password).

#### Bước 4: Thêm payload

-   Tab **Payloads**:
    -   Nếu brute force password cho user `admin`: nhập danh sách
        password.\
    -   Nếu brute force cả username và password: Payload set 1 =
        usernames, Payload set 2 = passwords.

#### Bước 5: Chạy tấn công

-   Nhấn **Start Attack**.\
-   Quan sát bảng kết quả:
    -   Cột **Status**: thường thấy 200 (fail) vs 302 redirect
        (success).\
    -   Cột **Length**: độ dài khác biệt giữa login fail/success.\
-   Response login thành công sẽ redirect về `/wp-admin/`.

### 3.3. Phát hiện brute force trong log

-   **Web server log (Apache/Nginx)**:

    -   Nhiều request POST tới `/wp-login.php`.\
    -   Tần suất cao, cùng 1 IP, nhiều password thử.\

-   Ví dụ grep log:

    ``` bash
    grep "POST /wp-login.php" /var/log/apache2/access.log | wc -l
    ```

-   Có thể thấy IP tấn công gửi hàng trăm request trong vài phút.

### 3.4. Biện pháp giảm thiểu (Mitigation)

#### 1. Limit Login Attempts (plugin WordPress)

-   Chặn tài khoản hoặc IP sau số lần đăng nhập sai.\
-   Ví dụ: 5 lần sai → khóa 30 phút.\
-   Hiệu quả với brute force chậm.

#### 2. Fail2Ban

-   Theo dõi log web server.\

-   Khi phát hiện brute force → chặn IP bằng iptables/firewalld.\

-   Rule mẫu cho WordPress:

    ``` ini
    [wordpress]
    enabled  = true
    filter   = wordpress
    logpath  = /var/log/apache2/access.log
    maxretry = 5
    bantime  = 600
    ```

-   Khi brute force → IP bị block trong 10 phút.

#### 3. MFA / Captcha

-   Thêm lớp bảo mật thứ hai (OTP, reCAPTCHA).\
-   Ngăn brute force gần như tuyệt đối.

## 4. Demo Lab

1.  Bước 1: Bắt request login thất bại trong Burp.\
2.  Bước 2: Cấu hình Intruder brute force password cho user `admin`.\
3.  Bước 3: Quan sát kết quả: request nào có **Status 302, Length khác
    biệt** → login thành công.\
4.  Bước 4: Quan sát Apache log để thấy dấu hiệu brute force.\
5.  Bước 5: Cài Limit Login Attempts → thử brute force lại → bị khóa sau
    5 lần sai.\
6.  Bước 6: Cấu hình Fail2Ban → brute force từ 1 IP bị chặn tự động.

## 5. Tổng kết

-   Brute force là tấn công phổ biến vào WordPress.\
-   Burp Suite Intruder giúp brute force trực quan và phân tích kết quả
    dễ dàng.\
-   Cần theo dõi log web server để phát hiện.\
-   Biện pháp giảm thiểu: Limit Login Attempts, Fail2Ban, MFA.
