Ghép nối những kiến thức trong phần User Story 1 và minh họa cụ thể bằng các phần code trong Laravel Framework.

# Laravel Framework Web App (repo Project)

+ install Composer

```
composer create-project --prefer-dist laravel/laravel Project_name

```

# Ghép nối kiến thức của User Story 1 với minh họa cụ thể từ Project vừa tạo

## 1.2 Cú pháp PHP

bắt đầu code:
```
<?php
```

Khai báo biến

```
protected $fillable = [
        'name',
        'email',
        'password',
    ];


protected $hidden = [
        'password',
        'remember_token',
    ];
```

Chú thích


+ 1 dòng

```
// use Illuminate\Contracts\Auth\MustVerifyEmail;


```
+ Nhiều dòng
```
/**
     * The attributes that are mass assignable.
     *
     * @var list<string>
     */
```

## 1.3 Cấu trúc điều khiển
```
 public function index()
    {
        $tuoi = 16;
        if ($tuoi >= 18) {
            echo "Đã đủ tuổi.";
        } elseif ($tuoi == 17) {
            echo "Gần đủ tuổi.";
        } else {
            echo "Chưa đủ tuổi.";
        }

        return view('DucAnhView');
    }

```

## 1.4 Hàm

```
class DucAnhController extends Controller
{
    public function index(){

        return view('DucAnhView');
    }
}

```

# Phân tích Project Framework
