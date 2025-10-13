# Báo cáo Spring Meeting – Quá trình phát triển dự án Library Management (Laravel)

## **1. Spring 1 – Khởi tạo và cài đặt môi trường**

### **Mục tiêu:**
- Thiết lập môi trường phát triển Laravel trong workspace.
- Cấu hình GitHub repository và workflow CI/CD cơ bản.

### **Quá trình thực hiện:**
1. **Khởi tạo dự án Laravel**
   ```bash
   composer create-project laravel/laravel library-management
   cd library-management
   ```

2. **Cấu hình `.gitignore`**
   - Thêm `vendor/`, `.env`, và `node_modules/` vào `.gitignore` để tránh commit các file cục bộ.

3. **Cấu hình GitHub repository**
   ```bash
   git init
   git remote add origin https://github.com/<tên_user>/library-management.git
   git add .
   git commit -m "Initial commit – setup Laravel project"
   git push -u origin main
   ```

4. **Cài đặt các dependency**
   ```bash
   composer install
   npm install
   npm run dev
   ```

5. **Cấu hình môi trường**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

6. **Chạy ứng dụng thử**
   ```bash
   php artisan serve
   ```
   Kiểm tra tại `http://localhost:8000`.

5. **Kết quả Sprint 1**

* Laravel project khởi tạo thành công
* Database kết nối được
* GitHub hoạt động ổn định