# Nexus Command 🎛️

![Nexus Command Banner](client/public/icon-512.png)

*A premium, sci-fi inspired System Control Console & Telemetry Dashboard.*
*(Cuộc điều khiển và Giám sát hệ thống máy tính giao diện Sci-Fi cao cấp)*

---

## 🇺🇸 English

### Overview
**Nexus Command** is a full-stack application that turns any mobile device or tablet into a powerful PC macro pad and hardware monitoring dashboard. 

The application architecture features a stunning sci-fi aesthetic frontend designed primarily for iPad/mobile devices, and a **Standalone Windows executable (.exe)** server that runs silently from your PC's System Tray. The server handles real-time telemetry (via Libre Hardware Monitor) and robust macro execution capable of hardware-level keypress simulations.

### Features
- 📊 **Real-time Hardware Telemetry:** Monitor CPU, GPU, RAM, network speeds, and temperatures.
- ⌨️ **Advanced Macro Pad:** Create mult-step macros, launch apps, control media, and simulate complex hotkeys.
- 📱 **PWA Support:** Install directly to your iOS/Android home screen for a native app experience.
- 🎨 **Sci-Fi Aesthetic:** Highly polished "command center" UI with glowing gauges and sparkline charts.

### Prerequisites
1. **Node.js** (v18+)
2. **[Libre Hardware Monitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor)** (LHM) running on your PC.

### Installation
1. Clone this repository.
2. Install Server dependencies:
   ```bash
   cd server
   npm install
   ```
   *(Note: The server uses Windows-specific APIs for low-level keyboard simulation).*
3. Install Client dependencies:
   ```bash
   cd client
   npm install
   ```

### Running the App
1. **Start Libre Hardware Monitor**
   - Must be run as **Administrator** to read hardware sensors correctly.
   - Go to `Options` -> `Remote Web Server` -> `Run`.
   - Ensure the Port is set to `8085`.
   - **Crucial:** You must allow port `8085` through your **Windows Defender Firewall** (Incoming Rules) so the app can read telemetry from your iPad/Phone.
2. **Start the Nexus Server**
   ```bash
   cd server
   npm run build:exe
   ```
   *(Double-click the generated `nexus-command-server.exe` to run it silently in your Windows System Tray. The server will automatically generate a random Security PIN and run on port 3001 by default).*
3. **Start the Nexus Client**
   - **Web App (Recommended):** Simply visit the live deployed client at [https://nexus-command-flax.vercel.app/](https://nexus-command-flax.vercel.app/) directly from your iPad, Tablet, or Phone browser.
   - **Local Dev:**
   ```bash
   cd client
   npm run dev
   ```
   *(Runs on port 5173 by default)*

### Usage & Setup
1. On your Mobile device (connected to the same Wi-Fi as your PC), open the live app: [https://nexus-command-flax.vercel.app/](https://nexus-command-flax.vercel.app/) (or `http://<YOUR_PC_LOCAL_IP>:5173` if running locally).
2. Navigate to the **Settings** tab (⚙️ icon).
3. Enter your PC's Local IP address (e.g., `192.168.1.5`).
4. Keep LHM Port at `8085` and Control Port at `3000`.
5. Check the **Monitor** tab to select the hardware sensors you want to track.
6. Check the **Macro** tab to create profiles and assign custom shortcut buttons.
7. **Pro Tip:** On iOS Safari or Android Chrome, use the "Add to Home Screen" option to install Nexus Command as a full-screen standalone app!

---

## 🇻🇳 Tiếng Việt

### Tổng quan
**Nexus Command** là một ứng dụng full-stack giúp biến mọi thiết bị di động hoặc máy tính bảng thành một bàn phím macro mạnh mẽ kiêm bảng điều khiển giám sát phần cứng PC. 

Cấu trúc của ứng dụng bao gồm một Frontend giao diện sci-fi (khoa học viễn tưởng) tuyệt đẹp được tối ưu cho màn hình iPad/Mobile, và một **Máy chủ hoàn toàn độc lập (Standalone .exe)** chạy ngầm nhẹ nhàng dưới góc phải màn hình tính (Windows System Tray). Máy chủ này phụ trách việc thu thập thông số theo thời gian thực (thông qua Libre Hardware Monitor) và khả năng thực thi macro ở cấp độ mô phỏng trực tiếp phần cứng.

### Tính năng
- 📊 **Giám sát phần cứng thời gian thực:** Theo dõi CPU, GPU, RAM, tốc độ mạng và nhiệt độ.
- ⌨️ **Bàn phím Macro nâng cao:** Tạo macro nhiều bước, khởi chạy ứng dụng, điều khiển media, và mô phỏng các tổ hợp phím phức tạp.
- 📱 **Hỗ trợ PWA:** Cài đặt trực tiếp vào màn hình chính iOS/Android để sử dụng như một native app.
- 🎨 **Giao diện Sci-Fi:** Giao diện "trung tâm chỉ huy" được trau chuốt tỉ mỉ với các vòng đo và biểu đồ phát sáng.

### Yêu cầu hệ thống
1. **Node.js** (v18+)
2. **[Libre Hardware Monitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor)** (LHM) đang chạy trên PC của bạn.

### Cài đặt
1. Tải source code về máy.
2. Cài đặt các thư viện cho Server:
   ```bash
   cd server
   npm install
   ```
   *(Lưu ý: Server sử dụng Windows API để mô phỏng bàn phím ở cấp độ phần cứng).*
3. Cài đặt các thư viện cho Client:
   ```bash
   cd client
   npm install
   ```

### Chạy ứng dụng
1. **Khởi chạy Libre Hardware Monitor**
   - Bắt buộc phải chạy phần mềm dưới quyền **Administrator** (Quản trị viên) để có thể đọc được cảm biến phần cứng.
   - Vào `Options` -> `Remote Web Server` -> Chọn `Run`.
   - Đảm bảo Port được đặt là `8085`.
   - **Quan trọng:** Bạn bắt buộc phải mở port `8085` trong **Windows Defender Firewall** (Inbound Rules) thì điện thoại/iPad mới có thể lấy được dữ liệu nhiệt độ từ PC.
2. **Khởi chạy Nexus Server**
   ```bash
   cd server
   npm run build:exe
   ```
   *(Nhấp đúp chuột vào file `nexus-command-server.exe` vừa tạo ra để khởi động nó chạy ngầm dưới System Tray Windows của bạn. Máy chủ sẽ tự động đẻ ra 1 mã PIN bảo mật ngẫu nhiên và chạy trên port 3001 theo mặc định).*
3. **Khởi chạy Nexus Client**
   - **Web App (Khuyên dùng):** Truy cập thẳng vào app đã được deploy tại [https://nexus-command-flax.vercel.app/](https://nexus-command-flax.vercel.app/) thông qua trình duyệt trên iPad, Tablet hoặc Điện thoại của bạn.
   - **Chạy Local (Dev):**
   ```bash
   cd client
   npm run dev
   ```
   *(Chạy trên port 5173 theo mặc định)*

### Hướng dẫn sử dụng
1. Trên thiết bị di động (kết nối cùng mạng Wi-Fi với PC máy chủ), mở trình duyệt web và truy cập vào app: [https://nexus-command-flax.vercel.app/](https://nexus-command-flax.vercel.app/) (hoặc `http://<IP_LAN_CỦA_PC>:5173` nếu bạn tự chạy code local).
2. Chuyển sang tab **Settings** (biểu tượng ⚙️).
3. Nhập địa chỉ Local IP của PC của bạn (ví dụ: `192.168.1.5`).
4. Giữ nguyên LHM Port là `8085` và Control Port là `3000`.
5. Trong tab **Monitor**, chọn các cảm biến phần cứng mà bạn muốn hiển thị lên màn hình.
6. Trong tab **Macro**, tạo các Profile và gán chức năng cho các nút bấm custom.
7. **Mẹo:** Trên iOS Safari hoặc Android Chrome, hãy dùng tính năng "Thêm vào màn hình chính" (Add to Home Screen) để cài đặt Nexus Command thành một ứng dụng độc lập toàn màn hình siêu mượt!
