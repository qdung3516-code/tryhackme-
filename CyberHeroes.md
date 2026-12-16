# 🦸 Cyber Heroes — TryHackMe Write-up

> **Chủ đề:** Client-Side Authentication Bypass · Source Code Review
> **Độ khó:** Easy
> **Nền tảng:** [TryHackMe](https://tryhackme.com/)
> **Tác giả write-up:** wduwdu
> **Ngày:** 16/12/2026

---

## 📌 Tóm tắt (TL;DR)

Toàn bộ logic đăng nhập của challenge nằm ở **client-side (JavaScript)**. Form login không gửi credential đi đâu cả — nó **so sánh ngay trong trình duyệt** với giá trị hard-code trong source.

Xem **View Page Source** là thấy cả username lẫn password (password bị đảo ngược chuỗi). Giải mã và đăng nhập → nhận flag.

```text
Username: h3ck3rBoi
Password: SuperSecret@12345   (đảo ngược của "54321@terceSrepuS")
```

```text
flag{edb0be532c540b1a150c3a7e85d2466e}
```

---

## 🗺️ Mục lục

1. [Reconnaissance](#1--reconnaissance)
2. [Phân tích source code](#2--phân-tích-source-code)
3. [Giải mã credential](#3--giải-mã-credential)
4. [Lấy Flag](#4--lấy-flag)
5. [Bài học & Cách phòng chống](#5--bài-học--cách-phòng-chống)

---

## 1. 🔍 Reconnaissance

`nmap` + `dirsearch` **không cho nhiều kết quả hữu ích**. Có một trang **`login.html`** nhưng không kèm thông tin đăng nhập.

Thử submit form: dường như dữ liệu **không thực sự được gửi đi** — nó chỉ được so sánh với "một cái gì đó" ngay ở client rồi báo sai. Dấu hiệu rõ của **client-side authentication** → đáp án nằm trong chính source của trang.

---

## 2. 🧩 Phân tích source code

Mở **View Page Source**, phần `<script>` lộ ra hàm `authenticate()`:

![Source code](images/cyberheroes-01-source.png)

```javascript
function authenticate() {
  a = document.getElementById('uname')
  b = document.getElementById('pass')
  const RevereString = str => [...str].reverse().join('');
  if (a.value == "h3ck3rBoi" & b.value == RevereString("54321@terceSrepuS")) {
    var xhttp = new XMLHttpRequest();
    ...
    xhttp.open("GET", "RandomLo0o...gpath12345_Flag_"+a.value+"_"+b.value+".txt", true);
    xhttp.send();
  } else {
    alert("Incorrect Password, try again.. you got this hacker !")
  }
}
```

Mọi thứ đều ở đây:
- **Username** so sánh trực tiếp với chuỗi hard-code `h3ck3rBoi`.
- **Password** so với `RevereString("54321@terceSrepuS")` — tức chuỗi `"54321@terceSrepuS"` **bị đảo ngược**.
- Nếu đúng, JS tự `GET` tới một file `.txt` (đường dẫn chứa cả username + password) và đổ `responseText` vào phần tử `flag`.

---

## 3. 🔑 Giải mã credential

`RevereString` chỉ đảo ngược chuỗi. Đảo `"54321@terceSrepuS"`:

```bash
python3 -c "print('54321@terceSrepuS'[::-1])"
# SuperSecret@12345
```

→ Credential hợp lệ:

| Field | Value |
|-------|-------|
| Username | `h3ck3rBoi` |
| Password | `SuperSecret@12345` |

---

## 4. 🚩 Lấy Flag

Nhập `h3ck3rBoi` / `SuperSecret@12345` vào form và đăng nhập. Điều kiện `if` pass → JS fetch file flag và hiển thị:

![Flag](images/cyberheroes-02-flag.png)

```text
Congrats Hacker, you made it !! Go ahead and nail other challenges as well :D
flag{edb0be532c540b1a150c3a7e85d2466e}
```

> 🎉 Hoàn thành: đọc source để lấy credential hard-code (password chỉ bị "giấu" bằng cách đảo chuỗi) → đăng nhập → flag.

---

## 5. 🛡️ Bài học & Cách phòng chống

### Về kỹ thuật khai thác
- **Luôn đọc View Page Source / file JS** khi gặp form login — credential, logic kiểm tra, endpoint ẩn thường lộ ngay ở client.
- "Mã hoá" phía client như đảo chuỗi, base64, XOR đơn giản… chỉ là **obfuscation**, không phải bảo mật — ai cũng chạy ngược lại được.
- Khi form "submit mà không gọi mạng", gần như chắc chắn là **client-side auth** → bypass bằng cách đọc/chỉnh JS.

### Về phía phòng thủ (Remediation)
- **Không bao giờ xác thực ở client.** Toàn bộ kiểm tra credential phải thực hiện **phía server**; client chỉ gửi dữ liệu đi.
- Không hard-code secret/credential/đường dẫn file nhạy cảm trong HTML/JS gửi về trình duyệt.
- Lưu mật khẩu đã **hash + salt** ở server, so sánh server-side; trả về kết quả, không trả về bí mật.

---

<div align="center">

**— Hết write-up —**

*Made with ☕ by wduwdu*

</div>
