🎯 Mục tiêu Sprint

Tích hợp module Borrow (mượn – trả)

Viết Unit test

Hoàn thiện tài liệu và Wiki GitHub

⚙️ 1. Borrow module

Migration

php artisan make:model BorrowRecord -m


database/migrations/xxxx_create_borrow_records_table.php

Schema::create('borrow_records', function (Blueprint $table) {
    $table->id();
    $table->foreignId('book_id')->constrained('books');
    $table->string('borrower');
    $table->date('borrow_date');
    $table->date('return_date')->nullable();
    $table->timestamps();
});


Controller

php artisan make:controller BorrowController --resource

🧪 2. Unit Testing

tests/Feature/BookTest.php

public function test_can_create_book()
{
    $response = $this->postJson('/api/books', [
        'title' => 'Test',
        'author' => 'Tester',
        'year' => 2024,
        'genre' => 'Education'
    ]);

    $response->assertStatus(201)
             ->assertJsonStructure(['id', 'title']);
}


Chạy test:

php artisan test

📚 3. Tài liệu Wiki và hướng dẫn cài đặt

Tạo file docs/INSTALLATION.md:

touch docs/INSTALLATION.md


Nội dung tóm tắt:

# Hướng dẫn cài đặt
1. Clone dự án
   ```bash
   git clone https://github.com/nhomxx/library-management.git
   cd library-management


Cài dependencies

composer install
npm install


Tạo file .env và chỉnh thông tin DB

Chạy migration

php artisan migrate --seed


Chạy server

php artisan serve


---

## ✅ Kết quả Sprint 3
- Hoàn thiện module Borrow và Book.  
- Toàn bộ API hoạt động ổn định.  
- Viết tài liệu Wiki + hướng dẫn cài đặt.  
- Tích hợp test và xử lý merge conflict thành công.

---

# 🏁 **Tổng kết 3 Sprint**

| Nội dung | Kết quả |
|:----------|:--------|
| Tổng thời gian | 3 tuần |
| Framework | Laravel 10 |
| CSDL | MySQL |
| API | CRUD cho Book & Borrow |
| Giao diện | Blade + Bootstrap |
| Test | PHPUnit |
| Báo cáo | Có Wiki, file hướng dẫn cài đặt đầy đủ |

---

👉 **Gợi ý mở rộng:**
- Thêm xác thực (Auth + Sanctum)  
- Phân quyền quản trị viên / người dùng  
- Tích hợp API mobile (React Native / Flutter)

---

Nếu bạn muốn, mình có thể **xuất toàn bộ phần trên thành file Markdown (`SPRINT-REPORT.md`)**, format sẵn để bạn chỉ việc push vào `/docs` hoặc `Wiki` trên GitHub.  
Bạn có muốn mình tạo file đó luôn không (để bạn tải về)?