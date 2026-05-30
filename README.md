👁️ Hệ thống Cảnh báo Buồn ngủ & Gục đầu Thông minh
---

## ✨ Tính năng nổi bật

*   **📷 Real-time Face Tracking:** Nhận diện và theo dõi 468 điểm trên khuôn mặt ở thời gian thực (FPS cao) bằng MediaPipe Face Mesh.
*   **👀 Nhận diện Ngủ gật (Eye Aspect Ratio - EAR):** Tính toán độ mở của mắt. Tự động đánh giá trạng thái mắt (Mở tốt, nửa nhắm, đang nhắm).
*   **🙇 Nhận diện Gục đầu (Head Pitch):** Đo lường tỷ lệ hình học trên khuôn mặt để phát hiện hành vi gục đầu xuống.
*   **🔊 Âm thanh Cảnh báo Đa lớp:** 
    *   Tích hợp tiếng *BEEP* để đánh thức lập tức.
    *   Sử dụng API **Google Translate TTS** để đọc cảnh báo bằng Tiếng Việt chuẩn (có cơ chế Caching để không bị delay mạng).
*   **🎯 Tự động Hiệu chỉnh (Auto-Calibration):** Quét khuôn mặt người dùng trong vài giây đầu để tự động tính toán ngưỡng mắt mở/nhắm phù hợp với từng cá nhân.
*   **📊 Trực quan hóa dữ liệu (Data Viz):** Vẽ biểu đồ (Graph) theo dõi nhịp độ mắt trực tiếp trên thẻ Canvas.

---

## 🛠️ Công nghệ sử dụng

Dự án được xây dựng hoàn toàn bằng **Client-side Technologies** (Xử lý tại thiết bị của người dùng, không gửi dữ liệu video lên Server, đảm bảo 100% quyền riêng tư):

*   **Core AI:** [Google MediaPipe Face Mesh](https://google.github.io/mediapipe/solutions/face_mesh.html)
*   **Frontend:** Vanilla HTML5, CSS3, JavaScript (Không sử dụng Framework để tối ưu hiệu năng).
*   **Web APIs:**
    *   `WebRTC (getUserMedia)`: Truy cập luồng Video từ Webcam.
    *   `Canvas 2D API`: Vẽ đồ họa, biểu đồ và tracking box.
    *   `Web Audio API`: Tạo lập tần số âm thanh cảnh báo (Beep, Siren).

---

## 🧠 Cơ chế hoạt động (Thuật toán cốt lõi)

1.  **EAR (Eye Aspect Ratio):** Thuật toán trích xuất tọa độ 6 điểm (Landmarks) xung quanh mỗi mắt. Bằng cách tính khoảng cách Euclid giữa các điểm dọc và ngang, hệ thống đưa ra tỷ lệ EAR. Nếu EAR giảm xuống dưới ngưỡng được thiết lập (ví dụ: `< 0.20`), hệ thống xác định mắt đang nhắm.
2.  **Head Pitch Estimation:** Sử dụng các điểm mốc ở đỉnh trán, mũi và cằm để tính toán tỷ lệ chiều dọc. Nếu mũi di chuyển quá gần xuống cằm (theo góc nhìn 2D), hệ thống xác định người dùng đang cúi gập đầu.

---

## 🚀 Hướng dẫn cài đặt & Chạy ứng dụng

Vì đây là ứng dụng thuần Client-side, bạn không cần cài đặt Node.js hay Database.

1. Clone repository này về máy hoặc tải file code.
2. Để trình duyệt cấp quyền truy cập Webcam, file HTML cần được chạy trên một máy chủ cục bộ (Local Server) thay vì mở trực tiếp bằng đường dẫn `file://`.
3. Khuyến nghị sử dụng **VS Code** và cài đặt Extension **Live Server**.
4. Mở file `.html`, click chuột phải chọn `Open with Live Server`.
5. Cấp quyền Camera trên trình duyệt và nhấn nút **BẮT ĐẦU**.

---

## 🔮 Hướng phát triển tương lai (Roadmap)

*   [ ] Đưa thuật toán AI sang xử lý ngầm bằng **Web Worker** để giải phóng Main Thread, tăng độ mượt cho giao diện.
*   [ ] Nâng cấp thuật toán nhận diện gục đầu từ 2D sang **Tính toán ma trận xoay 3D (Pitch, Yaw, Roll)** để tăng độ chính xác khi người dùng nghiêng mặt.
*   [ ] Đóng gói thành **PWA (Progressive Web App)** để có thể cài đặt và sử dụng offline trên các thiết bị di động/màn hình xe hơi.
*   [ ] Hỗ trợ chế độ lái xe ban đêm (Kết nối với camera hồng ngoại).

---
*Dự án được phát triển nhằm mục đích nghiên cứu ứng dụng AI vào an toàn giao thông và nâng cao hiệu suất làm việc.*
