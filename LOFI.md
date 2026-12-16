# 🎧 LOFI — TryHackMe Write-up

> **Chủ đề:** Local File Inclusion (LFI) · Filter Bypass
> **Độ khó:** Easy
> **Nền tảng:** [TryHackMe](https://tryhackme.com/)
> **Tác giả write-up:** wduwdu
> **Ngày:** 16/12/2026

---

## 📌 Tóm tắt (TL;DR)

Trang **Lo-Fi Music** tải nội dung từng mục trong *Discography* qua tham số **`?page=...`** rồi `include()` phía server → lỗ hổng **Local File Inclusion (LFI)**.

Ứng dụng có một **bộ lọc ngây thơ**: khi phát hiện chuỗi traversal `../`, nó trả về thông báo *"HACKKERRR!! HACKER DETECTED..."*. Bypass bằng cách **dùng đường dẫn tuyệt đối** (không chứa `../`) để đọc file hệ thống và cuối cùng là file flag.

```text
?page=/etc/passwd        # xác nhận LFI
?page=/etc/flag.txt      # đọc flag (xác nhận lại đường dẫn trong room)
```

---

## 🗺️ Mục lục

1. [Reconnaissance](#1--reconnaissance)
2. [Phát hiện LFI](#2--phát-hiện-lfi)
3. [Bộ lọc & Bypass](#3--bộ-lọc--bypass)
4. [Khai thác](#4--khai-thác)
5. [Lấy Flag](#5--lấy-flag)
6. [Bài học & Cách phòng chống](#6--bài-học--cách-phòng-chống)

---

## 1. 🔍 Reconnaissance

Trang **Lo-Fi Music** ("Cool beats to listen to") có một sidebar **Discography** gồm các mục: *Relax, Sleep, Chill, Coffee, Vibe, Game*.

Mỗi link dẫn tới dạng:

```text
http://<SERVER_IP>/?page=relax.php
```

→ Nội dung được nạp động theo tham số `page`, dấu hiệu rõ của **file inclusion**.

---

## 2. 🧩 Phát hiện LFI

Vì server nạp file theo `page`, thử đọc một file hệ thống quen thuộc bằng **đường dẫn tương đối**:

```text
?page=../../../../etc/passwd
```

Kết quả: trang hiện thông báo chặn:

![HACKER DETECTED](images/lofi-01-hacker-detected.png)

```text
HACKKERRR!! HACKER DETECTED. STOP HACKING YOU STINKIN HACKER!
```

→ Có một **bộ lọc** đang chặn chuỗi traversal `../`. Nhưng việc nó phản ứng với đầu vào cho thấy `page` thực sự được xử lý ở server → LFI vẫn còn, chỉ cần vượt filter.

---

## 3. 🚧 Bộ lọc & Bypass

Bộ lọc chỉ kiểm tra (blacklist) sự xuất hiện của **`../`**. Vài hướng bypass điển hình:

| Kỹ thuật | Payload |
|----------|---------|
| **Đường dẫn tuyệt đối** (không có `../`) | `?page=/etc/passwd` |
| Nested traversal (nếu filter chỉ strip 1 lần) | `?page=....//....//....//etc/passwd` |
| Encode | `?page=..%2f..%2f..%2fetc/passwd` |

Với room này, cách gọn nhất là **đường dẫn tuyệt đối** — vì include không ép prefix thư mục nên `/etc/passwd` nạp trực tiếp mà không hề chứa `../` → **không trigger filter**.

---

## 4. 💥 Khai thác

Xác nhận LFI bằng `/etc/passwd`:

```text
http://<SERVER_IP>/?page=/etc/passwd
```

Trang trả về nội dung `/etc/passwd` (danh sách user) → **LFI thành công**, đọc được file tùy ý trên hệ thống.

---

## 5. 🚩 Lấy Flag

Đọc file flag bằng đường dẫn tuyệt đối:

```text
http://<SERVER_IP>/?page=/etc/flag.txt
```

Flag xuất hiện trong nội dung trang:

```text
THM{****************}
```

> 🎉 Hoàn thành: vượt bộ lọc `../` bằng đường dẫn tuyệt đối để khai thác LFI và đọc file flag.

---

## 6. 🛡️ Bài học & Cách phòng chống

### Về kỹ thuật khai thác
- Tham số nạp nội dung (`page`, `file`, `include`, `template`, `lang`…) luôn đáng nghi là **LFI**.
- **Blacklist `../` là vô dụng**: bypass bằng đường dẫn tuyệt đối, nested `....//`, URL/double-URL encoding, hoặc null byte (trên PHP cũ).
- Sau khi xác nhận LFI qua `/etc/passwd`, tìm flag ở các vị trí hay gặp: `/etc/flag.txt`, `/flag.txt`, thư mục web root, biến môi trường (`/proc/self/environ`), log poisoning để leo lên RCE.

### Về phía phòng thủ (Remediation)
- **Không include file theo input người dùng.** Nếu buộc phải, dùng **allowlist** ánh xạ giá trị → file cố định (vd `relax` → `pages/relax.php`), không ghép chuỗi đường dẫn.
- Chuẩn hoá (canonicalize) và kiểm tra đường dẫn nằm trong thư mục cho phép; từ chối mọi đường dẫn tuyệt đối và traversal — bằng **allowlist**, không phải blacklist.
- Tắt `allow_url_include`, chạy web server với quyền tối thiểu, không để file nhạy cảm nơi tiến trình web đọc được.

---

<div align="center">

**— Hết write-up —**

*Made with ☕ by wduwdu*

</div>
