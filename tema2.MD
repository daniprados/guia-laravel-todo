# Preparació de les dades

[← Capítol anterior: Instal·lació](tema1.MD) · [Índex de la guia](README.MD)

Amb MySQL en marxa, crearem la taula `tasks` i hi desarem deu tasques de prova per a un mateix usuari. Al [capítol 4](tema4.MD) les recuperarem per mostrar-les al llistat.

Podeu ampliar aquesta informació amb la documentació oficial de Laravel sobre [migracions](https://laravel.com/docs/migrations), [models Eloquent](https://laravel.com/docs/eloquent), [factories](https://laravel.com/docs/13.x/eloquent-factories) i [seeders](https://laravel.com/docs/seeding).

## Comandes d'Artisan

Artisan és la interfície de línia d'ordres de Laravel. La farem servir per generar fitxers i executar tasques del projecte. Les classes que genera ens proporcionen una estructura inicial de codi (boilerplate) que podrem completar. Les ordres següents són exemples. Executarem cada ordre quan arribem al pas corresponent.

```bash
sail artisan make:controller TaskController
sail artisan make:model Task
sail artisan make:migration create_tasks
sail artisan make:seeder TaskSeeder
```

Quan treballem sense Sail, executarem les comandes d'Artisan amb `php artisan`. Amb Sail, escriurem `sail artisan`. Si feu servir la ruta completa del [capítol 1](tema1.MD), llegiu `sail` com a `./vendor/bin/sail`.

## Migracions

Abans de crear la taula `tasks`, dibuixareu el model entitat-relació per representar com s’associen els usuaris i les tasques. Amb la migració traslladarem aquesta relació a MySQL i amb el seeder hi carregarem dades per comprovar-la. En acabar, podrem verificar que les deu tasques pertanyen al mateix compte. Quan preparem el llistat, farem servir aquesta associació per mostrar a cada usuari només les seves tasques.

Les migracions permeten definir l'estructura de la base de dades amb codi. Això ens ajuda a mantenir-la coherent en els diferents entorns.

Crearem la migració de la taula `tasks`:

```bash
sail artisan make:migration create_tasks
```

Artisan crearà un fitxer a `database/migrations/` amb una marca temporal al nom, per exemple `2026_12_24_174631_create_tasks.php`. La migració tindrà una estructura semblant a aquesta.

Fitxer: `database/migrations/2026_12_24_174631_create_tasks.php`

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('tasks', function (Blueprint $table) {
            $table->id();
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('tasks');
    }
};
```

El nom `create_tasks` segueix la convenció de Laravel: `create_` indica que crearem una taula i `tasks` n'indica el nom. Utilitzarem noms en anglès per als elements del projecte.

Afegirem aquests camps dins de la funció que crea la taula `tasks`.

Fitxer: `database/migrations/2026_12_24_174631_create_tasks.php`

```php
$table->string('task')->default('');
$table->boolean('done')->default(false);
$table->foreignId('user_id')->constrained();
```

Laravel ja crea la taula `users` quan instal·lem l'autenticació. Amb `constrained()` indicarem que `user_id` referencia la clau principal de la taula corresponent.

Per executar la migració, farem servir:

```bash
sail artisan migrate
```

També podem esborrar totes les taules i tornar a executar les migracions amb aquesta comanda:

```bash
sail artisan migrate:fresh
```

Aquesta comanda és destructiva: elimina les taules i les dades i torna a executar totes les migracions. La farem servir només en un entorn de proves.

Quan vulguem canviar una taula després d'haver executat una migració, crearem una migració nova. Per exemple, aquesta migració afegirà una columna `description` a `tasks`. És només una mostra de com afegir un camp; no forma part de les dades de l'aplicació que definim en aquesta guia.

Comanda:

```bash
sail artisan make:migration add_description_to_tasks_table --table=tasks
```

Fitxer: `database/migrations/[marca temporal]_add_description_to_tasks_table.php`

Afegirem aquest fragment al mètode `up()` de la migració:

```php
Schema::table('tasks', function (Blueprint $table) {
    $table->text('description')->nullable();
});
```

## Models i factories

Ja tenim l’estructura de la taula `tasks`. Per treballar amb les tasques des de PHP, crearem el model `Task`.

```bash
sail artisan make:model Task
```

Els models d'Eloquent representen les dades amb què treballarem. Laravel relacionarà el model `Task` amb la taula `tasks` seguint les convencions de noms.

Per generar dades de prova, crearem un factory que definirà quins valors rebrà cada tasca.

```bash
sail artisan make:factory Task
```

Artisan crearà aquest fitxer:

Fitxer: `database/factories/TaskFactory.php`

```php
<?php

namespace Database\Factories;

use App\Models\Task;
use Illuminate\Database\Eloquent\Factories\Factory;

/**
 * @extends Factory<Task>
 */
class TaskFactory extends Factory
{
    /**
     * Define the model's default state.
     *
     * @return array<string, mixed>
     */
    public function definition(): array
    {
        return [

        ];
    }
}
```

Per poder crear instàncies amb `Task::factory()`, el model ha d'utilitzar el trait `HasFactory`. Afegirem aquest `use` i el trait al model si encara no hi són.

Fitxer: `app/Models/Task.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Factories\HasFactory;

class Task extends Model
{
    use HasFactory;
}
```

Dins del `return` del factory definirem com es generaran els valors dels camps:

Fitxer: `database/factories/TaskFactory.php`

```php
<?php

namespace Database\Factories;

use App\Models\Task;
use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;

/**
 * @extends Factory<Task>
 */
class TaskFactory extends Factory
{
    /**
     * Define the model's default state.
     *
     * @return array<string, mixed>
     */
    public function definition(): array
    {
        return [
            'task' => fake()->sentence(4),
            'done' => fake()->boolean(30), // 30% de probabilitat que la tasca estigui feta.
            'user_id' => User::factory(),
        ];
    }
}
```

El mètode `definition()` retorna un array amb els valors per defecte d’una tasca de prova. Cada clau correspon a un atribut del model. Quan cridem `Task::factory()`, Laravel localitza `TaskFactory` pel nom i aplica aquesta definició quan genera cada tasca.

Amb `fake()` accedim a Faker, la biblioteca que genera dades de prova. `sentence(4)` genera una frase d’aproximadament quatre paraules. `boolean(30)` retorna `true` amb una probabilitat del 30% per a cada tasca. Per això, si generem deu tasques, no sempre n’hi haurà exactament tres de fetes.

El valor `User::factory()` indica a Laravel que creï un usuari de prova i en posi l’identificador a `user_id`. Al seeder passarem l’identificador d’un usuari que ja existeix perquè totes les tasques quedin associades al mateix compte.

## Seeders

El factory defineix com generar una tasca. Al seeder decidirem quantes en crearem i a qui les assignarem. Modificarem `DatabaseSeeder` perquè associï les deu tasques a l’usuari que ja crea l’exemple.

Fitxer: `database/seeders/DatabaseSeeder.php`

```php
<?php

namespace Database\Seeders;

use App\Models\User;
use App\Models\Task;
use Illuminate\Database\Console\Seeds\WithoutModelEvents;
use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    use WithoutModelEvents;

    /**
     * Seed the application's database.
     */
    public function run(): void
    {
        // User::factory(10)->create();

        $user = User::factory()->create([
            'name' => 'Test User',
            'email' => 'test@example.com',
        ]);

        Task::factory()->count(10)->create([
            'user_id' => $user->id,
        ]);
    }
}
```

Amb `count(10)` indiquem quantes tasques volem generar. `create()` les desa a la base de dades i l’array que li passem substitueix el valor per defecte de `user_id`.

Executarem el seeder amb:

```bash
sail artisan db:seed
```

Si hem configurat phpMyAdmin, comprovarem que s'han creat l'usuari i les deu tasques associades.


## Tasques pendents

Per practicar, haureu de crear una taula i un factory amb dades de categories. Aquests canvis són temporals i no s'integraran a l'aplicació. Feu la pràctica en una branca separada perquè pugueu descartar els canvis fàcilment.

1. Creeu la branca de pràctica.
2. A la branca nova, creeu la taula de categories i el factory corresponent.
3. Executeu la migració i comproveu que el factory pot generar dades.
4. En acabar, torneu a la branca `main` i descarteu la branca de pràctica sense integrar-ne els canvis.
5. A `main`, reconstruïu la base de dades i torneu a carregar les dades inicials.

   ```bash
   sail artisan migrate:fresh
   sail artisan db:seed
   ```

   - Després, proveu d'iniciar sessió amb l'usuari creat pel seeder. Quin correu electrònic i quina contrasenya haureu d'utilitzar?

---

[Índex de la guia](README.MD) · [Capítol següent: Rutes, controladors i vistes →](tema3.MD)
