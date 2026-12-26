# Formularis per afegir tasques

[← Capítol anterior: Llistat de tasques](tema4.MD) · [Índex de la guia](README.MD)

Afegirem un formulari al llistat perquè l’usuari hi pugui crear tasques. Això ens permetrà seguir el recorregut de les dades des del camp de Vue fins a Laravel. En acabar, una descripció vàlida quedarà desada i apareixerà al llistat. Si hi ha un error, es podrà corregir al mateix formulari. També haureu de fer que l’usuari arribi al llistat quan iniciï sessió.

Abans de preparar el formulari, descriureu el cas d’ús «Afegir una tasca». Indiqueu qui la pot crear i quin resultat espera veure al llistat. Incloeu el camp buit i les descripcions de 255 i 256 caràcters. Definiu què haureu d’observar al formulari i al llistat per donar la funcionalitat per acabada.

## Preparem el formulari

Al component del llistat, `tasks` conté les tasques que rebem de Laravel. Per preparar les dades de la nova tasca abans d’enviar-les, farem servir la funció `useForm()` d’Inertia. A `<script setup>`, substituirem l’import de `Head` pel següent.

Fitxer `resources/js/pages/tasks/index.vue`

```typescript
import { Head, useForm } from '@inertiajs/vue3';
```

Després de `defineOptions()`, afegirem la declaració de `form`.

Fitxer `resources/js/pages/tasks/index.vue`

```typescript
const form = useForm({
    task: '',
});
```

`useForm()` és una funció d’Inertia. Li passarem un objecte amb els camps que volem enviar i el valor inicial de cadascun. En aquest cas només tenim `task`, que comença amb una cadena buida. Guardarem el resultat a la variable `form`.

A partir d’aquí, farem servir `form` per llegir i modificar les dades i per gestionar-ne l’enviament.

| Expressió | Què hi trobarem o què farà |
| --- | --- |
| `form.task` | El text que enviarem a Laravel amb el nom `task`. |
| `form.processing` | Un booleà que indica si hi ha una petició en curs. |
| `form.errors.task` | El missatge de validació del camp `task`, si Laravel n’ha retornat un. |
| `form.post()` | El mètode que envia els camps del formulari amb una petició `POST`. |
| `form.reset()` | El mètode que recupera els valors inicials dels camps. |

`task` és l’únic camp de dades que hem declarat a `useForm()`. Inertia afegeix `processing`, `errors` i els mètodes per gestionar el formulari des de Vue.

## Afegim el camp i escoltem l’enviament

Ara afegirem l’element HTML `<form>`, que agruparà el camp de text i el botó d’enviament. Vincularem el camp amb `form.task` mitjançant `v-model`. Posarem aquest bloc a `<template>`, just abans del títol «Llistat de tasques».

Fitxer `resources/js/pages/tasks/index.vue`

```vue
<h2 class="text-xl font-semibold">Nova tasca</h2>

<div class="rounded-xl border border-sidebar-border p-3">

    <form @submit.prevent="submit" class="flex flex-col gap-2">

        <label for="task" class="font-medium">
            Descripció de la tasca
        </label>

        <div class="flex flex-col gap-3 sm:flex-row">

            <input
                id="task"
                v-model="form.task"
                type="text"
                placeholder="Escriu una nova tasca..."
                class="flex-1 rounded-lg border border-sidebar-border bg-background px-3 py-2"
            />

            <button
                type="submit"
                :disabled="form.processing"
                class="rounded-lg bg-primary px-4 py-2 text-primary-foreground disabled:opacity-50"
            >
                Afegir tasca
            </button>

        </div>

    </form>

</div>
```

Amb `v-model="form.task"`, Vue mantindrà sincronitzats el valor de l’`<input>` i la propietat `form.task`. Quan es mostri el formulari per primer cop, el camp estarà buit perquè aquest és el valor que hem passat a `useForm()`. Si hi escrivim «Comprar pa», `form.task` passarà a valer `'Comprar pa'` mentre teclegem. Quan el codi canviï `form.task`, Vue actualitzarà el text del camp.

L’atribut `id="task"` permet que l’etiqueta `<label for="task">` quedi associada a l’`<input>`. El nom `task` amb què enviarem la descripció prové de la clau que hem declarat a `useForm()`.

Quan cliquem «Afegir tasca» o premem Retorn dins del camp, l’element `<form>` generarà l’esdeveniment `submit`. A `@submit.prevent="submit"` hi intervenen tres peces.

- `@submit` escolta l’esdeveniment del formulari.
- `.prevent` evita que el navegador enviï el formulari pel seu compte.
- El `submit` entre cometes indica a Vue quina funció ha de cridar dins de `<script setup>`.

D’aquesta manera, tant el clic al botó com la tecla Retorn passaran per la mateixa funció. Dins d’aquesta funció decidirem on s’envien les dades.

Al llistat, el títol passarà de `h1` a `h2`. Dins de `<tbody>`, afegirem una fila amb `v-if="tasks.length === 0"` per mostrar «No hi ha cap tasca» quan el llistat sigui buit. A les files de les tasques, `last:border-b-0` traurà la vora inferior de l’última fila. Veurem aquests canvis al component complet.

## Afegim la funció `submit()`

El formulari ja indica que Vue ha de cridar `submit()` quan l’enviem. Ens falta definir què farà aquesta funció. L’afegirem a `<script setup>`, després de la declaració de `form`.

Fitxer `resources/js/pages/tasks/index.vue`

```typescript
function submit() {
    form.post('/tasks', {
        onSuccess: () => form.reset(),
        preserveScroll: true,
    });
}
```

Quan Vue cridi `submit()`, `form.post('/tasks', ...)` agafarà el valor que tingui `form.task` en aquell moment i l’enviarà a `POST /tasks`. Si hi hem escrit «Comprar pa», Laravel rebrà un camp `task` amb aquest text. Més endavant, connectarem aquesta adreça amb el mètode `store()` del controlador.

Mentre esperem la resposta, Inertia posarà `form.processing` a `true`. Com que el botó té `:disabled="form.processing"`, Vue el desactivarà durant l’enviament i el tornarà a activar quan acabi.

El segon argument de `form.post()` conté les opcions de l’enviament. Amb `onSuccess`, indiquem què farem quan Laravel accepti la tasca. Cridarem `form.reset()`, que tornarà `form.task` a `''`. Com que l’`<input>` hi està vinculat amb `v-model`, el camp quedarà buit. L’opció `preserveScroll` mantindrà la posició de desplaçament quan es mostri el llistat actualitzat.

### Component complet

Fitxer `resources/js/pages/tasks/index.vue`

```vue
<script setup lang="ts">
import { Head, useForm } from '@inertiajs/vue3';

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

const form = useForm({
    task: '',
});

function submit() {
    form.post('/tasks', {
        onSuccess: () => form.reset(),
        preserveScroll: true,
    });
}

defineProps<{
    tasks: {
        id: number;
        task: string;
        done: boolean;
        user_id: number;
    }[];
}>();
</script>

<template>
    <Head title="Tasques" />

    <div class="flex h-full flex-1 flex-col gap-4 overflow-x-auto rounded-xl p-4">

        <h2 class="text-xl font-semibold">Nova tasca</h2>

        <div class="rounded-xl border border-sidebar-border p-3">

            <form @submit.prevent="submit" class="flex flex-col gap-2">

                <label for="task" class="font-medium">
                    Descripció de la tasca
                </label>

                <div class="flex flex-col gap-3 sm:flex-row">

                    <input
                        id="task"
                        v-model="form.task"
                        type="text"
                        placeholder="Escriu una nova tasca..."
                        class="flex-1 rounded-lg border border-sidebar-border bg-background px-3 py-2"
                    />

                    <button
                        type="submit"
                        :disabled="form.processing"
                        class="rounded-lg bg-primary px-4 py-2 text-primary-foreground disabled:opacity-50"
                    >
                        Afegir tasca
                    </button>

                </div>

            </form>

        </div>

        <h2 class="text-xl font-semibold">Llistat de tasques</h2>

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
                        class="border-b last:border-b-0"
                    >
                        <td class="p-3">{{ task.id }}</td>
                        <td class="p-3">{{ task.task }}</td>
                        <td class="p-3">
                            {{ task.done ? 'Completada' : 'Pendent' }}
                        </td>
                    </tr>

                    <tr v-if="tasks.length === 0">
                        <td colspan="3" class="p-3 text-center text-muted-foreground">
                            No hi ha cap tasca.
                        </td>
                    </tr>
                </tbody>

            </table>

        </div>

    </div>
</template>
```

## Rebem i desem les dades a Laravel

El formulari enviarà la descripció amb un `POST` a `/tasks`. Al capítol anterior, `TaskController` ja tenia el mètode `index()` per mostrar el llistat. Ara hi afegirem `store()` per rebre les dades del formulari i desar la tasca.

Afegirem els imports de `Request` i `RedirectResponse` al costat de les altres declaracions `use` del controlador.

Fitxer `app/Http/Controllers/TaskController.php`

```php
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
```

Dins de `store()`, farem servir `$request` per llegir el camp `task` que ha enviat el formulari. Associarem la tasca a l’usuari autenticat i la desarem. Després, `to_route('tasks.index')` ens tornarà al llistat.

Fitxer `app/Http/Controllers/TaskController.php`

```php
public function store(Request $request) : RedirectResponse
{
    $task = $request->get("task");

    $taskModel = new Task;
    $taskModel->task = $task;
    $taskModel->user_id = auth()->id();
    $taskModel->save();

    return to_route('tasks.index');
}
```

### Afegim la ruta `POST`

Ja tenim `store()`, però encara ens falta indicar a Laravel quan l’ha de cridar. La ruta `GET /tasks` executa `index()` per mostrar el llistat. Just a sota, dins del mateix grup amb el middleware `auth`, afegirem la ruta `POST /tasks` perquè la petició del formulari executi `store()`.

Fitxer `routes/web.php`

```php
Route::middleware(['auth'])->group(function () {
    Route::inertia('dashboard', 'Dashboard')->name('dashboard');
    Route::get('tasks', [TaskController::class, 'index'])->name('tasks.index');
    Route::post('tasks', [TaskController::class, 'store'])->name('tasks.store');
});
```

## Validem les dades a Laravel

Amb la ruta i el controlador connectats, ja podem enviar una descripció i desar-la. Ara mateix, però, `store()` agafa el valor de `task` tal com arriba. Què passa si cliquem «Afegir tasca» amb el camp buit o hi escrivim més de 255 caràcters? Cal que Laravel comprovi la descripció abans de desar-la.

Ho farem amb `$request->validate()`. Per al camp `task`, `required` exigeix un valor, `string` comprova que sigui un text i `max:255` en limita la llargada. Si compleix les tres regles, tindrem el valor validat a `$validated['task']`.

Fitxer `app/Http/Controllers/TaskController.php`

```php
$validated = $request->validate([
    'task' => 'required|string|max:255',
]);
```

Substituirem el mètode `store()` perquè primer validi la petició i després desi el valor de `$validated['task']`.

Fitxer `app/Http/Controllers/TaskController.php`

```php
public function store(Request $request) : RedirectResponse
{
    $validated = $request->validate([
        'task' => 'required|string|max:255',
    ]);

    $taskModel = new Task;
    $taskModel->task = $validated['task'];
    $taskModel->user_id = auth()->id();
    $taskModel->save();

    return to_route('tasks.index');
}
```

### Mostrem els errors de validació

Si una descripció incompleix alguna regla, Laravel aturarà `store()` abans de desar-la i ens tornarà al formulari amb l’error. En aquest cas, Inertia conserva el valor de `form.task` i posa el missatge a `form.errors.task`. La funció `onSuccess` només s’executa quan l’enviament té èxit, de manera que podrem corregir el text que ja havíem escrit.

Dins del `<form>`, afegirem aquest paràgraf just després del bloc que conté el camp i el botó.

Fitxer `resources/js/pages/tasks/index.vue`

```vue
<p v-if="form.errors.task" class="text-sm text-red-500">
    {{ form.errors.task }}
</p>
```

Amb `v-if="form.errors.task"`, Vue només mostrarà el paràgraf si hi ha un missatge. `{{ form.errors.task }}` n’escriurà el text sota el camp.

[Formularis d’Inertia](https://laravel.com/inertia/docs/forms) · [Errors de validació amb Inertia](https://laravel.com/inertia/docs/validation) · [Esdeveniments de Vue](https://vuejs.org/guide/essentials/event-handling.html)

## Comprovació

Enviarem una descripció de més de 255 caràcters. Comprovarem que el text continua al camp, que el missatge d’error apareix a sota i que el llistat conserva les mateixes tasques.

## Tasques pendents

Feu que l’aplicació us porti al llistat de tasques després d’iniciar sessió. Per comprovar-ho, tanqueu la sessió i feu servir l’enllaç «Iniciar sessió» que vau afegir al [peu de la pàgina d’inici](tema3.MD#afegim-els-enllaços-al-peu).

**Pista.** Busqueu a la configuració de Fortify com es defineix la destinació després d’iniciar sessió.

---

[Índex de la guia](README.MD) · [Capítol següent: Marcar tasques com a fetes →](tema6.MD)
