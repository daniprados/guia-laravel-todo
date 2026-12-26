# Edició de tasques amb un modal

[← Capítol anterior: Relacions entre models amb Eloquent](tema7.MD) · [Índex de la guia](README.MD)

Afegirem un modal perquè l’usuari pugui corregir la descripció d’una tasca des del mateix llistat. Primer comprovarem com s’obre i es tanca. Després hi carregarem el text de la fila i connectarem el formulari amb Laravel. En acabar, podrem cancel·lar l’edició o desar el canvi i veure el text actualitzat al llistat.

Abans de preparar el modal, descriureu el cas d’ús «Editar una tasca». Indiqueu què ha de veure l’usuari quan obre una tasca i què espera que passi quan desa o cancel·la. Incloeu una descripció massa llarga i el cas en què la tasca pertany a un altre usuari. Definiu què comprovareu al modal i al llistat per donar l’edició per acabada.

## Obrirem i tancarem un modal senzill

Treballarem al component del llistat de tasques pendents. A `<script setup>`, afegirem els imports següents al costat dels que ja hi tenim. Són els components de diàleg que l’starter kit inclou al projecte i que estan basats en Reka UI.

Fitxer `resources/js/pages/tasks/index.vue`

```typescript
import {
    Dialog,
    DialogClose,
    DialogContent,
    DialogDescription,
    DialogTitle,
    DialogTrigger,
} from '@/components/ui/dialog';
```

Dins de `<template>`, just després de la taula i fora del `v-for`, afegirem aquest modal de prova.

Fitxer `resources/js/pages/tasks/index.vue`

```vue
<Dialog>
    <DialogTrigger as-child>
        <button type="button">Obre el modal</button>
    </DialogTrigger>

    <DialogContent>
        <DialogTitle>Edita la tasca</DialogTitle>
        <DialogDescription>
            Aquí podrem canviar la descripció de la tasca.
        </DialogDescription>

        <DialogClose as-child>
            <button type="button">Tanca</button>
        </DialogClose>
    </DialogContent>
</Dialog>
```

`Dialog` agrupa les peces i gestiona l’obertura. `DialogTrigger` obre el modal i `DialogClose` el tanca. Amb `as-child`, cada component aplica la seva acció al botó que hi hem posat a dins.

`DialogContent` conté el que veurem quan el modal sigui obert. El component de l’starter kit ja incorpora el fons enfosquit i una creu per tancar-lo. A dins hi posem el títol amb `DialogTitle` i el text explicatiu amb `DialogDescription`.

Obrirem el llistat i provarem els botons «Obre el modal» i «Tanca». Quan això funcioni, farem que el clic en una fila obri el mateix modal.

## Controlarem l’obertura des de Vue

El botó de prova sempre obre el mateix contingut. Quan cliquem una tasca, necessitarem preparar-ne les dades abans d’obrir el modal. Per poder decidir quan s’obre, guardarem el seu estat al component.

A `<script setup>`, afegirem l’import de `ref` i traurem `DialogTrigger` de la llista d’imports del modal.

Fitxer `resources/js/pages/tasks/index.vue`

```typescript
import { ref } from 'vue';
```

Després del formulari de creació, declararem `editOpen`. Començarà a `false` perquè el modal es mostri tancat.

Fitxer `resources/js/pages/tasks/index.vue`

```typescript
const editOpen = ref(false);
```

Al modal, substituirem l’etiqueta d’obertura `<Dialog>` per aquesta i traurem tot el bloc `<DialogTrigger>` amb el botó de prova.

Fitxer `resources/js/pages/tasks/index.vue`

```vue
<Dialog v-model:open="editOpen">
```

Al [tema 5](tema5.MD#afegim-el-camp-i-escoltem-lenviament) vam vincular el text d’un camp amb `v-model`. Aquí vinculem la propietat `open` del modal amb `v-model:open`. Quan assignem `true` a `editOpen.value` des de l’`<script setup>`, el modal s’obrirà. Quan el tanquem amb «Tanca» o amb la creu, el modal actualitzarà `editOpen` a `false`.

## Carregarem les dades de la fila seleccionada

Ja podem controlar quan s’obre el modal. Abans d’obrir-lo, desarem l’ID per saber quina tasca haurem d’actualitzar i copiarem el text al formulari d’edició. Farem servir el mateix `useForm()` d’Inertia que ja tenim importat per al formulari de creació.

A `<script setup>`, just després de `editOpen`, afegirem aquestes declaracions i la funció `openEdit()`.

Fitxer `resources/js/pages/tasks/index.vue`

```typescript
const idTask = ref(0);
const editForm = useForm({
    task: '',
});

function openEdit(id: number, task: string) {
    idTask.value = id;
    editForm.task = task;
    editOpen.value = true;
}
```

Dins del `v-for` de la taula, substituirem les cel·les de l’ID i de la descripció per aquestes. Totes dues passen a `openEdit()` les dades de la seva fila.

Fitxer `resources/js/pages/tasks/index.vue`

```vue
<td class="p-3" @click="openEdit(task.id, task.task)">
    {{ task.id }}
</td>
<td class="p-3" @click="openEdit(task.id, task.task)">
    {{ task.task }}
</td>
```

Ara, quan cliquem una d’aquestes cel·les, primer es copiaran l’ID i el text de la tasca i després s’obrirà el modal. Com que el modal és fora del `v-for`, el mateix formulari servirà per a totes les files.

## Afegirem el formulari al modal

Tenim la descripció a `editForm.task`. Ara la vincularem a l’`<input>` del modal amb `v-model`. Així podrem editar la còpia del text. Si cancel·lem i tornem a obrir la mateixa tasca, `openEdit()` tornarà a copiar-hi el text del llistat.

Substituirem el bloc `<DialogContent>` de prova pel següent.

Fitxer `resources/js/pages/tasks/index.vue`

```vue
<DialogContent>
    <DialogTitle>Edita la tasca</DialogTitle>
    <DialogDescription>
        Pots actualitzar la descripció de la tasca, màxim 255 caràcters.
    </DialogDescription>

    <form @submit.prevent="updateTask">
        <input id="edit-task" v-model="editForm.task" type="text" />

        <DialogClose as-child>
            <button type="button">Cancel·la</button>
        </DialogClose>

        <button type="submit" :disabled="editForm.processing">
            Desa
        </button>

        <p v-if="editForm.errors.task">
            {{ editForm.errors.task }}
        </p>
    </form>
</DialogContent>
```

«Cancel·la» tanca el modal i, com que és un botó de tipus `button`, no envia el formulari. «Desa» genera l’esdeveniment `submit`. Amb `@submit.prevent="updateTask"`, Vue cridarà la funció que afegirem ara.

## Enviarem els canvis amb Inertia

Com al formulari de creació, enviarem les dades amb l’objecte que conté el text. Aquí farem servir `editForm.put()` i inclourem l’ID de la tasca a l’adreça. Per exemple, si editem la tasca amb ID `12`, enviarem una petició `PUT /tasks/12`.

Afegirem `updateTask()` a `<script setup>`, després d’`openEdit()`.

Fitxer `resources/js/pages/tasks/index.vue`

```typescript
function updateTask() {
    editForm.put(`/tasks/${idTask.value}`, {
        onSuccess: () => {
            editOpen.value = false;
        },
        preserveScroll: true,
    });
}
```

Mentre esperem la resposta, `editForm.processing` desactivarà «Desa». Quan l’enviament tingui èxit, `onSuccess` tancarà el modal. Si falla la validació, el modal quedarà obert amb el text escrit i el missatge a `editForm.errors.task`.

## Registrarem la ruta d’actualització

El formulari ja indica quina petició ha d’enviar Inertia. Afegirem aquesta ruta al grup amb el middleware `auth`, just després de la ruta `POST` que fa servir el formulari de creació.

Fitxer `routes/web.php`

```php
Route::put('tasks/{task}', [TaskController::class, 'update'])->name('tasks.update');
```

Com al [tema 6](tema6.MD#rebrem-el-model-amb-route-model-binding), el paràmetre `{task}` farà que Laravel cerqui la tasca i la passi al controlador com un model `Task`.

## Validarem i desarem la descripció

Afegirem `update()` dins de `TaskController`. Primer comprovarem que la tasca pertany a l’usuari autenticat. Després aplicarem les mateixes regles de validació que al formulari de creació i desarem el text validat.

Fitxer `app/Http/Controllers/TaskController.php`

```php
public function update(Request $request, Task $task): RedirectResponse
{
    if ($task->user_id !== auth()->id()) {
        abort(403);
    }

    $validated = $request->validate([
        'task' => 'required|string|max:255',
    ]);

    $task->task = $validated['task'];
    $task->update();

    return to_route('tasks.index');
}
```

Quan s’hagi desat el canvi, Laravel redirigirà a la ruta del llistat. Inertia seguirà la redirecció i actualitzarà les dades de la pàgina que ja tenim oberta, mantenint la posició del llistat. [Redireccions d’Inertia](https://laravel.com/inertia/docs/redirects)

## Comprovació

Obrirem el modal clicant la descripció d’una tasca i comprovarem que el camp mostra el text de la fila. El modificarem i cancel·larem. Quan tornem a obrir el modal, veurem el text original. Després desarem un canvi vàlid i comprovarem que el modal es tanca i la fila mostra la descripció nova. Finalment, provarem de desar un text de més de 255 caràcters i comprovarem que el modal continua obert i mostra l’error.

Després haureu de provar el recorregut d’un usuari nou, des del registre fins a la creació, l’edició i el moviment de tasques entre els dos llistats. Comproveu l’ordre de les tasques i repetiu la prova amb un altre compte per verificar que cadascú només pot veure i modificar les seves tasques. Anoteu quins passos resulten poc clars o quins acabats falten.

---

[Índex de la guia](README.MD)
