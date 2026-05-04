# Staff Management Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a first-pass Staff Management module for the POS so admins can create, edit, delete, enable, and disable employee accounts with `admin` and `cashier` roles.

**Architecture:** Keep authentication credentials in `users` and add a one-to-one `staff` profile model for POS-specific employee data. Because this repo is still close to a fresh Laravel skeleton, the plan also adds a minimal session-based login flow, role/enabled middleware, and Blade-based admin screens needed to make Staff Management usable end-to-end.

**Tech Stack:** Laravel 13, Blade, Eloquent ORM, Form Requests, PHPUnit 12, in-memory SQLite for tests

---

> **Workspace note:** The current workspace snapshot is not a git repository. The commit steps below are still included for the engineer who executes this plan inside the real project branch.

## File Structure / Responsibility Map

### Create

- `app/Models/Staff.php` — Eloquent model for employee profile data
- `database/migrations/2026_05_04_000001_create_staff_table.php` — `staff` table schema with `user_id`, `phone`, `role`, `is_enabled`
- `database/factories/StaffFactory.php` — test factory for staff records
- `app/Http/Controllers/Auth/AuthenticatedSessionController.php` — login/logout actions
- `app/Http/Requests/Auth/LoginRequest.php` — login validation and credential authentication
- `app/Http/Middleware/EnsureUserIsEnabled.php` — blocks disabled staff from protected routes
- `app/Http/Middleware/EnsureUserHasRole.php` — restricts admin-only routes
- `app/Http/Controllers/StaffController.php` — index/create/store/edit/update/destroy/toggle-status actions
- `app/Http/Requests/StoreStaffRequest.php` — create validation rules
- `app/Http/Requests/UpdateStaffRequest.php` — update validation rules
- `app/Actions/Staff/CreateStaffAction.php` — create `users` + `staff` transactionally
- `app/Actions/Staff/UpdateStaffAction.php` — update `users` + `staff` transactionally
- `app/Actions/Staff/DeleteStaffAction.php` — hard-delete linked records with guard rules
- `app/Actions/Staff/ToggleStaffStatusAction.php` — enable/disable staff with guard rules
- `resources/views/layouts/app.blade.php` — shared authenticated layout
- `resources/views/auth/login.blade.php` — login form
- `resources/views/staff/index.blade.php` — staff list with actions
- `resources/views/staff/create.blade.php` — create staff form
- `resources/views/staff/edit.blade.php` — edit staff form
- `resources/views/staff/partials/form.blade.php` — shared create/edit form fields
- `tests/Feature/Auth/StaffAuthenticationTest.php` — login flow and disabled-account checks
- `tests/Feature/Staff/StaffPersistenceTest.php` — schema/model relationship coverage
- `tests/Feature/Staff/StaffAuthorizationTest.php` — admin/cashier access checks
- `tests/Feature/Staff/ManageStaffWriteTest.php` — create/update flows
- `tests/Feature/Staff/ManageStaffSafeguardsTest.php` — delete/disable/last-admin protections
- `tests/Feature/Staff/StaffPagesTest.php` — list/create/edit page rendering

### Modify

- `app/Models/User.php` — add `staff()` relation and keep auth model aligned
- `routes/web.php` — auth routes, logout route, and admin-protected staff routes
- `bootstrap/app.php` — register custom middleware aliases
- `database/seeders/DatabaseSeeder.php` — seed an initial admin user + staff profile for local use

## Task 1: Build the staff persistence layer

**Files:**
- Create: `database/migrations/2026_05_04_000001_create_staff_table.php`
- Create: `app/Models/Staff.php`
- Create: `database/factories/StaffFactory.php`
- Modify: `app/Models/User.php`
- Test: `tests/Feature/Staff/StaffPersistenceTest.php`

- [ ] **Step 1: Write the failing test**

```php
<?php

namespace Tests\Feature\Staff;

use App\Models\Staff;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class StaffPersistenceTest extends TestCase
{
    use RefreshDatabase;

    public function test_staff_profile_belongs_to_a_user(): void
    {
        $user = User::factory()->create();
        $staff = Staff::factory()->for($user)->create();

        $this->assertTrue($staff->user->is($user));
        $this->assertTrue($user->staff->is($staff));
    }

    public function test_deleting_a_user_removes_the_linked_staff_profile(): void
    {
        $user = User::factory()->create();
        $staff = Staff::factory()->for($user)->create();

        $user->delete();

        $this->assertDatabaseMissing('staff', [
            'id' => $staff->id,
        ]);
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php artisan test tests/Feature/Staff/StaffPersistenceTest.php`

Expected: FAIL because `App\Models\Staff` and the `staff` table do not exist yet.

- [ ] **Step 3: Write minimal implementation**

`database/migrations/2026_05_04_000001_create_staff_table.php`

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('staff', function (Blueprint $table) {
            $table->id();
            $table->foreignId('user_id')->unique()->constrained()->cascadeOnDelete();
            $table->string('name');
            $table->string('phone');
            $table->string('role');
            $table->boolean('is_enabled')->default(true);
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('staff');
    }
};
```

`app/Models/Staff.php`

```php
<?php

namespace App\Models;

use Database\Factories\StaffFactory;
use Illuminate\Database\Eloquent\Attributes\Fillable;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

#[Fillable(['user_id', 'name', 'phone', 'role', 'is_enabled'])]
class Staff extends Model
{
    use HasFactory;

    protected static function newFactory(): StaffFactory
    {
        return StaffFactory::new();
    }

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}
```

`database/factories/StaffFactory.php`

```php
<?php

namespace Database\Factories;

use App\Models\Staff;
use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;

/**
 * @extends Factory<Staff>
 */
class StaffFactory extends Factory
{
    protected $model = Staff::class;

    public function definition(): array
    {
        return [
            'user_id' => User::factory(),
            'name' => fake()->name(),
            'phone' => fake()->phoneNumber(),
            'role' => 'cashier',
            'is_enabled' => true,
        ];
    }
}
```

`app/Models/User.php`

```php
use Illuminate\Database\Eloquent\Relations\HasOne;

public function staff(): HasOne
{
    return $this->hasOne(Staff::class);
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `php artisan test tests/Feature/Staff/StaffPersistenceTest.php`

Expected: PASS with 2 passing tests.

- [ ] **Step 5: Commit**

```bash
git add app/Models/User.php app/Models/Staff.php database/migrations/2026_05_04_000001_create_staff_table.php database/factories/StaffFactory.php tests/Feature/Staff/StaffPersistenceTest.php
git commit -m "feat: add staff persistence layer"
```

## Task 2: Add the minimal login/logout flow with disabled-account checks

**Files:**
- Create: `app/Http/Controllers/Auth/AuthenticatedSessionController.php`
- Create: `app/Http/Requests/Auth/LoginRequest.php`
- Create: `resources/views/layouts/app.blade.php`
- Create: `resources/views/auth/login.blade.php`
- Modify: `routes/web.php`
- Test: `tests/Feature/Auth/StaffAuthenticationTest.php`

- [ ] **Step 1: Write the failing test**

```php
<?php

namespace Tests\Feature\Auth;

use App\Models\Staff;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Hash;
use Tests\TestCase;

class StaffAuthenticationTest extends TestCase
{
    use RefreshDatabase;

    public function test_admin_can_log_in_with_valid_credentials(): void
    {
        $user = User::factory()->create([
            'email' => 'admin@example.com',
            'password' => Hash::make('secret123'),
        ]);

        Staff::factory()->for($user)->create([
            'role' => 'admin',
            'is_enabled' => true,
        ]);

        $response = $this->post('/login', [
            'email' => 'admin@example.com',
            'password' => 'secret123',
        ]);

        $response->assertRedirect('/staff');
        $this->assertAuthenticatedAs($user);
    }

    public function test_disabled_staff_cannot_log_in(): void
    {
        $user = User::factory()->create([
            'email' => 'cashier@example.com',
            'password' => Hash::make('secret123'),
        ]);

        Staff::factory()->for($user)->create([
            'role' => 'cashier',
            'is_enabled' => false,
        ]);

        $response = $this->from('/login')->post('/login', [
            'email' => 'cashier@example.com',
            'password' => 'secret123',
        ]);

        $response->assertRedirect('/login');
        $response->assertSessionHasErrors('email');
        $this->assertGuest();
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php artisan test tests/Feature/Auth/StaffAuthenticationTest.php`

Expected: FAIL because `/login` routes and controller logic are not implemented.

- [ ] **Step 3: Write minimal implementation**

`app/Http/Requests/Auth/LoginRequest.php`

```php
<?php

namespace App\Http\Requests\Auth;

use Illuminate\Auth\Events\Lockout;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\Str;
use Illuminate\Validation\ValidationException;

class LoginRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'email' => ['required', 'email'],
            'password' => ['required', 'string'],
        ];
    }

    public function authenticate(): void
    {
        $this->ensureIsNotRateLimited();

        if (! Auth::attempt($this->only('email', 'password'), $this->boolean('remember'))) {
            RateLimiter::hit($this->throttleKey());

            throw ValidationException::withMessages([
                'email' => __('These credentials do not match our records.'),
            ]);
        }

        $user = $this->user()->load('staff');

        if (! $user->staff?->is_enabled) {
            Auth::logout();

            throw ValidationException::withMessages([
                'email' => __('This account is disabled.'),
            ]);
        }

        RateLimiter::clear($this->throttleKey());
    }

    protected function ensureIsNotRateLimited(): void
    {
        if (! RateLimiter::tooManyAttempts($this->throttleKey(), 5)) {
            return;
        }

        event(new Lockout($this));

        throw ValidationException::withMessages([
            'email' => __('Too many login attempts.'),
        ]);
    }

    protected function throttleKey(): string
    {
        return Str::transliterate(Str::lower($this->string('email')).'|'.$this->ip());
    }
}
```

`app/Http/Controllers/Auth/AuthenticatedSessionController.php`

```php
<?php

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use App\Http\Requests\Auth\LoginRequest;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\View\View;

class AuthenticatedSessionController extends Controller
{
    public function create(): View
    {
        return view('auth.login');
    }

    public function store(LoginRequest $request): RedirectResponse
    {
        $request->authenticate();
        $request->session()->regenerate();

        return redirect()->intended('/staff');
    }

    public function destroy(Request $request): RedirectResponse
    {
        Auth::guard('web')->logout();

        $request->session()->invalidate();
        $request->session()->regenerateToken();

        return redirect('/login');
    }
}
```

`routes/web.php`

```php
<?php

use App\Http\Controllers\Auth\AuthenticatedSessionController;
use Illuminate\Support\Facades\Route;

Route::redirect('/', '/login');

Route::middleware('guest')->group(function (): void {
    Route::get('/login', [AuthenticatedSessionController::class, 'create'])->name('login');
    Route::post('/login', [AuthenticatedSessionController::class, 'store']);
});

Route::middleware('auth')->group(function (): void {
    Route::post('/logout', [AuthenticatedSessionController::class, 'destroy'])->name('logout');
});
```

`resources/views/layouts/app.blade.php`

```blade
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>@yield('title', 'POS')</title>
</head>
<body>
    <main>
        @if (session('status'))
            <p>{{ session('status') }}</p>
        @endif

        @if ($errors->any())
            <ul>
                @foreach ($errors->all() as $error)
                    <li>{{ $error }}</li>
                @endforeach
            </ul>
        @endif

        @yield('content')
    </main>
</body>
</html>
```

`resources/views/auth/login.blade.php`

```blade
@extends('layouts.app')

@section('title', 'Login')

@section('content')
    <h1>Login</h1>

    <form method="POST" action="/login">
        @csrf
        <label>
            Email
            <input type="email" name="email" value="{{ old('email') }}" required>
        </label>

        <label>
            Password
            <input type="password" name="password" required>
        </label>

        <button type="submit">Sign in</button>
    </form>
@endsection
```

- [ ] **Step 4: Run test to verify it passes**

Run: `php artisan test tests/Feature/Auth/StaffAuthenticationTest.php`

Expected: PASS with 2 passing tests.

- [ ] **Step 5: Commit**

```bash
git add app/Http/Controllers/Auth/AuthenticatedSessionController.php app/Http/Requests/Auth/LoginRequest.php resources/views/layouts/app.blade.php resources/views/auth/login.blade.php routes/web.php tests/Feature/Auth/StaffAuthenticationTest.php
git commit -m "feat: add minimal staff authentication"
```

## Task 3: Add admin-only route protection and the staff page skeleton

**Files:**
- Create: `app/Http/Middleware/EnsureUserIsEnabled.php`
- Create: `app/Http/Middleware/EnsureUserHasRole.php`
- Create: `app/Http/Controllers/StaffController.php`
- Create: `resources/views/staff/index.blade.php`
- Create: `resources/views/staff/create.blade.php`
- Create: `resources/views/staff/edit.blade.php`
- Modify: `bootstrap/app.php`
- Modify: `routes/web.php`
- Test: `tests/Feature/Staff/StaffAuthorizationTest.php`

- [ ] **Step 1: Write the failing test**

```php
<?php

namespace Tests\Feature\Staff;

use App\Models\Staff;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class StaffAuthorizationTest extends TestCase
{
    use RefreshDatabase;

    public function test_admin_can_open_the_staff_index(): void
    {
        $user = User::factory()->create();
        Staff::factory()->for($user)->create([
            'role' => 'admin',
            'is_enabled' => true,
        ]);

        $response = $this->actingAs($user)->get('/staff');

        $response->assertOk();
        $response->assertSee('Staff Management');
    }

    public function test_cashier_cannot_access_staff_management(): void
    {
        $user = User::factory()->create();
        Staff::factory()->for($user)->create([
            'role' => 'cashier',
            'is_enabled' => true,
        ]);

        $response = $this->actingAs($user)->get('/staff');

        $response->assertForbidden();
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php artisan test tests/Feature/Staff/StaffAuthorizationTest.php`

Expected: FAIL because `/staff` is not routed and the middleware aliases do not exist.

- [ ] **Step 3: Write minimal implementation**

`app/Http/Middleware/EnsureUserIsEnabled.php`

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class EnsureUserIsEnabled
{
    public function handle(Request $request, Closure $next): Response
    {
        $user = $request->user()?->loadMissing('staff');

        if (! $user?->staff?->is_enabled) {
            auth()->logout();
            $request->session()->invalidate();
            $request->session()->regenerateToken();

            return redirect('/login')->withErrors([
                'email' => __('This account is disabled.'),
            ]);
        }

        return $next($request);
    }
}
```

`app/Http/Middleware/EnsureUserHasRole.php`

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class EnsureUserHasRole
{
    public function handle(Request $request, Closure $next, string ...$roles): Response
    {
        $role = $request->user()?->staff?->role;

        abort_unless(in_array($role, $roles, true), 403);

        return $next($request);
    }
}
```

`bootstrap/app.php`

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->alias([
        'enabled' => \App\Http\Middleware\EnsureUserIsEnabled::class,
        'role' => \App\Http\Middleware\EnsureUserHasRole::class,
    ]);
})
```

`app/Http/Controllers/StaffController.php`

```php
<?php

namespace App\Http\Controllers;

use App\Models\Staff;
use Illuminate\Contracts\View\View;

class StaffController extends Controller
{
    public function index(): View
    {
        $staff = Staff::query()->with('user')->orderBy('name')->get();

        return view('staff.index', compact('staff'));
    }

    public function create(): View
    {
        return view('staff.create');
    }

    public function edit(Staff $staff): View
    {
        $staff->load('user');

        return view('staff.edit', compact('staff'));
    }
}
```

`routes/web.php`

```php
use App\Http\Controllers\StaffController;

Route::middleware(['auth', 'enabled', 'role:admin'])->group(function (): void {
    Route::get('/staff', [StaffController::class, 'index'])->name('staff.index');
    Route::get('/staff/create', [StaffController::class, 'create'])->name('staff.create');
    Route::get('/staff/{staff}/edit', [StaffController::class, 'edit'])->name('staff.edit');
});
```

`resources/views/staff/index.blade.php`

```blade
@extends('layouts.app')

@section('title', 'Staff Management')

@section('content')
    <h1>Staff Management</h1>

    <a href="{{ route('staff.create') }}">Add staff</a>

    <table>
        <thead>
            <tr>
                <th>Name</th>
                <th>Email</th>
                <th>Phone</th>
                <th>Role</th>
                <th>Status</th>
                <th>Actions</th>
            </tr>
        </thead>
        <tbody>
            @foreach ($staff as $member)
                <tr>
                    <td>{{ $member->name }}</td>
                    <td>{{ $member->user->email }}</td>
                    <td>{{ $member->phone }}</td>
                    <td>{{ $member->role }}</td>
                    <td>{{ $member->is_enabled ? 'Enabled' : 'Disabled' }}</td>
                    <td>Edit</td>
                </tr>
            @endforeach
        </tbody>
    </table>
@endsection
```

`resources/views/staff/create.blade.php`

```blade
@extends('layouts.app')

@section('title', 'Create Staff')

@section('content')
    <h1>Create Staff</h1>
@endsection
```

`resources/views/staff/edit.blade.php`

```blade
@extends('layouts.app')

@section('title', 'Edit Staff')

@section('content')
    <h1>Edit Staff</h1>
@endsection
```

- [ ] **Step 4: Run test to verify it passes**

Run: `php artisan test tests/Feature/Staff/StaffAuthorizationTest.php`

Expected: PASS with 2 passing tests.

- [ ] **Step 5: Commit**

```bash
git add app/Http/Middleware/EnsureUserIsEnabled.php app/Http/Middleware/EnsureUserHasRole.php app/Http/Controllers/StaffController.php bootstrap/app.php routes/web.php resources/views/staff/index.blade.php resources/views/staff/create.blade.php resources/views/staff/edit.blade.php tests/Feature/Staff/StaffAuthorizationTest.php
git commit -m "feat: protect staff routes for admins"
```

## Task 4: Implement staff create and update flows

**Files:**
- Create: `app/Http/Requests/StoreStaffRequest.php`
- Create: `app/Http/Requests/UpdateStaffRequest.php`
- Create: `app/Actions/Staff/CreateStaffAction.php`
- Create: `app/Actions/Staff/UpdateStaffAction.php`
- Create: `resources/views/staff/partials/form.blade.php`
- Modify: `app/Http/Controllers/StaffController.php`
- Modify: `resources/views/staff/create.blade.php`
- Modify: `resources/views/staff/edit.blade.php`
- Modify: `routes/web.php`
- Test: `tests/Feature/Staff/ManageStaffWriteTest.php`

- [ ] **Step 1: Write the failing test**

```php
<?php

namespace Tests\Feature\Staff;

use App\Models\Staff;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ManageStaffWriteTest extends TestCase
{
    use RefreshDatabase;

    public function test_admin_can_create_a_staff_member(): void
    {
        $admin = User::factory()->create();
        Staff::factory()->for($admin)->create(['role' => 'admin']);

        $response = $this->actingAs($admin)->post('/staff', [
            'name' => 'Cashier One',
            'email' => 'cashier1@example.com',
            'phone' => '0900000001',
            'role' => 'cashier',
            'password' => 'secret123',
            'password_confirmation' => 'secret123',
            'is_enabled' => true,
        ]);

        $response->assertRedirect('/staff');
        $this->assertDatabaseHas('users', ['email' => 'cashier1@example.com']);
        $this->assertDatabaseHas('staff', [
            'name' => 'Cashier One',
            'phone' => '0900000001',
            'role' => 'cashier',
            'is_enabled' => true,
        ]);
    }

    public function test_admin_can_update_staff_without_changing_password(): void
    {
        $admin = User::factory()->create();
        Staff::factory()->for($admin)->create(['role' => 'admin']);

        $user = User::factory()->create(['email' => 'cashier@example.com']);
        $staff = Staff::factory()->for($user)->create([
            'name' => 'Old Name',
            'phone' => '0900000001',
            'role' => 'cashier',
        ]);

        $response = $this->actingAs($admin)->put("/staff/{$staff->id}", [
            'name' => 'New Name',
            'email' => 'cashier@example.com',
            'phone' => '0900009999',
            'role' => 'cashier',
            'password' => '',
            'password_confirmation' => '',
            'is_enabled' => true,
        ]);

        $response->assertRedirect('/staff');
        $this->assertDatabaseHas('staff', [
            'id' => $staff->id,
            'name' => 'New Name',
            'phone' => '0900009999',
        ]);
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php artisan test tests/Feature/Staff/ManageStaffWriteTest.php`

Expected: FAIL because store/update routes, requests, and transactional write logic do not exist.

- [ ] **Step 3: Write minimal implementation**

`app/Http/Requests/StoreStaffRequest.php`

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class StoreStaffRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'name' => ['required', 'string', 'max:255'],
            'email' => ['required', 'email', 'max:255', 'unique:users,email'],
            'phone' => ['required', 'string', 'max:255'],
            'role' => ['required', Rule::in(['admin', 'cashier'])],
            'password' => ['required', 'confirmed', 'min:8'],
            'is_enabled' => ['required', 'boolean'],
        ];
    }
}
```

`app/Http/Requests/UpdateStaffRequest.php`

```php
<?php

namespace App\Http\Requests;

use App\Models\Staff;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class UpdateStaffRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        /** @var Staff $staff */
        $staff = $this->route('staff');

        return [
            'name' => ['required', 'string', 'max:255'],
            'email' => ['required', 'email', 'max:255', Rule::unique('users', 'email')->ignore($staff->user_id)],
            'phone' => ['required', 'string', 'max:255'],
            'role' => ['required', Rule::in(['admin', 'cashier'])],
            'password' => ['nullable', 'confirmed', 'min:8'],
            'is_enabled' => ['required', 'boolean'],
        ];
    }
}
```

`app/Actions/Staff/CreateStaffAction.php`

```php
<?php

namespace App\Actions\Staff;

use App\Models\Staff;
use App\Models\User;
use Illuminate\Support\Facades\DB;

class CreateStaffAction
{
    public function handle(array $data): Staff
    {
        return DB::transaction(function () use ($data): Staff {
            $user = User::query()->create([
                'name' => $data['name'],
                'email' => $data['email'],
                'password' => $data['password'],
            ]);

            return Staff::query()->create([
                'user_id' => $user->id,
                'name' => $data['name'],
                'phone' => $data['phone'],
                'role' => $data['role'],
                'is_enabled' => $data['is_enabled'],
            ]);
        });
    }
}
```

`app/Actions/Staff/UpdateStaffAction.php`

```php
<?php

namespace App\Actions\Staff;

use App\Models\Staff;
use Illuminate\Support\Facades\DB;

class UpdateStaffAction
{
    public function handle(Staff $staff, array $data): Staff
    {
        return DB::transaction(function () use ($staff, $data): Staff {
            $staff->user()->update([
                'name' => $data['name'],
                'email' => $data['email'],
                'password' => filled($data['password'] ?? null)
                    ? $data['password']
                    : $staff->user->password,
            ]);

            $staff->update([
                'name' => $data['name'],
                'phone' => $data['phone'],
                'role' => $data['role'],
                'is_enabled' => $data['is_enabled'],
            ]);

            return $staff->fresh('user');
        });
    }
}
```

`app/Http/Controllers/StaffController.php`

```php
use App\Actions\Staff\CreateStaffAction;
use App\Actions\Staff\UpdateStaffAction;
use App\Http\Requests\StoreStaffRequest;
use App\Http\Requests\UpdateStaffRequest;
use Illuminate\Http\RedirectResponse;

public function store(StoreStaffRequest $request, CreateStaffAction $createStaff): RedirectResponse
{
    $createStaff->handle($request->validated());

    return redirect('/staff')->with('status', 'Staff member created.');
}

public function update(
    UpdateStaffRequest $request,
    Staff $staff,
    UpdateStaffAction $updateStaff,
): RedirectResponse {
    $updateStaff->handle($staff->load('user'), $request->validated());

    return redirect('/staff')->with('status', 'Staff member updated.');
}
```

`routes/web.php`

```php
Route::middleware(['auth', 'enabled', 'role:admin'])->group(function (): void {
    Route::get('/staff', [StaffController::class, 'index'])->name('staff.index');
    Route::get('/staff/create', [StaffController::class, 'create'])->name('staff.create');
    Route::post('/staff', [StaffController::class, 'store'])->name('staff.store');
    Route::get('/staff/{staff}/edit', [StaffController::class, 'edit'])->name('staff.edit');
    Route::put('/staff/{staff}', [StaffController::class, 'update'])->name('staff.update');
});
```

`resources/views/staff/create.blade.php`

```blade
@extends('layouts.app')

@section('title', 'Create Staff')

@section('content')
    <h1>Create Staff</h1>

    <form method="POST" action="{{ route('staff.store') }}">
        @csrf
        @include('staff.partials.form', ['staff' => null])
        <button type="submit">Create</button>
    </form>
@endsection
```

`resources/views/staff/edit.blade.php`

```blade
@extends('layouts.app')

@section('title', 'Edit Staff')

@section('content')
    <h1>Edit Staff</h1>

    <form method="POST" action="{{ route('staff.update', $staff) }}">
        @csrf
        @method('PUT')
        @include('staff.partials.form', ['staff' => $staff])
        <button type="submit">Save</button>
    </form>
@endsection
```

> While executing this step, also extract the repeated inputs into `resources/views/staff/partials/form.blade.php` so create/edit stay in sync.

- [ ] **Step 4: Run test to verify it passes**

Run: `php artisan test tests/Feature/Staff/ManageStaffWriteTest.php`

Expected: PASS with 2 passing tests.

- [ ] **Step 5: Commit**

```bash
git add app/Http/Requests/StoreStaffRequest.php app/Http/Requests/UpdateStaffRequest.php app/Actions/Staff/CreateStaffAction.php app/Actions/Staff/UpdateStaffAction.php app/Http/Controllers/StaffController.php routes/web.php resources/views/staff/create.blade.php resources/views/staff/edit.blade.php resources/views/staff/partials/form.blade.php tests/Feature/Staff/ManageStaffWriteTest.php
git commit -m "feat: implement staff create and update flows"
```

## Task 5: Implement delete, enable/disable, and guard rules

**Files:**
- Create: `app/Actions/Staff/DeleteStaffAction.php`
- Create: `app/Actions/Staff/ToggleStaffStatusAction.php`
- Modify: `app/Actions/Staff/UpdateStaffAction.php`
- Modify: `app/Http/Controllers/StaffController.php`
- Modify: `resources/views/staff/index.blade.php`
- Modify: `routes/web.php`
- Test: `tests/Feature/Staff/ManageStaffSafeguardsTest.php`

- [ ] **Step 1: Write the failing test**

```php
<?php

namespace Tests\Feature\Staff;

use App\Models\Staff;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ManageStaffSafeguardsTest extends TestCase
{
    use RefreshDatabase;

    public function test_admin_can_disable_another_staff_member(): void
    {
        $admin = User::factory()->create();
        Staff::factory()->for($admin)->create(['role' => 'admin']);

        $user = User::factory()->create();
        $staff = Staff::factory()->for($user)->create([
            'role' => 'cashier',
            'is_enabled' => true,
        ]);

        $response = $this->actingAs($admin)->patch("/staff/{$staff->id}/status", [
            'is_enabled' => false,
        ]);

        $response->assertRedirect('/staff');
        $this->assertDatabaseHas('staff', [
            'id' => $staff->id,
            'is_enabled' => false,
        ]);
    }

    public function test_admin_cannot_disable_own_account(): void
    {
        $admin = User::factory()->create();
        $staff = Staff::factory()->for($admin)->create([
            'role' => 'admin',
            'is_enabled' => true,
        ]);

        $response = $this->actingAs($admin)->patch("/staff/{$staff->id}/status", [
            'is_enabled' => false,
        ]);

        $response->assertSessionHasErrors('staff');
        $this->assertDatabaseHas('staff', [
            'id' => $staff->id,
            'is_enabled' => true,
        ]);
    }

    public function test_admin_cannot_delete_own_account(): void
    {
        $admin = User::factory()->create();
        $staff = Staff::factory()->for($admin)->create(['role' => 'admin']);

        $response = $this->actingAs($admin)->delete("/staff/{$staff->id}");

        $response->assertSessionHasErrors('staff');
        $this->assertDatabaseHas('staff', ['id' => $staff->id]);
    }

    public function test_last_admin_cannot_be_downgraded_to_cashier(): void
    {
        $admin = User::factory()->create();
        $staff = Staff::factory()->for($admin)->create([
            'role' => 'admin',
            'is_enabled' => true,
        ]);

        $response = $this->actingAs($admin)->put("/staff/{$staff->id}", [
            'name' => $staff->name,
            'email' => $admin->email,
            'phone' => $staff->phone,
            'role' => 'cashier',
            'password' => '',
            'password_confirmation' => '',
            'is_enabled' => true,
        ]);

        $response->assertSessionHasErrors('role');
        $this->assertDatabaseHas('staff', [
            'id' => $staff->id,
            'role' => 'admin',
        ]);
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php artisan test tests/Feature/Staff/ManageStaffSafeguardsTest.php`

Expected: FAIL because the toggle/delete routes and backend guard rules are not implemented.

- [ ] **Step 3: Write minimal implementation**

`app/Actions/Staff/DeleteStaffAction.php`

```php
<?php

namespace App\Actions\Staff;

use App\Models\Staff;
use Illuminate\Validation\ValidationException;

class DeleteStaffAction
{
    public function handle(Staff $staff, int $actorUserId): void
    {
        if ($staff->user_id === $actorUserId) {
            throw ValidationException::withMessages([
                'staff' => __('You cannot delete your own account.'),
            ]);
        }

        $staff->user()->delete();
    }
}
```

`app/Actions/Staff/ToggleStaffStatusAction.php`

```php
<?php

namespace App\Actions\Staff;

use App\Models\Staff;
use Illuminate\Validation\ValidationException;

class ToggleStaffStatusAction
{
    public function handle(Staff $staff, int $actorUserId, bool $isEnabled): void
    {
        if ($staff->user_id === $actorUserId) {
            throw ValidationException::withMessages([
                'staff' => __('You cannot disable your own account.'),
            ]);
        }

        $staff->update([
            'is_enabled' => $isEnabled,
        ]);
    }
}
```

`app/Actions/Staff/UpdateStaffAction.php`

```php
use Illuminate\Validation\ValidationException;

if (
    $staff->user_id === auth()->id()
    && $staff->role === 'admin'
    && $data['role'] === 'cashier'
    && \App\Models\Staff::query()->where('role', 'admin')->count() === 1
) {
    throw ValidationException::withMessages([
        'role' => __('The last admin cannot be downgraded.'),
    ]);
}
```

`app/Http/Controllers/StaffController.php`

```php
use App\Actions\Staff\DeleteStaffAction;
use App\Actions\Staff\ToggleStaffStatusAction;
use Illuminate\Http\Request;

public function destroy(Staff $staff, DeleteStaffAction $deleteStaff): RedirectResponse
{
    $deleteStaff->handle($staff, auth()->id());

    return redirect('/staff')->with('status', 'Staff member deleted.');
}

public function toggleStatus(
    Request $request,
    Staff $staff,
    ToggleStaffStatusAction $toggleStaffStatus,
): RedirectResponse {
    $request->validate([
        'is_enabled' => ['required', 'boolean'],
    ]);

    $toggleStaffStatus->handle($staff, auth()->id(), (bool) $request->boolean('is_enabled'));

    return redirect('/staff')->with('status', 'Staff status updated.');
}
```

`routes/web.php`

```php
Route::middleware(['auth', 'enabled', 'role:admin'])->group(function (): void {
    Route::delete('/staff/{staff}', [StaffController::class, 'destroy'])->name('staff.destroy');
    Route::patch('/staff/{staff}/status', [StaffController::class, 'toggleStatus'])->name('staff.status');
});
```

`resources/views/staff/index.blade.php`

```blade
<td>
    <a href="{{ route('staff.edit', $member) }}">Edit</a>

    @if ($member->user_id !== auth()->id())
        <form method="POST" action="{{ route('staff.status', $member) }}">
            @csrf
            @method('PATCH')
            <input type="hidden" name="is_enabled" value="{{ $member->is_enabled ? 0 : 1 }}">
            <button type="submit">{{ $member->is_enabled ? 'Disable' : 'Enable' }}</button>
        </form>

        <form method="POST" action="{{ route('staff.destroy', $member) }}">
            @csrf
            @method('DELETE')
            <button type="submit">Delete</button>
        </form>
    @endif
</td>
```

- [ ] **Step 4: Run test to verify it passes**

Run: `php artisan test tests/Feature/Staff/ManageStaffSafeguardsTest.php`

Expected: PASS with 4 passing tests.

- [ ] **Step 5: Commit**

```bash
git add app/Actions/Staff/DeleteStaffAction.php app/Actions/Staff/ToggleStaffStatusAction.php app/Actions/Staff/UpdateStaffAction.php app/Http/Controllers/StaffController.php routes/web.php resources/views/staff/index.blade.php tests/Feature/Staff/ManageStaffSafeguardsTest.php
git commit -m "feat: add staff guard rules and status actions"
```

## Task 6: Finish the Blade forms, page rendering coverage, and local admin seed

**Files:**
- Modify: `resources/views/staff/index.blade.php`
- Modify: `resources/views/staff/partials/form.blade.php`
- Modify: `resources/views/staff/create.blade.php`
- Modify: `resources/views/staff/edit.blade.php`
- Modify: `database/seeders/DatabaseSeeder.php`
- Test: `tests/Feature/Staff/StaffPagesTest.php`

- [ ] **Step 1: Write the failing test**

```php
<?php

namespace Tests\Feature\Staff;

use App\Models\Staff;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class StaffPagesTest extends TestCase
{
    use RefreshDatabase;

    public function test_staff_index_shows_existing_staff_rows(): void
    {
        $admin = User::factory()->create();
        Staff::factory()->for($admin)->create(['role' => 'admin', 'name' => 'Admin One']);

        $cashierUser = User::factory()->create(['email' => 'cashier@example.com']);
        Staff::factory()->for($cashierUser)->create([
            'name' => 'Cashier One',
            'phone' => '0900000009',
            'role' => 'cashier',
            'is_enabled' => false,
        ]);

        $response = $this->actingAs($admin)->get('/staff');

        $response->assertSee('Cashier One');
        $response->assertSee('cashier@example.com');
        $response->assertSee('Disabled');
    }

    public function test_create_page_renders_expected_fields(): void
    {
        $admin = User::factory()->create();
        Staff::factory()->for($admin)->create(['role' => 'admin']);

        $response = $this->actingAs($admin)->get('/staff/create');

        $response->assertSee('name="name"', false);
        $response->assertSee('name="email"', false);
        $response->assertSee('name="phone"', false);
        $response->assertSee('name="role"', false);
        $response->assertSee('name="password"', false);
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php artisan test tests/Feature/Staff/StaffPagesTest.php`

Expected: FAIL because the current views do not render the complete form fields and seeded content.

- [ ] **Step 3: Write minimal implementation**

`resources/views/staff/partials/form.blade.php`

```blade
<label>
    Name
    <input type="text" name="name" value="{{ old('name', $staff?->name) }}" required>
</label>

<label>
    Email
    <input type="email" name="email" value="{{ old('email', $staff?->user?->email) }}" required>
</label>

<label>
    Phone
    <input type="text" name="phone" value="{{ old('phone', $staff?->phone) }}" required>
</label>

<label>
    Role
    <select name="role" required>
        @foreach (['admin' => 'Admin', 'cashier' => 'Cashier'] as $value => $label)
            <option value="{{ $value }}" @selected(old('role', $staff?->role) === $value)>{{ $label }}</option>
        @endforeach
    </select>
</label>

<label>
    Password
    <input type="password" name="password" {{ $staff ? '' : 'required' }}>
</label>

<label>
    Password confirmation
    <input type="password" name="password_confirmation" {{ $staff ? '' : 'required' }}>
</label>

<label>
    Enabled
    <input type="hidden" name="is_enabled" value="0">
    <input
        type="checkbox"
        name="is_enabled"
        value="1"
        @checked(old('is_enabled', $staff?->is_enabled ?? true))
    >
</label>
```

`resources/views/staff/create.blade.php`

```blade
@extends('layouts.app')

@section('title', 'Create Staff')

@section('content')
    <h1>Create Staff</h1>

    <form method="POST" action="{{ route('staff.store') }}">
        @csrf
        @include('staff.partials.form', ['staff' => null])
        <button type="submit">Create</button>
    </form>
@endsection
```

`resources/views/staff/edit.blade.php`

```blade
@extends('layouts.app')

@section('title', 'Edit Staff')

@section('content')
    <h1>Edit Staff</h1>

    <form method="POST" action="{{ route('staff.update', $staff) }}">
        @csrf
        @method('PUT')
        @include('staff.partials.form', ['staff' => $staff])
        <button type="submit">Save</button>
    </form>
@endsection
```

`database/seeders/DatabaseSeeder.php`

```php
<?php

namespace Database\Seeders;

use App\Models\Staff;
use App\Models\User;
use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    public function run(): void
    {
        $admin = User::factory()->create([
            'name' => 'Admin User',
            'email' => 'admin@example.com',
            'password' => 'password',
        ]);

        Staff::factory()->for($admin)->create([
            'name' => 'Admin User',
            'phone' => '0900000000',
            'role' => 'admin',
            'is_enabled' => true,
        ]);
    }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `php artisan test tests/Feature/Staff/StaffPagesTest.php`

Expected: PASS with 2 passing tests.

- [ ] **Step 5: Commit**

```bash
git add database/seeders/DatabaseSeeder.php resources/views/staff/partials/form.blade.php resources/views/staff/index.blade.php resources/views/staff/create.blade.php resources/views/staff/edit.blade.php tests/Feature/Staff/StaffPagesTest.php
git commit -m "feat: finish staff pages and seed admin account"
```

## Final verification

- [ ] Run the full feature suite for the new module:

```bash
php artisan test tests/Feature/Auth/StaffAuthenticationTest.php tests/Feature/Staff/StaffPersistenceTest.php tests/Feature/Staff/StaffAuthorizationTest.php tests/Feature/Staff/ManageStaffWriteTest.php tests/Feature/Staff/ManageStaffSafeguardsTest.php tests/Feature/Staff/StaffPagesTest.php
```

Expected: PASS with all targeted auth/staff tests green.

- [ ] Run the broader repository suite:

```bash
composer test
```

Expected: PASS with the repository test suite green.

- [ ] Run formatting on touched PHP files:

```bash
./vendor/bin/pint app bootstrap routes database tests
```

Expected: PASS with no remaining formatting changes.
