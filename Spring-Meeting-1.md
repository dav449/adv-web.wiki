<html>
<body>
<!--StartFragment--><h3 data-start="582" data-end="608"><strong data-start="589" data-end="608">Mục tiêu Sprint</strong></h3>
<ul data-start="609" data-end="777">
<li data-start="609" data-end="675">
<p data-start="611" data-end="675">Xây dựng môi trường phát triển thống nhất giữa các thành viên.</p>
</li>
<li data-start="676" data-end="728">
<p data-start="678" data-end="728">Khởi tạo dự án Laravel và kết nối cơ sở dữ liệu.</p>
</li>
<li data-start="729" data-end="777">
<p data-start="731" data-end="777">Đưa code khởi tạo lên GitHub để làm việc nhóm.</p>
</li>
</ul>
<hr data-start="779" data-end="782">
<h2 data-start="784" data-end="813">⚙️ 1. Thiết lập môi trường</h2>
<h3 data-start="815" data-end="838">🔧 Cấu hình yêu cầu</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">

<html>
<body>
<!--StartFragment--><html><head></head><body>
Thành phần | Phiên bản khuyến nghị
-- | --
PHP | >= 8.2
Composer | >= 2.6
MySQL | 8.0+
Node.js | >= 18
Laravel | 10.x / 11.x

</body></html><!--EndFragment-->
</body>
</html>

</div></div>
<h3 data-start="1041" data-end="1075">💻 Câu lệnh cài đặt môi trường</h3>
<pre class="overflow-visible!" data-start="1077" data-end="1469"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-comment"># Kiểm tra phiên bản PHP</span></span><span>
php -v

</span><span><span class="hljs-comment"># Cài Composer (nếu chưa có)</span></span><span>
sudo apt install composer -y

</span><span><span class="hljs-comment"># Kiểm tra Composer</span></span><span>
composer -V

</span><span><span class="hljs-comment"># Cài Laravel</span></span><span>
composer create-project laravel/laravel library-management

</span><span><span class="hljs-comment"># Di chuyển vào thư mục dự án</span></span><span>
</span><span><span class="hljs-built_in">cd</span></span><span> library-management

</span><span><span class="hljs-comment"># Tạo file .env từ mẫu</span></span><span>
</span><span><span class="hljs-built_in">cp</span></span><span> .env.example .</span><span><span class="hljs-built_in">env</span></span><span>

</span><span><span class="hljs-comment"># Tạo key ứng dụng</span></span><span>
php artisan key:generate

</span><span><span class="hljs-comment"># Cài Node.js dependencies</span></span><span>
npm install
</span></span></code></div></div></pre>
<hr data-start="1471" data-end="1474">
<h2 data-start="1476" data-end="1510">🧩 2. Cấu hình kết nối Database</h2>
<p data-start="1512" data-end="1547">Mở file <code data-start="1520" data-end="1526">.env</code> và sửa các dòng sau:</p>
<pre class="overflow-visible!" data-start="1549" data-end="1680"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-dotenv"><span>DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=library_management
DB_USERNAME=root
DB_PASSWORD=123456
</span></code></div></div></pre>
<p data-start="1682" data-end="1701">Tạo database MySQL:</p>
<pre class="overflow-visible!" data-start="1702" data-end="1797"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-sql"><span><span><span class="hljs-keyword">CREATE</span></span><span> DATABASE library_management </span><span><span class="hljs-type">CHARACTER</span></span><span> </span><span><span class="hljs-keyword">SET</span></span><span> utf8mb4 </span><span><span class="hljs-keyword">COLLATE</span></span><span> utf8mb4_unicode_ci;
</span></span></code></div></div></pre>
<hr data-start="1799" data-end="1802">
<h2 data-start="1804" data-end="1845">🧰 3. Cấu trúc thư mục chính của dự án</h2>
<pre class="overflow-visible!" data-start="1846" data-end="2096"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>library-management/
├── app/
│   ├── Http/Controllers/
│   └── Models/
├── </span><span><span class="hljs-keyword">database</span></span><span>/
│   ├── migrations/
│   └── seeders/
├── routes/
│   ├── web.php
│   └── api.php
├── </span><span><span class="hljs-built_in">public</span></span><span>/
├── resources/views/
├── .env
├── composer.json
└── package.json
</span></span></code></div></div></pre>
<hr data-start="2098" data-end="2101">
<h2 data-start="2103" data-end="2139">🧱 4. Thiết lập GitHub Repository</h2>
<pre class="overflow-visible!" data-start="2141" data-end="2317"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git init
git remote add origin https://github.com/nhomxx/library-management.git
git add .
git commit -m </span><span><span class="hljs-string">"Initial commit: Laravel base setup"</span></span><span>
git push -u origin main
</span></span></code></div></div></pre>
<p data-start="2319" data-end="2411">📌 <em data-start="2322" data-end="2411">File <code data-start="2328" data-end="2340">.gitignore</code> đã bao gồm thư mục <code data-start="2360" data-end="2369">vendor/</code> để tránh commit các gói cài đặt tự động.</em></p>
<hr data-start="2413" data-end="2416">
<h2 data-start="2418" data-end="2443">🧩 5. Kết quả Sprint 1</h2>
<p data-start="2444" data-end="2583">✅ Laravel project khởi tạo thành công<br data-start="2481" data-end="2484">
✅ Database kết nối được<br data-start="2507" data-end="2510">
✅ GitHub hoạt động ổn định</p><!--EndFragment-->
</body>
</html>