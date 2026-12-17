# Koh-RTA (Real-time Attack)

Game đua xe 3D WebGL 2 chạy trực tiếp trên trình duyệt, thuộc hệ sinh thái **Koh** — Việt hoá toàn bộ giao diện.

## Tính năng chính
- **Cung đường Passo Sera (24 km)**: 6 chặng liên tục từ hồ núi cao *Lago di Sera* đến ngọn hải đăng *Punta Stella* cùng 10 điểm ngắm cảnh.
- **3 mẫu siêu xe hãng KOHR**: *KOHR Apex R1* (flagship mặc định 920 mã lực, 368 km/h, gói khí động học carbon 3D & huy hiệu chrome KOHR), *KOHR Falco R*, *KOHR Strale 82* — tuỳ biến 8 màu sơn, 4 kiểu tem xe, 3 bề mặt sơn và 4 loại mâm xe.
- **Tay đua mặc định**: *Khánh Nguyễn*.
- **Nhiều chế độ chơi**: Lái tự do, Đua đường trường (6 xe), Chạy tính giờ (có xe bóng ma kỷ lục), Chế độ chụp ảnh chuyên sâu (khẩu độ, khoảng lấy nét, 7 góc máy).
- **Mô phỏng vật lý & thời tiết**: Đường ướt, mưa, nhiệt độ phanh, xì hơi/nổ lốp, hộp số tự động & lẫy chuyển số, hỗ trợ bàn phím, tay cầm và cảm ứng di động.

## Điều khiển cơ bản
- `W` / `↑`: Tăng tốc
- `S` / `↓`: Phanh / Lùi
- `A` `D` / `←` `→`: Đánh lái
- `Space`: Phanh tay
- `Z` / `X`: Về số / Lên số (khi bật Lẫy chuyển số)
- `C`: Đổi góc nhìn | `P`: Chế độ chụp ảnh | `R`: Khôi phục & sửa xe | `Esc`: Menu tạm dừng

## Triển khai
- Ứng dụng tĩnh (HTML/CSS/JS + WebGL 2 / Three.js), không cần bước build.
- Triển khai chính thức trên **Cloudflare Pages** (tài khoản `koh.hiep`): `https://koh-rta.pages.dev`
