### 23. Query Builder khác Eloquent là gì? So sánh chúng

👉 Trả lời:

**1. Khái niệm:**

* **Query Builder**

  * Cung cấp **cách viết SQL bằng PHP** linh hoạt, không cần model.
  * Trả về **collection hoặc array**, không map trực tiếp tới object.
  * Dùng khi cần truy vấn nhanh, complex query, join nhiều bảng.

  **Ví dụ:**

  ```php
  $users = DB::table('users')
              ->where('status', 1)
              ->orderBy('name')
              ->get();
  ```

* **Eloquent ORM**

  * Là **Active Record ORM** của Laravel, mỗi bảng map tới 1 model class.
  * Trả về **model instance** → có thể gọi method, accessor, mutator.
  * Hỗ trợ relationship, mass assignment, soft delete, events.

  **Ví dụ:**

  ```php
  $users = User::where('status', 1)
               ->orderBy('name')
               ->get();
  ```

---

**2. So sánh:**

| Tiêu chí             | Query Builder                         | Eloquent ORM                        |
| -------------------- | ------------------------------------- | ----------------------------------- |
| Mapping data         | Collection / array                    | Model instance (object)             |
| Tính năng            | Truy vấn linh hoạt, join complex      | CRUD chuẩn, relationship, events    |
| Performance          | Nhanh hơn vì không instantiate object | Chậm hơn khi query nhiều record     |
| Code maintainability | Thường dài và procedural              | Clean, readable, OOP                |
| Khi dùng             | Query phức tạp, join nhiều bảng       | CRUD, liên kết bảng, business logic |

---

✅ **Tóm gọn khi trả lời phỏng vấn:**

* "Query Builder dùng để viết SQL bằng PHP, trả về array/collection, phù hợp query phức tạp. Eloquent là ORM, map bảng thành model, trả về object, hỗ trợ relationship và CRUD chuẩn. Eloquent dễ maintain, Query Builder nhanh hơn với query phức tạp."

---
### 24. Primary Key mặc định trong Eloquent là gì?

👉 Trả lời:

**1. Khái niệm:**

* Primary Key là **cột định danh duy nhất** của bảng trong database.
* Trong Eloquent, mỗi model tự động **gán một primary key** để thao tác CRUD.

---

**2. Giá trị mặc định:**

* Tên cột: `id`
* Kiểu dữ liệu: `int`, auto-increment
* Laravel dùng primary key này để tìm record, update, delete.

**Ví dụ mặc định:**

```php
class User extends Model
{
    // không cần khai báo, Eloquent mặc định primary key là 'id'
}
```

* Khi query:

```php
$user = User::find(1); // tìm record có id = 1
```

---

**3. Tuỳ chỉnh primary key:**

* Nếu bảng dùng cột khác làm primary key:

```php
class User extends Model
{
    protected $primaryKey = 'user_id'; // tên cột khác
    public $incrementing = true;       // có auto increment hay không
    protected $keyType = 'string';     // nếu là string
}
```

---

**4. Lợi ích:**

* Primary key giúp Eloquent **xác định record duy nhất** để thao tác.
* Dễ dùng với các method như `find()`, `update()`, `delete()`.

✅ **Tóm gọn khi trả lời phỏng vấn:**

* "Trong Eloquent, primary key mặc định là cột `id`, int, auto-increment. Có thể tuỳ chỉnh bằng `$primaryKey` nếu dùng tên khác hoặc kiểu khác."

---
### 26. Timestamps trong Eloquent là gì? Có thể tắt, thay đổi tên không?

👉 Trả lời:

**1. Khái niệm:**

* `timestamps` là cơ chế Eloquent **tự động quản lý cột `created_at` và `updated_at`** trong bảng.
* Khi insert record → Laravel tự set `created_at` và `updated_at`.
* Khi update record → Laravel tự update `updated_at`.

---

**2. Ví dụ mặc định:**

```php
$user = new User();
$user->name = "Hoang Quy";
$user->save(); 
// Laravel tự set created_at và updated_at
```

---

**3. Tắt timestamps:**

* Nếu không muốn dùng timestamps:

```php
class User extends Model
{
    public $timestamps = false;
}
```

---

**4. Thay đổi tên cột:**

* Nếu bảng không dùng `created_at`, `updated_at` mà dùng tên khác:

```php
class User extends Model
{
    const CREATED_AT = 'ngay_tao';
    const UPDATED_AT = 'ngay_cap_nhat';
}
```

---

**5. Lợi ích:**

* Giúp tracking dữ liệu khi thêm/sửa record.
* Hỗ trợ cho auditing, logging.

✅ **Tóm gọn khi trả lời phỏng vấn:**

* "Trong Eloquent, `timestamps` tự động quản lý `created_at` và `updated_at`. Có thể tắt bằng `$timestamps = false`, hoặc đổi tên bằng `CREATED_AT`, `UPDATED_AT`."

---
### 27. Mass Assignment là gì? \$fillable và \$guarded dùng thế nào?

👉 Trả lời:

**1. Mass Assignment là gì?**

* Là cơ chế **gán giá trị cho nhiều field cùng lúc** khi tạo hoặc cập nhật model.
* Thay vì gán từng thuộc tính, ta truyền nguyên mảng dữ liệu vào.

**Ví dụ:**

```php
// Mass Assignment
User::create([
    'name' => 'Quý',
    'email' => 'quy@example.com',
    'password' => bcrypt('123456'),
]);

// Thay vì
$user = new User();
$user->name = 'Quý';
$user->email = 'quy@example.com';
$user->password = bcrypt('123456');
$user->save();
```

---

**2. Vấn đề bảo mật:**

* Nếu không giới hạn field, hacker có thể **gửi thêm trường ngoài ý muốn** (ví dụ: `is_admin = 1`) và ghi đè dữ liệu quan trọng.
* Do đó Laravel cung cấp `$fillable` và `$guarded` để bảo vệ.

---

**3. `$fillable`: chỉ định field được phép mass assignment**

```php
class User extends Model
{
    protected $fillable = ['name', 'email', 'password'];
}
```

➡ Chỉ 3 field trên được gán qua mass assignment.

---

**4. `$guarded`: chỉ định field KHÔNG được phép mass assignment**

```php
class User extends Model
{
    protected $guarded = ['is_admin'];
}
```

➡ Tất cả field khác được gán, trừ `is_admin`.

* Nếu muốn cho phép tất cả field:

```php
protected $guarded = [];
```

---

**5. Khi nào dùng `$fillable` vs `$guarded`:**

* **\$fillable**: an toàn hơn, dùng khi bạn biết rõ những field nào được phép nhận dữ liệu từ request.
* **\$guarded**: dùng khi bảng có rất nhiều cột và bạn chỉ muốn bảo vệ vài cột nhạy cảm.

---

✅ **Tóm gọn khi trả lời phỏng vấn:**

* "Mass assignment là gán nhiều field cùng lúc khi tạo/cập nhật model. Để tránh hacker ghi đè field nhạy cảm, Laravel cung cấp `$fillable` (chỉ cho phép field này) và `$guarded` (cấm field này). Nên ưu tiên `$fillable` để an toàn."

---
### 28. CRUD với Eloquent

👉 Trả lời:

**1. Create (Tạo mới):**
Có 2 cách chính:

```php
// Cách 1: new + save()
$user = new User();
$user->name = "Quý";
$user->email = "quy@example.com";
$user->password = bcrypt("123456");
$user->save();

// Cách 2: create() + Mass Assignment
User::create([
    'name' => 'Quý',
    'email' => 'quy@example.com',
    'password' => bcrypt('123456'),
]);
```

> Lưu ý: Dùng `create()` phải khai báo `$fillable` trong model.

---

**2. Read (Đọc dữ liệu):**

```php
// Lấy tất cả
$users = User::all();

// Lấy theo id
$user = User::find(1);

// Lấy theo điều kiện
$user = User::where('email', 'quy@example.com')->first();

// Lấy nhiều record
$users = User::where('status', 'active')->get();

// Phân trang
$users = User::paginate(10);
```

---

**3. Update (Cập nhật):**

```php
// Cách 1: update trực tiếp qua model
$user = User::find(1);
$user->name = "Quý Update";
$user->save();

// Cách 2: update() theo điều kiện
User::where('id', 1)->update(['name' => 'Quý Update']);
```

---

**4. Delete (Xoá):**

```php
// Cách 1: xoá bằng model
$user = User::find(1);
$user->delete();

// Cách 2: xoá trực tiếp qua id
User::destroy(1);

// Xoá nhiều id
User::destroy([1, 2, 3]);

// Xoá theo điều kiện
User::where('status', 'inactive')->delete();
```

---

**5. Soft Delete (Xoá mềm):**

* Thêm cột `deleted_at` trong bảng.
* Trong model thêm:

```php
use Illuminate\Database\Eloquent\SoftDeletes;

class User extends Model
{
    use SoftDeletes;
}
```

* Khi đó:

```php
User::destroy(1); // không xoá hẳn mà chỉ set deleted_at
User::withTrashed()->get(); // lấy cả bản ghi đã xoá
User::onlyTrashed()->get(); // chỉ lấy bản ghi đã xoá
User::withTrashed()->find(1)->restore(); // khôi phục
```

---

✅ **Tóm gọn khi trả lời phỏng vấn:**

* "CRUD với Eloquent: Create bằng `save()` hoặc `create()`, Read bằng `find`, `where`, `get`, Update bằng `update()` hoặc `save()`, Delete bằng `delete()` hoặc `destroy()`. Laravel hỗ trợ Soft Delete để xoá mềm và khôi phục dữ liệu."

---
### 29. Relationship trong Eloquent: 1-1, 1-n, n-n

👉 Trả lời:

---

🔹 **1. One To One (1-1):**

* **Ý nghĩa:** Một bản ghi ở bảng A chỉ liên kết với duy nhất một bản ghi ở bảng B.
* **SQL bản chất:** Ràng buộc qua **foreign key** (khoá ngoại) trong bảng B.

**Ví dụ:**

* Một `User` có **một** `Profile`.

```php
// Model User
public function profile()
{
    return $this->hasOne(Profile::class);
}

// Model Profile
public function user()
{
    return $this->belongsTo(User::class);
}
```

**SQL khi truy vấn:**

```sql
SELECT * FROM profiles WHERE user_id = 1 LIMIT 1;
```

---

🔹 **2. One To Many (1-n):**

* **Ý nghĩa:** Một bản ghi ở bảng A có thể liên kết với nhiều bản ghi ở bảng B.
* **SQL bản chất:** Ràng buộc qua **foreign key** trong bảng B, nhưng một A có nhiều B.

**Ví dụ:**

* Một `User` có nhiều `Post`.

```php
// Model User
public function posts()
{
    return $this->hasMany(Post::class);
}

// Model Post
public function user()
{
    return $this->belongsTo(User::class);
}
```

**SQL khi truy vấn:**

```sql
SELECT * FROM posts WHERE user_id = 1;
```

---

🔹 **3. Many To Many (n-n):**

* **Ý nghĩa:** Một bản ghi ở bảng A có thể liên kết nhiều bản ghi ở bảng B, và ngược lại.
* **SQL bản chất:** Cần **bảng trung gian** (pivot table) để lưu mối quan hệ.

**Ví dụ:**

* Một `Student` học nhiều `Course`, một `Course` có nhiều `Student`.
* Tạo bảng pivot `course_student` (theo chuẩn: alphabet order).

```php
// Model Student
public function courses()
{
    return $this->belongsToMany(Course::class);
}

// Model Course
public function students()
{
    return $this->belongsToMany(Student::class);
}
```

**SQL khi truy vấn:**

```sql
SELECT * FROM course_student WHERE student_id = 1;
SELECT * FROM courses 
JOIN course_student ON courses.id = course_student.course_id
WHERE course_student.student_id = 1;
```

---

✅ **Tóm gọn khi trả lời phỏng vấn:**

* "Quan hệ trong Eloquent thực chất là ánh xạ các mối quan hệ SQL qua foreign key hoặc pivot table.

  * **1-1**: `hasOne`/`belongsTo`, dùng foreign key trong bảng con.
  * **1-n**: `hasMany`/`belongsTo`, dùng foreign key trong bảng nhiều.
  * **n-n**: `belongsToMany`, cần bảng pivot để ánh xạ mối quan hệ."

---
### 30. Accessor và Mutator là gì?

👉 Trả lời:

---

🔹 **Accessor**

* Dùng để **lấy dữ liệu từ model** và **tự động biến đổi** trước khi trả về.
* Được định nghĩa bằng cú pháp:

```php
public function get{AttributeName}Attribute($value)
{
    return biến_đổi($value);
}
```

**Ví dụ:**

```php
class User extends Model
{
    // Accessor: luôn viết hoa tên khi lấy từ DB
    public function getNameAttribute($value)
    {
        return ucfirst($value);
    }
}

$user = User::first();
echo $user->name; // "John" thay vì "john"
```

---

🔹 **Mutator**

* Dùng để **ghi dữ liệu vào DB** và **tự động biến đổi** trước khi lưu.
* Được định nghĩa bằng cú pháp:

```php
public function set{AttributeName}Attribute($value)
{
    $this->attributes['tên_cột'] = biến_đổi($value);
}
```

**Ví dụ:**

```php
class User extends Model
{
    // Mutator: luôn hash password khi lưu vào DB
    public function setPasswordAttribute($value)
    {
        $this->attributes['password'] = bcrypt($value);
    }
}

User::create([
    'name' => 'john',
    'password' => '123456'
]);
// Password trong DB được lưu dưới dạng hash
```

---

✅ **Tóm gọn khi trả lời phỏng vấn:**

* **Accessor**: xử lý dữ liệu **khi lấy ra** từ DB (`get...Attribute`).
* **Mutator**: xử lý dữ liệu **khi ghi vào** DB (`set...Attribute`).
* Dùng để đảm bảo dữ liệu **nhất quán, bảo mật và tiện lợi** khi làm việc với Eloquent.

---
### 31. Scope là gì? Viết Local Scope và Global Scope thế nào?

👉 Trả lời:

---

🔹 **Scope là gì?**

* Scope trong Laravel Eloquent là **cách đóng gói các điều kiện query logic** để tái sử dụng.
* Có 2 loại:

  * **Local Scope**: định nghĩa trong Model, gọi thủ công khi cần.
  * **Global Scope**: áp dụng mặc định cho tất cả query của model.

---

🔹 **Local Scope**

* Được định nghĩa trong model bằng prefix `scope` + TênScope.
* Khi gọi thì bỏ chữ `scope`.

**Ví dụ:**

```php
class User extends Model
{
    // Local Scope: chỉ lấy user active
    public function scopeActive($query)
    {
        return $query->where('status', 'active');
    }
}

// Cách dùng:
$users = User::active()->get();
```

**Ưu điểm:** code gọn, dễ tái sử dụng.

---

🔹 **Global Scope**

* Áp dụng cho **mọi query** của model.
* Định nghĩa bằng cách implement `Scope` interface hoặc closure trong `booted()` method.

**Ví dụ 1: Closure trong `booted()`**

```php
class User extends Model
{
    protected static function booted()
    {
        static::addGlobalScope('active', function ($builder) {
            $builder->where('status', 'active');
        });
    }
}
```

👉 Khi gọi `User::all()`, mặc định chỉ lấy user `status = active`.

**Ví dụ 2: Class Scope riêng**

```php
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Scope;

class ActiveScope implements Scope
{
    public function apply(Builder $builder, Model $model)
    {
        $builder->where('status', 'active');
    }
}

class User extends Model
{
    protected static function booted()
    {
        static::addGlobalScope(new ActiveScope);
    }
}
```

---

🔹 **Bỏ Global Scope khi cần:**

```php
User::withoutGlobalScope('active')->get();
User::withoutGlobalScopes()->get(); // bỏ tất cả scope
```

---

✅ **Tóm gọn khi trả lời phỏng vấn:**

* Scope giúp tái sử dụng logic query.
* **Local Scope**: định nghĩa trong model, gọi thủ công.
* **Global Scope**: tự động áp dụng cho tất cả query, có thể remove khi cần.

---

Bạn có muốn mình viết tiếp câu **32. Eager Loading và Lazy Loading trong Eloquent là gì? So sánh?** không?

### 32. Eager Loading và Lazy Loading khác nhau thế nào?

👉 Trả lời:

---

🔹 **Lazy Loading**

* Là cách Laravel **tự động truy vấn quan hệ khi cần**.
* Khi bạn gọi thuộc tính quan hệ, Eloquent sẽ **gửi thêm 1 query**.
* Dễ gây ra vấn đề **N+1 Query Problem** (tốn nhiều query không cần thiết).

**Ví dụ:**

```php
$users = User::all();

foreach ($users as $user) {
    echo $user->profile->phone; 
    // Mỗi lần gọi profile => chạy thêm 1 query
}
```

👉 Nếu có 100 users → sẽ chạy **101 query** (1 lấy users + 100 lấy profile).

---

🔹 **Eager Loading**

* Là cách **load quan hệ trước** khi query model chính.
* Dùng `with()` để **join trước dữ liệu** quan hệ vào kết quả.
* Giúp tối ưu, tránh N+1 Query Problem.

**Ví dụ:**

```php
$users = User::with('profile')->get();

foreach ($users as $user) {
    echo $user->profile->phone; 
    // Không chạy thêm query, vì đã load sẵn
}
```

👉 Chỉ chạy **2 query** (1 lấy users + 1 lấy profiles).

---

🔹 **So sánh**

| Tiêu chí  | Lazy Loading                                | Eager Loading                                        |
| --------- | ------------------------------------------- | ---------------------------------------------------- |
| Cách load | Load quan hệ khi gọi thuộc tính             | Load quan hệ ngay từ đầu bằng `with()`               |
| Số query  | Có thể gây N+1 query                        | Giảm query đáng kể                                   |
| Hiệu năng | Chậm khi nhiều bản ghi                      | Tối ưu hơn                                           |
| Khi dùng  | Khi chỉ cần 1-2 quan hệ, không thường xuyên | Khi lặp nhiều bản ghi, cần dữ liệu quan hệ nhiều lần |

---

🔹 **Eager Loading nâng cao**

* Load nhiều quan hệ cùng lúc:

```php
$users = User::with(['profile', 'posts'])->get();
```

* Eager loading có điều kiện:

```php
$users = User::with(['posts' => function($query) {
    $query->where('status', 'published');
}])->get();
```

---

✅ **Tóm gọn khi trả lời phỏng vấn:**

* **Lazy Loading**: chỉ query khi gọi thuộc tính, dễ gây N+1 query.
* **Eager Loading**: query trước bằng `with()`, giảm số query, tối ưu performance.

---
### 33. Pagination trong Eloquent hoạt động thế nào?

👉 Trả lời:

---

🔹 **Pagination** trong Laravel giúp chia dữ liệu thành nhiều trang, tránh việc load quá nhiều record một lúc.

Laravel cung cấp **3 phương thức chính**:

1. **`paginate($perPage)`**

   * Tự động phân trang, trả về `LengthAwarePaginator` (có tổng số trang, tổng số bản ghi).

   ```php
   $users = User::paginate(10);  
   // mỗi trang 10 user, có link next/prev
   ```

2. **`simplePaginate($perPage)`**

   * Phân trang đơn giản, chỉ có **nút next/prev**, không tính tổng số bản ghi.
   * Nhanh hơn vì không chạy `COUNT(*)`.

   ```php
   $users = User::simplePaginate(10);
   ```

3. **`cursorPaginate($perPage)`** (từ Laravel 8)

   * Dùng **con trỏ (cursor)** thay vì offset, phù hợp khi dữ liệu rất lớn.
   * Tránh vấn đề **OFFSET chậm** khi có nhiều bản ghi.

   ```php
   $users = User::orderBy('id')->cursorPaginate(10);
   ```

---

🔹 **Hiển thị trong view**

```blade
@foreach ($users as $user)
    <p>{{ $user->name }}</p>
@endforeach

{{ $users->links() }} 
```

👉 Tự động render UI bootstrap/tailwind cho phân trang.

---

🔹 **So sánh các loại**

| Loại               | Đặc điểm                            | Khi dùng                               |
| ------------------ | ----------------------------------- | -------------------------------------- |
| `paginate()`       | Có tổng số trang, dễ dùng           | Khi số lượng bản ghi vừa phải          |
| `simplePaginate()` | Không tính tổng bản ghi             | Khi không cần biết tổng số trang       |
| `cursorPaginate()` | Dùng con trỏ, nhanh với dữ liệu lớn | Khi dữ liệu cực lớn, cần hiệu năng cao |

---

✅ **Tóm gọn khi trả lời phỏng vấn:**

* Laravel có 3 loại phân trang: `paginate`, `simplePaginate`, `cursorPaginate`.
* `paginate` dễ dùng, `simplePaginate` nhanh hơn, `cursorPaginate` tối ưu cho dữ liệu lớn.

---
### 34. Các phương thức lấy dữ liệu phổ biến trong Eloquent?

👉 Trả lời:

---

🔹 **1. `all()`**

* Lấy **toàn bộ bản ghi** trong bảng.
* Trả về `Collection`.

```php
$users = User::all();
```

⚠️ Không nên dùng khi dữ liệu rất lớn.

---

🔹 **2. `find($id)`**

* Lấy **1 bản ghi theo Primary Key**.
* Nếu không tìm thấy trả về `null`.

```php
$user = User::find(1);
```

---

🔹 **3. `first()`**

* Lấy **bản ghi đầu tiên** trong query (ORDER BY theo DB).

```php
$user = User::where('email', 'test@gmail.com')->first();
```

---

🔹 **4. `get()`**

* Thực thi query và trả về **Collection** chứa nhiều bản ghi.

```php
$users = User::where('status', 1)->get();
```

---

🔹 **5. `pluck('column')`**

* Lấy giá trị của 1 cột cụ thể (mảng hoặc collection).

```php
$emails = User::pluck('email');
// [ 'a@gmail.com', 'b@gmail.com', ... ]

$users = User::pluck('email','id');
// [1 => 'a@gmail.com', 2 => 'b@gmail.com']
```

---

🔹 **6. `count()`**

* Đếm số bản ghi.

```php
$total = User::count();
$active = User::where('status', 1)->count();
```

---

✅ **Tóm gọn khi trả lời phỏng vấn:**

* `all()` → tất cả record.
* `find(id)` → theo primary key.
* `first()` → bản ghi đầu tiên.
* `get()` → nhiều bản ghi (collection).
* `pluck(col)` → lấy giá trị 1 cột.
* `count()` → đếm số bản ghi.

---
### 35. Events và Observers trong Laravel

👉 Trả lời:

---

🔹 **1. Events là gì?**

* Cơ chế giúp **bắn ra một hành động** (event) và có thể có **nhiều listener** lắng nghe để xử lý.
* Dùng khi cần **decouple logic**, giúp code dễ bảo trì, tách biệt trigger và xử lý.

Ví dụ:

```php
// Event: UserRegistered
event(new UserRegistered($user));
```

Listener có thể gửi email, log, analytics,... mà Controller/Model không cần biết.

---

🔹 **2. Observers là gì?**

* Là **class chuyên theo dõi các sự kiện Eloquent Model** như:

  * `creating`, `created`
  * `updating`, `updated`
  * `deleting`, `deleted`
  * `saving`, `saved` …
* Dùng để xử lý logic **trước hoặc sau khi model thay đổi**.

Ví dụ:

```php
class UserObserver {
    public function creating(User $user) {
        $user->uuid = Str::uuid();
    }
}
User::observe(UserObserver::class);
```

---

🔹 **3. So sánh Events và Observers**

| Tiêu chí       | **Events**                                                  | **Observers**                                                      |
| -------------- | ----------------------------------------------------------- | ------------------------------------------------------------------ |
| Mục đích       | Cho phép tách biệt logic theo kiến trúc "publish-subscribe" | Theo dõi lifecycle của Model                                       |
| Độ phức tạp    | Dùng được trong nhiều ngữ cảnh (not chỉ model)              | Chỉ áp dụng cho Eloquent Model                                     |
| Tính linh hoạt | Một Event có nhiều Listener                                 | Observer gắn cố định vào 1 Model                                   |
| Use-case       | Gửi email, thông báo, xử lý async, log hệ thống             | Xử lý dữ liệu trước/sau khi model lưu, validate, tự động set field |

---

🔹 **4. Trường hợp thực tế nên dùng Observer thay vì Controller**

* Khi logic **gắn chặt với lifecycle của model** (ví dụ: auto-hash password khi `creating`, auto-generate slug khi `saving`).
* Giúp Controller gọn gàng, không phải xử lý logic database-related.

---

🔹 **5. Trường hợp thực tế nên dùng Events**

* Khi 1 hành động có thể dẫn tới nhiều tác vụ khác nhau.
  Ví dụ:
* `UserRegistered` → gửi email, tạo profile mặc định, push log ra analytics.
* `OrderPlaced` → trừ tồn kho, gửi mail, gửi notification đến admin.

---

🔹 **6. Nếu muốn gửi email sau khi model được tạo, bạn dùng Event nào?**

* Có 2 cách:

  * **Observer:** `created(User $user)` → gửi mail ngay khi user được tạo.
  * **Event:** Tạo `UserRegistered` event, bắn sau khi tạo user.
    👉 Best practice: **dùng Event** để dễ mở rộng (nhiều listener).

---

🔹 **7. Observer có thể ngăn việc lưu dữ liệu không?**

* **Có.**
* Ở các hook **`creating`** hoặc **`updating`**, nếu return `false` thì việc lưu sẽ bị hủy.

```php
public function creating(User $user) {
    if ($user->email == 'blocked@example.com') {
        return false; // Hủy việc lưu
    }
}
```

---

🔹 **8. Có thể chạy queue job trong Observer không?**

* **Có.**
* Trong Observer, bạn hoàn toàn có thể dispatch job vào queue để xử lý async.

```php
public function created(User $user) {
    SendWelcomeEmail::dispatch($user);
}
```

---

✅ **Tóm gọn khi trả lời phỏng vấn:**

* **Observer**: dùng cho logic liên quan đến model lifecycle (hash password, tạo slug). Có thể chặn lưu ở `creating/updating`. Có thể dispatch queue.
* **Event**: dùng khi 1 action cần tách biệt thành nhiều tác vụ (gửi mail, log, notify). Gửi mail sau khi model tạo nên dùng **Event (UserRegistered)**.

---
### 79. Khi nào dùng `upsert()` trong Eloquent

👉 **Trả lời:**

---

### 1. **`upsert()` là gì?**

* `upsert()` là phương thức trong **Eloquent / Query Builder** để **chèn hoặc cập nhật nhiều bản ghi cùng lúc**.
* Thay vì phải **check tồn tại rồi insert hoặc update**, `upsert()` thực hiện **atomic operation** trực tiếp.

---

### 2. **Cú pháp cơ bản**

```php
DB::table('users')->upsert(
    [
        ['email' => 'john@example.com', 'name' => 'John'],
        ['email' => 'jane@example.com', 'name' => 'Jane'],
    ],
    ['email'], // uniqueBy: cột kiểm tra tồn tại
    ['name']   // update: cột cập nhật nếu tồn tại
);
```

* **Tham số:**

  1. Array các bản ghi
  2. `uniqueBy` → cột hoặc key duy nhất để kiểm tra tồn tại
  3. `update` → cột cập nhật nếu record tồn tại

---

### 3. **Khi nào dùng**

🔹 **Chèn hoặc cập nhật nhiều bản ghi cùng lúc** → tiết kiệm query.

* Ví dụ: import danh sách user từ file CSV, muốn chèn mới hoặc update nếu email đã tồn tại.

🔹 **Tránh race condition** khi nhiều client insert cùng lúc.

🔹 **Thay thế logic check-exist → insert/update** → code ngắn gọn, hiệu suất tốt hơn.

---

### 4. **Ví dụ thực tế**

```php
$users = [
    ['email' => 'a@gmail.com', 'name' => 'Alice'],
    ['email' => 'b@gmail.com', 'name' => 'Bob'],
];

// Nếu email tồn tại → update name, nếu chưa → insert
User::upsert($users, ['email'], ['name']);
```

* Chỉ 1 query SQL → insert hoặc update.

---

✅ **Tóm gọn khi phỏng vấn:**

* `upsert()` = insert nếu chưa tồn tại, update nếu tồn tại → **thay thế check-exist + insert/update**.
* Dùng khi **insert/update nhiều record cùng lúc**, **import dữ liệu**, **sync data**, **tránh race condition**.
### 80. Giải thích `chunk()` vs `cursor()` trong Laravel khi xử lý dữ liệu lớn

👉 **Trả lời:**

---

### 1. **`chunk()`**

* **Định nghĩa:**

  * Lấy dữ liệu theo **nhóm (chunk)**, mỗi nhóm có số bản ghi giới hạn (`$count`).
  * Thường dùng khi cần xử lý **batch dữ liệu lớn** mà tránh load tất cả vào memory.
* **Cú pháp:**

```php
User::chunk(100, function($users) {
    foreach ($users as $user) {
        // xử lý từng user
    }
});
```

* **Cơ chế:**

  * Thực hiện **query nhiều lần**, mỗi lần lấy 100 bản ghi.
* **Ưu điểm:**

  * Tiết kiệm bộ nhớ hơn `all()`.
  * Dễ xử lý batch, insert/update từng chunk.
* **Nhược điểm:**

  * Nếu có thay đổi dữ liệu trong DB khi chunk đang chạy → có thể **bỏ sót hoặc duplicate record**.

---

### 2. **`cursor()`**

* **Định nghĩa:**

  * Trả về **iterator**, lấy **một bản ghi tại một thời điểm**.
  * Sử dụng **generator** để tiết kiệm memory.
* **Cú pháp:**

```php
foreach (User::cursor() as $user) {
    // xử lý từng user
}
```

* **Cơ chế:**

  * Dùng **lazy loading**, query một lần, lấy từng record khi cần.
* **Ưu điểm:**

  * Tiết kiệm bộ nhớ tối đa → có thể xử lý **hàng triệu record**.
  * Dữ liệu thay đổi trong DB ít ảnh hưởng, vì mỗi record được load khi iterator chạy.
* **Nhược điểm:**

  * Chậm hơn `chunk()` nếu muốn batch xử lý.
  * Không phù hợp nếu cần update nhiều record theo batch, vì phải commit từng bản ghi.

---

### 3. **So sánh nhanh**

| Tiêu chí                  | chunk()                  | cursor()                |
| ------------------------- | ------------------------ | ----------------------- |
| Bộ nhớ                    | Load chunk (100 bản ghi) | Load từng record (lazy) |
| Query                     | Nhiều query              | 1 query                 |
| Performance batch update  | Tốt                      | Không phù hợp           |
| Dữ liệu thay đổi trong DB | Có thể duplicate / miss  | Ít ảnh hưởng            |
| Xử lý dữ liệu cực lớn     | OK, nhưng memory cao hơn | Tốt nhất                |

---

✅ **Tóm gọn khi phỏng vấn:**

* **chunk():** load dữ liệu theo batch, tiết kiệm memory, phù hợp update nhiều record cùng lúc.
* **cursor():** lazy loading, load từng record, tiết kiệm memory tối đa, phù hợp xử lý read-only dữ liệu cực lớn.
### 81. So sánh `firstOrCreate()` vs `updateOrCreate()` trong Laravel

👉 **Trả lời:**

---

### 1. **`firstOrCreate()`**

* **Định nghĩa:**

  * Tìm bản ghi **theo điều kiện**, nếu tồn tại → trả về bản ghi đó, nếu không → tạo mới.
* **Cú pháp:**

```php
$user = User::firstOrCreate(
    ['email' => 'john@example.com'],
    ['name' => 'John Doe']
);
```

* **Cơ chế:**

  * Nếu email tồn tại → trả về record.
  * Nếu không → insert mới với cả **attributes tìm kiếm + attributes thêm**.
* **Điểm nổi bật:**

  * Không cập nhật dữ liệu nếu record đã tồn tại.

---

### 2. **`updateOrCreate()`**

* **Định nghĩa:**

  * Tìm bản ghi theo điều kiện, nếu tồn tại → **update** các giá trị mới, nếu không → **tạo mới**.
* **Cú pháp:**

```php
$user = User::updateOrCreate(
    ['email' => 'john@example.com'],
    ['name' => 'John Updated']
);
```

* **Cơ chế:**

  * Nếu email tồn tại → cập nhật name thành “John Updated”.
  * Nếu không → insert mới với email + name.
* **Điểm nổi bật:**

  * Dùng khi cần **insert hoặc update dữ liệu** cùng lúc.

---

### 3. **So sánh nhanh**

| Tiêu chí                     | firstOrCreate()           | updateOrCreate()                 |
| ---------------------------- | ------------------------- | -------------------------------- |
| Cập nhật dữ liệu nếu tồn tại | ❌ Không                   | ✅ Có                             |
| Tạo mới nếu không tồn tại    | ✅                         | ✅                                |
| Use-case điển hình           | Insert nếu chưa tồn tại   | Insert hoặc update record        |
| Query                        | SELECT + INSERT (nếu cần) | SELECT + INSERT/UPDATE (nếu cần) |

---

✅ **Tóm gọn khi phỏng vấn:**

* `firstOrCreate()`: tạo mới nếu chưa tồn tại, không update nếu tồn tại.
* `updateOrCreate()`: tạo mới nếu chưa tồn tại, **cập nhật** nếu đã tồn tại.
* Chọn method tùy vào **nếu cần update dữ liệu hoặc chỉ insert khi chưa có**.
