### 52. So sánh **`web` middleware group** và **`api` middleware group**

👉 **Trả lời:**

Trong Laravel, hai group middleware mặc định được định nghĩa trong `app/Http/Kernel.php`:

```php
protected $middlewareGroups = [
    'web' => [
        \App\Http\Middleware\EncryptCookies::class,
        \Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse::class,
        \Illuminate\Session\Middleware\StartSession::class,
        \Illuminate\View\Middleware\ShareErrorsFromSession::class,
        \App\Http\Middleware\VerifyCsrfToken::class,
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
    ],

    'api' => [
        'throttle:api',
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
    ],
];
```

---

### 1. **`web` middleware group**

* Dùng cho **ứng dụng web** (routes trong `routes/web.php`).
* Có các middleware quan trọng:

  * **Session** → để lưu dữ liệu người dùng (ví dụ giỏ hàng, đăng nhập).
  * **CSRF protection** → bảo vệ form khỏi Cross-Site Request Forgery.
  * **Cookies** → mã hóa và quản lý cookies.
  * **ShareErrorsFromSession** → hiển thị lỗi validation trong view.
* Thường trả về **HTML view**.

---

### 2. **`api` middleware group**

* Dùng cho **API routes** (routes trong `routes/api.php`).
* Đặc điểm:

  * **Stateless** (không dùng session, cookie).
  * **Không có CSRF** vì API thường gọi bằng token/bearer, không dùng form truyền thống.
  * Có **throttle\:api** → giới hạn số request để tránh spam.
  * Vẫn hỗ trợ **SubstituteBindings** để bind model.
* Thường trả về **JSON response**.

---

### 3. **So sánh tổng quan**

| Tiêu chí              | `web` middleware group\` | `api` middleware group\` |
| --------------------- | ------------------------ | ------------------------ |
| Session               | ✅ Có                     | ❌ Không                  |
| Cookies               | ✅ Có                     | ❌ Không                  |
| CSRF protection       | ✅ Có                     | ❌ Không                  |
| Throttle (rate limit) | ❌ Không mặc định         | ✅ Có (`throttle:api`)    |
| Response format       | HTML view                | JSON (REST API)          |
| Use case              | Website, form            | API cho mobile, SPA      |

---

✅ **Tóm gọn khi phỏng vấn:**

* `web` group → stateful, có session, CSRF, cookie, trả về HTML.
* `api` group → stateless, không session/cookie, có throttle, trả về JSON.
### 53. So sánh **route parameter required** và **optional** trong Laravel

👉 **Trả lời:**

Trong Laravel routing, **parameter** được khai báo trong dấu `{}`.

---

### 1. **Required parameter** (tham số bắt buộc)

* Cú pháp:

  ```php
  Route::get('/user/{id}', function ($id) {
      return "User ID: " . $id;
  });
  ```
* Khi gọi:

  * `/user/5` ✅ hợp lệ → trả về "User ID: 5".
  * `/user` ❌ lỗi 404 vì thiếu parameter.

📌 Bản chất: Laravel sẽ bắt buộc bạn phải truyền giá trị cho `{id}`.

---

### 2. **Optional parameter** (tham số tùy chọn)

* Cú pháp:

  ```php
  Route::get('/user/{name?}', function ($name = 'Guest') {
      return "Hello, " . $name;
  });
  ```
* Khi gọi:

  * `/user/John` ✅ trả về "Hello, John".
  * `/user` ✅ trả về "Hello, Guest" (dùng giá trị mặc định).

📌 Bản chất: dấu `?` biến parameter thành tùy chọn, và bạn nên gán giá trị mặc định trong function.

---

### 3. **So sánh tổng quan**

| Tiêu chí         | Required parameter        | Optional parameter                |
| ---------------- | ------------------------- | --------------------------------- |
| Khai báo         | `{id}`                    | `{id?}`                           |
| Bắt buộc truyền  | ✅ Có                      | ❌ Không                           |
| Giá trị mặc định | ❌ Không (nếu thiếu → 404) | ✅ Có (qua default trong function) |
| Ví dụ URL hợp lệ | `/user/5`                 | `/user` hoặc `/user/5`            |

---

✅ **Tóm gọn khi phỏng vấn:**

* `{param}` → bắt buộc, thiếu thì 404.
* `{param?}` → tùy chọn, nếu thiếu dùng default trong function.

---
### 54. So sánh **route prefix** và **namespace** trong route group (Laravel)

👉 **Trả lời:**

Laravel cho phép gom nhóm nhiều route lại với nhau bằng **Route Group**, trong đó có thể dùng **prefix** và **namespace** để tránh lặp code.

---

### 1. **Route Prefix**

* **Dùng để thêm tiền tố vào URL** của tất cả route trong group.
* Cú pháp:

  ```php
  Route::prefix('admin')->group(function () {
      Route::get('/users', function () {
          return 'Admin Users';
      });
  });
  ```
* Kết quả:

  * URL thực tế: `/admin/users`.
* 📌 Bản chất: chỉ thay đổi **URL path**.

---

### 2. **Route Namespace**

* **Dùng để thêm namespace cho controller** trong group.
* (Trong Laravel 8+ thì mặc định namespace tự động bị bỏ, bạn phải khai báo tay).
* Cú pháp:

  ```php
  Route::namespace('Admin')->group(function () {
      Route::get('users', 'UserController@index');
  });
  ```
* Kết quả:

  * Route trỏ đến: `App\Http\Controllers\Admin\UserController@index`.
* 📌 Bản chất: chỉ thay đổi **controller class path**.

---

### 3. **So sánh tổng quan**

| Tiêu chí          | Prefix                  | Namespace                                   |
| ----------------- | ----------------------- | ------------------------------------------- |
| Ảnh hưởng đến     | **URL path**            | **Controller path**                         |
| Ví dụ URL         | `/admin/users`          | `/users`                                    |
| Ví dụ Controller  | Không đổi (nếu closure) | `App\Http\Controllers\Admin\UserController` |
| Laravel 8+ status | Vẫn dùng bình thường    | Bỏ auto-namespace, cần chỉ rõ FQN           |

---

✅ **Tóm gọn khi phỏng vấn:**

* `prefix` → thêm tiền tố vào URL.
* `namespace` → thêm namespace vào controller.
* Một cái ảnh hưởng **route URL**, một cái ảnh hưởng **controller path**.

---
### 55. So sánh **Middleware closure** và **Class middleware** trong Laravel

👉 **Trả lời:**

Trong Laravel, middleware có thể viết theo **closure** hoặc **class**. Cả hai đều giúp chặn request trước khi vào controller, nhưng có sự khác biệt:

---

### 1. **Closure Middleware**

* Định nghĩa trực tiếp trong `app/Http/Kernel.php` hoặc trong route.
* Không cần tạo file class.
* Ví dụ:

  ```php
  use Illuminate\Support\Facades\Route;

  Route::get('/admin', function () {
      return 'Admin Panel';
  })->middleware(function ($request, $next) {
      if (!auth()->check()) {
          return redirect('login');
      }
      return $next($request);
  });
  ```
* 📌 Ưu điểm:

  * Viết nhanh, ngắn gọn, phù hợp middleware **đơn giản, dùng tạm thời**.
* 📌 Nhược điểm:

  * Không tái sử dụng được.
  * Khó test, khó maintain nếu logic phức tạp.

---

### 2. **Class Middleware**

* Được định nghĩa thành một class riêng trong `app/Http/Middleware`.
* Ví dụ:

  ```php
  namespace App\Http\Middleware;

  use Closure;

  class CheckAdmin
  {
      public function handle($request, Closure $next)
      {
          if (!auth()->check() || !auth()->user()->is_admin) {
              return redirect('login');
          }
          return $next($request);
      }
  }
  ```
* Đăng ký trong `Kernel.php`:

  ```php
  protected $routeMiddleware = [
      'check.admin' => \App\Http\Middleware\CheckAdmin::class,
  ];
  ```
* 📌 Ưu điểm:

  * Tái sử dụng nhiều route.
  * Dễ test, dễ maintain.
  * Chuẩn hóa code trong các project lớn.
* 📌 Nhược điểm:

  * Viết dài dòng hơn so với closure.

---

### 3. **So sánh tổng quan**

| Tiêu chí        | Middleware Closure       | Class Middleware                           |
| --------------- | ------------------------ | ------------------------------------------ |
| Cách viết       | Inline trong route       | Tạo file riêng trong `app/Http/Middleware` |
| Reusable        | ❌ Không                  | ✅ Có thể tái sử dụng                       |
| Phù hợp         | Middleware nhỏ, tạm thời | Middleware phức tạp, dùng nhiều nơi        |
| Maintainability | Khó maintain             | Dễ maintain                                |

---

✅ **Tóm gọn khi phỏng vấn:**

* **Closure middleware**: viết trực tiếp, nhanh nhưng không tái sử dụng.
* **Class middleware**: viết chuẩn hóa, tái sử dụng, phù hợp dự án lớn.

---
### 56. So sánh **Global middleware** và **Route middleware** trong Laravel

👉 **Trả lời:**

---

### 1. **Global Middleware**

* Được đăng ký trong mảng `$middleware` của `app/Http/Kernel.php`.
* Tự động chạy cho **mọi request** vào hệ thống.
* Ví dụ:

  ```php
  protected $middleware = [
      \App\Http\Middleware\CheckForMaintenanceMode::class,
      \Illuminate\Foundation\Http\Middleware\ValidatePostSize::class,
  ];
  ```
* 📌 Dùng khi:

  * Middleware **bắt buộc cho mọi request**, ví dụ:

    * Kiểm tra ứng dụng có đang bảo trì không.
    * Kiểm tra kích thước request.
    * Trim input, convert empty string thành null.

---

### 2. **Route Middleware**

* Được đăng ký trong `$routeMiddleware` của `Kernel.php`.

* Chỉ chạy khi được **gắn vào route hoặc group**.

* Ví dụ:

  ```php
  protected $routeMiddleware = [
      'auth' => \App\Http\Middleware\Authenticate::class,
      'check.admin' => \App\Http\Middleware\CheckAdmin::class,
  ];
  ```

* Gắn vào route:

  ```php
  Route::get('/admin', 'AdminController@index')->middleware('check.admin');
  ```

* 📌 Dùng khi:

  * Middleware **chỉ áp dụng cho một số route**, ví dụ:

    * Route cần login mới được truy cập.
    * Route dành riêng cho admin.

---

### 3. **So sánh nhanh**

| Tiêu chí        | Global Middleware                | Route Middleware                    |
| --------------- | -------------------------------- | ----------------------------------- |
| Phạm vi áp dụng | Mọi request                      | Chỉ route chỉ định                  |
| Đăng ký ở đâu   | `$middleware`                    | `$routeMiddleware` hoặc group route |
| Tái sử dụng     | Không cần gọi lại, chạy mặc định | Phải khai báo trong route           |
| Ví dụ thực tế   | Kiểm tra bảo trì, trim input     | Auth, role check (admin, user,…)    |

---

✅ **Tóm gọn khi phỏng vấn:**

* **Global middleware**: áp dụng cho toàn bộ request, ví dụ kiểm tra bảo trì.
* **Route middleware**: chỉ áp dụng cho route cụ thể, ví dụ auth, check role.

---
### Request & Validation – So sánh các khái niệm quan trọng trong Laravel

---

### 1. **`validate()` trong controller vs FormRequest**

| Tiêu chí               | `validate()` trong controller                 | FormRequest                                                                                              |
| ---------------------- | --------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Cách dùng              | Gọi trực tiếp `$request->validate([...])`     | Tạo class riêng: `php artisan make:request` và override `rules()`                                        |
| Nơi định nghĩa rules   | Trong controller method                       | Trong class FormRequest riêng                                                                            |
| Khả năng tái sử dụng   | ❌ Chỉ dùng trong method đó                    | ✅ Dễ tái sử dụng nhiều route                                                                             |
| Authorization          | Không dễ check user                           | Có method `authorize()` để kiểm tra quyền                                                                |
| Test & maintainability | Khó maintain nếu nhiều rule                   | Dễ maintain, logic validation tập trung                                                                  |
| Ví dụ:                 | `$request->validate(['name' => 'required']);` | `class StoreUserRequest extends FormRequest { public function rules() { return ['name'=>'required']; }}` |

✅ **Tóm gọn:**

* `validate()` nhanh gọn cho validation đơn giản.
* FormRequest tốt cho dự án lớn, tái sử dụng, dễ maintain và authorize.

---

### 2. **`old()` vs `session()->flash()`**

| Tiêu chí | `old()`                                         | `session()->flash()`                                         |
| -------- | ----------------------------------------------- | ------------------------------------------------------------ |
| Mục đích | Lấy giá trị input cũ sau redirect (form)        | Lưu dữ liệu tạm thời vào session                             |
| Scope    | Chỉ dùng trong view (Blade)                     | Có thể dùng ở controller và view                             |
| Lifetime | 1 request (auto flash)                          | 1 request nếu flash, hoặc dùng forever()                     |
| Ví dụ    | `<input name="name" value="{{ old('name') }}">` | `session()->flash('success', 'Saved');` → hiển thị thông báo |

✅ **Tóm gọn:**

* `old()`: dùng cho **form repopulate** sau validation fail.
* `session()->flash()`: dùng cho **thông báo tạm thời** hoặc dữ liệu bất kỳ giữa redirect.

---

### 3. **`Request::all()` vs `Request::only()`**

| Tiêu chí       | `Request::all()`                         | `Request::only([...])`                        |
| -------------- | ---------------------------------------- | --------------------------------------------- |
| Trả về dữ liệu | Toàn bộ input request                    | Chỉ lấy các key định nghĩa                    |
| Bảo mật        | Có thể lấy cả các trường không cần thiết | Hạn chế dữ liệu không mong muốn → an toàn hơn |
| Ví dụ          | `$request->all()`                        | `$request->only(['name','email'])`            |

✅ **Tóm gọn:**

* `all()` lấy hết input.
* `only()` lọc ra những key cần thiết, tránh mass assignment hoặc lộ dữ liệu.

---

### 4. **`sometimes` vs `nullable` trong validation**

| Tiêu chí         | `sometimes`                            | `nullable`                                                          |                        |            |
| ---------------- | -------------------------------------- | ------------------------------------------------------------------- | ---------------------- | ---------- |
| Ý nghĩa          | Rule chỉ áp dụng **khi input tồn tại** | Trường có thể **null**, nhưng nếu có giá trị thì validate theo rule |                        |            |
| Khi nào validate | Nếu input có trong request             | Nếu input **không null** thì validate                               |                        |            |
| Ví dụ            | \`'phone' => 'sometimes                | numeric'\`                                                          | \`'phone' => 'nullable | numeric'\` |

✅ **Tóm gọn:**

* `sometimes`: validate **chỉ khi input tồn tại trong request**.
* `nullable`: input **có thể null**, nếu có giá trị mới check rule.

---

### 5. **`bail` rule vs không dùng `bail`**

| Tiêu chí     | `bail`                                        | Không dùng `bail`             |           |                       |           |
| ------------ | --------------------------------------------- | ----------------------------- | --------- | --------------------- | --------- |
| Ý nghĩa      | Stop validate **ngay khi rule đầu tiên fail** | Tiếp tục validate tất cả rule |           |                       |           |
| Ví dụ        | \`'name' => 'bail                             | required                      | max:10'\` | \`'name' => 'required | max:10'\` |
| Khi nào dùng | Muốn giảm lỗi dư thừa, báo lỗi nhanh          | Muốn hiển thị **tất cả lỗi**  |           |                       |           |

✅ **Tóm gọn:**

* `bail`: stop validate sớm khi gặp lỗi đầu tiên.
* Không dùng bail: validate hết tất cả rules → hiển thị nhiều lỗi cùng lúc.

---
### 57. So sánh **Lazy Loading** và **Eager Loading** trong Laravel Eloquent

👉 **Trả lời:**

Trong Eloquent, khi truy xuất **relationship** giữa các model (1-1, 1-n, n-n), Laravel hỗ trợ **lazy loading** và **eager loading** để tối ưu query và hiệu năng.

---

### 1. **Lazy Loading**

* **Định nghĩa:**

  * Dữ liệu **relationship chỉ được load khi bạn truy cập property** lần đầu.
* **Cách hoạt động:**

  * Khi gọi `$user->posts`, Laravel mới thực hiện query lấy posts của user đó.
* **Ví dụ:**

```php
$users = User::all(); // 1 query lấy tất cả users

foreach ($users as $user) {
    echo $user->posts->count(); // Mỗi lần truy cập posts, 1 query mới chạy
}
```

* **Vấn đề:** N+1 query problem → nhiều query gây chậm.

---

### 2. **Eager Loading**

* **Định nghĩa:**

  * Dữ liệu relationship được **load cùng lúc khi query chính**, dùng `with()`.
* **Cách hoạt động:**

  * Laravel thực hiện **1 query cho model chính + 1 query cho relationship** → giảm số lượng query.
* **Ví dụ:**

```php
$users = User::with('posts')->get(); // 2 query tổng thể: users + posts

foreach ($users as $user) {
    echo $user->posts->count(); // Không phát sinh query mới
}
```

* **Lợi ích:**

  * Giảm query → tăng tốc độ, tránh N+1 problem.

---

### 3. **So sánh tổng quan**

| Tiêu chí         | Lazy Loading                 | Eager Loading                          |
| ---------------- | ---------------------------- | -------------------------------------- |
| Khi dữ liệu load | Khi truy cập property        | Khi query model chính (`with()`)       |
| Query phát sinh  | N+1 query problem            | Chỉ 1 query cho chính + relationship   |
| Hiệu năng        | Thấp nếu nhiều records       | Cao, tối ưu query                      |
| Cú pháp          | `$user->posts`               | `User::with('posts')->get()`           |
| Khi nào dùng     | Chỉ cần lấy vài bản ghi, nhỏ | Lấy nhiều bản ghi với relationship lớn |

---

✅ **Tóm gọn khi phỏng vấn:**

* **Lazy loading:** load relationship **khi cần**, dễ gây N+1 query.
* **Eager loading:** load relationship **ngay lúc query**, tối ưu hiệu năng, tránh N+1.

---
### 58. So sánh **hasOne** vs **belongsTo** trong Laravel Eloquent

👉 **Trả lời:**

Cả `hasOne` và `belongsTo` đều là **relationship 1-1**, nhưng **hướng quan hệ** khác nhau:

---

### 1. **hasOne**

* **Định nghĩa:**

  * Model **chủ sở hữu** có **1 bản ghi liên quan** ở bảng khác.
* **Cách khai báo:**

```php
class User extends Model
{
    public function profile()
    {
        return $this->hasOne(Profile::class);
    }
}
```

* **Bản chất SQL:**

  * User **có thể có 1 Profile**, `profiles.user_id` là foreign key.
* **Query ví dụ:**

```php
$user = User::find(1);
$profile = $user->profile; // SELECT * FROM profiles WHERE user_id = 1
```

---

### 2. **belongsTo**

* **Định nghĩa:**

  * Model **thuộc về** model khác.
* **Cách khai báo:**

```php
class Profile extends Model
{
    public function user()
    {
        return $this->belongsTo(User::class);
    }
}
```

* **Bản chất SQL:**

  * Profile **thuộc về 1 User**, `profiles.user_id` là foreign key.
* **Query ví dụ:**

```php
$profile = Profile::find(1);
$user = $profile->user; // SELECT * FROM users WHERE id = 1
```

---

### 3. **So sánh tổng quan**

| Tiêu chí      | `hasOne`                         | `belongsTo`                   |
| ------------- | -------------------------------- | ----------------------------- |
| Hướng quan hệ | Model **chủ sở hữu** → liên quan | Model **thuộc về** model khác |
| Foreign key   | Nằm ở **bảng liên quan**         | Nằm ở **bảng hiện tại**       |
| Ví dụ         | User → Profile                   | Profile → User                |
| Query khi gọi | `$user->profile`                 | `$profile->user`              |

---

✅ **Tóm gọn khi phỏng vấn:**

* `hasOne`: model **có 1 bản ghi liên quan** (foreign key ở bảng liên quan).
* `belongsTo`: model **thuộc về 1 model khác** (foreign key ở bảng hiện tại).

---
### 59. So sánh **Soft Delete** vs **Hard Delete** trong Laravel

👉 **Trả lời:**

---

### 1. **Hard Delete**

* **Định nghĩa:**

  * Xóa trực tiếp bản ghi khỏi database.
* **Cú pháp Eloquent:**

```php
$user = User::find(1);
$user->delete(); // Xóa vĩnh viễn
```

* **Bản chất SQL:**

```sql
DELETE FROM users WHERE id = 1;
```

* **Hậu quả:**

  * Dữ liệu **mất hoàn toàn**, không thể phục hồi.

---

### 2. **Soft Delete**

* **Định nghĩa:**

  * Xóa **mềm**, không xóa khỏi database, mà đánh dấu `deleted_at` (timestamp).
* **Cú pháp Eloquent:**

```php
use Illuminate\Database\Eloquent\SoftDeletes;

class User extends Model
{
    use SoftDeletes;
}

// Xóa mềm
$user = User::find(1);
$user->delete(); // Chỉ cập nhật deleted_at = now()
```

* **Bản chất SQL:**

```sql
UPDATE users SET deleted_at = CURRENT_TIMESTAMP WHERE id = 1;
```

* **Đặc điểm:**

  * Dữ liệu **vẫn tồn tại**, có thể phục hồi:

```php
User::withTrashed()->find(1)->restore();
```

* **Query mặc định:**

  * `User::all()` **không lấy các bản ghi soft deleted**.
  * Muốn lấy cả soft deleted → dùng `withTrashed()`.

---

### 3. **So sánh tổng quan**

| Tiêu chí        | Hard Delete                    | Soft Delete                       |
| --------------- | ------------------------------ | --------------------------------- |
| Cách xóa        | DELETE FROM table              | UPDATE deleted\_at                |
| Dữ liệu sau xóa | ❌ Mất vĩnh viễn                | ✅ Vẫn trong database              |
| Phục hồi        | ❌ Không                        | ✅ Có thể restore                  |
| Query mặc định  | Chỉ lấy record còn tồn tại     | Bản ghi deleted tự động exclude   |
| Use case        | Dữ liệu tạm thời không cần lưu | Dữ liệu quan trọng, cần audit log |

---

✅ **Tóm gọn khi phỏng vấn:**

* **Hard delete**: xóa vĩnh viễn, dữ liệu mất hẳn.
* **Soft delete**: xóa “mềm”, lưu lại `deleted_at`, có thể restore sau.

---
### 60. So sánh **`update()` vs `save()`** trong Laravel Eloquent

👉 **Trả lời:**

Trong Eloquent, cả `update()` và `save()` đều dùng để **cập nhật dữ liệu**, nhưng có sự khác biệt về cách sử dụng và scope:

---

### 1. **`update()`**

* **Định nghĩa:**

  * Thường gọi trực tiếp trên **query builder hoặc collection**.
* **Cú pháp:**

```php
// Cập nhật theo điều kiện
User::where('id', 1)->update(['name' => 'Quý']);

// Cập nhật nhiều bản ghi
User::where('active', 0)->update(['active' => 1]);
```

* **Đặc điểm:**

  * **Trả về số lượng bản ghi bị ảnh hưởng**.
  * Không gọi các **Eloquent events** (`saving`, `saved`, `updating`, `updated`) nếu dùng query builder.
  * Thường dùng **mass update** nhiều bản ghi cùng lúc.

---

### 2. **`save()`**

* **Định nghĩa:**

  * Gọi trên **instance của model** đã load từ DB hoặc mới tạo.
* **Cú pháp:**

```php
$user = User::find(1);
$user->name = 'Quý';
$user->save();
```

* **Đặc điểm:**

  * Chỉ cập nhật **bản ghi hiện tại**.
  * Gọi đầy đủ các **Eloquent events** (`saving`, `saved`, `updating`, `updated`).
  * Dùng cho **update từng model** hoặc tạo mới (`$user->save()` trên instance mới).

---

### 3. **So sánh tổng quan**

| Tiêu chí        | `update()`                           | `save()`                               |
| --------------- | ------------------------------------ | -------------------------------------- |
| Scope           | Trên query / nhiều bản ghi           | Trên instance duy nhất                 |
| Eloquent events | ❌ Nếu dùng query builder             | ✅ Luôn gọi events                      |
| Trả về          | Số bản ghi bị ảnh hưởng              | Boolean (true/false)                   |
| Khi dùng        | Mass update, query trực tiếp         | Update từng model, tạo mới             |
| Ví dụ           | `User::where('id',1)->update([...])` | `$user = User::find(1); $user->save()` |

---

✅ **Tóm gọn khi phỏng vấn:**

* `update()`: nhanh, dùng query trực tiếp, mass update, **không trigger events** nếu query builder.
* `save()`: dùng trên model instance, trigger events, update từng bản ghi hoặc tạo mới.

---
### 61. So sánh **`auth()` helper vs `Auth` facade** trong Laravel

👉 **Trả lời:**

Laravel cung cấp **hai cách để truy cập authentication**: helper `auth()` và facade `Auth`. Cả hai đều hoạt động tương tự nhưng có khác biệt nhỏ về cú pháp và khả năng mở rộng.

---

### 1. **`auth()` helper**

* **Định nghĩa:**

  * Là **function helper toàn cục**, trả về instance của **Auth manager**.
* **Cú pháp phổ biến:**

```php
$user = auth()->user();            // Lấy user đang login
$id = auth()->id();                // Lấy ID user
auth()->login($user);              // Login user
auth()->logout();                  // Logout user
```

* **Ưu điểm:**

  * Ngắn gọn, dễ đọc, viết nhanh.
  * Có thể dùng chaining: `auth()->check()`, `auth()->attempt([...])`.

---

### 2. **`Auth` facade**

* **Định nghĩa:**

  * Là **facade** trỏ tới `Illuminate\Support\Facades\Auth`, cung cấp interface tĩnh cho Auth manager.
* **Cú pháp phổ biến:**

```php
use Illuminate\Support\Facades\Auth;

$user = Auth::user();              // Lấy user
$id = Auth::id();                  // Lấy ID
Auth::login($user);                // Login
Auth::logout();                    // Logout
```

* **Ưu điểm:**

  * Tương thích với dependency injection, testable (fake auth).
  * Dễ mock trong unit test: `Auth::shouldReceive('user')->andReturn($mockUser)`.

---

### 3. **So sánh tổng quan**

| Tiêu chí     | `auth()` helper    | `Auth` facade                             |
| ------------ | ------------------ | ----------------------------------------- |
| Cú pháp      | function, chaining | class facade, static method               |
| Namespace    | Không cần `use`    | Cần `use Illuminate\Support\Facades\Auth` |
| Test / Mock  | Khó mock hơn       | Dễ mock với facade testing                |
| Ưu tiên dùng | Shortcut, code gọn | Khi muốn test / mock dễ dàng              |

---

✅ **Tóm gọn khi phỏng vấn:**

* `auth()` → helper ngắn gọn, dùng nhanh.
* `Auth` → facade tĩnh, tiện mock/test, phù hợp code chuẩn theo OOP.
* Cả hai đều trỏ tới **Auth manager**, dùng thay thế nhau tuỳ context.

---
### 62. So sánh **Guards vs Providers** trong Laravel Auth

👉 **Trả lời:**

Trong Laravel, hệ thống authentication được tách thành **guards** và **providers**, phục vụ cho việc **xác thực và truy xuất user**.

---

### 1. **Guard**

* **Định nghĩa:**

  * Quyết định **cách xác thực request** (session, token, jwt…).
* **Cách hoạt động:**

  * Kiểm soát `login()`, `check()`, `user()`.
  * Dùng để quản lý **session-based auth** hoặc **token-based auth** cho API.
* **Cấu hình (`config/auth.php`):**

```php
'guards' => [
    'web' => [
        'driver' => 'session',
        'provider' => 'users',
    ],
    'api' => [
        'driver' => 'token',
        'provider' => 'users',
        'hash' => false,
    ],
],
```

* **Ví dụ sử dụng:**

```php
auth()->guard('web')->user(); // Sử dụng guard web
auth()->guard('api')->check(); // Kiểm tra api token
```

---

### 2. **Provider**

* **Định nghĩa:**

  * Quyết định **cách lấy dữ liệu user** (bảng nào, model nào, cách query).
* **Cách hoạt động:**

  * Liên kết guard với **nguồn dữ liệu**.
  * Hỗ trợ Eloquent model hoặc database query builder.
* **Cấu hình (`config/auth.php`):**

```php
'providers' => [
    'users' => [
        'driver' => 'eloquent',
        'model' => App\Models\User::class,
    ],
    'admins' => [
        'driver' => 'database',
        'table' => 'admins',
    ],
],
```

* **Ví dụ:**

```php
// Guard 'web' dùng provider 'users', tức là user table theo model App\Models\User
```

---

### 3. **So sánh tổng quan**

| Tiêu chí  | Guard                               | Provider                                 |
| --------- | ----------------------------------- | ---------------------------------------- |
| Chức năng | **Xác thực request** (login, check) | **Lấy dữ liệu user** từ DB               |
| Scope     | Session, token, jwt                 | Model Eloquent hoặc DB table             |
| Cấu hình  | `'guards'` trong config/auth.php    | `'providers'` trong config/auth.php      |
| Ví dụ     | web, api, admin                     | users, admins                            |
| Liên kết  | Mỗi guard dùng 1 provider           | Một provider có thể dùng cho nhiều guard |

---

✅ **Tóm gọn khi phỏng vấn:**

* **Guard:** quy định **cách xác thực**, kiểu session/token.
* **Provider:** quy định **nguồn dữ liệu user**, bảng nào, model nào.
* Guard cần provider để biết **lấy user từ đâu** và xác thực ra sao.

---
### 63. So sánh **`can()` vs `Gate::allows()`** trong Laravel

👉 **Trả lời:**

Laravel cung cấp **authorization** thông qua **policies** hoặc **gates**. Hai cách kiểm tra quyền phổ biến là `can()` và `Gate::allows()`.

---

### 1. **`can()`**

* **Định nghĩa:**

  * Là **method của model User** hoặc **helper** trên instance user.
* **Cú pháp phổ biến:**

```php
if (auth()->user()->can('update', $post)) {
    // User được phép update
}
```

* **Ngoài ra:** có thể dùng **Blade directive**:

```blade
@can('update', $post)
    <button>Edit</button>
@endcan
```

* **Ưu điểm:**

  * Ngắn gọn, gắn trực tiếp với **instance user**.
  * Dễ dùng trong controller và Blade.

---

### 2. **`Gate::allows()`**

* **Định nghĩa:**

  * Static method trên **Gate facade**, kiểm tra quyền **tương tự can()**, nhưng không cần instance user trực tiếp.
* **Cú pháp:**

```php
use Illuminate\Support\Facades\Gate;

if (Gate::allows('update', $post)) {
    // User được phép update
}
```

* **Ngoài ra:**

```php
Gate::denies('update', $post); // Ngược lại
```

* **Ưu điểm:**

  * Tiện dùng ở **nơi không có instance user**, ví dụ trong service class hoặc middleware.

---

### 3. **So sánh tổng quan**

| Tiêu chí             | `can()`                               | `Gate::allows()`                   |
| -------------------- | ------------------------------------- | ---------------------------------- |
| Gọi từ đâu           | Instance User (`auth()->user()->can`) | Static facade `Gate::allows()`     |
| Blade                | ✅ @can directive                      | ❌ Không dùng trực tiếp             |
| Middleware / Service | ✅ Có thể dùng                         | ✅ Có thể dùng                      |
| Dữ liệu user         | Cần user instance                     | Lấy từ hiện tại (`auth()->user()`) |
| Ngữ cảnh dùng        | Controller, Blade                     | Service class, middleware, console |

---

✅ **Tóm gọn khi phỏng vấn:**

* `can()`: gọi trực tiếp trên **user instance**, ngắn gọn, dùng trong controller & Blade.
* `Gate::allows()`: static facade, tiện dùng ở **nơi không có user instance trực tiếp**, như service hoặc middleware.

---
### 64. So sánh **Policy vs Gate** trong Laravel

👉 **Trả lời:**

Laravel cung cấp **authorization** qua hai cách chính: **Policies** và **Gates**. Cả hai đều kiểm soát quyền của user, nhưng cách sử dụng và scope khác nhau.

---

### 1. **Gate**

* **Định nghĩa:**

  * Gate là **closure-based authorization**, dùng để kiểm tra quyền **một hành động cụ thể**.
* **Cú pháp:**

```php
use Illuminate\Support\Facades\Gate;

Gate::define('update-post', function ($user, $post) {
    return $user->id === $post->user_id;
});

if (Gate::allows('update-post', $post)) {
    // User có quyền
}
```

* **Ưu điểm:**

  * Nhẹ, dễ tạo nhanh cho các **action riêng lẻ**.
* **Hạn chế:**

  * Không chuẩn hóa cho model, khó maintain nếu nhiều hành động.

---

### 2. **Policy**

* **Định nghĩa:**

  * Policy là **class-based authorization**, liên kết **một model cụ thể** với nhiều hành động (view, update, delete…).
* **Cú pháp:**

```php
// Tạo policy: php artisan make:policy PostPolicy --model=Post

class PostPolicy
{
    public function update(User $user, Post $post)
    {
        return $user->id === $post->user_id;
    }
}

// Sử dụng
if (auth()->user()->can('update', $post)) {
    // User có quyền
}
```

* **Ưu điểm:**

  * Chuẩn hóa, dễ maintain, tái sử dụng cho cùng model.
  * Tích hợp tốt với controller và Blade (`@can`).
* **Hạn chế:**

  * Tốn công tạo class cho những action nhỏ lẻ.

---

### 3. **So sánh tổng quan**

| Tiêu chí                | Gate                           | Policy                                    |
| ----------------------- | ------------------------------ | ----------------------------------------- |
| Định nghĩa              | Closure-based, action riêng lẻ | Class-based, liên kết model               |
| Scope                   | Một action                     | Nhiều action trên một model               |
| Reusable / Maintainable | Khó maintain nếu nhiều action  | Dễ maintain, chuẩn hóa                    |
| Blade / Controller      | Dùng `Gate::allows()`          | Dùng `can()` / `@can`                     |
| Khi nào dùng            | Quick check, action độc lập    | Project lớn, nhiều action liên quan model |

---

✅ **Tóm gọn khi phỏng vấn:**

* **Gate:** action nhỏ lẻ, closure, nhanh, không cần model.
* **Policy:** chuẩn hóa, class-based, gắn với model, dễ maintain & reuse.

---
### 65. So sánh **Session-based Auth vs Token-based Auth** trong Laravel

👉 **Trả lời:**

Laravel hỗ trợ nhiều cơ chế authentication, trong đó phổ biến là **session-based** và **token-based**. Chúng khác nhau về cách lưu trạng thái user, bảo mật, và use case.

---

### 1. **Session-based Authentication**

* **Định nghĩa:**

  * Xác thực dựa trên **session** lưu trên server.
* **Cách hoạt động:**

  1. User login → server tạo **session ID**.
  2. Session ID được gửi qua **cookie** đến client.
  3. Mỗi request client gửi cookie → server check session → xác thực user.
* **Cú pháp Laravel:** dùng **`web` guard**, driver `session`.

```php
auth()->guard('web')->attempt($credentials);
```

* **Ưu điểm:**

  * Tích hợp dễ dàng với **Blade, form, redirect**.
  * Tự động invalidate khi logout.

* **Nhược điểm:**

  * Khó mở rộng cho API (cross-domain).
  * Dữ liệu session cần lưu trên server → tốn RAM cho nhiều user.

* **Use case:**

  * Website truyền thống, login bằng form, user duy trì session trên browser.

---

### 2. **Token-based Authentication**

* **Định nghĩa:**

  * Xác thực dựa trên **token** (API token, JWT), không phụ thuộc session server.
* **Cách hoạt động:**

  1. User login → server trả về **token**.
  2. Client lưu token (header, localStorage, mobile app).
  3. Mỗi request gửi token → server verify → xác thực user.
* **Cú pháp Laravel:** dùng **`api` guard**, driver `token` hoặc `sanctum/passport`.

```php
auth()->guard('api')->attempt($credentials); // hoặc Laravel Sanctum
```

* **Ưu điểm:**

  * Không cần session server → scale tốt cho API.
  * Thích hợp **SPA, mobile app, third-party API**.

* **Nhược điểm:**

  * Cần implement token expiration, refresh, revoke.
  * Không tự động invalidate token như session.

* **Use case:**

  * RESTful API, SPA, mobile app, microservices.

---

### 3. **So sánh tổng quan**

| Tiêu chí            | Session-based Auth            | Token-based Auth                         |
| ------------------- | ----------------------------- | ---------------------------------------- |
| State               | Stateful (server lưu session) | Stateless (client giữ token)             |
| Guard driver        | `session`                     | `token`, `sanctum`, `passport`           |
| Cookie              | Cần cookie để duy trì session | Không cần cookie, token gửi header       |
| Scalability         | Tốn tài nguyên server         | Dễ scale cho API, không cần server state |
| Expiration / Logout | Tự động với session           | Cần implement token expire/revoke        |
| Use case            | Web truyền thống              | API, SPA, mobile app                     |

---

✅ **Tóm gọn khi phỏng vấn:**

* **Session-based:** dùng cho website, stateful, cookie + session, dễ dùng với Blade/form.
* **Token-based:** dùng cho API, stateless, client giữ token, dễ scale và dùng SPA/mobile.

---
### 66. Queues & Jobs trong Laravel và so sánh **sync vs database queue driver**

👉 **Trả lời:**

---

### 1. **Queues & Jobs là gì?**

* **Queue:**

  * Hàng đợi các task (job) cần xử lý **asynchronous**.
  * Giúp **tăng tốc request**, không block user khi thực hiện task nặng (ví dụ gửi email, resize ảnh).
* **Job:**

  * Class đại diện cho một task trong queue, định nghĩa **logic xử lý**.
  * Laravel cung cấp artisan để tạo job:

```bash
php artisan make:job SendEmailJob
```

* **Ví dụ Job:**

```php
class SendEmailJob implements ShouldQueue
{
    use Dispatchable, Queueable, SerializesModels;

    protected $user;

    public function __construct(User $user)
    {
        $this->user = $user;
    }

    public function handle()
    {
        Mail::to($this->user->email)->send(new WelcomeMail());
    }
}
```

* **Đẩy job vào queue:**

```php
SendEmailJob::dispatch($user);
```

---

### 2. **Queue driver trong Laravel**

Laravel hỗ trợ nhiều **queue driver** như `sync`, `database`, `redis`, `sqs`…

#### **a. Sync queue**

* **Định nghĩa:**

  * Xử lý job **ngay lập tức**, không qua hàng đợi thực sự.
* **Ưu điểm:**

  * Dễ debug, không cần cấu hình queue backend.
* **Nhược điểm:**

  * Không giảm tải request, nếu job nặng sẽ block user request.
* **Cấu hình:**

```php
// config/queue.php
'default' => 'sync',
```

#### **b. Database queue**

* **Định nghĩa:**

  * Job được lưu trong **bảng jobs** và xử lý **asynchronously** bằng queue worker.
* **Ưu điểm:**

  * Không block user request.
  * Dễ scale và retry job khi fail.
* **Cấu hình:**

```php
'default' => 'database',
```

* **Tạo bảng jobs:**

```bash
php artisan queue:table
php artisan migrate
```

* **Chạy worker:**

```bash
php artisan queue:work
```

---

### 3. **So sánh Sync vs Database Queue Driver**

| Tiêu chí            | Sync                       | Database                        |
| ------------------- | -------------------------- | ------------------------------- |
| Thực thi job        | Ngay lập tức trong request | Asynchronously bởi queue worker |
| Tốc độ user request | Chậm nếu job nặng          | Nhanh, job chạy background      |
| Setup               | Không cần backend          | Cần bảng jobs + worker          |
| Retry / Fail        | Không tự động              | Hỗ trợ retry, fail xử lý sau    |
| Use case            | Test, job nhẹ, debug       | Email, notification, task nặng  |

---

✅ **Tóm gọn khi phỏng vấn:**

* **Queue & Job:** tách logic nặng ra chạy **asynchronously** → cải thiện performance.
* **Sync driver:** xử lý ngay, dễ debug, không giảm tải request.
* **Database driver:** xử lý background, worker chạy, retry khi fail, phù hợp production.

---
