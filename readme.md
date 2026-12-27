# 📱 Simple Math App — MIT App Inventor

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=flat&logo=android&logoColor=white)
![Built With](https://img.shields.io/badge/Built%20With-MIT%20App%20Inventor-FF9900?style=flat)
![License](https://img.shields.io/badge/License-MIT-blue.svg)

Một ứng dụng Android đơn giản được xây dựng bằng nền tảng lập trình kéo-thả **MIT App Inventor**, thực hiện chức năng tính tổng hai số $A + B$ với giao diện đa màn hình trực quan và dễ tiếp cận cho người mới bắt đầu.

---

## ✨ Tính năng chính

* **Điều hướng đa màn hình (3 Screens):** Chuyển đổi mượt mà giữa màn hình chính, màn hình thông tin tác giả và màn hình tính toán.
* **Nhập liệu an toàn (`NumbersOnly`):** Giới hạn bàn phím chỉ nhận giá trị số, ngăn ngừa lỗi nhập ký tự văn bản.
* **Kiểm tra dữ liệu đầu vào (Input Validation):** Tự động phát hiện ô nhập bị bỏ trống và hiển thị cảnh báo thông qua `Notifier` trước khi thực hiện phép tính.
* **Xử lý & hiển thị kết quả tức thì:** Tính toán phép cộng $A + B$ và xuất kết quả trực tiếp ra giao diện.

---

## 🛠️ Về công cụ MIT App Inventor

**MIT App Inventor** là môi trường phát triển ứng dụng di động trực tuyến sử dụng ngôn ngữ lập trình trực quan dạng khối (Block-based programming):

* **Không cần cài đặt SDK nặng:** Chạy trực tiếp trên trình duyệt web, đồng bộ lưu trữ trên đám mây.
* **Phân tách rõ Giao diện & Logic:**
  * **Designer:** Kéo thả các thành phần UI (`Screen`, `Label`, `TextBox`, `Button`, `Notifier`) và cấu hình thuộc tính trực quan.
  * **Blocks:** Lắp ghép các khối sự kiện và luồng điều khiển như mảnh ghép Lego, loại bỏ hoàn toàn lỗi cú pháp gõ phím.
* **Đóng gói nhanh:** Hỗ trợ xuất trực tiếp tệp cài đặt `.apk` hoặc tạo mã QR để triển khai sang thiết bị Android trong vài phút.

---

## 🏗️ Kiến trúc ứng dụng & Luồng hoạt động

```text
┌─────────────────────────────┐
│          Screen1            │
│  (Màn hình chính / Đề bài)  │
└──────┬───────────────┬──────┘
       │               │
       ▼               ▼
┌─────────────┐ ┌─────────────┐
│   Screen2   │ │   Screen3   │
│ (Tác giả)   │ │ (Giải toán) │
└─────────────┘ └─────────────┘
```

### 1. `Screen1` — Màn hình chính
* **UI Components:** `Label1` (mô tả bài toán), `Button1` (*Vào giải toán*), `Button2` (*Xem info tác giả*).
* **Logic:** Sử dụng khối `open another screen` để điều hướng sang `Screen3` hoặc `Screen2` khi người dùng nhấn nút tương ứng.

### 2. `Screen2` — Thông tin tác giả
* **UI Components:** Các `Label` hiển thị thông tin cá nhân/tác giả dự án và `Button1` (*Quay lại*).
* **Logic:** Điều hướng quay trở về `Screen1`.

### 3. `Screen3` — Màn hình tính toán ($A + B$)
- **UI Components:** `TextBox1` (số A), `TextBox2` (số B), `Button1` (Giải), `Label3` (hiển thị Output), `Notifier1` (cảnh báo lỗi), `Button2` (Quay lại).
- **Logic xử lý:**
  1. Kiểm tra điều kiện `(TextBox1.Text != "") and (TextBox2.Text != "")`.
  2. Nếu hợp lệ: Thực hiện phép cộng `TextBox1.Text + TextBox2.Text` và gán trực tiếp giá trị kết quả lên `Label3.Text`.
  3. Nếu thiếu dữ liệu: Gọi `Notifier1.ShowAlert` với thông báo `"Vui lòng nhập đủ 2 số a và b !"`.

---

## 📦 Build & Cài đặt

### Xuất gói cài đặt từ MIT App Inventor
1. Trên thanh menu của dự án, chọn **Build** $\rightarrow$ **Android App (.apk)**.
2. Sau khi biên dịch hoàn tất, hệ thống cung cấp hai tùy chọn triển khai:
   * **File `.apk`:** Tệp gói cài đặt Android hoàn chỉnh dùng để cài trực tiếp lên máy ảo hoặc thiết bị Android.
   * **Mã QR:** Liên kết tải nhanh tệp `.apk` từ máy chủ MIT (hiệu lực trong 2 giờ), thuận tiện quét trực tiếp bằng camera điện thoại mà không cần cáp kết nối.

### Cài đặt trên thiết bị / Máy ảo Android
* **Trên máy ảo Android (BlueStacks, LDPlayer, Android Emulator):** Kéo thả trực tiếp tệp `.apk` vào cửa sổ trình giả lập hoặc chọn tính năng **Install APK** trên thanh công cụ.
* **Trên điện thoại Android thật:** Quét mã QR (hoặc chép tệp `.apk` vào máy), mở tệp, bật tùy chọn *Cho phép cài đặt từ nguồn không xác định* khi được hỏi và nhấn **Install**.

---

## 🧪 Kiểm thử & Đánh giá

| Kịch bản kiểm thử (Test Case) | Đầu vào (Input) | Kết quả mong đợi (Expected Output) | Trạng thái |
| :--- | :--- | :--- | :---: |
| Chuyển màn hình từ trang chủ | Nhấn nút điều hướng | Mở đúng `Screen2` / `Screen3`, không crash | ✅ Pass |
| Cộng hai số nguyên dương | $A = 12$, $B = 8$ | `Kết quả: 20` | ✅ Pass |
| Cộng hai số thập phân | $A = 2.5$, $B = 3.5$ | `Kết quả: 6` | ✅ Pass |
| Bỏ trống một hoặc hai ô nhập | $A = 5$, $B = \text{trống}$ | Hiển thị thông báo *"Vui lòng nhập đủ 2 số a và b!"* | ✅ Pass |

---

## 📸 Ảnh chụp màn hình các bước thực hiện (Screenshots)

### Giao diện ứng dụng Android

| Màn hình chính | Thông tin tác giả |
| :---: | :---: |
| ![Màn hình chính của ứng dụng](Screenshots/app-home-screen.jpg) | ![Màn hình thông tin tác giả](Screenshots/app-author-screen.jpg) |

| Màn hình nhập liệu và cảnh báo khi bỏ trống | Cộng hai số nguyên: 12 + 8 = 20 |
| :---: | :---: |
| ![Màn hình tính toán với cảnh báo nhập thiếu dữ liệu](Screenshots/app-calculator-empty-validation.jpg) | ![Kết quả phép cộng 12 và 8](Screenshots/app-addition-integers-12-plus-8.jpg) |

![Kết quả phép cộng số thập phân](Screenshots/app-addition-decimals.jpg)

### Thiết kế và khối lệnh trong MIT App Inventor

| Designer: Screen1 | Designer: Screen2 | Designer: Screen3 |
| :---: | :---: | :---: |
| ![Thiết kế màn hình chính Screen1](Screenshots/editor-screen1-home.png) | ![Thiết kế màn hình tác giả Screen2](Screenshots/editor-screen2-author.png) | ![Thiết kế màn hình tính toán Screen3](Screenshots/editor-screen3-calculator.png) |

| Khối điều hướng từ Screen1 | Khối quay lại từ Screen2 | Khối tính tổng và kiểm tra dữ liệu |
| :---: | :---: | :---: |
| ![Khối điều hướng từ Screen1 đến các màn hình khác](Screenshots/blocks-screen1-navigation.png) | ![Khối điều hướng quay lại Screen1 từ Screen2](Screenshots/blocks-screen2-back-navigation.png) | ![Khối tính tổng và cảnh báo khi thiếu dữ liệu](Screenshots/blocks-screen3-calculation-validation.png) |
## 👤 Tác giả (Author)

* **Tên:** \[Hoàng Trường Phúc / htphuc_dev\]
