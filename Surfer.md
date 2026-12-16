# 🏄 Surfer — TryHackMe Write-up

> **Chủ đề:** Server-Side Request Forgery (SSRF)
> **Độ khó:** Easy
> **Nền tảng:** [TryHackMe](https://tryhackme.com/)
> **Tác giả write-up:** Dương Quang Dũng
> **Ngày:** 16/12/2026

---

## 📌 Tóm tắt (TL;DR)

Room gợi ý thẳng chủ đề là **SSRF**. Luồng khai thác:

1. Recon thấy `/robots.txt` → một entry `Disallow` dẫn tới `/backup/chat.txt` → lộ credential admin **`admin:admin`**.
2. Đăng nhập, phần *Recent activities* cho biết flag nằm ở `/internal/admin.php` nhưng **chỉ truy cập được từ nội bộ**.
3. Ứng dụng có chức năng **export file** gửi một `url` tới `127.0.0.1`. Lợi dụng (SSRF) để ép server tự truy cập trang internal:
   ```text
   url=http://127.0.0.1/internal/admin.php
   ```
4. Server fetch trang nội bộ → trả về **flag**.

---

## 🗺️ Mục lục

1. [Reconnaissance](#1--reconnaissance)
2. [Rò rỉ credential qua robots.txt](#2--rò-rỉ-credential-qua-robotstxt)
3. [Đăng nhập & Xác định mục tiêu](#3--đăng-nhập--xác-định-mục-tiêu)
4. [Khai thác SSRF](#4--khai-thác-ssrf)
5. [Lấy Flag](#5--lấy-flag)
6. [Bài học & Cách phòng chống](#6--bài-học--cách-phòng-chống)

---

## 1. 🔍 Reconnaissance

Quét bằng `nmap` + `feroxbuster`: server chỉ mở **port 80** và lộ khá nhiều endpoint, trong đó có **`/robots.txt`**.

**Target:** `http://10.48.168.112`

---

## 2. 📄 Rò rỉ credential qua robots.txt

Xem `/robots.txt` thấy một đường dẫn bị `Disallow` — dấu hiệu kinh điển của thứ bị "giấu":

```text
Disallow: /backup/
```

Truy cập `/backup/chat.txt` → nội dung là một đoạn chat để lộ **credential của admin**:

```text
admin:admin
```

> 💡 `robots.txt` không phải cơ chế bảo mật — nó chỉ "yêu cầu" bot đừng index, nhưng lại chỉ thẳng cho attacker biết chỗ nhạy cảm.

---

## 3. 🔑 Đăng nhập & Xác định mục tiêu

Quay lại trang `index`, đăng nhập bằng `admin:admin`. Trong phần **Recent activities**, hệ thống cho biết flag sẽ lấy được khi **truy cập `/internal/admin.php`**.

Tuy nhiên truy cập trực tiếp `http://10.48.168.112/internal/admin.php` thì **bị chặn** — trang này chỉ phục vụ **nội bộ** (`127.0.0.1`). Cần một cách khiến *chính server* truy cập nó hộ → hướng tới **SSRF**.

---

## 4. 💥 Khai thác SSRF

Để ý ứng dụng có chức năng **export (sang PDF)**. Dùng Burp Suite bắt request khi export, thấy nó gửi một tham số `url` trỏ về `127.0.0.1`:

![SSRF request](images/surfer-01-ssrf-request.png)

Đây chính là điểm SSRF. Server sẽ tự fetch bất kỳ URL nào ta đưa vào `url` — kể cả trang internal mà bên ngoài bị chặn. Sửa body request thành:

```http
POST /export2pdf.php HTTP/1.1
Host: 10.48.168.112
Content-Type: application/x-www-form-urlencoded
Cookie: PHPSESSID=<session của bạn>

url=http://127.0.0.1/internal/admin.php
```

(`url` dạng URL-encode: `url=http%3A%2F%2F127.0.0.1%2Finternal%2Fadmin.php`)

Vì request xuất phát từ `127.0.0.1` (chính server), kiểm tra "chỉ nội bộ" bị qua mặt.

> ⚠️ **Lưu ý quan trọng (điểm dễ sai):** phải **tạo request mới và dùng Intercept** để sửa rồi gửi. Nếu chỉnh qua **Repeater** thì **không lấy được flag**, vì request đó đã mang sẵn nội dung/ngữ cảnh của trang trước đó.

---

## 5. 🚩 Lấy Flag

Sau khi forward request SSRF, server render trang `/internal/admin.php` vào kết quả export → **flag** xuất hiện:

```text
THM{****************}
```

> 🎉 Hoàn thành: dùng chức năng export làm "proxy" để đọc tài nguyên chỉ truy cập được từ localhost.

---

## 6. 🛡️ Bài học & Cách phòng chống

### Về kỹ thuật khai thác
- Luôn đọc `/robots.txt` — các entry `Disallow` thường chỉ thẳng tới backup, file config, khu vực ẩn.
- Bất kỳ chức năng nào nhận **URL do người dùng cung cấp** rồi server tự fetch (export PDF, preview link, webhook, image proxy, import from URL) đều là bề mặt **SSRF**.
- SSRF điển hình dùng để chạm tới `127.0.0.1` / `localhost` / dải IP nội bộ / metadata endpoint cloud (`169.254.169.254`).
- Chi tiết thực chiến: đôi khi phải **bắt request gốc (Intercept)** thay vì Repeater, vì state/ngữ cảnh của request ảnh hưởng tới kết quả.

### Về phía phòng thủ (Remediation)
- **Không bao giờ** dùng `robots.txt` để giấu thông tin nhạy cảm; chặn thật sự bằng xác thực/ACL. Không để credential trong file có thể truy cập công khai.
- Với chức năng fetch URL: **allowlist** domain/scheme được phép; chặn `localhost`, `127.0.0.0/8`, dải RFC1918 và metadata endpoint; resolve DNS rồi kiểm tra IP đích trước khi request (chống DNS rebinding).
- Trang "chỉ nội bộ" không nên tin cậy mỗi IP nguồn `127.0.0.1` — thêm xác thực thực sự, vì SSRF khiến request đến từ chính localhost.
- Đừng dùng mật khẩu mặc định/yếu như `admin:admin`.

---

<div align="center">

**— Hết write-up —**

*Made with ☕ by Dương Quang Dũng*

</div>
