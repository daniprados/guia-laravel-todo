# Llistat de tasques

[← Capítol anterior: Rutes, controladors i vistes](tema3.MD) · [Índex de la guia](README.MD)

Al [capítol 2](tema2.MD#seeders) hem creat tasques de prova i al [capítol 3](tema3.MD) hem afegit l’enllaç «Veure les teves tasques». Ara el connectarem amb un controlador que recuperarà les tasques de l’usuari autenticat i les passarà a Vue.

Inertia connecta Laravel amb components de pàgina de Vue. Laravel s’encarrega de les rutes i de consultar les dades; Inertia envia aquestes dades al component corresponent com a `props`.

Abans de programar el llistat, descriureu el cas d’ús «Consultar les tasques pendents». Indiqueu qui el pot obrir, què hi ha de veure i en quin ordre. Aquest cas d’ús ens servirà per comprovar el resultat. Primer mostrarem les tasques de l’usuari autenticat. Per completar el llistat, haureu d’aplicar el filtre de pendents i l’ordre cronològic a les tasques del final del capítol.

## Ruta i controlador

Crearem la ruta `/tasks` perquè funcioni l’enllaç que hem afegit a la pàgina d’inici. Quan visitem `/tasks`, Laravel executarà el mètode `index` de `TaskController`.

Si encara no hi és, afegirem l’import del controlador al costat de les altres declaracions `use`.

Fitxer: `routes/web.php`

```php
use App\Http\Controllers\TaskController;
```

Afegirem la línia `Route::get('tasks', ...)` dins del grup `Route::middleware(...)`, just després de la ruta del `dashboard`. Conservarem la ruta pública `/about` fora d’aquest grup.

Fitxer: `routes/web.php`

```php
Route::middleware(['auth'])->group(function () {
    Route::inertia('dashboard', 'Dashboard')->name('dashboard');
    Route::get('tasks', [TaskController::class, 'index'])->name('tasks.index');
});
```

A la línia de la ruta:

- `Route::get()` indica que atendrem una petició HTTP de tipus GET.
- `'tasks'` és la URI que visitarem: `/tasks`.
- `[TaskController::class, 'index']` indica que Laravel cridarà el mètode `index` del controlador `TaskController`.
- `name('tasks.index')` assigna un nom a la ruta perquè la puguem identificar des de l’aplicació.
- El middleware `auth` exigeix que l’usuari hagi iniciat sessió per accedir al llistat.

Crearem el controlador amb Artisan:

```bash
sail artisan make:controller TaskController
```

Artisan crearà l’estructura inicial del controlador. De moment, la classe no tindrà cap mètode.

Fitxer: `app/Http/Controllers/TaskController.php`

```php
<?php

namespace App\Http\Controllers;

class TaskController extends Controller
{
}
```

### Afegim els imports

A sota de la declaració del namespace, afegirem els imports que utilitzarem. `Task` ens permetrà consultar les tasques i `Inertia` ens permetrà retornar una pàgina d’Inertia.

Fitxer: `app/Http/Controllers/TaskController.php`

```php
use App\Models\Task;
use Inertia\Inertia;
```

A Laravel, declararem al mètode només els paràmetres que necessiti. En aquest cas, `index` no en necessita cap.

### Afegim el mètode `index`

Dins de la classe `TaskController`, afegirem un mètode buit que respondrà a la ruta.

Fitxer: `app/Http/Controllers/TaskController.php`

```php
public function index()
{
}
```

Ara, dins del cos del mètode `index`, afegirem la consulta:

Fitxer: `app/Http/Controllers/TaskController.php`

```php
$tasks = Task::where('user_id', auth()->id())->get();
```

`Task::where(...)` inicia una consulta sobre el model `Task`. `where('user_id', auth()->id())` limita els resultats a les tasques que tenen l’identificador de l’usuari autenticat. `auth()->id()` obté aquest identificador. `get()` executa la consulta i retorna els resultats, que guardarem a `$tasks`.

Amb Eloquent podem encadenar mètodes per construir consultes. `where()` afegeix una condició de filtratge. `orderBy()` permet ordenar els resultats per una columna i, opcionalment, indicar la direcció. En aquest exemple farem servir `where()`. A la segona tasca pendent haureu d’aplicar `orderBy()`. Trobareu més exemples a l’[ampliació de consultes amb Eloquent](ampliacio-consultes.MD).

### Retornem la pàgina d’Inertia

Al final del mètode `index`, afegirem el retorn de la pàgina. El nom `tasks/index` correspon al component `resources/js/pages/tasks/index.vue`. Enviarem `$tasks` amb la clau `tasks`.

Fitxer: `app/Http/Controllers/TaskController.php`

```php
return Inertia::render('tasks/index', ['tasks' => $tasks]);
```

`Inertia::render()` crea una resposta d’Inertia. El primer argument és el nom del component de pàgina. El segon és un array associatiu amb les dades que rebrà Vue; la clau `tasks` serà el nom de la prop.

## Facades

Com podem cridar `Inertia::render()` sense crear cap objecte? Una facade de Laravel permet cridar un servei del framework amb una sintaxi que sembla una crida estàtica. Per exemple, `Inertia::render()` sembla una crida al mètode estàtic `render` de la classe `Inertia`. En realitat, la facade encamina la crida al servei d’Inertia que Laravel té registrat al seu service container. Així podem utilitzar el servei sense haver de recuperar-lo manualment del container.

El nom *facade* també té una anècdota automobilística: Taylor Otwell, creador de Laravel, va posar `FACADE` a la matrícula del seu Lamborghini. Explica que era una picada d’ullet a les crítiques que havia rebut per aquesta funcionalitat i que també li recorda que el cotxe és només una possessió. [En podeu escoltar l’explicació en aquesta entrevista](https://syntax.fm/show/824/taylor-otwell-s-opinions-on-php-react-laravel-and-lamborghini-memes/transcript).

Podeu ampliar aquesta informació amb la documentació oficial de Laravel sobre [routing](https://laravel.com/docs/routing), [facades](https://laravel.com/docs/13.x/facades) i [consultes Eloquent](https://laravel.com/docs/eloquent), i la documentació d’Inertia sobre [pàgines i props](https://laravel.com/inertia/docs/pages).

## Pàgina de Vue

El controlador ja envia les tasques amb la clau `tasks`. Ara crearem la pàgina que les rebrà. El nom `tasks/index` que hem passat a `Inertia::render()` ens indica on crear el fitxer. Començarem amb un component buit, amb un bloc per al codi i un altre per al contingut HTML.

Fitxer: `resources/js/pages/tasks/index.vue`

```vue
<script setup lang="ts">
</script>

<template>
</template>
```

### Afegim la configuració del component

Dins de `<script setup>`, afegirem la importació de `Head` i la configuració del layout que ja utilitza l’starter kit. `Head` ens permetrà establir el títol de la pàgina.

Fitxer: `resources/js/pages/tasks/index.vue`

```vue
import { Head } from '@inertiajs/vue3';

defineOptions({
    layout: {
        breadcrumbs: [
            {
                title: 'Tasques',
                href: '/tasks',
            },
        ],
    },
});
```

A continuació, també dins de `<script setup>`, declararem la prop `tasks` i els tipus dels camps que farem servir a la plantilla.

Fitxer: `resources/js/pages/tasks/index.vue`

```vue
defineProps<{
    tasks: {
        id: number;
        task: string;
        done: boolean;
        user_id: number;
    }[];
}>();
```

`defineProps()` declara quines dades rep el component. Aquí indiquem que `tasks` és una llista d’objectes i especifiquem el tipus de cada camp. El nom coincideix amb la clau que hem passat a `Inertia::render()`.

### Afegim la plantilla

Dins de `<template>`, afegirem el títol de la pàgina i una taula. A cada fila mostrarem les dades d’una tasca.

Fitxer: `resources/js/pages/tasks/index.vue`

```vue
<Head title="Tasques" />

<div
    class="flex h-full flex-1 flex-col gap-4 overflow-x-auto rounded-xl p-4"
>
    <h1 class="text-xl font-semibold">Llistat de tasques</h1>

    <div class="overflow-hidden rounded-xl border border-sidebar-border">
        <table class="w-full text-left">
            <thead>
                <tr class="border-b bg-muted">
                    <th class="p-3">ID</th>
                    <th class="p-3">Tasca</th>
                    <th class="p-3">Estat</th>
                </tr>
            </thead>
            <tbody>
                <tr
                    v-for="task in tasks"
                    :key="task.id"
                    class="border-b"
                >
                    <td class="p-3">{{ task.id }}</td>
                    <td class="p-3">{{ task.task }}</td>
                    <td class="p-3">
                        {{ task.done ? 'Completada' : 'Pendent' }}
                    </td>
                </tr>
            </tbody>
        </table>
    </div>
</div>
```

`<Head>` defineix el títol de la pestanya. Els elements `<table>`, `<thead>`, `<tbody>`, `<tr>` i `<th>` formen la taula. Els elements `<td>` mostren els valors de cada tasca.

`v-for` repeteix una fila per a cada element de `tasks`. `:key` identifica cada fila amb l’ID de la tasca. Les expressions entre `{{ }}` mostren els valors. L’expressió condicional presenta l’estat com a «Completada» o «Pendent».

Vue fa que la vista es torni a representar quan canvien dades reactives que aquesta utilitza. En aquesta pàgina, `tasks` arriba com a prop d’Inertia i Vue la fa servir per generar les files de la taula. Podeu ampliar la informació a la documentació de Vue sobre [components i props](https://vuejs.org/guide/essentials/component-basics) i [reactivitat](https://vuejs.org/guide/essentials/reactivity-fundamentals).

## Comprovació

Iniciarem sessió i visitarem `/tasks`. Si utilitzem el compte creat pel [seeder](tema2.MD#seeders), hauríem de veure les deu tasques de prova associades a aquest compte.

## Tasques pendents

1. Modifiqueu la consulta perquè només obtingui les tasques pendents.
2. Ordeneu les tasques de la més antiga a la més recent.
3. Personalitzeu el menú del dashboard perquè, un cop hàgiu iniciat sessió, pugueu obrir el llistat `/tasks` des d’una opció «Tasques».

   **Pista.** Al [capítol 3](tema3.MD#ajustem-el-layout) vam veure com es carrega `AppLayout.vue`. Seguiu els components que utilitza aquest layout i busqueu on es defineixen les opcions que ja apareixen al menú. Vegeu com es defineix l’opció «Tauler» a l’[ampliació sobre els layouts](ampliacio-layout.MD#canviem-el-nom-duna-opció-del-menú).
4. Ara que ja tenim la ruta del llistat, repreneu la [tasca del capítol 3](tema3.MD#tasques-pendents). Modifiqueu l’enllaç «Veure les teves tasques» de la pàgina d’inici perquè utilitzi la funció de ruta corresponent.

---

[Índex de la guia](README.MD) · [Capítol següent: Formularis per afegir tasques →](tema5.MD)
