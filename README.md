<p align="center">
  <img src="logo/aot-logo-app-icon-460.png" width="140" alt="AoT logo">
</p>

<h1 align="center">AoT — Agent of Things</h1>

<p align="center">Bộ nhận diện logo cho <a href="https://github.com/aot-labs/aot-hq">aot-labs/aot-hq</a> và <a href="https://aot.ap.vn">aot.ap.vn</a>.</p>

---

## Ý tưởng

**AoT = Agent of Things** (Agentic of Things · AIoT = AI + IoT).

Logo là một con chip IoT hiển thị như màn hình terminal: dòng trên là dấu nhắc `>_` của agent, dòng dưới là chữ **AoT**. Chữ A vẽ như một đồ thị (đỉnh đặc là agent, hai chân rỗng là thiết bị), chữ o có chấm agent ở giữa, và một đường bus nối A → o → T.

## Cấu trúc thư mục

```
AoT/
├── master/          Bản gốc SVG — sửa ở đây rồi xuất lại các bản khác
│   ├── aot-logo.svg       Logo chính
│   ├── aot-favicon.svg    Bản nét đậm cho kích thước nhỏ (favicon, app icon)
│   ├── aot-avatar.svg     Avatar GitHub: Amber trên nền Ink
│   └── aot-wordmark.svg   Chỉ chữ AoT
├── logo/            Biến thể logo: đen, trắng, Amber, app icon, avatar — SVG + PNG 256/460/1024
├── web/             Favicon + icon PWA + site.webmanifest + head-snippet.html cho aot.ap.vn
├── wordmark/        Chữ AoT: đen, trắng, Amber — SVG + PNG 1200 px
├── profile/         README.md hiển thị trên trang github.com/aot-labs
├── HUONG-DAN.md     Hướng dẫn sử dụng chi tiết (màu, kích thước tối thiểu, khoảng trống, điều cấm)
└── preview.html     Trang xem trước tất cả các bản
```

## Màu

| Tên | HEX | RGB |
|---|---|---|
| Ink | `#121417` | 18, 20, 23 |
| Amber | `#F2A93B` | 242, 169, 59 |
| Trắng | `#FFFFFF` | 255, 255, 255 |

## Dùng nhanh

**README trên GitHub** — chép `logo/aot-logo-app-icon-460.png` vào repo (ví dụ `docs/assets/`). Bản này có ô nền Ink riêng nên rõ trên cả giao diện sáng lẫn tối:

```html
<p align="center"><img src="docs/assets/aot-logo-app-icon-460.png" width="140" alt="AoT"></p>
```

Muốn dùng logo không có ô nền thì phải tách hai bản theo giao diện, nếu không bản Ink sẽ chìm trên nền tối:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/aot-logo-white.svg">
  <img src="docs/assets/aot-logo-black.svg" width="140" alt="AoT">
</picture>
```

**Avatar GitHub org `aot-labs`** — tải lên `logo/aot-avatar-github-460.png` ở *Settings → Profile picture*.

**Website `aot.ap.vn`** — chép các file trong `web/` lên thư mục gốc của site, rồi dán nội dung `web/head-snippet.html` vào thẻ `<head>`:

```html
<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">
<meta name="theme-color" content="#121417">
```

## Chọn bản nào

| Nơi dùng | File |
|---|---|
| Nền sáng | `logo/aot-logo-black.svg` |
| Nền tối | `logo/aot-logo-white.svg` hoặc `logo/aot-logo-mono-f2a93b.svg` |
| Avatar, mạng xã hội | `logo/aot-avatar-github-460.png` |
| Dưới 64 px | `master/aot-favicon.svg` / `web/` |

Quy tắc đầy đủ: xem [HUONG-DAN.md](HUONG-DAN.md).

## Lưu ý

- Các nét trong SVG đang là `stroke`. Trước khi in, cắt decal hay thêu, chuyển nét thành đường viền bằng Inkscape hoặc Illustrator.
- Chưa tra cứu nhãn hiệu; nên kiểm tra trước khi đăng ký hoặc dùng thương mại.
