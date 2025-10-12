Xây dựng ứng dụng CRUD hoàn chỉnh

**Mục tiêu:**
**Xây dựng một ứng dụng quản lý bài viết (Posts Management) có khả năng thêm, sửa, xóa và hiển thị dữ liệu từ database.**

## 4.1 Chuẩn bị project
```
php artisan make:controller PostController --resource
php artisan make:model Post -m
```
**Cập nhật `routes/web.php`:**
```
use App\Http\Controllers\PostController;
Route::resource('posts', PostController::class);
```

## 4.2 Controller CRUD
```
public function index() {
  $posts = Post::all();
  return view('posts.index', compact('posts'));
}

public function create() {
  return view('posts.create');
}

public function store(Request $request) {
  $request->validate([
    'title' => 'required|max:255',
    'content' => 'required'
  ]);

  Post::create($request->all());
  return redirect()->route('posts.index');
}
```


## 4.3 View CRUD
**Danh sách bài viết (index.blade.php):**
```
@extends('layouts.app')
@section('content')
<h2>Danh sách bài viết</h2>
<a href="{{ route('posts.create') }}">+ Thêm bài viết</a>
<ul>
  @foreach ($posts as $post)
    <li>
      <strong>{{ $post->title }}</strong>
      <a href="{{ route('posts.edit', $post->id) }}">Sửa</a>
      <form method="POST" action="{{ route('posts.destroy', $post->id) }}">
        @csrf @method('DELETE')
        <button type="submit">Xóa</button>
      </form>
    </li>
  @endforeach
</ul>
@endsection
```

## 4.4 Validation và CSRF
**Laravel tự động thêm token CSRF để chống tấn công:**
```
<form method="POST" action="/posts">
  @csrf
  <input type="text" name="title" placeholder="Tiêu đề">
  <textarea name="content" placeholder="Nội dung"></textarea>
  <button type="submit">Lưu</button>
</form>
```