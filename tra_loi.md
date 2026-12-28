# Trả lời bài N1

## 1. Bề rộng phần tử `html` của `lich-chup.html` ở 390 px
- **Trước khi sửa:** `980 px` (do thiếu thẻ `<meta name="viewport">`, trình duyệt dùng khung nhìn mặc định 980 px rồi thu nhỏ lại nên chữ bị nhỏ li ti).
- **Sau khi sửa:** `390 px` (đã có `<meta name="viewport" content="width=device-width, initial-scale=1.0">`, khung nhìn khớp với bề rộng thiết bị).

## 2. Bề rộng mỗi ảnh ở 390 px, 768 px, 1280 px
*(Tính với `main` có `padding: 1rem` = 16 px mỗi bên, tổng vùng đệm ngang 32 px; giữa 3 ảnh trong `.photo-list` có 2 khoảng hở `gap: 1rem` = 32 px).*

- **Ở 390 px:**
  - Mỗi ảnh trong `.photo-list`: **358 px** (`390 - 32 = 358 px`).
  - Ảnh banner: **358 px**.
- **Ở 768 px:**
  - Mỗi ảnh trong `.photo-list`: **234.7 px** (`(768 - 32 - 32) / 3 = 704 / 3 ≈ 234.7 px`).
  - Ảnh banner: **736 px** (`768 - 32 = 736 px`).
- **Ở 1280 px:**
  - Mỗi ảnh trong `.photo-list`: **405.3 px** (`(1280 - 32 - 32) / 3 = 1216 / 3 ≈ 405.3 px`).
  - Ảnh banner: **1200 px** (bằng kích thước gốc `width="1200"` vì `1200 px < 1248 px`).