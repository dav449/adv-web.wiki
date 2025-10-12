**Laravel API & Authentication**
**Mục tiêu:**
**Hiểu và xây dựng API RESTful bằng Laravel, tích hợp Laravel Sanctum để xác thực token.**

## 5.1 Xây dựng API Controller
```
php artisan make:controller Api/PostApiController --api
```
```
namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Post;
use Illuminate\Http\Request;

class PostApiController extends Controller
{
    public function index() {
        return response()->json(Post::all());
    }

    public function store(Request $request) {
        $post = Post::create($request->all());
        return response()->json($post, 201);
    }

    public function show(Post $post) {
        return response()->json($post);
    }
}
```


## 5.2 Cấu hình route API
```
// routes/api.php
use App\Http\Controllers\Api\PostApiController;
Route::apiResource('posts', PostApiController::class);
```
Test API:    
GET → `/api/posts`    
POST → `/api/posts`


## 5.3 Laravel Sanctum Authentication
```
composer require laravel/sanctum
php artisan migrate
```
Cấu hình `config/sanctum.php` và thêm middleware:
```
'api' => [
  \Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful::class,
  'throttle:api',
  \Illuminate\Routing\Middleware\SubstituteBindings::class,
],
```

## 5.4 Bảo mật và Validation

* Bắt buộc xác thực token khi thao tác ghi/xóa.

* Sử dụng `auth:sanctum`:
```
Route::middleware('auth:sanctum')->group(function () {
  Route::apiResource('posts', PostApiController::class);
});
```
