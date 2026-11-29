# CafeOrder

[![Android](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![ADB](https://img.shields.io/badge/Testing-ADB%20%2F%20Emulator-0A0A0A)](https://developer.android.com/tools/adb)

Ứng dụng đặt đồ uống **CafeOrder** trên Android, minh họa điều hướng đa tab, quản lý trạng thái đăng nhập và xử lý **Deep Link** cũng như **Pending Deep Link** thông qua Custom URI Scheme (`cafeorder://shop.vn/...`).

---

## Mục lục

- [Tổng quan](#tổng-quan)
- [Tính năng chính](#tính-năng-chính)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Cấu hình & Cấu trúc URI](#cấu-hình--cấu-trúc-uri)
- [Cơ chế Deep Link & Pending Deep Link](#cơ-chế-deep-link--pending-deep-link)
- [Cài đặt và chạy dự án](#cài-đặt-và-chạy-dự-án)
- [Kiểm thử Deep Link bằng ADB](#kiểm-thử-deep-link-bằng-adb)
- [Khắc phục sự cố thường gặp](#khắc-phục-sự-cố-thường-gặp)
- [Giấy phép](#giấy-phép)

---

## Tổng quan

**CafeOrder** mô phỏng luồng đặt đồ uống tại quán cà phê kèm bàn (`table`), đồng thời giải quyết bài toán điều hướng trực tiếp từ liên kết bên ngoài (ví dụ mã QR tại bàn hoặc đường dẫn chia sẻ) và bảo toàn liên kết đó khi người dùng chưa đăng nhập.

---

## Tính năng chính

- **Điều hướng 3 tab chính**:
  - **Tab `0` — Thực đơn**: Duyệt danh sách đồ uống và mở trang chi tiết từng món.
  - **Tab `1` — Đơn đã gọi**: Theo dõi các món đã đặt kèm thông tin bàn.
  - **Tab `2` — Tài khoản**: Quản lý phiên đăng nhập / đăng xuất.
- **Direct Deep Link (`ACTION_VIEW` + `CATEGORY_BROWSABLE`)**: Mở thẳng tab hoặc chi tiết món kèm tham số bàn từ URI bên ngoài.
- **Pending Deep Link**: Lưu tạm URI khi người dùng chưa đăng nhập và tự động điều hướng tới đích sau khi đăng nhập thành công.

---

## Cấu trúc thư mục

```text
CafeOrder/
├── app/
│   ├── build.gradle.kts
│   └── src/
│       └── main/
│           ├── AndroidManifest.xml
│           └── java/
│               └── com/
│                   └── example/
│                       └── cafeorder/
│                           └── MainActivity.kt
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

---

## Cấu hình & Cấu trúc URI

### 1. Khai báo Intent Filter trong `AndroidManifest.xml`

`MainActivity` được cấu hình để lắng nghe Custom URI Scheme `cafeorder` và host `shop.vn`:

```xml
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data
        android:scheme="cafeorder"
        android:host="shop.vn" />
</intent-filter>
```

### 2. Định dạng đường dẫn và tham số

```text
cafeorder://shop.vn/<path>?<query>
```

| Thành phần | Ví dụ | Mô tả |
| :--- | :--- | :--- |
| `scheme` | `cafeorder` | Giao thức URI tùy chỉnh của ứng dụng |
| `host` | `shop.vn` | Host khớp với `<data>` trong `AndroidManifest.xml` |
| `path` | `/0` | Chuyển thẳng tới tab tương ứng (`0`, `1`, `2`) |
| `path` | `/0/drink/2` | Mở chi tiết đồ uống có ID là `2` |
| `query` | `?table=5` | Gắn thông tin bàn số `5` cho phiên/màn hình đích |

---

## Cơ chế Deep Link & Pending Deep Link

1. **Khi đã đăng nhập**: Ứng dụng nhận URI qua Intent, phân tích `path` và `query` (`table`), sau đó điều hướng trực tiếp tới màn hình đích.
2. **Khi chưa đăng nhập**: Ứng dụng lưu URI vào biến chờ (`pendingUri`) và hiển thị màn hình đăng nhập. Sau khi đăng nhập thành công, ứng dụng đọc lại `pendingUri`, thực hiện điều hướng tới đích đã lưu và xóa trạng thái chờ để tránh lặp lại.

---

## Cài đặt và chạy dự án

1. Clone repository về máy:
   ```bash
   git clone <url-repository-cua-ban>
   cd CafeOrder
   ```
2. Mở thư mục dự án bằng **Android Studio**.
3. Chờ Gradle đồng bộ hoàn tất, chọn thiết bị/máy ảo (ví dụ **Pixel 7 Pro**) và nhấn **Run (`Shift + F10`)**.

---

## Kiểm thử Deep Link bằng ADB

Mở **Terminal** (PowerShell) trong Android Studio và chạy các lệnh sau:

### Mở chi tiết món kèm số bàn
```powershell
& "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe" shell am start -a android.intent.action.VIEW -c android.intent.category.BROWSABLE -d "cafeorder://shop.vn/0/drink/2?table=5"
```

### Chuyển sang tab theo đường dẫn
```powershell
& "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe" shell am start -a android.intent.action.VIEW -c android.intent.category.BROWSABLE -d "cafeorder://shop.vn/1"
```

### Kiểm thử Pending Deep Link
1. Trong ứng dụng, mở tab **Tài khoản** và chọn **Đăng xuất**.
2. Chạy lệnh mở chi tiết món + số bàn ở trên qua PowerShell.
3. Xác nhận ứng dụng dừng ở màn hình đăng nhập.
4. Thực hiện đăng nhập và kiểm tra ứng dụng tự điều hướng đến đúng món và số bàn đã gửi.

---

## Khắc phục sự cố thường gặp

- **Dán mỗi URI vào PowerShell bị báo `CommandNotFoundException`**: Cần dán đầy đủ lệnh `& "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe" shell am start ...` thay vì chỉ dán chuỗi `cafeorder://...`.
- **Thông báo `Warning: Activity not started, intent has been delivered to currently running top-most instance`**: Ứng dụng đang chạy sẵn và đã nhận Intent mới vào instance hiện tại.

---

## Giấy phép

Dự án phục vụ mục đích học tập và minh họa kỹ thuật điều hướng Deep Link trên Android.
