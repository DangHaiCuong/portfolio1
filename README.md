# Portfolio — Đặng Hải Cường · Xưởng dựng phim

Trang portfolio một file (`index.html`), không cần build. Bố cục:

- **Hero "giữa xưởng"**: nhân vật 3D (`assets/character.png`) ngồi giữa, sáu màn hình kính bay quanh (showreel, thống kê, kênh, timeline, công cụ, dự án đang làm). Kéo chuột để xoay. Nếu chưa có `character.png`, trang tự dùng `assets/portrait.jpg`.
- **Showreel**: khung program monitor; bấm vào để mở video Drive.
- **Timeline tác phẩm**: cuộn trang để tua playhead qua các clip V1/V2/A1; màn hình phía trên đổi theo clip đang nằm dưới playhead.
- **Kênh**: dạng project bin.
- **Giới thiệu** và **Liên hệ** (export settings).

## Sửa nội dung

Mọi nội dung nằm trong `const CONFIG = {...}` ở cuối `index.html`: tagline, số liệu, kỹ năng, kênh, video (Google Drive ID). Video đầu tiên trong danh sách được dùng làm showreel.

## Xem thử trên máy

Mở `index.html` bằng trình duyệt, hoặc chạy `npx serve .` rồi vào http://localhost:3000.

Các file `.jsx` và `tokens.css` ở thư mục gốc là bản UI kit React cũ; trang mới không dùng chúng. Bản `index.html` cũ vẫn còn trong lịch sử git (commit `01d19e3`).
