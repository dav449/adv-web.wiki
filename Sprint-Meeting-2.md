## **2. Spring 2 – Thiết kế cơ sở dữ liệu và mô hình API**

### **Mục tiêu:**
- Thiết kế hệ thống quản lý thư viện (Books, Users, Borrowings).
- Xây dựng các model, migration, và controller API.

### **Các bước thực hiện:**

1. **Tạo migration và model**
   ```bash
   php artisan make:model Book -mcr
   php artisan make:model User -mcr
   php artisan make:model Borrowing -mcr
   ```

2. **Cấu trúc database:**
   - **Books:** `id`, `title`, `author`, `category`, `published_year`, `status`
   - **Users:** `id`, `name`, `email`, `password`, `role`
   - **Borrowings:** `id`, `user_id`, `book_id`, `borrow_date`, `return_date`, `status`

3. **Chạy migration**
   ```bash
   php artisan migrate
   ```

4. **Viết API routes (`routes/api.php`)**
   ```php
   Route::apiResource('books', BookController::class);
   Route::apiResource('users', UserController::class);
   Route::apiResource('borrowings', BorrowingController::class);
   ```

5. **Thử nghiệm API**
   - Sử dụng **Postman** để test CRUD:
     - `GET /api/books`
     - `POST /api/books`
     - `PUT /api/books/{id}`
     - `DELETE /api/books/{id}`

6. **Kết nối Database**
   - Cập nhật trong `.env`:
     ```env
     DB_CONNECTION=mysql
     DB_HOST=127.0.0.1
     DB_PORT=3306
     DB_DATABASE=library_db
     DB_USERNAME=root
     DB_PASSWORD=
     ```
7. **Kết quả Sprint 2**

* API CRUD hoạt động đầy đủ (đã test qua Postman)

* Giao diện hiển thị danh sách sách

* Seeder thêm dữ liệu mẫu