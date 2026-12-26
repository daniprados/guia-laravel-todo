# Marcar tasques com a fetes

[← Capítol anterior: Formularis per afegir tasques](tema5.MD) · [Índex de la guia](README.MD)

Afegirem un botó per treure una tasca del llistat de pendents quan l’usuari l’acabi. Al controlador, comprovarem qui n’és el propietari i actualitzarem `done` per conservar la tasca amb el nou estat. Per completar el canvi d’estat en tots dos sentits, haureu de crear el llistat de fetes i permetre que l’usuari torni a marcar una tasca pròpia com a pendent.

Abans d’afegir el botó, descriureu els casos d’ús «Marcar una tasca com a feta» i «Tornar a marcar una tasca com a pendent». Indiqueu des de quin llistat comença cada acció i on ha d’aparèixer la tasca després. Incloeu el cas en què la tasca pertany a un altre usuari. Definiu què comprovareu als dos llistats per donar els canvis d’estat per acabats.

## Afegirem un botó a cada fila

Al `<template>` del llistat, `v-for="task in tasks"` crea una fila per a cada tasca. Dins de cada fila, `task` és la tasca que s’hi mostra i `task.id` n’és l’identificador.

Dins del `<template>`, substituirem la cel·la «Estat» per una cel·la amb el botó. Amb `v-if="!task.done"`, Vue només el mostrarà si la tasca està pendent. Amb `@click="completeTask(task.id)"`, li indicarem quina funció ha de cridar i li passarem l’identificador de la tasca de la fila.

El botó mostrarà el text «✓ Feta». El símbol `✓` forma part del text.

Fitxer `resources/js/pages/tasks/index.vue`

```vue
<td class="p-3">
    <button
        v-if="!task.done"
        type="button"
        @click="completeTask(task.id)"
        class="rounded-lg border border-green-600/30 bg-green-500/10 px-3 py-1.5 text-sm font-medium text-green-700 transition-colors hover:bg-green-500/20 dark:text-green-400"
    >
        ✓ Feta
    </button>
</td>
```

## Enviarem la petició amb Inertia

Ara crearem la funció que crida el botó. Al [capítol anterior](tema5.MD#afegim-la-funció-submit) fèiem servir `form.post('/tasks')` per enviar la descripció d’una tasca nova. Per marcar una tasca com a feta, posarem el seu identificador a l’adreça de la petició. Per això, al bloc `<script setup>` afegirem un segon `useForm()` sense camps, aprofitant l’import que ja tenim.

Fitxer `resources/js/pages/tasks/index.vue`

```ts
const formDone = useForm();
```

Al mateix bloc afegirem `completeTask()`. Quan premem el botó de la tasca `7`, Vue cridarà `completeTask(7)`. El paràmetre `index` rebrà el valor `7` i `'/tasks/' + index` construirà l’adreça `/tasks/7`. Inertia hi enviarà una petició `DELETE`. Amb `preserveScroll: true`, mantindrem la posició del llistat quan hi tornem.

Fitxer `resources/js/pages/tasks/index.vue`

```ts
function completeTask(index: number) {
    formDone.delete('/tasks/' + index,{
        preserveScroll: true,
    });
}
```

## Cercarem la tasca al controlador

El botó ja indica a Inertia quina petició ha d’enviar. Perquè Laravel la pugui atendre, afegirem una ruta `DELETE` al grup amb el middleware `auth`. El segment `{id}` recollirà l’identificador que hem posat a l’adreça.

Fitxer `routes/web.php`

```php
Route::delete('tasks/{id}', [TaskController::class, 'delete'])->name('tasks.delete');
```

Quan arribi la petició `DELETE /tasks/7`, Laravel cridarà `delete(int $id)` amb el valor `7`. Afegirem el mètode `delete()` al controlador i farem servir `Task::findOrFail($id)` per cercar la tasca. Si no existeix, Laravel retornarà un `404`. Si existeix, posarem `done` a `true`, desarem el canvi i tornarem al llistat. En aquest exercici, `DELETE` vol dir «treure la tasca del llistat actual». La fila es mantindrà a la base de dades amb `done` a `true`. Així deixarà d’aparèixer a les pendents i apareixerà al llistat de fetes quan el creeu.

Fitxer `app/Http/Controllers/TaskController.php`

```php
public function delete(int $id) : RedirectResponse
{
    $task = Task::findOrFail($id);
    $task->done = true;
    $task->update();
    return to_route('tasks.index');
}
```

## Rebrem el model amb route model binding

Amb la primera versió, Laravel passa l’identificador al controlador i `findOrFail()` fa la cerca. Ara delegarem aquesta cerca a Laravel perquè el mètode rebi directament un model `Task`. Aquest mecanisme s’anomena *route model binding*.

Primer, canviarem el nom del paràmetre de la ruta de `{id}` a `{task}`. La petició que envia Vue continuarà sent `DELETE /tasks/7`.

Fitxer `routes/web.php`

```php
Route::delete('tasks/{task}', [TaskController::class, 'delete'])->name('tasks.delete');
```

Al controlador, substituirem `int $id` per `Task $task`. Quan arribi la petició, Laravel farà aquests passos abans d’executar el mètode.

1. Llegirà el valor `7` del segment `{task}` de la ruta.
2. Associarà `{task}` amb el paràmetre `$task` del mètode perquè tenen el mateix nom. El tipus `Task` li indicarà quin model ha de cercar.
3. Cercarà la tasca per la seva clau primària, que en aquest cas és `id`. Si la troba, passarà el model a `delete()`. Si no la troba, retornarà un `404` abans d’executar el mètode.

Quan comenci `delete()`, ja podrem accedir a `$task->done`. Traurem la crida a `findOrFail()` i mantindrem l’actualització i el retorn al llistat.

Fitxer `app/Http/Controllers/TaskController.php`

```php
public function delete(Task $task) : RedirectResponse
{
    $task->done = true;
    $task->update();
    return to_route('tasks.index');
}
```

## Comprovarem si l’usuari pot marcar la tasca com a feta

Amb el *route model binding*, el controlador ja rep la tasca que s’ha demanat. Ara falta comprovar si l’usuari autenticat té permís per modificar-la.

Abans de canviar l’estat, compararem el propietari de la tasca (`$task->user_id`) amb l’usuari autenticat (`auth()->id()`). Si els identificadors són diferents, `abort(403)` aturarà la petició. Substituirem el mètode `delete()` per aquesta versió.

Fitxer `app/Http/Controllers/TaskController.php`

```php
public function delete(Task $task) : RedirectResponse
{
    if($task->user_id !== auth()->id()){
        abort(403);
    }
    $task->done = true;
    $task->update();
    return to_route('tasks.index');
}
```

Laravel també ofereix *gates* i *policies* per organitzar les comprovacions de permisos. Podeu consultar la [documentació d’autorització de Laravel](https://laravel.com/docs/authorization).

## Tasques pendents

1. Creeu un controlador que llisti només les tasques fetes (CompletedTaskController) de l’usuari autenticat, de la més antiga a la més recent.
2. Afegiu-hi l’acció `delete` per tornar a marcar una tasca com a pendent posant el camp `done` a `0`. Comproveu que l’usuari només pot tornar a marcar com a pendents les seves pròpies tasques.
3. Afegiu una entrada al menú per consultar les tasques fetes.

---

[Índex de la guia](README.MD) · [Capítol següent: Relacions entre models amb Eloquent →](tema7.MD)
