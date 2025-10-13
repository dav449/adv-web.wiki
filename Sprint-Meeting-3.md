## **3. Spring 3 – Tích hợp giao diện và hoàn thiện hệ thống**

### **Mục tiêu:**
- Tích hợp giao diện quản lý bằng Blade hoặc React.
- Hoàn thiện API và kiểm thử toàn hệ thống.

### **Quy trình thực hiện:**

1. **Tích hợp Blade UI**
   ```bash
   php artisan make:controller DashboardController
   ```
   Thêm route web:
   ```php
   Route::get('/', [DashboardController::class, 'index']);
   ```

2. **Tạo giao diện hiển thị danh sách sách (`resources/views/books/index.blade.php`)**
   ```php
   @foreach($books as $book)
       <tr>
           <td>{{ $book->title }}</td>
           <td>{{ $book->author }}</td>
           <td>{{ $book->status }}</td>
       </tr>
   @endforeach
   ```

3. **Tích hợp API vào frontend (nếu dùng React/Vue)**
   ```bash
   npm install axios
   ```
   Ví dụ gọi API trong React:
   ```javascript
   useEffect(() => {
       axios.get('/api/books').then(res => setBooks(res.data));
   }, []);
   ```

4. **Kiểm thử toàn hệ thống**
   ```bash
   php artisan test
   ```

5. **Triển khai lên GitHub và môi trường chạy (Render/Vercel/Heroku)**
   ```bash
   git add .
   git commit -m "Spring 3 – Complete API and UI integration"
   git push
   ```

6. **Cấu hình CI/CD (nếu có)**
   - Thêm workflow GitHub Actions `.github/workflows/laravel.yml`:
     ```yaml
     name: Laravel Tests
     on: [push]
     jobs:
       test:
         runs-on: ubuntu-latest
         steps:
           - uses: actions/checkout@v3
           - name: Setup PHP
             uses: shivammathur/setup-php@v2
             with:
               php-version: 8.2
           - run: composer install
           - run: php artisan test
     ```

---

### **Kết quả đạt được sau 3 Spring:**
- Hoàn thiện toàn bộ backend (Laravel API).
- Tích hợp giao diện cơ bản.
- Hoạt động đầy đủ CRUD cho Books, Users, và Borrowings.
- Dự án có thể triển khai trên máy chủ và tiếp tục mở rộng trong giai đoạn sau.

