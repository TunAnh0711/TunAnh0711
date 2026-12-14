<div align="center">

<h1>Hi, I'm Tun 👋</h1>

<p><strong>@TunAnh0711</strong> · Sinh viên <strong>UET-VNU</strong> · Việt Nam (GMT+7)</p>

<p>
  <em>Xây hệ thống từ đầu đến cuối — từ hook DirectX / IL2CPP, overlay chống lộ stream ngoài tiến trình,<br/>
  đến công cụ tự động hoá chạy cục bộ ít phụ thuộc.</em>
</p>

<p>
  <a href="https://github.com/TunAnh0711"><img src="https://img.shields.io/badge/GitHub-@TunAnh0711-181717?style=flat-square&logo=github" alt="GitHub @TunAnh0711" /></a>
  <img src="https://img.shields.io/badge/Discord-@users__0711-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord @users_0711" />
  <a href="mailto:tun228922@gmail.com"><img src="https://img.shields.io/badge/Email-tun228922%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Location-Vietnam%20(GMT%2B7)-00B894?style=flat-square" alt="Vietnam GMT+7" />
</p>

</div>

---

## 🔥 3 Dự án chính · Featured Projects

| Dự án | Lĩnh vực & Stack | Tóm tắt |
| :--- | :--- | :--- |
| ⚡ **[PetitPlanet-Photon](https://github.com/TunAnh0711/PetitPlanet-Photon)** | `C++20` · `DX11/12` · `ImGui` · `IL2CPP` | Bảng hỗ trợ trong game cho *Petit Planet* (VI / EN / ZH) với Automation, ESP, TuTu Card ESP & `FaultGuard` |
| 🧱 **[minecraft-esp-external](https://github.com/TunAnh0711/minecraft-esp-external)** | `Java 25` · `Fabric 26.3` · `.NET 10` · `Win32` | Overlay ESP chạy ngoài tiến trình Minecraft qua UDP `240Hz`, ẩn hoàn toàn khỏi OBS Capture |
| 🎓 **[AUTO-DKMH-TLU](https://github.com/TunAnh0711/AUTO-DKMH-TLU)** | `JavaScript` · `Node.js` · `TLS Pinning` | Công cụ tự động đăng ký học phần Đại học Thủy Lợi chạy cục bộ (`localhost`), không dependency |

---

### ⚡ 1. [PetitPlanet-Photon](https://github.com/TunAnh0711/PetitPlanet-Photon)

<p>
  <img src="https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++20" />
  <img src="https://img.shields.io/badge/DirectX-11%20%7C%2012-6C5CE7?style=flat-square" alt="DX11 / DX12" />
  <img src="https://img.shields.io/badge/UI-Dear%20ImGui%20%2B%20MinHook-00B4D8?style=flat-square" alt="ImGui + MinHook" />
  <img src="https://img.shields.io/badge/Runtime-IL2CPP%20x64-F39C12?style=flat-square" alt="IL2CPP x64" />
  <img src="https://img.shields.io/badge/Lang-VI%20%C2%B7%20EN%20%C2%B7%20ZH-00B894?style=flat-square" alt="VI EN ZH" />
</p>

> Bảng hỗ trợ trong game cho **Petit Planet (星布谷地)** trên Windows x64 — thiết kế modular, giao diện đa ngôn ngữ (VI / EN / ZH) và ưu tiên độ ổn định khi vận hành.

- **Automation & QoL:** Thu hoạch theo khu vực, tưới nụ hoa theo lô, câu cá *Instant Hook* + *Auto-Reel* tự dọn âm thanh cuộn dây, *Auto-Cook* đa phần, nhận thưởng hằng ngày 1 chạm & tua nhanh / bỏ qua hội thoại.
- **World ESP & TuTu Card ESP:** Hiển thị kiểu *Iris Pill* / *2D Box*, lọc sinh vật Hiếm (Tím) & Huyền Thoại (Vàng), chống đè chữ, kèm bảng nổi giải mã bài đối thủ TuTu theo thời gian thực.
- **Safety-First Architecture:** Cơ chế `FaultGuard` cô lập lỗi SEH theo từng module, `Safe Mode` kiểm tra build `GameAssembly.dll` khi game cập nhật, phím <kbd>End</kbd> *Panic Stop* tức thì & bộ unit test độc lập (`Photon_Tests`).

---

### 🧱 2. [minecraft-esp-external](https://github.com/TunAnh0711/minecraft-esp-external)

<p>
  <img src="https://img.shields.io/badge/Minecraft-26.3%20(Fabric)-52A535?style=flat-square&logo=minecraft&logoColor=white" alt="Minecraft 26.3" />
  <img src="https://img.shields.io/badge/Java-25%2B-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 25+" />
  <img src="https://img.shields.io/badge/.NET%2010-Win32%20Overlay-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 10 Win32" />
  <img src="https://img.shields.io/badge/OBS-Stream%20Proof-00C853?style=flat-square" alt="Stream Proof OBS" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License" />
</p>

> Overlay ESP chạy hoàn toàn **ngoài tiến trình Minecraft** — vô hình tuyệt đối trước OBS Game Capture, Window Capture và Display Capture.

- **Kiến trúc 2 tiến trình sạch:** Không inject DLL, không đọc/ghi bộ nhớ ngoài tiến trình — *Fabric Bridge* chiếu tọa độ 3D→2D và truyền gói JSON v2 qua UDP nội bộ tới `240Hz`.
- **Fail-Closed chống lộ Stream:** Áp dụng Win32 `WDA_EXCLUDEFROMCAPTURE` và kiểm tra ngược mỗi tick cho cả khung 3D, Status HUD lẫn *Director Menu* (<kbd>F9</kbd> song ngữ VI/EN).
- **Độ trễ `< 1ms`:** Parse JSON không cấp phát (`Utf8JsonReader`), bù rung shader Iris, đi kèm `mock_sender.py` để test offline và bộ automated tests cho cả Overlay lẫn Fabric Mod.

---

### 🎓 3. [AUTO-DKMH-TLU](https://github.com/TunAnh0711/AUTO-DKMH-TLU)

<p>
  <img src="https://img.shields.io/badge/JavaScript-Node.js-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Dependencies-Zero%20(Native%20Node)-00B894?style=flat-square" alt="Zero Dependencies" />
  <img src="https://img.shields.io/badge/Security-TLS%20CA%20Pinning-0984E3?style=flat-square" alt="TLS Pinning" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License" />
</p>

> Công cụ tự động đăng ký học phần chạy hoàn toàn **cục bộ (`localhost`)** dành cho sinh viên Đại học Thủy Lợi (TLU).

- **Node.js thuần 100%:** Không cần `npm install`, ghim chứng chỉ TLS CA cổng trường và không thu thập hay gửi `Bearer Token` / cookie ra bất kỳ máy chủ ngoài nào.
- **Đăng ký thông minh:** Giãn nhịp request ngẫu nhiên tránh quá tải server, tự bám đợi khi lớp FULL, hỗ trợ tải lại lịch & hủy lớp học phần trực tiếp trên giao diện web nội bộ.
- **Kiểm soát trực quan:** Tích hợp chế độ proxy / test, bảng `Result` theo dõi trạng thái từng môn theo thời gian thực và nút xóa bộ nhớ đệm lỗi riêng cho từng lớp.

---

## 🛠️ Công nghệ & Hướng tập trung · Tech Stack & Focus

| Nhóm | Công nghệ | Định hướng |
| :--- | :--- | :--- |
| **Languages** | `C++20` · `C# / .NET 10` · `Java` · `TypeScript` · `JavaScript` | Nền tảng cho hệ thống hiệu năng cao & công cụ web |
| **Systems & Graphics** | `Win32 API` · `DirectX 11/12` · `IL2CPP` · `CMake / MSVC` · `Three.js / WebGL` | Hook runtime, overlay trong suốt, parser nhị phân & đồ họa 3D |
| **Web & Tooling** | `Node.js` · `REST / WebSocket` · `TLS` · `Git` | Tự động hoá cục bộ không phụ thuộc ngoài |

- **Systems & Reverse Engineering:** Đọc định dạng nhị phân, runtime IL2CPP, Win32 hooking & kiến trúc cách ly lỗi.
- **Đồ họa & Overlay thời gian thực:** DirectX 11/12, Win32 transparent overlay, Three.js / WebGL & ECS.
- **Công cụ tự động hoá cục bộ:** Node thuần, ít hoặc không phụ thuộc ngoài, giữ toàn quyền kiểm soát dữ liệu trên máy người dùng.

> *Nguyên tắc làm việc: Tự viết khi học được nhiều hơn là import; chỉ thêm dependency khi thời gian đắt hơn sự thấu hiểu — ưu tiên code chạy được, gọn và đọc lại được sau nhiều tháng.*

---

## 📦 Một số dự án khác · Other Projects

<details>
<summary><strong>Xem thêm các repository tiêu biểu khác (nhấn để mở rộng)</strong></summary>

| Dự án | Ngôn ngữ | Mô tả ngắn |
| :--- | :--- | :--- |
| **[cs2-demoparser-cpp](https://github.com/TunAnh0711/cs2-demoparser-cpp)** | `C++20` | Parser định dạng file demo Source 2 viết từ đầu bằng C++20: dựng entity graph, vị trí & loadout, xuất radar động kèm bảng điểm |
| **[PetitPlanet-Fps-Unlocker](https://github.com/TunAnh0711/PetitPlanet-Fps-Unlocker)** | `C#` | Công cụ mở khóa giới hạn khung hình (FPS) cho *Petit Planet* |
| **[MOBAGAME](https://github.com/TunAnh0711/MOBAGAME)** | `TypeScript` | *Aether Rift 3D* — MOBA 3D chạy hoàn toàn trên trình duyệt với Three.js + `bitecs` ECS 30Hz (bản đồ 240×240, 5 tướng, 20 kỹ năng) |
| **[VNXX](https://github.com/TunAnh0711/VNXX)** | `JavaScript` | *HALF NIFE* — roguelite bắn sinh tồn top-down trên Canvas 2D (5 màn, 5 boss 3 phase, 20 vũ khí, co-op LAN WebSocket) |
| **[Discord-Lyrics](https://github.com/TunAnh0711/Discord-Lyrics)** | `TypeScript` | Hiển thị lời bài hát realtime trên Discord |
| **[madstore](https://github.com/TunAnh0711/madstore)** | `JavaScript` | Nền tảng cửa hàng dịch vụ & nạp game viết bằng Node thuần, không dependency, đầy đủ ví, giỏ hàng và đơn hàng |
| **[dsh-wallpaper-engine-vi](https://github.com/TunAnh0711/dsh-wallpaper-engine-vi)** | `JavaScript` | Đưa scene WebGL của Wallpaper Engine lên web kèm UI tùy biến và bản Việt hóa |

</details>

---

<div align="center">

### 📬 Liên hệ · Contact

Mở cho trao đổi về **Reverse Engineering**, **Systems / Graphics**, **Overlay**, và **Automation Tooling**.

<p>
  <a href="https://github.com/TunAnh0711">GitHub (@TunAnh0711)</a> ·
  Discord <code>@users_0711</code> ·
  <a href="mailto:tun228922@gmail.com">tun228922@gmail.com</a> ·
  <a href="https://github.com/TunAnh0711?tab=repositories">Tất cả Repositories →</a>
</p>

</div>
