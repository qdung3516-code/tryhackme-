# 🎧 LOFI — TryHackMe Write-up

> **Chủ đề:** Local File Inclusion (LFI) · Path Traversal
> **Độ khó:** Easy
> **Nền tảng:** [TryHackMe](https://tryhackme.com/)
> **Tác giả write-up:** wduwdu
> **Ngày:** 16/12/2026

---

## 📌 Tóm tắt (TL;DR)

Trang **Lo-Fi Music** nạp nội dung các mục trong *Discography* qua một tham số đường dẫn rồi `include()` phía server → lỗ hổng **Local File Inclusion (LFI)**.

Ứng dụng có **bộ lọc**: khi nhập **đường dẫn tuyệt đối** (ví dụ `/var/www/html`) thì bị chặn với thông báo *"HACKKERRR!! HACKER DETECTED..."*. Bypass bằng **path traversal** (`../`) để leo từ thư mục hiện tại về **root của filesystem**, nơi đề gợi ý chứa flag — đọc được tại **`/flag.txt`**.

```text
?page=../../../../../flag.txt      # leo về root, đọc /flag.txt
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

`nmap` + `dirsearch` **không ra thông tin gì hữu dụng** — chỉ biết server mở **port 80** và chạy **Apache**.

Trang **Lo-Fi Music** ("Cool beats to listen to") có sidebar **Discography** gồm: *Relax, Sleep, Chill, Coffee, Vibe, Game*. Mỗi mục nạp nội dung động theo một tham số đường dẫn → điểm cần soi là chức năng include này.

**Target:** `http://<SERVER_IP>`

---

## 2. 🧩 Phát hiện LFI

Thử can thiệp vào tham số đường dẫn, thấy server **trả về đúng nội dung file được chỉ định** → xác nhận **LFI** (có thể retrieve file từ đường dẫn nhập vào).

---

## 3. 🚧 Bộ lọc & Bypass

Thử trỏ bằng **đường dẫn tuyệt đối**:

```text
/var/www/html
```

Server chặn lại với thông báo:

![HACKER DETECTED](images/lofi-01-hacker-detected.png)

```text
HACKKERRR!! HACKER DETECTED. STOP HACKING YOU STINKIN HACKER!
```

→ Bộ lọc chặn **đường dẫn tuyệt đối** (bắt đầu bằng `/`). Giải pháp: **dùng path traversal** — đường dẫn **tương đối** với `../` để đi ra ngoài thư mục web mà không bắt đầu bằng `/`, nên không bị filter tóm.

---

## 4. 💥 Khai thác

Đề gợi ý **flag nằm ở root của filesystem**. Từ thư mục web hiện tại, chèn đủ số `../` để leo về `/` rồi đọc file:

```text
http://<SERVER_IP>/?page=../../../../../flag.txt
```

(Thêm/bớt số lượng `../` cho tới khi chạm được root — thường 4–6 lần là đủ.)

---

## 5. 🚩 Lấy Flag

Sau một hồi dò, flag nằm tại **`/flag.txt`**:

```text
http://<SERVER_IP>/?page=../../../../../flag.txt
```

Nội dung trả về chính là flag:

```text
THM{****************}
```

> 🎉 Hoàn thành: vượt bộ lọc chặn đường dẫn tuyệt đối bằng **path traversal** để đọc `/flag.txt` ở root.

---

## 6. 🛡️ Bài học & Cách phòng chống

### Về kỹ thuật khai thác
- Tham số nạp nội dung (`page`, `file`, `include`, `path`…) luôn đáng nghi là **LFI/Path Traversal**.
- Khi **đường dẫn tuyệt đối bị chặn**, đổi sang **traversal tương đối** (`../`) — và ngược lại; filter thường chỉ bắt một dạng.
- Số lượng `../` cần đủ lớn để chắc chắn về tới `/` (dư `../` ở root vẫn vô hại). Flag/CTF hay đặt ở `/flag.txt`, `/`, web root, hoặc `/home/<user>/`.
- Các bypass khác đáng thử khi gặp filter: nested `....//`, URL/double-URL encode (`..%2f`), null byte trên PHP cũ.

### Về phía phòng thủ (Remediation)
- **Không include/đọc file theo input người dùng.** Nếu buộc phải, dùng **allowlist** ánh xạ giá trị → file cố định (vd `relax` → `pages/relax.php`), không ghép chuỗi đường dẫn.
- Canonicalize đường dẫn (resolve `../`) rồi kiểm tra kết quả **vẫn nằm trong thư mục cho phép**; từ chối cả đường dẫn tuyệt đối lẫn traversal — bằng **allowlist**, không phải blacklist kiểu "chặn chuỗi".
- Chạy Apache/PHP với quyền tối thiểu; không đặt file nhạy cảm ở nơi tiến trình web đọc được.

---

<div align="center">

**— Hết write-up —**

*Made with ☕ by wduwdu*

</div>
