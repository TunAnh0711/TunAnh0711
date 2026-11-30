# Tun

`@TunAnh0711` · `071107` · Việt Nam

Tôi xây các hệ thống nhỏ từ đầu đến cuối — parser nhị phân, runtime đồ hoạ, công cụ web tự động hoá. Ưu tiên code chạy được, ít phụ thuộc, và đọc lại được sau sáu tháng.

---

## Giới thiệu

Sinh viên Trường Đại học Thuỷ Lợi. Phần lớn thời gian dành cho việc đọc định dạng file, dựng engine nhỏ, và viết lại những thứ đã có sẵn để hiểu chúng chạy thế nào.

Ba hướng đang theo:

- **Đồ hoạ realtime trên web** — Three.js, WebGL, kiến trúc ECS.
- **Định dạng nhị phân & reverse engineering** — Source 2 demo, cấu trúc entity.
- **Công cụ tự động hoá** — Node thuần, không dependency, chạy cục bộ.

Nguyên tắc làm việc: tự viết khi học được nhiều hơn là import; thêm dependency khi thời gian đắt hơn hiểu biết.

---

## Kỹ năng

| Nhóm | Công nghệ | Áp dụng vào |
| :--- | :--- | :--- |
| Ngôn ngữ | `TypeScript` · `JavaScript` · `C++20` · `Java` · `HTML/CSS` | Toàn bộ dự án |
| Đồ hoạ & game | `Three.js` · `WebGL` · `bitecs` · `Canvas 2D` | MOBAGAME, HALF NIFE |
| Hệ thống | `Win32` · `.NET 10` · `UDP` · `protobuf` · `MSVC` | cs2-demoparser-cpp, ESP overlay |
| Web & tooling | `Node.js` · `REST` · `WebSocket` · `ffmpeg` · `Git` | AUTO-DKMH-TLU, madstore |

---

## Dự án

### Đồ hoạ & game

- **[MOBAGAME](https://github.com/TunAnh0711/MOBAGAME)** — Aether Rift 3D: MOBA 3D chạy hoàn toàn trên trình duyệt, không server, không tài khoản. Bản đồ 240×240, 5 tướng với 20 kỹ năng, 9 bot, mô phỏng ECS cố định 30Hz.
  <br><sub>`TypeScript` · `Three.js` · `bitecs` · `WebGL`</sub>

- **[VNXX](https://github.com/TunAnh0711/VNXX)** — HALF NIFE: roguelite bắn sinh tồn góc nhìn từ trên xuống, bối cảnh lò phản ứng đã chết. 5 màn, 5 boss ba phase, 20 vũ khí, 53 thẻ nâng cấp, co-op LAN.
  <br><sub>`JavaScript` · `Canvas 2D` · `WebSocket`</sub>

### Hệ thống & phân tích nhị phân

- **[cs2-demoparser-cpp](https://github.com/TunAnh0711/cs2-demoparser-cpp)** — Hiện thực lại từ đầu định dạng demo Source 2 bằng C++20: đọc file `.dem`, dựng lại entity graph, phân giải vị trí và loadout của từng người chơi, xuất radar động kèm bảng điểm. Không game file, không thư viện ngoài.
  <br><sub>`C++20` · `protobuf` · `MSVC` · `Win32`</sub>

- **[minecraft-esp-external](https://github.com/TunAnh0711/minecraft-esp-external)** — Overlay ESP chạy ngoài tiến trình game theo kiến trúc hai process: Fabric bridge chiếu 3D→2D rồi truyền qua UDP nội bộ, overlay .NET vẽ bằng Win32 và tự loại khỏi capture của OBS.
  <br><sub>`Java` · `Fabric` · `.NET 10` · `Win32`</sub>

### Web & tự động hoá

- **[AUTO-DKMH-TLU](https://github.com/TunAnh0711/AUTO-DKMH-TLU)** — Công cụ đăng ký học phần tự động cho sinh viên Đại học Thuỷ Lợi. Node thuần không `npm install`, ghim TLS CA của cổng trường, hai chế độ proxy/test, tự treo đợi khi lớp FULL.
  <br><sub>`JavaScript` · `Node.js` · `TLS`</sub>

- **[madstore](https://github.com/TunAnh0711/madstore)** — Cửa hàng tài khoản premium và nạp game dựng lại từ đầu: front-end tĩnh không bundler, lớp API nội bộ, đăng nhập, ví, giỏ hàng và đơn hàng thật. Chạy offline, không dependency.
  <br><sub>`JavaScript` · `Node.js` · `REST`</sub>

- **[dsh-wallpaper-engine-vi](https://github.com/TunAnh0711/dsh-wallpaper-engine-vi)** — Đưa wallpaper Wallpaper Engine lên web: scene render WebGL thời gian thực, tự hạ cấp sang MP4 hoặc khung tĩnh khi thiếu tài nguyên, kèm bản Việt hoá toàn bộ giao diện.
  <br><sub>`JavaScript` · `WebGL` · `ffmpeg`</sub>

### Lưu trữ

- **[doctruyen-v1](https://github.com/TunAnh0711/doctruyen-v1)** — Thử nghiệm đọc truyện trên web, bản đầu tay trước khi chuyển sang các dự án có build và kiến trúc rõ ràng.
  <br><sub>`HTML` · `CSS`</sub>

---

## Hiện tại

Đang triển khai parser demo Source 2 và lớp radar overlay. Tiếp theo: mở rộng hỗ trợ sang các bản build mới và tách phần render khỏi phần đọc.

---

## Liên hệ

| Kênh | Liên kết |
| :--- | :--- |
| GitHub | [github.com/TunAnh0711](https://github.com/TunAnh0711) |
| Email | [tun228922@gmail.com](mailto:tun228922@gmail.com) |
| Khu vực | Việt Nam · GMT+7 |

Mở cho trao đổi về parser, đồ hoạ web, và công cụ nhỏ.

---

[Tất cả repository](https://github.com/TunAnh0711?tab=repositories)
