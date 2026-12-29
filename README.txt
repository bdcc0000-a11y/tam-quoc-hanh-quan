TAM QUỐC HÀNH QUÂN v7 (112 TƯỚNG • TỐI ƯU IPHONE SE 2 • LAZY-LOAD)
==================================================================

Cấu trúc gói:
- index.html        : Mã nguồn chính (< 1 MB, tải tức thì)
- assets/sheets/    : 496 sprite sheet WebP/PNG tải theo nhu cầu (lazy-load + LRU cache 24 sheet)

Cách chạy mượt nhất (đặc biệt trên iPhone SE 2):
1. Đưa thẳng thư mục này lên GitHub Pages, Cloudflare Pages, Netlify hoặc Vercel.
2. Hoặc chạy thử trên máy tính / LAN cho điện thoại truy cập:
   Mở Terminal tại thư mục giải nén và chạy:
     python3 -m http.server 8080
   Sau đó mở trình duyệt vào: http://localhost:8080 (hoặc http://<IP-máy-tính>:8080 trên iPhone).

Lưu ý: Mở qua HTTP/HTTPS (thay vì mở file:// trực tiếp) giúp avatar đồng bộ theo Bậc biến hình hoạt động trọn vẹn 100% không bị chặn bảo mật trình duyệt.
