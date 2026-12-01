# Tutorial: marketplace no Laravel

Neste tutorial, você construirá um catálogo público de produtos. Cada vendedor gerencia seus próprios produtos, e o administrador gerencia usuários e categorias. O projeto usa Laravel, MySQL, Blade e Tailwind e reúne [autorização](../11-autenticacao-autorizacao/), [Storage](../12-storage/), [API](../13-apis/) e [transações](../14-transacoes/).

Crie o projeto e copie os trechos para os arquivos indicados. Execute os comandos no terminal do [Ubuntu no WSL](../../apoio/ambiente-web2-wsl/).

## Etapas

1. [Criar o projeto](#1-criar-o-projeto)
2. [Configurar o MySQL](#2-configurar-o-mysql)
3. [Criar as migrations](#3-criar-as-migrations)
4. [Definir os models](#4-definir-os-models)
5. [Criar o administrador com um seeder](#5-criar-o-administrador-com-um-seeder)
6. [Definir as policies](#6-definir-as-policies)
7. [Escrever os controllers e as rotas web](#7-escrever-os-controllers-e-as-rotas-web)
8. [Montar as views](#8-montar-as-views)
9. [Expor a API pública](#9-expor-a-api-pública)
10. [Testar o marketplace](#10-testar-o-marketplace)

## 1. Criar o projeto

No terminal do Ubuntu, crie o projeto.

```bash
mkdir -p ~/projetos
cd ~/projetos
laravel new marketplace
```

No instalador, escolha **None** para starter kit e **MySQL** para banco de dados. Se ele oferecer executar as migrations ou rodar o npm nessa etapa, escolha **No**.

```bash
cd marketplace
code .
```

Execute os próximos comandos na pasta `marketplace`, onde está o arquivo `artisan`.

## 2. Configurar o MySQL

Com o MySQL acessível pelo Ubuntu em `127.0.0.1`, na porta `3308`, substitua o bloco `DB_*` do arquivo `.env` pelo seguinte.

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3308
DB_DATABASE=marketplace_db
DB_USERNAME=root
DB_PASSWORD=root
```

## 3. Criar as migrations

Gere e preencha cada arquivo em `database/migrations/` antes de passar ao próximo. O Laravel usa a data e a hora no nome para determinar a ordem de execução.

### `database/migrations/..._add_role_to_users_table.php`

Acrescente `role` à tabela `users`. O valor inicial de uma conta nova é `vendor`.

```bash
php artisan make:migration add_role_to_users_table
```

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->string('role', 10)->default('vendor');
        });
    }

    public function down(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->dropColumn('role');
        });
    }
};
```

### `database/migrations/..._create_categories_table.php`

Cada categoria tem ID e nome.

```bash
php artisan make:migration create_categories_table
```

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('categories', function (Blueprint $table) {
            $table->id();
            $table->string('name')->unique();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('categories');
    }
};
```

### `database/migrations/..._create_products_table.php`

O `user_id` liga o produto ao vendedor. O `image_path` pode ficar nulo.

```bash
php artisan make:migration create_products_table
```

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('products', function (Blueprint $table) {
            $table->id();
            $table->foreignId('user_id')->constrained()->cascadeOnDelete();
            $table->string('name');
            $table->text('description');
            $table->decimal('price', 10, 2);
            $table->string('image_path')->nullable();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('products');
    }
};
```

### `database/migrations/..._create_category_product_table.php`

A tabela intermediária permite escolher zero ou mais categorias por produto. Sua chave primária composta evita repetir uma associação.

```bash
php artisan make:migration create_category_product_table
```

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('category_product', function (Blueprint $table) {
            $table->foreignId('category_id')->constrained()->cascadeOnDelete();
            $table->foreignId('product_id')->constrained()->cascadeOnDelete();
            $table->primary(['category_id', 'product_id']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('category_product');
    }
};
```

`cascadeOnDelete()` remove os produtos ao excluir o vendedor e remove os vínculos ao excluir um produto ou uma categoria.

```bash
php artisan migrate
```

Quando o Laravel perguntar se pode criar o banco `marketplace_db`, confirme.

## 4. Definir os models

```bash
php artisan make:model Product
php artisan make:model Category
```

Substitua o conteúdo dos três arquivos. O model `User` continua usando o cast `hashed` do Laravel para guardar senhas e ganha o relacionamento `products()`.

### `app/Models/User.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable
{
    use HasFactory, Notifiable;

    protected $fillable = ['name', 'email', 'password'];

    protected $hidden = ['password', 'remember_token'];

    protected function casts(): array
    {
        return [
            'email_verified_at' => 'datetime',
            'password' => 'hashed',
        ];
    }

    public function products(): HasMany
    {
        return $this->hasMany(Product::class);
    }
}
```

### `app/Models/Product.php`

`imageUrl()` fornece o endereço da foto para a galeria, o detalhe e a API. Com `image_path` nulo, retorna a imagem padrão.

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class Product extends Model
{
    protected $fillable = ['name', 'description', 'price', 'image_path'];

    protected function casts(): array
    {
        return ['price' => 'decimal:2'];
    }

    public function vendor(): BelongsTo
    {
        return $this->belongsTo(User::class, 'user_id');
    }

    public function categories(): BelongsToMany
    {
        return $this->belongsToMany(Category::class);
    }

    public function imageUrl(): string
    {
        return $this->image_path === null
            ? asset('images/produto-padrao.jpg')
            : asset('storage/'.$this->image_path);
    }
}
```

### `app/Models/Category.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class Category extends Model
{
    public $timestamps = false;

    protected $fillable = ['name'];

    public function products(): BelongsToMany
    {
        return $this->belongsToMany(Product::class);
    }
}
```

## 5. Criar o administrador com um seeder

O `DatabaseSeeder` cria a conta administrativa de aula na primeira execução. A senha passará pelo cast `hashed` do model.

### `database/seeders/DatabaseSeeder.php`

```php
<?php

namespace Database\Seeders;

use App\Models\User;
use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    public function run(): void
    {
        User::firstOrCreate(
            ['email' => 'admin@example.test'],
            ['name' => 'Administrador', 'password' => '12345678', 'role' => 'admin'],
        );
    }
}
```

```bash
php artisan db:seed
```

## 6. Definir as policies

O catálogo e as páginas dos vendedores são públicos. As policies definem quem pode alterar produtos e acessar as telas de administração. O Laravel encontra as classes em `app/Policies` pelo nome do model.

```bash
php artisan make:policy ProductPolicy
php artisan make:policy CategoryPolicy
php artisan make:policy UserPolicy
```

### `app/Policies/ProductPolicy.php`

Em `create()`, o segundo argumento é o vendedor cujo perfil recebeu a ação. Em `update()` e `delete()`, o produto já tem o ID do seu dono.

```php
<?php

namespace App\Policies;

use App\Models\Product;
use App\Models\User;

class ProductPolicy
{
    public function create(User $user, User $vendor): bool
    {
        return $vendor->role === 'vendor' && $user->is($vendor);
    }

    public function update(User $user, Product $product): bool
    {
        return $user->role === 'vendor' && $user->id === $product->user_id;
    }

    public function delete(User $user, Product $product): bool
    {
        return $this->update($user, $product);
    }
}
```

### `app/Policies/CategoryPolicy.php`

```php
<?php

namespace App\Policies;

use App\Models\User;

class CategoryPolicy
{
    public function manage(User $user): bool
    {
        return $user->role === 'admin';
    }
}
```

### `app/Policies/UserPolicy.php`

Um admin pode editar e excluir contas. Para mudar um vendedor para `admin`, a conta precisa ter zero produtos.

```php
<?php

namespace App\Policies;

use App\Models\User;

class UserPolicy
{
    public function manage(User $user): bool
    {
        return $user->role === 'admin';
    }

    public function promote(User $user, User $account): bool
    {
        return $this->manage($user)
            && ($account->role === 'admin' || ! $account->products()->exists());
    }
}
```

## 7. Escrever os controllers e as rotas web

```bash
php artisan make:controller AuthController
php artisan make:controller VendorController
php artisan make:controller ProductController
php artisan make:controller CategoryController
php artisan make:controller UserController
```

Os controllers consultam as policies com `Gate::authorize()`. Se a ação for proibida, o Laravel responde com status 403.

### `app/Http/Controllers/AuthController.php`

O cadastro grava nome, e-mail e senha. A migration já define o papel inicial como `vendor`. Após cadastro ou login, o Laravel regenera a sessão.

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\View\View;

class AuthController extends Controller
{
    public function showRegister(): View
    {
        return view('auth.register');
    }

    public function register(Request $request): RedirectResponse
    {
        $data = $request->validate([
            'name' => ['required', 'string', 'max:255'],
            'email' => ['required', 'email', 'max:255', 'unique:users'],
            'password' => ['required', 'confirmed', 'min:8'],
        ]);

        $user = User::create($data);
        Auth::login($user);
        $request->session()->regenerate();

        return redirect()->route('vendors.show', $user);
    }

    public function showLogin(): View
    {
        return view('auth.login');
    }

    public function login(Request $request): RedirectResponse
    {
        $credentials = $request->validate([
            'email' => ['required', 'email'],
            'password' => ['required', 'string'],
        ]);

        if (! Auth::attempt($credentials)) {
            return back()->withErrors(['email' => 'E-mail ou senha inválidos.'])->onlyInput('email');
        }

        $request->session()->regenerate();

        return redirect()->route('products.index');
    }

    public function logout(Request $request): RedirectResponse
    {
        Auth::logout();
        $request->session()->invalidate();
        $request->session()->regenerateToken();

        return redirect()->route('products.index');
    }
}
```

### `app/Http/Controllers/VendorController.php`

A consulta pública seleciona usuários com papel `vendor`. Cada página da galeria carrega seis produtos do vendedor.

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;
use Illuminate\View\View;

class VendorController extends Controller
{
    public function index(): View
    {
        $vendors = User::where('role', 'vendor')->orderBy('id')->paginate(10);

        return view('vendors.index', compact('vendors'));
    }

    public function show(string $vendor): View
    {
        $vendor = User::where('role', 'vendor')->findOrFail($vendor);
        $products = $vendor->products()->latest('id')->paginate(6);

        return view('vendors.show', compact('vendor', 'products'));
    }
}
```

### `app/Http/Controllers/ProductController.php`

No cadastro, `DB::transaction()` grava o produto e associa as categorias com `sync()`. A edição usa o mesmo método para salvar a seleção atual. Ao salvar uma seleção vazia, `sync([])` remove os vínculos anteriores.

A criação e a promoção de uma conta usam `lockForUpdate()` no usuário dentro da transação. Assim, o cadastro de um produto e a mudança de papel esperam um pelo outro.

`store()` grava a foto após o cadastro do produto. `update()` troca o arquivo quando o formulário envia uma nova foto e apaga a anterior depois de salvar o caminho.

```php
<?php

namespace App\Http\Controllers;

use App\Models\Category;
use App\Models\Product;
use App\Models\User;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Arr;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Storage;
use Illuminate\View\View;

class ProductController extends Controller
{
    public function index(): View
    {
        $products = Product::latest('id')->paginate(6);

        return view('products.index', compact('products'));
    }

    public function show(Product $product): View
    {
        $product->load(['vendor', 'categories']);

        return view('products.show', compact('product'));
    }

    public function create(User $vendor): View
    {
        Gate::authorize('create', [Product::class, $vendor]);

        $product = new Product;
        $categories = Category::orderBy('name')->get();

        return view('products.form', compact('product', 'vendor', 'categories'));
    }

    public function store(Request $request, User $vendor): RedirectResponse
    {
        $product = DB::transaction(function () use ($request, $vendor) {
            $vendor = User::lockForUpdate()->findOrFail($vendor->id);
            Gate::authorize('create', [Product::class, $vendor]);

            $data = $this->validateProduct($request);
            $product = $vendor->products()->create(Arr::only($data, ['name', 'description', 'price']));
            $product->categories()->sync($data['category_ids'] ?? []);

            return $product;
        });

        $path = $request->file('image')?->store('products', 'public');
        if ($path) {
            $product->update(['image_path' => $path]);
        }

        return redirect()->route('products.show', $product);
    }

    public function edit(Product $product): View
    {
        Gate::authorize('update', $product);

        $vendor = $product->vendor;
        $categories = Category::orderBy('name')->get();

        return view('products.form', compact('product', 'vendor', 'categories'));
    }

    public function update(Request $request, Product $product): RedirectResponse
    {
        Gate::authorize('update', $product);
        $data = $this->validateProduct($request);

        $previousPath = DB::transaction(function () use ($request, $data, $product) {
            $product = Product::lockForUpdate()->findOrFail($product->id);
            $product->update(Arr::only($data, ['name', 'description', 'price']));
            $product->categories()->sync($data['category_ids'] ?? []);

            $previousPath = $product->image_path;
            $path = $request->file('image')?->store('products', 'public');
            if ($path) {
                $product->update(['image_path' => $path]);
            }

            return $path ? $previousPath : null;
        });

        if ($previousPath) {
            Storage::disk('public')->delete($previousPath);
        }

        return redirect()->route('products.show', $product);
    }

    public function destroy(Product $product): RedirectResponse
    {
        Gate::authorize('delete', $product);

        $path = DB::transaction(function () use ($product) {
            $product = Product::lockForUpdate()->findOrFail($product->id);
            $product->delete();

            return $product->image_path;
        });

        if ($path !== null) {
            Storage::disk('public')->delete($path);
        }

        return redirect()->route('vendors.show', $product->user_id);
    }

    private function validateProduct(Request $request): array
    {
        return $request->validate([
            'name' => ['required', 'string', 'max:255'],
            'description' => ['required', 'string'],
            'price' => ['required', 'numeric', 'decimal:0,2', 'min:0', 'max:99999999.99'],
            'category_ids' => ['array'],
            'category_ids.*' => ['integer', 'exists:categories,id'],
            'image' => ['nullable', 'image', 'mimes:jpg,jpeg,png,webp', 'max:2048'],
        ]);
    }
}
```

### `app/Http/Controllers/CategoryController.php`

O formulário de cadastro fica na própria listagem. A página de detalhe mostra os produtos associados à categoria.

```php
<?php

namespace App\Http\Controllers;

use App\Models\Category;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;
use Illuminate\Validation\Rule;
use Illuminate\View\View;

class CategoryController extends Controller
{
    public function index(): View
    {
        Gate::authorize('manage', Category::class);
        $categories = Category::orderBy('name')->get();

        return view('categories.index', compact('categories'));
    }

    public function store(Request $request): RedirectResponse
    {
        Gate::authorize('manage', Category::class);
        $data = $request->validate([
            'name' => ['required', 'string', 'max:255', 'unique:categories'],
        ]);

        Category::create($data);

        return redirect()->route('categories.index');
    }

    public function show(Category $category): View
    {
        Gate::authorize('manage', Category::class);
        $products = $category->products()->latest('products.id')->paginate(6);

        return view('categories.show', compact('category', 'products'));
    }

    public function edit(Category $category): View
    {
        Gate::authorize('manage', Category::class);

        return view('categories.edit', compact('category'));
    }

    public function update(Request $request, Category $category): RedirectResponse
    {
        Gate::authorize('manage', Category::class);
        $data = $request->validate([
            'name' => ['required', 'string', 'max:255', Rule::unique('categories')->ignore($category)],
        ]);

        $category->update($data);

        return redirect()->route('categories.show', $category);
    }

    public function destroy(Category $category): RedirectResponse
    {
        Gate::authorize('manage', Category::class);
        $category->delete();

        return redirect()->route('categories.index');
    }
}
```

### `app/Http/Controllers/UserController.php`

O admin edita nome, e-mail e papel. Para excluir uma conta, o controller lê os caminhos das fotos antes de o MySQL excluir o usuário, os produtos e os vínculos. Após a transação, o `Storage` apaga as fotos.

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Storage;
use Illuminate\Validation\Rule;
use Illuminate\View\View;

class UserController extends Controller
{
    public function index(): View
    {
        Gate::authorize('manage', User::class);
        $users = User::orderBy('id')->paginate(10);

        return view('users.index', compact('users'));
    }

    public function edit(User $user): View
    {
        Gate::authorize('manage', User::class);

        return view('users.edit', ['account' => $user]);
    }

    public function update(Request $request, User $user): RedirectResponse
    {
        Gate::authorize('manage', User::class);
        $data = $request->validate([
            'name' => ['required', 'string', 'max:255'],
            'email' => ['required', 'email', 'max:255', Rule::unique('users')->ignore($user)],
            'role' => ['required', Rule::in(['vendor', 'admin'])],
        ]);

        DB::transaction(function () use ($data, $user) {
            $account = User::lockForUpdate()->findOrFail($user->id);

            if ($data['role'] === 'admin') {
                Gate::authorize('promote', $account);
            }

            $account->name = $data['name'];
            $account->email = $data['email'];
            $account->role = $data['role'];
            $account->save();
        });

        if ($request->user()->is($user) && $data['role'] === 'vendor') {
            return redirect()->route('vendors.show', $user);
        }

        return redirect()->route('users.index');
    }

    public function destroy(Request $request, User $user): RedirectResponse
    {
        Gate::authorize('manage', User::class);

        $paths = DB::transaction(function () use ($user) {
            $account = User::lockForUpdate()->findOrFail($user->id);
            $paths = $account->products()->lockForUpdate()->pluck('image_path')->filter()->all();
            $account->delete();

            return $paths;
        });

        Storage::disk('public')->delete($paths);

        if ($request->user()->is($user)) {
            return redirect()->route('products.index');
        }

        return redirect()->route('users.index');
    }
}
```

### `routes/web.php`

As rotas ligam os endereços aos controllers. O cadastro de produto parte do perfil do vendedor. A edição e a exclusão usam o ID do produto.

```php
<?php

use App\Http\Controllers\AuthController;
use App\Http\Controllers\CategoryController;
use App\Http\Controllers\ProductController;
use App\Http\Controllers\UserController;
use App\Http\Controllers\VendorController;
use Illuminate\Support\Facades\Route;

Route::redirect('/', '/products');

Route::get('/register', [AuthController::class, 'showRegister'])->name('register');
Route::post('/register', [AuthController::class, 'register'])->name('register.store');
Route::get('/login', [AuthController::class, 'showLogin'])->name('login');
Route::post('/login', [AuthController::class, 'login'])->name('login.store');
Route::post('/logout', [AuthController::class, 'logout'])->name('logout');

Route::get('/vendors', [VendorController::class, 'index'])->name('vendors.index');
Route::get('/vendors/{vendor}', [VendorController::class, 'show'])
    ->whereNumber('vendor')->name('vendors.show');
Route::get('/vendors/{vendor}/products/create', [ProductController::class, 'create'])
    ->name('vendors.products.create');
Route::post('/vendors/{vendor}/products', [ProductController::class, 'store'])
    ->name('vendors.products.store');

Route::resource('products', ProductController::class)->except(['create', 'store']);
Route::resource('categories', CategoryController::class)->except(['create']);
Route::resource('users', UserController::class)->only(['index', 'edit', 'update', 'destroy']);
```

## 8. Montar as views

Crie as pastas, prepare o link do disco `public` e salve a [foto padrão](produto-padrao.jpg) em `public/images/produto-padrao.jpg`.

```bash
mkdir -p resources/views/{auth,products,vendors,categories,users} public/images
php artisan storage:link
```

### `resources/views/layout.blade.php`

O layout carrega o Tailwind pelo CDN e reúne o menu e as mensagens de validação. O `@can` consulta a mesma policy que protege a ação no controller.

```blade
<!doctype html>
<html lang="pt-BR">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>@yield('title') · Marketplace</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
</head>
<body class="min-h-screen bg-slate-50 text-slate-900">
    <header class="border-b border-slate-200 bg-white">
        <nav aria-label="Menu principal" class="mx-auto flex max-w-5xl flex-wrap items-center gap-4 px-4 py-4">
            <a href="{{ route('products.index') }}" class="font-semibold">Produtos</a>
            <a href="{{ route('vendors.index') }}">Vendedores</a>

            @auth
                @can('create', [\App\Models\Product::class, auth()->user()])
                    <a href="{{ route('vendors.show', auth()->user()) }}">Meu perfil</a>
                @endcan
                @can('manage', \App\Models\Category::class)
                    <a href="{{ route('categories.index') }}">Categorias</a>
                @endcan
                @can('manage', \App\Models\User::class)
                    <a href="{{ route('users.index') }}">Usuários</a>
                @endcan
                <form method="POST" action="{{ route('logout') }}" class="sm:ml-auto">
                    @csrf
                    <button type="submit" class="cursor-pointer underline">Sair</button>
                </form>
            @else
                <a href="{{ route('login') }}" class="sm:ml-auto">Entrar</a>
                <a href="{{ route('register') }}">Criar conta</a>
            @endauth
        </nav>
    </header>

    <main class="mx-auto max-w-5xl space-y-5 px-4 py-8">
        @if ($errors->any())
            <ul role="alert" class="list-disc rounded-lg bg-red-50 py-3 pr-4 pl-8 text-red-800">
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

### `resources/views/auth/register.blade.php`

```blade
@extends('layout')
@section('title', 'Criar conta')

@section('content')
    <h1 class="text-2xl font-semibold">Criar conta de vendedor</h1>
    <form method="POST" action="{{ route('register.store') }}" class="max-w-md space-y-4">
        @csrf
        <label class="block">Nome
            <input name="name" value="{{ old('name') }}" autocomplete="name" required
                class="block w-full rounded border border-slate-300 bg-white p-2">
        </label>
        <label class="block">E-mail
            <input type="email" name="email" value="{{ old('email') }}" autocomplete="email" required
                class="block w-full rounded border border-slate-300 bg-white p-2">
        </label>
        <label class="block">Senha
            <input type="password" name="password" autocomplete="new-password" minlength="8" required
                class="block w-full rounded border border-slate-300 bg-white p-2">
        </label>
        <label class="block">Repita a senha
            <input type="password" name="password_confirmation" autocomplete="new-password" required
                class="block w-full rounded border border-slate-300 bg-white p-2">
        </label>
        <button type="submit" class="cursor-pointer rounded bg-slate-900 px-4 py-2 text-white">Cadastrar</button>
    </form>
@endsection
```

### `resources/views/auth/login.blade.php`

```blade
@extends('layout')
@section('title', 'Entrar')

@section('content')
    <h1 class="text-2xl font-semibold">Entrar</h1>
    <form method="POST" action="{{ route('login.store') }}" class="max-w-md space-y-4">
        @csrf
        <label class="block">E-mail
            <input type="email" name="email" value="{{ old('email') }}" autocomplete="username" required
                class="block w-full rounded border border-slate-300 bg-white p-2">
        </label>
        <label class="block">Senha
            <input type="password" name="password" autocomplete="current-password" required
                class="block w-full rounded border border-slate-300 bg-white p-2">
        </label>
        <button type="submit" class="cursor-pointer rounded bg-slate-900 px-4 py-2 text-white">Entrar</button>
    </form>
@endsection
```

### `resources/views/products/_gallery.blade.php`

A mesma galeria serve para o catálogo, o perfil e o detalhe da categoria. No perfil, a opção `showActions` habilita os ícones para quem passa pela policy. Os ícones ficam ao lado do link do card.

```blade
<div class="grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
    @forelse ($products as $product)
        <article class="overflow-hidden rounded-lg border border-slate-200 bg-white">
            <a href="{{ route('products.show', $product) }}" class="block hover:bg-slate-100">
                <img src="{{ $product->imageUrl() }}" alt="" class="aspect-[4/3] w-full object-cover">
                <div class="space-y-1 p-4">
                    <h2 class="font-semibold">{{ $product->name }}</h2>
                    <p>R$ {{ number_format((float) $product->price, 2, ',', '.') }}</p>
                </div>
            </a>

            @if ($showActions ?? false)
                @can('update', $product)
                    <div class="flex items-center gap-4 border-t border-slate-200 px-4 py-2">
                        <a href="{{ route('products.show', $product) }}" title="Ver produto"
                            aria-label="Ver {{ $product->name }}">↗</a>
                        <a href="{{ route('products.edit', $product) }}" title="Editar produto"
                            aria-label="Editar {{ $product->name }}">✎</a>
                        @can('delete', $product)
                            <form method="POST" action="{{ route('products.destroy', $product) }}">
                                @csrf
                                @method('DELETE')
                                <button type="submit" class="cursor-pointer" title="Excluir produto"
                                    aria-label="Excluir {{ $product->name }}">🗑</button>
                            </form>
                        @endcan
                    </div>
                @endcan
            @endif
        </article>
    @empty
        <p>Nenhum produto cadastrado.</p>
    @endforelse
</div>

{{ $products->links() }}
```

### `resources/views/products/index.blade.php`

```blade
@extends('layout')
@section('title', 'Produtos')

@section('content')
    <h1 class="text-2xl font-semibold">Produtos</h1>
    @include('products._gallery')
@endsection
```

### `resources/views/products/show.blade.php`

```blade
@extends('layout')
@section('title', $product->name)

@section('content')
    <div class="grid items-start gap-6 sm:grid-cols-2">
        <img src="{{ $product->imageUrl() }}" alt="Foto de {{ $product->name }}"
            class="aspect-square w-full rounded-lg object-cover">
        <div class="space-y-4">
            <h1 class="text-2xl font-semibold">{{ $product->name }}</h1>
            <p class="text-xl font-semibold">R$ {{ number_format((float) $product->price, 2, ',', '.') }}</p>
            <p class="whitespace-pre-line">{{ $product->description }}</p>
            <p>Vendedor <a href="{{ route('vendors.show', $product->vendor) }}" class="underline">{{ $product->vendor->name }}</a></p>
            <div>
                <h2 class="font-semibold">Categorias</h2>
                <ul class="list-inside list-disc">
                    @forelse ($product->categories as $category)
                        <li>{{ $category->name }}</li>
                    @empty
                        <li>Sem categoria</li>
                    @endforelse
                </ul>
            </div>
        </div>
    </div>
@endsection
```

### `resources/views/products/form.blade.php`

O formulário usa `multipart/form-data` para enviar a foto. O campo de categorias aceita várias caixas marcadas ou uma seleção vazia.

```blade
@extends('layout')

@php
    $editing = $product->exists;
    $title = $editing ? 'Editar produto' : 'Adicionar produto';
    $selected = session()->hasOldInput()
        ? (array) old('category_ids', [])
        : $product->categories->modelKeys();
@endphp

@section('title', $title)

@section('content')
    <h1 class="text-2xl font-semibold">{{ $title }}</h1>
    <form method="POST" enctype="multipart/form-data" class="max-w-xl space-y-4"
        action="{{ $editing ? route('products.update', $product) : route('vendors.products.store', $vendor) }}">
        @csrf
        @if ($editing)
            @method('PUT')
        @endif
        <label class="block">Nome
            <input name="name" value="{{ old('name', $product->name) }}" required
                class="block w-full rounded border border-slate-300 bg-white p-2">
        </label>
        <label class="block">Descrição
            <textarea name="description" rows="4" required
                class="block w-full rounded border border-slate-300 bg-white p-2">{{ old('description', $product->description) }}</textarea>
        </label>
        <label class="block">Preço (R$)
            <input name="price" type="number" min="0" step="0.01" value="{{ old('price', $product->price) }}" required
                class="block w-full rounded border border-slate-300 bg-white p-2">
        </label>
        <fieldset class="space-y-2">
            <legend class="font-semibold">Categorias</legend>
            @forelse ($categories as $category)
                <label class="block">
                    <input type="checkbox" name="category_ids[]" value="{{ $category->id }}"
                        @checked(in_array($category->id, $selected))>
                    {{ $category->name }}
                </label>
            @empty
                <p class="text-sm text-slate-600">Nenhuma categoria cadastrada.</p>
            @endforelse
        </fieldset>
        <label class="block">Foto (opcional, até 2 MB)
            <input type="file" name="image" accept="image/jpeg,image/png,image/webp"
                class="block w-full file:mr-3 file:rounded file:bg-slate-200 file:px-3 file:py-2">
        </label>
        <button type="submit" class="cursor-pointer rounded bg-slate-900 px-4 py-2 text-white">Salvar</button>
        <a href="{{ route('vendors.show', $vendor) }}" class="ml-3 underline">Voltar ao perfil</a>
    </form>
@endsection
```

### `resources/views/vendors/index.blade.php`

```blade
@extends('layout')
@section('title', 'Vendedores')

@section('content')
    <h1 class="text-2xl font-semibold">Vendedores</h1>
    <ul class="space-y-2">
        @forelse ($vendors as $vendor)
            <li><a href="{{ route('vendors.show', $vendor) }}" class="underline">{{ $vendor->name }}</a></li>
        @empty
            <li>Nenhum vendedor cadastrado.</li>
        @endforelse
    </ul>
    {{ $vendors->links() }}
@endsection
```

### `resources/views/vendors/show.blade.php`

```blade
@extends('layout')
@section('title', $vendor->name)

@section('content')
    <div class="flex flex-wrap items-center justify-between gap-3">
        <h1 class="text-2xl font-semibold">{{ $vendor->name }}</h1>
        @can('create', [\App\Models\Product::class, $vendor])
            <a href="{{ route('vendors.products.create', $vendor) }}" class="rounded bg-slate-900 px-4 py-2 text-white">
                Adicionar produto
            </a>
        @endcan
    </div>
    @include('products._gallery', ['showActions' => true])
@endsection
```

### `resources/views/categories/index.blade.php`

```blade
@extends('layout')
@section('title', 'Categorias')

@section('content')
    <h1 class="text-2xl font-semibold">Categorias</h1>
    <form method="POST" action="{{ route('categories.store') }}" class="flex flex-wrap items-end gap-3">
        @csrf
        <label>Nome da categoria
            <input name="name" value="{{ old('name') }}" required
                class="block rounded border border-slate-300 bg-white p-2">
        </label>
        <button type="submit" class="cursor-pointer rounded bg-slate-900 px-4 py-2 text-white">Adicionar</button>
    </form>

    <ul class="space-y-2">
        @forelse ($categories as $category)
            <li><a href="{{ route('categories.show', $category) }}" class="underline">{{ $category->name }}</a></li>
        @empty
            <li>Nenhuma categoria cadastrada.</li>
        @endforelse
    </ul>
@endsection
```

### `resources/views/categories/show.blade.php`

```blade
@extends('layout')
@section('title', $category->name)

@section('content')
    <h1 class="text-2xl font-semibold">{{ $category->name }}</h1>
    @can('manage', \App\Models\Category::class)
        <div class="flex gap-4">
            <a href="{{ route('categories.edit', $category) }}" class="underline">Editar categoria</a>
            <form method="POST" action="{{ route('categories.destroy', $category) }}">
                @csrf
                @method('DELETE')
                <button type="submit" class="cursor-pointer text-red-700 underline">Excluir categoria</button>
            </form>
        </div>
    @endcan
    @include('products._gallery')
@endsection
```

### `resources/views/categories/edit.blade.php`

```blade
@extends('layout')
@section('title', 'Editar categoria')

@section('content')
    <h1 class="text-2xl font-semibold">Editar categoria</h1>
    <form method="POST" action="{{ route('categories.update', $category) }}" class="max-w-md space-y-4">
        @csrf
        @method('PUT')
        <label class="block">Nome
            <input name="name" value="{{ old('name', $category->name) }}" required
                class="block w-full rounded border border-slate-300 bg-white p-2">
        </label>
        <button type="submit" class="cursor-pointer rounded bg-slate-900 px-4 py-2 text-white">Salvar</button>
    </form>
@endsection
```

### `resources/views/users/index.blade.php`

```blade
@extends('layout')
@section('title', 'Usuários')

@section('content')
    <h1 class="text-2xl font-semibold">Usuários</h1>
    <ul class="divide-y divide-slate-200 rounded-lg border border-slate-200 bg-white">
        @foreach ($users as $account)
            <li class="flex flex-wrap items-center justify-between gap-3 p-4">
                <div>
                    <p class="font-semibold">{{ $account->name }}</p>
                    <p>{{ $account->email }} · {{ $account->role }}</p>
                </div>
                @can('manage', \App\Models\User::class)
                    <a href="{{ route('users.edit', $account) }}" class="underline">Editar</a>
                @endcan
            </li>
        @endforeach
    </ul>
    {{ $users->links() }}
@endsection
```

### `resources/views/users/edit.blade.php`

```blade
@extends('layout')
@section('title', 'Editar usuário')

@section('content')
    <h1 class="text-2xl font-semibold">Editar usuário</h1>
    <form method="POST" action="{{ route('users.update', $account) }}" class="max-w-md space-y-4">
        @csrf
        @method('PUT')
        <label class="block">Nome
            <input name="name" value="{{ old('name', $account->name) }}" required
                class="block w-full rounded border border-slate-300 bg-white p-2">
        </label>
        <label class="block">E-mail
            <input type="email" name="email" value="{{ old('email', $account->email) }}" required
                class="block w-full rounded border border-slate-300 bg-white p-2">
        </label>
        <label class="block">Papel
            <select name="role" class="block w-full rounded border border-slate-300 bg-white p-2">
                <option value="vendor" @selected(old('role', $account->role) === 'vendor')>Vendedor</option>
                @can('promote', $account)
                    <option value="admin" @selected(old('role', $account->role) === 'admin')>Administrador</option>
                @else
                    <option disabled>Administrador (o catálogo precisa estar vazio)</option>
                @endcan
            </select>
        </label>
        <button type="submit" class="cursor-pointer rounded bg-slate-900 px-4 py-2 text-white">Salvar</button>
    </form>

    @can('manage', \App\Models\User::class)
        <form method="POST" action="{{ route('users.destroy', $account) }}">
            @csrf
            @method('DELETE')
            <button type="submit" class="cursor-pointer text-red-700 underline">Excluir usuário</button>
        </form>
    @endcan
@endsection
```

## 9. Expor a API pública

As três rotas respondem a `GET` e ficam disponíveis para visitantes. Os Resources escolhem os campos de cada resposta. As listas paginadas trazem os resultados em `data` e a paginação em `links` e `meta`.

```bash
php artisan make:resource VendorResource
php artisan make:resource ProductResource
php artisan make:controller Api/MarketplaceController
```

### `app/Http/Resources/VendorResource.php`

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class VendorResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'email' => $this->email,
        ];
    }
}
```

### `app/Http/Resources/ProductResource.php`

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class ProductResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'description' => $this->description,
            'price' => $this->price,
            'image_url' => $this->imageUrl(),
            'vendor_id' => $this->user_id,
            'categories' => $this->categories->pluck('name'),
        ];
    }
}
```

### `app/Http/Controllers/Api/MarketplaceController.php`

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Http\Resources\ProductResource;
use App\Http\Resources\VendorResource;
use App\Models\Product;
use App\Models\User;
use Illuminate\Http\Resources\Json\AnonymousResourceCollection;

class MarketplaceController extends Controller
{
    public function vendors(): AnonymousResourceCollection
    {
        $vendors = User::where('role', 'vendor')->orderBy('id')->paginate(10);

        return VendorResource::collection($vendors);
    }

    public function vendorProducts(string $vendor): AnonymousResourceCollection
    {
        $vendor = User::where('role', 'vendor')->findOrFail($vendor);
        $products = $vendor->products()->with('categories')->latest('id')->paginate(6);

        return ProductResource::collection($products);
    }

    public function product(Product $product): ProductResource
    {
        return new ProductResource($product->load('categories'));
    }
}
```

### `routes/api.php`

Crie o arquivo com estas rotas. O Laravel acrescenta o prefixo `/api`.

```php
<?php

use App\Http\Controllers\Api\MarketplaceController;
use Illuminate\Support\Facades\Route;

Route::get('/vendors', [MarketplaceController::class, 'vendors']);
Route::get('/vendors/{vendor}/products', [MarketplaceController::class, 'vendorProducts'])
    ->whereNumber('vendor');
Route::get('/products/{product}', [MarketplaceController::class, 'product'])
    ->whereNumber('product');
```

### `bootstrap/app.php`

Em `bootstrap/app.php`, substitua a chamada `withRouting()` pelo trecho abaixo para registrar `routes/api.php`.

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    api: __DIR__.'/../routes/api.php',
    commands: __DIR__.'/../routes/console.php',
    health: '/up',
)
```

## 10. Testar o marketplace

Inicie o servidor do Laravel.

```bash
php artisan serve
```

Abra [http://localhost:8000](http://localhost:8000) e siga a ordem abaixo.

1. **Admin e categorias.** Entre como `admin@example.test` com a senha `12345678`. Cadastre **Casa** e **Papelaria**, abra o detalhe de uma categoria e edite seu nome. Abra **Usuários** e confira o papel da conta criada pelo seeder.
2. **Cadastro e produtos.** Saia e crie a conta de **Ana** com `ana@example.test`. No perfil dela, cadastre um produto com duas categorias e a foto padrão. Cadastre outro com uma foto enviada. Abra os dois cards e confira os detalhes. Edite preço, categorias e foto. Crie produtos de teste até chegar a sete e navegue para a segunda página do perfil.
3. **Acesso e permissões.** Saia e visite o perfil de Ana para conferir a galeria pública. Crie a conta de **Bruno** com `bruno@example.test`. Volte ao perfil de Ana e confira a ausência dos controles de edição. Anote o ID de um produto pela URL do card e tente abrir `/products/ID/edit` como Bruno. O servidor deve responder com 403. Repita o acesso direto com `/users`.
4. **API.** Em outro terminal do Ubuntu, consulte as rotas abaixo. Troque `2` pelo ID de Ana na primeira resposta e `1` pelo ID de um produto na segunda. Confira os campos `id`, `name` e `email` do vendedor e abra a `image_url` de um produto. Consulte um ID inexistente para observar o 404 em JSON.

   ```bash
   curl -i -H 'Accept: application/json' http://localhost:8000/api/vendors
   curl -i -H 'Accept: application/json' http://localhost:8000/api/vendors/2/products
   curl -i -H 'Accept: application/json' http://localhost:8000/api/products/1
   ```

5. **Rollback.** Entre como Ana. Em `ProductController::store()`, insira a linha abaixo logo depois de `$vendor->products()->create(...)` e antes de `sync()`, dentro de `DB::transaction()`. Envie um produto com nome novo, duas categorias e a foto padrão. A requisição falha e o produto fica fora do catálogo. Remova a linha e envie o mesmo formulário para gravar o produto e seus vínculos.

   ```php
   throw new \RuntimeException('Falha simulada depois de gravar o produto.');
   ```

6. **Papéis e exclusões.** Como Ana, exclua um dos produtos pelo ícone da lixeira. Deixe outro produto com foto enviada para o teste em cascata. Entre como admin, edite os dados de Bruno e promova-o enquanto o catálogo dele estiver vazio. Na edição de Ana, confira que a promoção está indisponível. Exclua uma categoria usada e abra um produto que estava associado a ela. Por fim, anote a URL da foto de Ana, exclua sua conta e confira a remoção do perfil, dos produtos e do arquivo em `storage/app/public/products`.

## Referências

- [Laravel 13 — Policies](https://laravel.com/docs/13.x/authorization#creating-policies)
- [Laravel 13 — Storage](https://laravel.com/docs/13.x/filesystem#the-public-disk)
- [Laravel 13 — API Resources](https://laravel.com/docs/13.x/eloquent-resources)
- [Laravel 13 — Transações](https://laravel.com/docs/13.x/database#database-transactions)
