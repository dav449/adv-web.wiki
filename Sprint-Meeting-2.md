<html>
<body>
<!--StartFragment--><h3 data-start="2653" data-end="2679">🎯 <strong data-start="2660" data-end="2679">Mục tiêu Sprint</strong></h3>
<ul data-start="2680" data-end="2807">
<li data-start="2680" data-end="2713">
<p data-start="2682" data-end="2713">Hoàn thiện CRUD cho <strong data-start="2702" data-end="2711">Books</strong></p>
</li>
<li data-start="2714" data-end="2759">
<p data-start="2716" data-end="2759">Thiết lập API cơ bản và test trên Postman</p>
</li>
<li data-start="2760" data-end="2807">
<p data-start="2762" data-end="2807">Tạo giao diện hiển thị danh sách và thêm sách</p>
</li>
</ul>
<hr data-start="2809" data-end="2812">
<h2 data-start="2814" data-end="2840">⚙️ 1. Migration &amp; Model</h2>
<p data-start="2842" data-end="2860"><strong data-start="2842" data-end="2860">Tạo migration:</strong></p>
<pre class="overflow-visible!" data-start="2861" data-end="2903"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>php artisan make:model Book -m
</span></span></code></div></div></pre>
<p data-start="2905" data-end="2956"><strong data-start="2905" data-end="2956">database/migrations/xxxx_create_books_table.php</strong></p>
<pre class="overflow-visible!" data-start="2957" data-end="3249"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-php"><span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span> </span><span><span class="hljs-title">up</span></span><span>(</span><span><span class="hljs-params"></span></span><span>): </span><span><span class="hljs-title">void</span></span><span>
{
    </span><span><span class="hljs-title class_">Schema</span></span><span>::</span><span><span class="hljs-title function_ invoke__">create</span></span><span>(</span><span><span class="hljs-string">'books'</span></span><span>, function (Blueprint </span><span><span class="hljs-variable">$table</span></span><span>) {
        </span><span><span class="hljs-variable">$table</span></span><span>-&gt;</span><span><span class="hljs-title function_ invoke__">id</span></span><span>();
        </span><span><span class="hljs-variable">$table</span></span><span>-&gt;</span><span><span class="hljs-keyword">string</span></span><span>(</span><span><span class="hljs-string">'title'</span></span><span>);
        </span><span><span class="hljs-variable">$table</span></span><span>-&gt;</span><span><span class="hljs-keyword">string</span></span><span>(</span><span><span class="hljs-string">'author'</span></span><span>);
        </span><span><span class="hljs-variable">$table</span></span><span>-&gt;</span><span><span class="hljs-keyword">integer</span></span><span>(</span><span><span class="hljs-string">'year'</span></span><span>);
        </span><span><span class="hljs-variable">$table</span></span><span>-&gt;</span><span><span class="hljs-keyword">string</span></span><span>(</span><span><span class="hljs-string">'genre'</span></span><span>);
        </span><span><span class="hljs-variable">$table</span></span><span>-&gt;</span><span><span class="hljs-title function_ invoke__">timestamps</span></span><span>();
    });
}
</span></span></code></div></div></pre>
<p data-start="3251" data-end="3270"><strong data-start="3251" data-end="3270">Chạy migration:</strong></p>
<pre class="overflow-visible!" data-start="3271" data-end="3302"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>php artisan migrate
</span></span></code></div></div></pre>
<hr data-start="3304" data-end="3307">
<h2 data-start="3309" data-end="3338">📦 2. Controller &amp; Routing</h2>
<p data-start="3340" data-end="3359"><strong data-start="3340" data-end="3359">Tạo Controller:</strong></p>
<pre class="overflow-visible!" data-start="3360" data-end="3425"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>php artisan make:controller BookController --resource
</span></span></code></div></div></pre>
<p data-start="3427" data-end="3470"><strong data-start="3427" data-end="3470">app/Http/Controllers/BookController.php</strong></p>
<pre class="overflow-visible!" data-start="3471" data-end="4223"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-php"><span><span><span class="hljs-keyword">namespace</span></span><span> </span><span><span class="hljs-title class_">App</span></span><span>\</span><span><span class="hljs-title class_">Http</span></span><span>\</span><span><span class="hljs-title class_">Controllers</span></span><span>;

</span><span><span class="hljs-keyword">use</span></span><span> </span><span><span class="hljs-title">App</span></span><span>\</span><span><span class="hljs-title">Models</span></span><span>\</span><span><span class="hljs-title">Book</span></span><span>;
</span><span><span class="hljs-keyword">use</span></span><span> </span><span><span class="hljs-title">Illuminate</span></span><span>\</span><span><span class="hljs-title">Http</span></span><span>\</span><span><span class="hljs-title">Request</span></span><span>;

</span><span><span class="hljs-class"><span class="hljs-keyword">class</span></span></span><span> </span><span><span class="hljs-title">BookController</span></span><span> </span><span><span class="hljs-keyword">extends</span></span><span> </span><span><span class="hljs-title">Controller</span></span><span>
{
    </span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span> </span><span><span class="hljs-title">index</span></span><span>(</span><span><span class="hljs-params"></span></span><span>) {
        </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-title function_ invoke__">response</span></span><span>()-&gt;</span><span><span class="hljs-title function_ invoke__">json</span></span><span>(</span><span><span class="hljs-title class_">Book</span></span><span>::</span><span><span class="hljs-title function_ invoke__">all</span></span><span>());
    }

    </span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span> </span><span><span class="hljs-title">store</span></span><span>(</span><span><span class="hljs-params">Request <span class="hljs-variable">$request</span></span></span><span>) {
        </span><span><span class="hljs-variable">$book</span></span><span> = </span><span><span class="hljs-title class_">Book</span></span><span>::</span><span><span class="hljs-title function_ invoke__">create</span></span><span>(</span><span><span class="hljs-variable">$request</span></span><span>-&gt;</span><span><span class="hljs-title function_ invoke__">all</span></span><span>());
        </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-title function_ invoke__">response</span></span><span>()-&gt;</span><span><span class="hljs-title function_ invoke__">json</span></span><span>(</span><span><span class="hljs-variable">$book</span></span><span>, </span><span><span class="hljs-number">201</span></span><span>);
    }

    </span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span> </span><span><span class="hljs-title">show</span></span><span>(</span><span><span class="hljs-params"><span class="hljs-variable">$id</span></span></span><span>) {
        </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-title function_ invoke__">response</span></span><span>()-&gt;</span><span><span class="hljs-title function_ invoke__">json</span></span><span>(</span><span><span class="hljs-title class_">Book</span></span><span>::</span><span><span class="hljs-title function_ invoke__">findOrFail</span></span><span>(</span><span><span class="hljs-variable">$id</span></span><span>));
    }

    </span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span> </span><span><span class="hljs-title">update</span></span><span>(</span><span><span class="hljs-params">Request <span class="hljs-variable">$request</span></span></span><span>, </span><span><span class="hljs-variable">$id</span></span><span>) {
        </span><span><span class="hljs-variable">$book</span></span><span> = </span><span><span class="hljs-title class_">Book</span></span><span>::</span><span><span class="hljs-title function_ invoke__">findOrFail</span></span><span>(</span><span><span class="hljs-variable">$id</span></span><span>);
        </span><span><span class="hljs-variable">$book</span></span><span>-&gt;</span><span><span class="hljs-title function_ invoke__">update</span></span><span>(</span><span><span class="hljs-variable">$request</span></span><span>-&gt;</span><span><span class="hljs-title function_ invoke__">all</span></span><span>());
        </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-title function_ invoke__">response</span></span><span>()-&gt;</span><span><span class="hljs-title function_ invoke__">json</span></span><span>(</span><span><span class="hljs-variable">$book</span></span><span>);
    }

    </span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span> </span><span><span class="hljs-title">destroy</span></span><span>(</span><span><span class="hljs-params"><span class="hljs-variable">$id</span></span></span><span>) {
        </span><span><span class="hljs-title class_">Book</span></span><span>::</span><span><span class="hljs-title function_ invoke__">destroy</span></span><span>(</span><span><span class="hljs-variable">$id</span></span><span>);
        </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-title function_ invoke__">response</span></span><span>()-&gt;</span><span><span class="hljs-title function_ invoke__">json</span></span><span>(</span><span><span class="hljs-literal">null</span></span><span>, </span><span><span class="hljs-number">204</span></span><span>);
    }
}
</span></span></code></div></div></pre>
<hr data-start="4225" data-end="4228">
<h2 data-start="4230" data-end="4257">🔗 3. Cấu hình route API</h2>
<p data-start="4259" data-end="4277"><strong data-start="4259" data-end="4277">routes/api.php</strong></p>
<pre class="overflow-visible!" data-start="4278" data-end="4382"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-php"><span><span><span class="hljs-keyword">use</span></span><span> </span><span><span class="hljs-title">App</span></span><span>\</span><span><span class="hljs-title">Http</span></span><span>\</span><span><span class="hljs-title">Controllers</span></span><span>\</span><span><span class="hljs-title">BookController</span></span><span>;

</span><span><span class="hljs-title class_">Route</span></span><span>::</span><span><span class="hljs-title function_ invoke__">apiResource</span></span><span>(</span><span><span class="hljs-string">'books'</span></span><span>, </span><span><span class="hljs-title class_">BookController</span></span><span>::</span><span><span class="hljs-variable language_">class</span></span><span>);
</span></span></code></div></div></pre>
<hr data-start="4384" data-end="4387">
<h2 data-start="4389" data-end="4415">🧪 4. Test trên Postman</h2>
<p data-start="4417" data-end="4435"><strong data-start="4417" data-end="4435">Các API chính:</strong></p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Method | Endpoint | Mô tả
-- | -- | --
GET | /api/books | Lấy danh sách tất cả sách
POST | /api/books | Thêm sách mới
GET | /api/books/{id} | Lấy chi tiết sách
PUT | /api/books/{id} | Cập nhật thông tin sách
DELETE | /api/books/{id} | Xoá sách

</div></div>
<p data-start="4744" data-end="4780"><strong data-start="4744" data-end="4780">Ví dụ body khi thêm sách (POST):</strong></p>
<pre class="overflow-visible!" data-start="4781" data-end="4897"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"title"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"The Great Gatsby"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"author"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"F. Scott Fitzgerald"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"year"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">1925</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"genre"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Novel"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="4899" data-end="4902">
<h2 data-start="4904" data-end="4935">🧱 5. Giao diện Blade cơ bản</h2>
<p data-start="4937" data-end="4978"><strong data-start="4937" data-end="4978">resources/views/books/index.blade.php</strong></p>
<pre class="overflow-visible!" data-start="4979" data-end="5621"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-html"><span><span>@extends('layouts.app')

@section('content')
</span><span><span class="hljs-tag">&lt;<span class="hljs-name">div</span></span></span><span> </span><span><span class="hljs-attr">class</span></span><span>=</span><span><span class="hljs-string">"container"</span></span><span>&gt;
    </span><span><span class="hljs-tag">&lt;<span class="hljs-name">h2</span></span></span><span>&gt;Danh sách sách</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">h2</span></span></span><span>&gt;
    </span><span><span class="hljs-tag">&lt;<span class="hljs-name">table</span></span></span><span> </span><span><span class="hljs-attr">class</span></span><span>=</span><span><span class="hljs-string">"table table-bordered"</span></span><span>&gt;
        </span><span><span class="hljs-tag">&lt;<span class="hljs-name">thead</span></span></span><span>&gt;</span><span><span class="hljs-tag">&lt;<span class="hljs-name">tr</span></span></span><span>&gt;</span><span><span class="hljs-tag">&lt;<span class="hljs-name">th</span></span></span><span>&gt;STT</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">th</span></span></span><span>&gt;</span><span><span class="hljs-tag">&lt;<span class="hljs-name">th</span></span></span><span>&gt;Tên sách</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">th</span></span></span><span>&gt;</span><span><span class="hljs-tag">&lt;<span class="hljs-name">th</span></span></span><span>&gt;Tác giả</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">th</span></span></span><span>&gt;</span><span><span class="hljs-tag">&lt;<span class="hljs-name">th</span></span></span><span>&gt;Năm</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">th</span></span></span><span>&gt;</span><span><span class="hljs-tag">&lt;<span class="hljs-name">th</span></span></span><span>&gt;Thể loại</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">th</span></span></span><span>&gt;</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">tr</span></span></span><span>&gt;</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">thead</span></span></span><span>&gt;
        </span><span><span class="hljs-tag">&lt;<span class="hljs-name">tbody</span></span></span><span>&gt;
            @foreach($books as $book)
            </span><span><span class="hljs-tag">&lt;<span class="hljs-name">tr</span></span></span><span>&gt;
                </span><span><span class="hljs-tag">&lt;<span class="hljs-name">td</span></span></span><span>&gt;{{ $loop-&gt;iteration }}</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">td</span></span></span><span>&gt;
                </span><span><span class="hljs-tag">&lt;<span class="hljs-name">td</span></span></span><span>&gt;{{ $book-&gt;title }}</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">td</span></span></span><span>&gt;
                </span><span><span class="hljs-tag">&lt;<span class="hljs-name">td</span></span></span><span>&gt;{{ $book-&gt;author }}</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">td</span></span></span><span>&gt;
                </span><span><span class="hljs-tag">&lt;<span class="hljs-name">td</span></span></span><span>&gt;{{ $book-&gt;year }}</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">td</span></span></span><span>&gt;
                </span><span><span class="hljs-tag">&lt;<span class="hljs-name">td</span></span></span><span>&gt;{{ $book-&gt;genre }}</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">td</span></span></span><span>&gt;
            </span><span><span class="hljs-tag">&lt;/<span class="hljs-name">tr</span></span></span><span>&gt;
            @endforeach
        </span><span><span class="hljs-tag">&lt;/<span class="hljs-name">tbody</span></span></span><span>&gt;
    </span><span><span class="hljs-tag">&lt;/<span class="hljs-name">table</span></span></span><span>&gt;
</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">div</span></span></span><span>&gt;
@endsection
</span></span></code></div></div></pre>
<hr data-start="5623" data-end="5626">
<h2 data-start="5628" data-end="5649">✅ Kết quả Sprint 2</h2>
<ul data-start="5650" data-end="5761">
<li data-start="5650" data-end="5699">
<p data-start="5652" data-end="5699">API CRUD hoạt động đầy đủ (đã test qua Postman)</p>
</li>
<li data-start="5700" data-end="5735">
<p data-start="5702" data-end="5735">Giao diện hiển thị danh sách sách</p>
</li>
<li data-start="5736" data-end="5761">
<p data-start="5738" data-end="5761">Seeder thêm dữ liệu mẫu</p></li></ul><!--EndFragment-->
</body>
</html>