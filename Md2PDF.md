# 📝 Md2PDF — TryHackMe Write-up

> **Chủ đề:** Server-Side Request Forgery (SSRF)
> **Độ khó:** Medium
> **Nền tảng:** [TryHackMe](https://tryhackme.com/)
> **Tác giả write-up:** Dương Quang Dũng
> **Ngày:** 15/12/2026

---

## 📌 Tóm tắt (TL;DR)

Ứng dụng cung cấp chức năng chuyển nội dung người dùng nhập ở định dạng **Markdown → PDF**. Vì việc render được thực hiện **phía server**, ta có thể lợi dụng nó để buộc server tự gửi request tới các tài nguyên nội bộ mà bên ngoài không truy cập được — đây chính là lỗ hổng **SSRF**.

Trang `/admin` trên port `5000` chỉ cho phép truy cập từ `localhost` (internal). Bằng cách chèn thẻ `<iframe>` trỏ tới `http://localhost:5000/admin` vào nội dung Markdown, server sẽ render trang nội bộ đó vào file PDF và **để lộ flag**.

```text
Payload cuối cùng:
<iframe src="http://localhost:5000/admin"></iframe>
```

---

## 🗺️ Mục lục

1. [Reconnaissance (Trinh sát)](#1--reconnaissance-trinh-sát)
2. [Directory Enumeration](#2--directory-enumeration)
3. [Phân tích ứng dụng](#3--phân-tích-ứng-dụng)
4. [Xác định lỗ hổng — SSRF](#4--xác-định-lỗ-hổng--ssrf)
5. [Khai thác](#5--khai-thác)
6. [Lấy Flag](#6--lấy-flag)
7. [Bài học & Cách phòng chống](#7--bài-học--cách-phòng-chống)

---

## 1. 🔍 Reconnaissance (Trinh sát)

Bắt đầu bằng việc quét cổng mục tiêu bằng `nmap`:

```bash
nmap --top-ports 5000 10.48.153.146
```

![Nmap scan](images/02-nmap-scan.png)

Kết quả cho thấy **3 cổng mở**:

| Port | State | Service |
|------|-------|---------|
| 22   | open  | ssh     |
| 80   | open  | http    |
| 5000 | open  | http (hiển thị là `upnp`) |

> 💡 Cổng `80` chạy ứng dụng web chính (Md2PDF), còn cổng `5000` là một service HTTP riêng — đây là điểm cần chú ý.

---

## 2. 📂 Directory Enumeration

Tiến hành brute-force thư mục bằng `dirsearch`:

```bash
dirsearch -u http://10.48.153.146/
```

![Dirsearch admin](images/03-dirsearch-admin.png)

Phát hiện đường dẫn `/admin` nhưng trả về **`403 Forbidden`**:

```text
[21:52:42] 403 - 166B - /admin
```

Khi truy cập trực tiếp `/admin`, server báo:

![Admin Forbidden](images/04-admin-forbidden.png)

```text
Forbidden
This page can only be seen internally (localhost:5000)
```

> ⚠️ Đây là manh mối quan trọng: trang `/admin` **chỉ truy cập được từ nội bộ** (`localhost:5000`). Muốn đọc được nó, ta phải khiến **chính server** gửi request tới nó thay cho mình → hướng tới **SSRF**.

---

## 3. 🧩 Phân tích ứng dụng

Ứng dụng chính trên port `80` là một trình soạn thảo cho phép người dùng nhập **Markdown** rồi bấm **Convert to PDF**:

![Md2PDF app](images/01-md2pdf-app.png)

Quan sát luồng xử lý phía client sau khi convert:

```javascript
.then((response) => response.blob())
.then((data) => window.open(URL.createObjectURL(data)))
```

Nhận xét:

- Dữ liệu PDF được trả về dưới scheme `blob:http://<your-ip>/<uuid>` và mở ở tab mới.
- Nội dung ở dạng **binary** (blob) → file PDF được **render phía server** từ input của người dùng.
- Vì server tự fetch/render nội dung, nếu nội dung đó ép server truy cập tài nguyên khác thì ta có **SSRF**.

---

## 4. 🎯 Xác định lỗ hổng — SSRF

Logic suy luận:

1. Trang `/admin` chỉ mở cho `localhost:5000` (internal).
2. Trình chuyển Md→PDF render **phía server**.
3. Nếu ép được bộ render của server truy cập `http://localhost:5000/admin`, nội dung trang nội bộ sẽ được nhúng vào PDF → đọc được flag.

➡️ Mục tiêu: tìm một cách chèn nội dung khiến **server-side renderer** gửi request nội bộ.

---

## 5. 💥 Khai thác

### 5.1. Kiểm tra HTML Injection

Thử chèn HTML thô để xem renderer có thực thi HTML trong Markdown hay không:

```html
<h1>haha</h1>
```

✅ Thẻ được **render** (trigger) → renderer chấp nhận HTML. Đây là tín hiệu tốt cho SSRF.

### 5.2. Các payload KHÔNG hoạt động

Thử các hướng phổ biến để gọi tài nguyên ngoài/nội bộ:

```html
<!-- Dùng <script> để fetch -->
<script>fetch('http://localhost:5000/admin')</script>

<!-- Dùng <img> để trỏ tới tài nguyên -->
<img src="http://localhost:5000/admin">
```

❌ Cả hai đều trả về lỗi:

```text
Something went wrong
```

> `<script>` thường không chạy trong ngữ cảnh render PDF, còn `<img>` chỉ load được ảnh (không render được HTML của trang `/admin`).

### 5.3. Payload hoạt động — thẻ `<iframe>`

Tìm cách **render cả một URL** vào tài liệu, giải pháp là dùng `<iframe>`. Renderer phía server sẽ tự truy cập URL trong iframe (từ chính localhost) và nhúng nội dung vào PDF:

```html
<iframe src="http://localhost:5000/admin"></iframe>
```

✅ Server (đang ở `localhost`) fetch thành công `/admin`, render nội dung trang nội bộ vào PDF.

---

## 6. 🚩 Lấy Flag

Sau khi bấm **Convert to PDF** với payload `<iframe>`, file PDF trả về chứa nội dung trang `/admin` nội bộ — bên trong có **flag**.

```text
THM{****************}
```

> 🎉 Khai thác SSRF thành công: ta đã dùng server làm "proxy" để đọc tài nguyên chỉ truy cập được từ nội bộ.

---

## 7. 🛡️ Bài học & Cách phòng chống

### Về kỹ thuật khai thác
- SSRF không chỉ dùng được qua tham số URL — **bất kỳ chức năng nào render nội dung phía server** (Md→PDF, HTML→PDF, screenshot URL, image proxy...) đều là bề mặt tấn công tiềm năng.
- Khi `<script>`/`<img>` bị chặn, hãy thử các thẻ **nhúng tài nguyên** khác: `<iframe>`, `<embed>`, `<object>`, `<link>`, hoặc CSS `@import`.

### Về phía phòng thủ (Remediation)
- **Allowlist** nghiêm ngặt các domain/scheme mà renderer được phép truy cập; chặn `localhost`, `127.0.0.1`, dải IP nội bộ (RFC1918) và metadata endpoint (`169.254.169.254`).
- **Sanitize HTML** trước khi render: loại bỏ các thẻ nhúng tài nguyên (`iframe`, `object`, `embed`...).
- Cho renderer chạy trong môi trường **cách ly mạng** (không có route tới service nội bộ).
- Không dựa vào việc "chỉ chặn ở tầng web" (`403` theo IP) — vì chính server lại có quyền truy cập nội bộ.

---

<div align="center">

**— Hết write-up —**

*Made with ☕ by Dương Quang Dũng*

</div>
