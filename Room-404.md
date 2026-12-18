# 🗂️ Room 404 — TryHackMe Write-up

> **Chủ đề:** Exposed `.git` Directory · Git Objects Recovery
> **Độ khó:** Easy
> **Nền tảng:** [TryHackMe](https://tryhackme.com/)
> **Tác giả write-up:** wduwdu
> **Ngày:** 18/12/2026

---

## 📌 Tóm tắt (TL;DR)

Trang web không có gì để tương tác (link toàn trỏ về `#`, `/booking` trả **404**). Đề gợi ý thứ cần tìm **bí mật, không hiển thị trực tiếp**.

`dirsearch` phát hiện một **thư mục `.git/` bị lộ** (Git repository found) + bật **directory listing**. Tải các **git object** (file nén zlib) về, giải nén là đọc được nội dung commit → lộ **flag**.

```bash
zlib-flate -uncompress < <object_file> | strings
```

```text
THM{byt3_l0tus_n3v3r_f0rg3ts}
```

---

## 🗺️ Mục lục

1. [Reconnaissance](#1--reconnaissance)
2. [Phát hiện `.git` bị lộ](#2--phát-hiện-git-bị-lộ)
3. [Dump & Giải nén git objects](#3--dump--giải-nén-git-objects)
4. [Lấy Flag](#4--lấy-flag)
5. [Bài học & Cách phòng chống](#5--bài-học--cách-phòng-chống)

---

## 1. 🔍 Reconnaissance

Giao diện gần như **không có gì để tương tác** — các link chủ yếu trỏ về `#`. Thử `/booking` thì server **trả về 404**.

Đề gợi ý: thứ cần tìm khá **bí mật** và **không hiển thị trực tiếp** trên trang → cần soi những đường dẫn ẩn bằng công cụ liệt kê thư mục.

---

## 2. 🕳️ Phát hiện `.git` bị lộ

Chạy `dirsearch` lộ ra một thư mục **`.git/`** (Git repository found) — và nó còn bật **directory listing**:

![Index of /.git/objects/](images/room404-01-git-objects.png)

```text
Index of /.git/objects/
0a/  0f/  25/  a5/  fa/  info/  pack/
```

→ Toàn bộ **repo Git của ứng dụng bị public**. Lịch sử commit, source, và cả secret lỡ commit đều có thể lấy về.

> 💡 Với `.git` lộ, công cụ như **`git-dumper`** sẽ tự kéo hết repo về rồi `git checkout`. Ở đây ta làm thủ công: tải trực tiếp các **git object** trong `.git/objects/<xx>/<hash>`.

---

## 3. 📦 Dump & Giải nén git objects

Mỗi file trong `.git/objects/<2 ký tự>/<38 ký tự>` là một object được **nén bằng zlib** (blob/tree/commit). Tải lần lượt các file về — tìm được **5 file** có `file` type là *zlib compressed data*.

Giải nén từng file và lọc chuỗi đọc được:

```bash
zlib-flate -uncompress < 0a/<hash> | strings
# lặp cho 0f/, 25/, a5/, fa/ ...
```

(Không có `zlib-flate` (gói `qpdf`) thì có thể dùng `git cat-file -p <hash>` sau khi dựng lại cấu trúc `.git`, hoặc một snippet Python `zlib.decompress()`.)

Một trong các **blob** trả về nội dung một file README/config nội bộ:

```text
blob 238
# Byte Lotus
Guest Experience Platform
Internal staging repository for the guest app and concierge personalization
service. Do not deploy this folder to production.
Staging flag (remove before launch): THM{byt3_l0tus_n3v3r_f0rg3ts}
```

---

## 4. 🚩 Lấy Flag

Flag nằm ngay trong blob của repo staging bị lộ:

```text
THM{byt3_l0tus_n3v3r_f0rg3ts}
```

> 🎉 Hoàn thành: khai thác `.git` bị lộ, giải nén git objects để đọc nội dung đã commit và lấy flag.

---

## 5. 🛡️ Bài học & Cách phòng chống

### Về kỹ thuật khai thác
- Khi recon, **luôn thử `/.git/`** (và `.svn`, `.hg`, `.DS_Store`, backup `.zip`/`.bak`). `.git` lộ = lộ toàn bộ source + lịch sử.
- Có `.git/objects/` là đủ để khôi phục: dùng **`git-dumper`**, hoặc tải object thủ công rồi `zlib-flate -uncompress` / `git cat-file -p`.
- Secret hay nằm ở **lịch sử commit** dù đã bị "xoá" ở bản mới nhất — luôn xem `git log --all`, các blob cũ.

### Về phía phòng thủ (Remediation)
- **Không deploy thư mục `.git/`** lên production; chặn truy cập `.git` ở web server (Nginx/Apache `location ~ /\.git { deny all; }`), và **tắt directory listing**.
- Deploy bằng artifact/CI đã build sạch, không copy nguyên repo.
- **Không commit secret**; nếu lỡ, phải **rotate (thay mới) secret** — xoá khỏi history thôi là chưa đủ an toàn.

---

<div align="center">

**— Hết write-up —**

*Made with ☕ by wduwdu*

</div>
