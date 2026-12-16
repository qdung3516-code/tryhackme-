# 🚪 Corridor — TryHackMe Write-up

> **Chủ đề:** Insecure Direct Object Reference (IDOR)
> **Độ khó:** Easy
> **Nền tảng:** [TryHackMe](https://tryhackme.com/)
> **Tác giả write-up:** Dương Quang Dũng
> **Ngày:** 16/12/2026

---

## 📌 Tóm tắt (TL;DR)

Trang chủ là một **hành lang (corridor)** với nhiều cánh cửa, mỗi cửa là một `<area>` trong image map trỏ tới một đường dẫn dạng **hash MD5**. Giải mã các hash này ra chính là **số thứ tự phòng 1 → 13**.

Vì ứng dụng định danh phòng trực tiếp bằng `md5(số)` mà **không kiểm soát truy cập** → lỗ hổng **IDOR**. Thử truy cập phòng **ngoài dải hợp lệ** — `md5(0)` — sẽ lộ **flag**.

```text
md5(0) = cfcd208495d565ef66e7dff9f98764da
→ http://<SERVER_IP>/cfcd208495d565ef66e7dff9f98764da
```

---

## 🗺️ Mục lục

1. [Phân tích trang & Source](#1--phân-tích-trang--source)
2. [Recon](#2--recon)
3. [Giải mã các hash](#3--giải-mã-các-hash)
4. [Khai thác IDOR](#4--khai-thác-idor)
5. [Lấy Flag](#5--lấy-flag)
6. [Bài học & Cách phòng chống](#6--bài-học--cách-phòng-chống)

---

## 1. 🧩 Phân tích trang & Source

Trang hiển thị hình một hành lang. Xem source thấy một **image map** (`<map name="image-map">`): mỗi cánh cửa là một vùng `<area>` có `href` là một chuỗi **32 ký tự hex** — đặc trưng của **MD5**:

![Source image map](images/corridor-01-source.png)

```html
<img src="/static/img/corridor.png" usemap="#image-map">
<map name="image-map">
  <area ... href="c4ca4238a0b923820dcc509a6f75849b" ...>  <!-- cửa 1 -->
  <area ... href="c81e728d9d4c2f636f067f89cc14862c" ...>  <!-- cửa 2 -->
  ...
  <area ... href="c51ce410c124a10e0db5e4b97fc2af39" ...>  <!-- cửa 13 -->
</map>
```

Có **13 cửa** → 13 hash. Khi bấm vào bất kỳ cửa nào, chỉ hiện ra **một căn phòng trống**, không thu được thông tin gì.

---

## 2. 🔍 Recon

Chạy `nmap` và `dirsearch` lên IP mục tiêu — **không ra endpoint nào hữu dụng**. Đề bài gợi ý vấn đề nằm ở **IDOR**, tức là nằm ngay trong cách ứng dụng định danh các "phòng" chứ không phải ở endpoint ẩn.

---

## 3. 🔑 Giải mã các hash

Đưa các giá trị `href` vào [CrackStation](https://crackstation.net/) (hoặc tự tính), ta thấy chúng là **MD5 của các số 1 → 13**:

| Phòng | href (MD5) |
|------|------------|
| 1 | `c4ca4238a0b923820dcc509a6f75849b` |
| 2 | `c81e728d9d4c2f636f067f89cc14862c` |
| 3 | `eccbc87e4b5ce2fe28308fd9f2a7baf3` |
| … | … |
| 13 | `c51ce410c124a10e0db5e4b97fc2af39` |

Kiểm chứng nhanh:

```bash
echo -n 1 | md5sum   # c4ca4238a0b923820dcc509a6f75849b
echo -n 13 | md5sum  # c51ce410c124a10e0db5e4b97fc2af39
```

➡️ Mỗi phòng = `md5(<số thứ tự>)`. Tham chiếu đối tượng (phòng) bị lộ **trực tiếp và đoán được** → **IDOR**.

---

## 4. 💥 Khai thác IDOR

Hành lang chỉ cho ta phòng **1 → 13**. Nhưng URL phòng được sinh thuần tuý từ `md5(n)`, không kiểm tra quyền → ta có thể **tự tạo** URL cho một phòng **không được liệt kê**. Ứng cử viên tự nhiên nhất là **phòng 0**:

```bash
echo -n 0 | md5sum
# cfcd208495d565ef66e7dff9f98764da
```

Truy cập trực tiếp:

```text
http://<SERVER_IP>/cfcd208495d565ef66e7dff9f98764da
```

---

## 5. 🚩 Lấy Flag

Phòng `md5(0)` không phải phòng trống như 1–13 mà chứa **flag**:

```text
flag{****************}
```

> 🎉 Hoàn thành: giải mã tham chiếu `md5(n)`, rồi truy cập đối tượng ngoài dải hợp lệ (`n=0`) để đọc nội dung đáng lẽ bị ẩn.

---

## 6. 🛡️ Bài học & Cách phòng chống

### Về kỹ thuật khai thác
- Chuỗi 32 ký tự hex trong URL/param/cookie gần như luôn là **MD5** — thử crack (CrackStation) hoặc đoán theo chuỗi số/giá trị quen thuộc.
- Khi định danh đối tượng **đoán được** (id tuần tự, `md5(id)`, base64 của id…), luôn thử các giá trị **ngoài dải hiển thị**: `0`, số âm, số lớn, id của user/khác.
- **Băm (hash) không phải phân quyền** — `md5(id)` chỉ là id được "ngụy trang", không bảo vệ gì.

### Về phía phòng thủ (Remediation)
- Thực thi **kiểm soát truy cập phía server** cho mọi tài nguyên: kiểm tra người dùng hiện tại có quyền với đối tượng được yêu cầu hay không, bất kể họ biết định danh nào.
- Dùng **định danh không đoán được** (UUID/token ngẫu nhiên) **kết hợp** kiểm tra quyền — không thay thế kiểm tra quyền.
- Không phơi bày toàn bộ không gian định danh qua client (image map, danh sách link…) nếu không cần.

---

<div align="center">

**— Hết write-up —**

*Made with ☕ by Dương Quang Dũng*

</div>
