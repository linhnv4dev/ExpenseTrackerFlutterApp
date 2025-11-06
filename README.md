# 💰 Lab 7: Expense Tracker App - Flutter

Ứng dụng **theo dõi chi tiêu cá nhân** được xây dựng bằng Flutter và Dart, hỗ trợ lưu trữ **offline**, hiển thị **biểu đồ chi tiêu**, và giao diện **Dark/Light mode** hiện đại.

---

## 📱 Chức năng chính

- ✅ **Thêm, sửa, xóa chi tiêu** dễ dàng  
- 💾 **Lưu trữ cục bộ** bằng Hive (offline hoàn toàn)  
- 📊 **Biểu đồ chi tiêu** theo danh mục  
- 🌓 **Dark/Light mode** tùy chỉnh giao diện  
- 🔍 **Tìm kiếm và lọc** theo ngày hoặc danh mục  

---

## 🧩 Công nghệ sử dụng

| Thành phần | Gói | Mục đích |
|-------------|------|-----------|
| **State Management** | Provider | Quản lý trạng thái ứng dụng |
| **Database** | Hive + hive_flutter | Lưu trữ dữ liệu cục bộ |
| **Charts** | fl_chart | Biểu đồ phân tích chi tiêu |
| **Formatting** | intl | Định dạng ngày, tiền tệ |
| **ID Generator** | uuid | Sinh mã định danh duy nhất |

---

## ⚙️ Cài đặt & Chạy ứng dụng

### 1. Cài đặt dependencies
```bash
Copy code
flutter pub get
```
### 2. Chạy ứng dụng
```bash
Copy code
flutter run
```
Hoặc build bản phát hành:

```bash
Copy code
flutter build apk --release
```

## 🌟 Điểm nổi bật
Thiết kế Material 3 hiện đại, mượt mà

Biểu đồ PieChart trực quan, dễ theo dõi

Dữ liệu an toàn, không cần Internet

Cấu trúc code sạch, dễ mở rộng

