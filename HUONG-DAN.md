# AoT — Hướng dẫn sử dụng logo

**AoT = Agent of Things** (Agentic of Things · AIoT = AI + IoT). Dùng cho `aot-labs/aot-hq` và `aot.ap.vn`.

## Ý tưởng

Một con chip IoT hiển thị như màn hình terminal: dòng trên là dấu nhắc `>_` của agent, dòng dưới là kết quả, chữ **AoT**.

- Chữ **A** vẽ như một đồ thị: đỉnh đặc là *agent*, hai chân rỗng là các *thiết bị*.
- Chữ **o** có chấm đặc ở giữa, lặp lại hình nút agent.
- Một **đường bus** chạy từ A qua o sang T: agent kết nối các thiết bị.

## Các file

| Thư mục / file | Dùng cho |
|---|---|
| `master/aot-logo.svg` | Logo chính (vuông). Bản gốc để chỉnh sửa |
| `master/aot-favicon.svg` | Favicon / app icon: cùng bố cục logo chính (chip 4 phía, `>_`, AoT), nét đậm hơn để còn đọc được ở 32 px |
| `master/aot-wordmark.svg` | Chỉ chữ AoT (có đường bus) |
| `logo/` | Logo vuông: đen, trắng, Amber, bản đặt trên nền, PNG 256/460/1024 |
| `logo/aot-avatar-github-460.png` | Avatar GitHub org `aot-labs`: logo chính màu Amber trên nền Ink (nguồn: `master/aot-avatar.svg`) |
| `logo/aot-logo-app-icon*.png` | App icon: logo (bản nét đậm) màu Amber trên ô Ink bo góc |
| `web/` | `favicon.ico`, favicon PNG, apple-touch-icon, icon PWA, `site.webmanifest`, `head-snippet.html` cho `aot.ap.vn` |
| `wordmark/` | Chữ AoT: đen, trắng, Amber, PNG 1200 px |
| `preview.html` | Trang xem tất cả các bản |

## Màu

| Tên | HEX | RGB | Dùng |
|---|---|---|---|
| Ink | `#121417` | 18, 20, 23 | Màu chính của logo, nền tối |
| Amber | `#F2A93B` | 242, 169, 59 | Màu nhấn; logo trên nền Ink |
| Trắng | `#FFFFFF` | 255, 255, 255 | Logo trên nền tối / ảnh |

Các cặp màu được dùng: Ink trên trắng · Amber trên Ink · trắng trên Ink.
**Không** đặt Amber trên nền trắng cho chữ nhỏ (độ tương phản thấp, khoảng 2:1).

## Kích thước tối thiểu

| Bản | Tối thiểu |
|---|---|
| Logo vuông (`aot-logo`) | **64 px** trên màn hình · 15 mm khi in |
| Dưới 64 px (favicon, tab, menu) | Dùng `aot-favicon` (cùng họa tiết, nét đậm); đọc rõ từ 32 px, ở 16 px chỉ còn nhận ra dáng chip |
| Chữ AoT (`aot-wordmark`) | Cao 20 px |

## Khoảng trống

Chừa quanh logo một khoảng trống tối thiểu bằng **chiều dài một chân chip** (khoảng 8% cạnh logo). Không đặt chữ, viền hay hình khác vào vùng này.

## Không được

- Kéo méo, xoay nghiêng, đổi tỷ lệ chiều ngang/dọc.
- Đổi màu ngoài bảng màu, thêm gradient, đổ bóng hay hiệu ứng.
- Bỏ đường bus, hoặc thay chữ A, o bằng font chữ thường.
- Dùng logo vuông có chữ ở kích thước dưới 64 px.
- Đặt logo lên ảnh rối mà không có nền Ink phía sau.

## Dùng nhanh

README trên GitHub:

```markdown
<p align="center"><img src="docs/assets/aot-logo.svg" width="160" alt="AoT"></p>
```

Website `aot.ap.vn`: chép các file trong `web/` lên thư mục gốc của site, rồi dán nội dung `web/head-snippet.html` vào thẻ `<head>`.

`web/favicon.svg` tự đổi sang màu Amber khi trình duyệt ở chế độ tối. `favicon.ico` và các PNG không đổi được, nên chúng chỉ là bản dự phòng cho trình duyệt cũ.

## Lưu ý

- Các nét trong file SVG đang là `stroke` (chưa chuyển thành vùng tô). Màn hình và web hiển thị đúng; trước khi gửi đi in, cắt decal hay thêu, cần dùng Inkscape/Illustrator chuyển nét thành đường viền (Stroke to Path / Outline Stroke).
- Chưa tra cứu nhãn hiệu. Trước khi đăng ký hay dùng thương mại, nên tìm kiếm nhãn hiệu (WIPO, Cục SHTT) và tìm ảnh ngược.
