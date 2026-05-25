# Ocean Love 🌊🚢🐦

[![Three.js](https://img.shields.io/badge/Three.js-r160-black?style=for-the-badge&logo=three.js)](https://threejs.org/)
[![Vite](https://img.shields.io/badge/Vite-5.x-646CFF?style=for-the-badge&logo=vite)](https://vitejs.dev/)
[![GSAP](https://img.shields.io/badge/GSAP-3.12-green?style=for-the-badge)](https://gsap.com/)
[![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)](#)

Dự án đồ họa 3D tương tác đại dương premium được xây dựng trên nền tảng **Three.js** kết hợp custom shaders nâng cao và mô phỏng bầy đàn vật lý thời gian thực. Giao diện Web được thiết kế hoàn chỉnh, trực quan và tối ưu hóa hiệu suất hiển thị.

---

<h3 align="center">📸 Giao diện ứng dụng</h3>
<p align="center">
  <img src="docs/media/ocean_preview_1.png" width="49%" alt="Ocean Preview 1" />
  <img src="docs/media/ocean_preview_2.png" width="49%" alt="Ocean Preview 2" />
</p>
<p align="center">
  <img src="docs/media/ocean_preview_3.png" width="32%" alt="Ocean Preview 3" />
  <img src="docs/media/ocean_preview_4.png" width="32%" alt="Ocean Preview 4" />
  <img src="docs/media/ocean_preview_5.png" width="32%" alt="Ocean Preview 5" />
</p>

---

## ⚡ Các tính năng cốt lõi

### 1. Mô phỏng biển động & Tàu Black Pearl dập dềnh
*   **Vật lý sóng biển nâng cao**: Sóng biển chuyển động tự nhiên dựa trên thuật toán hình học sóng biển của Three.js Ocean shader.
*   **Động lực học Tàu 3D**: Tải mô hình tàu cướp biển Black Pearl chi tiết (OBJ/MTL). Tàu tự động dập dềnh, nghiêng lắc đồng bộ hoàn hảo theo nhịp độ cao và độ dốc của các ngọn sóng.
*   **Hệ thống đèn bão động**: Đèn cabin và đèn lồng trên boong phát sáng nhấp nháy thực tế theo chu kỳ động.

### 2. Đàn Hải Âu tương tác thông minh (Boids Simulation)
*   **Thuật toán bầy đàn**: Áp dụng mô hình **Boids** (Tách đàn, Căn hàng, Giao hội) giúp hàng chục chú chim hải âu bay lượn ngẫu nhiên xung quanh tàu mà không đâm vào nhau.
*   **Animation sống động**: Đàn chim có hoạt cảnh vỗ cánh lệch pha tự nhiên.
*   **Tương tác thông minh (Raycasting)**:
    *   **Hover**: Di chuột qua chú chim bất kỳ sẽ kích hoạt highlight phát sáng vàng dạ quang.
    *   **Click**: Nhấn chuột vào một chú chim bất kỳ để Camera tự động khóa mục tiêu và bám đuổi theo hành trình bay của chú chim đó.

### 3. Tán xạ ánh sáng khí quyển vật lý (Atmospheric Scattering)
*   **Ánh sáng tự nhiên**: Tùy chỉnh các thông số Rayleigh, Mie và Turbidity mô phỏng chính xác tán xạ ánh sáng mặt trời qua bầu khí quyển, mang lại chiều sâu không gian tốt nhất.
*   **Mây động nhiều lớp**: Bầu trời được phủ các lớp mây trôi tự nhiên thay đổi theo hướng gió.
*   **Bảng điều khiển GUI trực quan**: Tích hợp bộ công cụ tinh chỉnh trực tiếp các thông số của biển, mây, tốc độ gió, và độ sáng mặt trời thời gian thực ngay trên trình duyệt.

---

## 🛠️ Công nghệ sử dụng
*   **Core Engine**: Three.js (WebGL 3D Rendering)
*   **Animation**: GSAP (GreenSock Animation Platform) để mượt hóa chuyển động Camera.
*   **Build Tool**: Vite (Môi trường dev cực nhanh, bundle tối ưu).
*   **Shader**: Custom GLSL Shaders mô phỏng mặt nước và tán xạ ánh sáng bầu trời.

---

## 🚀 Hướng dẫn chạy cục bộ (Local Development)

Yêu cầu máy tính của bạn đã được cài đặt sẵn [Node.js](https://nodejs.org/).

### Bước 1: Khởi chạy dự án
Mở CMD hoặc PowerShell tại thư mục dự án và thực hiện các lệnh sau:

```bash
# 1. Cài đặt các dependencies cần thiết
npm install

# 2. Khởi chạy Server phát triển cục bộ
npm run dev
```

### Bước 2: Truy cập ứng dụng
Sau khi khởi chạy thành công, mở trình duyệt của bạn và truy cập địa chỉ hiển thị trên terminal:
*   Mặc định: `http://localhost:5173` (hoặc cổng được Vite hiển thị).

---

## 📂 Cấu trúc dự án chính
```text
├── 3dmodel/                 # Chứa các mô hình 3D (Tàu Black Pearl, Hải âu)
├── docs/
│   └── media/               # Chứa hình ảnh demo, screenshot dự án
├── src/                     # Source code logic xử lý Three.js & vật lý sóng
├── styles/                  # Định dạng CSS giao diện
├── index.html               # Trang khởi chạy chính của ứng dụng
├── package.json             # Khai báo thư viện dependencies (Three.js, GSAP...)
└── vite.config.js           # Cấu hình Vite bundler
```
