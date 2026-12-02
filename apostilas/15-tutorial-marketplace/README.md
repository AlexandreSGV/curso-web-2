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

Se o comando `laravel` ainda estiver faltando, instale o Laravel Installer. Execute os dois comandos no mesmo terminal do Ubuntu que você vai usar para criar o projeto.

```bash
composer global require laravel/installer
export PATH="$(composer global config bin-dir --absolute):$PATH"
```

No terminal do Ubuntu, crie o projeto.

```bash
mkdir -p ~/projetos
cd ~/projetos
laravel new marketplace
```

No instalador, escolha **No** ou **None** na pergunta sobre starter kit e **Blade** se aparecer a escolha de frontend. Se ele perguntar qual banco usar, escolha **MySQL**. Se perguntar se deve executar migrations ou rodar o npm, escolha **No**.

Se o instalador usar SQLite por padrão ou exibir um erro nas migrations do SQLite, siga para a configuração do MySQL no `.env` na próxima etapa.

```bash
cd marketplace
code .
```

Execute os próximos comandos na pasta `marketplace`, onde está o arquivo `artisan`.

## 2. Configurar o MySQL

Com o MySQL em execução, substitua o bloco `DB_*` do arquivo `.env` pelo seguinte. Ajuste a porta e as credenciais conforme sua instalação. O usuário do MySQL precisa ter permissão para criar o banco.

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
            // O cadastro público usa este papel padrão.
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
            // Ao excluir o vendedor, o banco também exclui seus produtos.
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
            // Cada par de produto e categoria pode aparecer uma vez.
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
            // Aplica hash quando o model recebe uma senha.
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
        // O Laravel usa category_product como tabela intermediária.
        return $this->belongsToMany(Category::class);
    }

    public function imageUrl(): string
    {
        // Um caminho nulo indica que o produto usa a foto padrão.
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
        // Busca pelo e-mail para criar a conta uma única vez.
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

`create()` libera o cadastro para o vendedor da sessão e mostra o botão no próprio perfil. `manage()` libera edição e exclusão para o dono do produto.

```php
<?php

namespace App\Policies;

use App\Models\Product;
use App\Models\User;

class ProductPolicy
{
    public function create(User $user, User $vendor): bool
    {
        // A conta da sessão deve ser a dona do perfil.
        return $vendor->role === 'vendor' && $user->is($vendor);
    }

    public function manage(User $user, Product $product): bool
    {
        return $user->role === 'vendor' && $user->id === $product->user_id;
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
        // Para um vendedor virar admin, o catálogo dele precisa estar vazio.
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

class AuthController extends Controller
{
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

    public function login(Request $request): RedirectResponse
    {
        $credentials = $request->validate([
            'email' => ['required', 'email'],
            'password' => ['required', 'string'],
        ]);

        if (! Auth::attempt($credentials)) {
            return back()->withErrors(['email' => 'E-mail ou senha inválidos.'])->onlyInput('email');
        }

        // Renova o identificador da sessão após o login.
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
        return view('vendors.index', [
            'vendors' => User::where('role', 'vendor')->orderBy('id')->paginate(10),
        ]);
    }

    public function show(string $vendor): View
    {
        // O perfil público busca o ID entre as contas de vendedores.
        $vendor = User::where('role', 'vendor')->findOrFail($vendor);
        $products = $vendor->products()->latest('id')->paginate(6);

        return view('vendors.show', compact('vendor', 'products'));
    }
}
```

### `app/Http/Controllers/ProductController.php`

O cadastro usa o vendedor da sessão. `DB::transaction()` grava o produto e seus vínculos com as categorias juntos. A foto é gravada depois.

`sync()` salva as categorias marcadas. Uma seleção vazia remove todos os vínculos. Na edição, enviar uma nova foto substitui a anterior.

```php
<?php

namespace App\Http\Controllers;

use App\Models\Category;
use App\Models\Product;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Storage;
use Illuminate\View\View;

class ProductController extends Controller
{
    public function index(): View
    {
        return view('products.index', ['products' => Product::latest('id')->paginate(6)]);
    }

    public function show(Product $product): View
    {
        return view('products.show', ['product' => $product->load(['vendor', 'categories'])]);
    }

    public function create(Request $request): View
    {
        $vendor = $request->user();
        Gate::authorize('create', [Product::class, $vendor]);

        $product = new Product;
        $categories = Category::orderBy('name')->get();

        return view('products.form', compact('product', 'vendor', 'categories'));
    }

    public function store(Request $request): RedirectResponse
    {
        $vendor = $request->user();
        Gate::authorize('create', [Product::class, $vendor]);
        $this->validateProduct($request);

        // Confirma o produto e os vínculos com as categorias juntos.
        $product = DB::transaction(function () use ($request, $vendor) {
            // products() preenche o user_id com o ID do vendedor.
            $product = $vendor->products()->create($request->only(['name', 'description', 'price']));
            $product->categories()->sync($request->input('category_ids', []));

            return $product;
        });

        // A foto vai para o disco público depois que o banco confirma o cadastro.
        $path = $request->file('image')?->store('products', 'public');
        if ($path) {
            $product->update(['image_path' => $path]);
        }

        return redirect()->route('products.show', $product);
    }

    public function edit(Product $product): View
    {
        Gate::authorize('manage', $product);

        $vendor = $product->vendor;
        $categories = Category::orderBy('name')->get();

        return view('products.form', compact('product', 'vendor', 'categories'));
    }

    public function update(Request $request, Product $product): RedirectResponse
    {
        Gate::authorize('manage', $product);
        $this->validateProduct($request);

        $product->update($request->only(['name', 'description', 'price']));
        // sync() atualiza os vínculos conforme as categorias marcadas.
        $product->categories()->sync($request->input('category_ids', []));

        $path = $request->file('image')?->store('products', 'public');
        if ($path) {
            $previousPath = $product->image_path;
            // Salva o novo caminho antes de apagar a foto anterior.
            $product->update(['image_path' => $path]);

            if ($previousPath) {
                Storage::disk('public')->delete($previousPath);
            }
        }

        return redirect()->route('products.show', $product);
    }

    public function destroy(Product $product): RedirectResponse
    {
        Gate::authorize('manage', $product);

        $product->delete();
        if ($product->image_path) {
            Storage::disk('public')->delete($product->image_path);
        }

        return redirect()->route('vendors.show', $product->user_id);
    }

    private function validateProduct(Request $request): void
    {
        $request->validate([
            'name' => ['required', 'string', 'max:255'],
            'description' => ['required', 'string'],
            'price' => ['required', 'decimal:0,2', 'min:0', 'max:99999999.99'],
            'category_ids' => ['array'],
            // O asterisco aplica a regra a cada ID da lista.
            'category_ids.*' => ['integer', 'exists:categories,id'],
            'image' => ['nullable', 'image', 'max:2048'],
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

        return view('categories.index', ['categories' => Category::orderBy('name')->get()]);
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
            // A regra de nome único ignora a categoria que está sendo editada.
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

O admin edita nome, e-mail e papel. Ao excluir a conta, o MySQL apaga os produtos e os vínculos em cascata. O controller lê os caminhos das fotos antes da exclusão e apaga os arquivos em seguida.

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Storage;
use Illuminate\Validation\Rule;
use Illuminate\View\View;

class UserController extends Controller
{
    public function index(): View
    {
        Gate::authorize('manage', User::class);

        return view('users.index', ['users' => User::orderBy('id')->paginate(10)]);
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

        if ($data['role'] === 'admin') {
            Gate::authorize('promote', $user);
        }

        $user->fill($request->only(['name', 'email']));
        $user->role = $data['role'];
        $user->save();

        return redirect()->route('products.index');
    }

    public function destroy(User $user): RedirectResponse
    {
        Gate::authorize('manage', User::class);

        // Guarda os caminhos das fotos antes de excluir os produtos em cascata.
        $paths = $user->products()->whereNotNull('image_path')->pluck('image_path')->all();
        $user->delete();
        Storage::disk('public')->delete($paths);

        return redirect()->route('products.index');
    }
}
```

### `routes/web.php`

`Route::view()` abre os formulários de login e cadastro. `Route::resource()` cria as rotas dos controllers. Nas ações de edição e exclusão, o Laravel busca o registro pelo ID da URL. O botão no perfil do vendedor leva a `/products/create`.

```php
<?php

use App\Http\Controllers\AuthController;
use App\Http\Controllers\CategoryController;
use App\Http\Controllers\ProductController;
use App\Http\Controllers\UserController;
use App\Http\Controllers\VendorController;
use Illuminate\Support\Facades\Route;

Route::redirect('/', '/products');

Route::view('/register', 'auth.register')->name('register');
Route::post('/register', [AuthController::class, 'register'])->name('register.store');
Route::view('/login', 'auth.login')->name('login');
Route::post('/login', [AuthController::class, 'login'])->name('login.store');
Route::post('/logout', [AuthController::class, 'logout'])->name('logout');

// Cada resource registra as rotas das ações do controller.
Route::resource('vendors', VendorController::class)->only(['index', 'show']);
Route::resource('products', ProductController::class);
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

A mesma galeria serve para o catálogo, o perfil e o detalhe da categoria. No perfil, `showActions` habilita os ícones. Um único `@can` usa a permissão `manage` para exibi-los ao dono do produto.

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
                {{-- A policy libera as ações de edição e exclusão para o dono. --}}
                @can('manage', $product)
                    <div class="flex items-center gap-4 border-t border-slate-200 px-4 py-2">
                        <a href="{{ route('products.show', $product) }}" title="Ver produto"
                            aria-label="Ver {{ $product->name }}">↗</a>
                        <a href="{{ route('products.edit', $product) }}" title="Editar produto"
                            aria-label="Editar {{ $product->name }}">✎</a>
                        <form method="POST" action="{{ route('products.destroy', $product) }}">
                            @csrf
                            @method('DELETE')
                            <button type="submit" class="cursor-pointer" title="Excluir produto"
                                aria-label="Excluir {{ $product->name }}">🗑</button>
                        </form>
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
@endphp

@section('title', $title)

@section('content')
    <h1 class="text-2xl font-semibold">{{ $title }}</h1>
    <form method="POST" enctype="multipart/form-data" class="max-w-xl space-y-4"
        action="{{ $editing ? route('products.update', $product) : route('products.store') }}">
        @csrf
        @if ($editing)
            {{-- Na edição, o Laravel trata o envio como PUT. --}}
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
            {{-- O nome category_ids[] envia os IDs marcados em uma lista. --}}
            @forelse ($categories as $category)
                <label class="block">
                    <input type="checkbox" name="category_ids[]" value="{{ $category->id }}"
                        @checked($product->categories->contains($category))>
                    {{ $category->name }}
                </label>
            @empty
                <p class="text-sm text-slate-600">Nenhuma categoria cadastrada.</p>
            @endforelse
        </fieldset>
        <label class="block">Foto (opcional, até 2 MB)
            <input type="file" name="image" accept="image/*"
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
            <a href="{{ route('products.create') }}" class="rounded bg-slate-900 px-4 py-2 text-white">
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
    <div class="flex gap-4">
        <a href="{{ route('categories.edit', $category) }}" class="underline">Editar categoria</a>
        <form method="POST" action="{{ route('categories.destroy', $category) }}">
            @csrf
            @method('DELETE')
            <button type="submit" class="cursor-pointer text-red-700 underline">Excluir categoria</button>
        </form>
    </div>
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
                <a href="{{ route('users.edit', $account) }}" class="underline">Editar</a>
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

    <form method="POST" action="{{ route('users.destroy', $account) }}">
        @csrf
        @method('DELETE')
        <button type="submit" class="cursor-pointer text-red-700 underline">Excluir usuário</button>
    </form>
@endsection
```

## 9. Expor a API pública

As três rotas respondem a `GET` e ficam disponíveis para visitantes. O controller escolhe os campos públicos e devolve JSON com `response()->json()`.

Nas listas, os registros ficam em `data`. O paginador do Laravel acrescenta campos como `current_page` e `next_page_url`.

Prepare as rotas pelo Artisan, como no exemplo da aula 13. O comando cria `routes/api.php`, registra o arquivo e instala o Sanctum. A opção deixa a migration de tokens pendente. [Exemplo da aula 13](../13-apis/exemplos/)

```bash
php artisan install:api --without-migration-prompt
php artisan make:controller Api/MarketplaceController
```

### `app/Http/Controllers/Api/MarketplaceController.php`

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Product;
use App\Models\User;
use Illuminate\Http\JsonResponse;

class MarketplaceController extends Controller
{
    public function vendors(): JsonResponse
    {
        // Seleciona só os campos públicos da conta.
        $vendors = User::where('role', 'vendor')->orderBy('id')->paginate(10, ['id', 'name', 'email']);

        return response()->json($vendors);
    }

    public function vendorProducts(string $vendor): JsonResponse
    {
        $vendor = User::where('role', 'vendor')->findOrFail($vendor);
        $products = $vendor->products()->with('categories')->latest('id')->paginate(6);
        // Aplica aos itens da página o mesmo formato do detalhe do produto.
        $products->through(fn (Product $product) => $this->productData($product));

        return response()->json($products);
    }

    public function product(Product $product): JsonResponse
    {
        $product->load('categories');

        return response()->json(['data' => $this->productData($product)]);
    }

    private function productData(Product $product): array
    {
        return [
            'id' => $product->id,
            'name' => $product->name,
            'description' => $product->description,
            'price' => $product->price,
            'image_url' => $product->imageUrl(),
            'vendor_id' => $product->user_id,
            'categories' => $product->categories->pluck('name'),
        ];
    }
}
```

### `routes/api.php`

Substitua a rota de exemplo do instalador pelas três consultas públicas abaixo. O Laravel acrescenta `/api` aos endereços.

```php
<?php

use App\Http\Controllers\Api\MarketplaceController;
use Illuminate\Support\Facades\Route;

// O Laravel acrescenta o prefixo /api a estas rotas.
Route::get('/vendors', [MarketplaceController::class, 'vendors']);
Route::get('/vendors/{vendor}/products', [MarketplaceController::class, 'vendorProducts']);
Route::get('/products/{product}', [MarketplaceController::class, 'product']);
```

## 10. Testar o marketplace

Inicie o servidor do Laravel.

```bash
php artisan serve
```

Abra o endereço mostrado no terminal, geralmente [http://127.0.0.1:8000](http://127.0.0.1:8000). Use a porta exibida também nas chamadas `curl`.

1. Entre como `admin@example.test` com a senha `12345678`. Cadastre duas categorias e edite o nome de uma delas.
2. Saia e crie a conta de Ana. No perfil dela, cadastre um produto com categorias e outro com foto. Abra os cards e edite o preço, a foto e as categorias de um produto.
3. Saia, crie a conta de Bruno e abra o perfil de Ana. A galeria está disponível. A URL `/products/ID/edit` de um produto de Ana retorna 403 para Bruno.
4. Consulte a API em outro terminal. Substitua `2` e `1` pelos IDs do vendedor e de um dos produtos.

   ```bash
   curl http://127.0.0.1:8000/api/vendors
   curl http://127.0.0.1:8000/api/vendors/2/products
   curl http://127.0.0.1:8000/api/products/1
   ```

### Ver o rollback e a cascata

Em `ProductController::store()`, coloque a linha abaixo temporariamente entre `create()` e `sync()`.

```php
throw new \RuntimeException('Falha simulada.');
```

Entre como Ana e tente cadastrar um produto com uma categoria. A falha cancela o cadastro inteiro. Retire a linha e salve o produto de novo.

Para terminar, exclua esse produto como Ana. Entre como admin, promova Bruno enquanto ele estiver sem produtos e confira que a promoção de Ana está indisponível. Exclua uma categoria usada para ver os vínculos sumirem. Exclua a conta de Ana e confira que os produtos e as fotos dela também foram removidos.

## Referências

- [Laravel 13 — Policies](https://laravel.com/docs/13.x/authorization#creating-policies)
- [Laravel 13 — Storage](https://laravel.com/docs/13.x/filesystem#the-public-disk)
- [Laravel 13 — Rotas de API](https://laravel.com/docs/13.x/routing#api-routes)
- [Laravel 13 — Respostas JSON](https://laravel.com/docs/13.x/responses#json-responses)
- [Laravel 13 — Transações](https://laravel.com/docs/13.x/database#database-transactions)
