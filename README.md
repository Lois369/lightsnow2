# Bốn mùa trên đồi

Cảnh 3D (Three.js) trong một hộp vuông: bốn mùa, ngày đêm tự chạy, thác nước, đường mòn lót đá,
cô gái đi dạo có hai chú mèo chạy theo. Một trang tĩnh duy nhất, không cần build.

## Chạy thử trên máy

Phải mở qua một máy chủ tĩnh (mở thẳng file có thể bị chặn tải model):

    npx serve .          # hoặc:  python -m http.server 8000

Rồi vào http://localhost:3000 (hoặc :8000).

## Cấu trúc

- `index.html`  toàn bộ cảnh (HTML + CSS + JS). Three.js nạp từ CDN jsdelivr qua importmap.
- `assets/`     model và texture CC0 từ Poly Haven (cỏ, hoa, dương xỉ, bụi cây, đá, vỏ cây, tuyết…).
- `_headers`    chặn công cụ tìm kiếm (Cloudflare Pages / Netlify).
- `archive/`    bản cũ và bản thử nghiệm (không đưa lên git).

## Sửa nhanh

- Lời nhắn ở góc trái trên: tìm `MESSAGES` trong `index.html`.
- Tham số URL để thử: `?s=winter|spring|summer|autumn`, `&t=giờ&auto=0` (đứng yên ở giờ đó),
  `&near=1` (cận cảnh), `&front=1|2` (nhìn nhân vật từ trước / bên trái), `&dbg=1|2` (kiểm tra đồ thị đường đi).
- Điều khiển: phím mũi tên / WASD, hoặc bấm vào đường mòn; trên điện thoại có nút điều hướng.

## Đưa lên mạng (repo private)

GitHub Pages miễn phí cần repo public. Để giữ repo private, dùng Cloudflare Pages hoặc Netlify:
kết nối repo, không cần lệnh build, thư mục xuất bản là thư mục gốc.
Trang có `<meta name="robots" content="noindex">` và `_headers` để không bị lập chỉ mục.

## Nguồn

Model/texture: Poly Haven (CC0). Three.js: MIT.
