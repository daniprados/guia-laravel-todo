# Ampliació: un gestor de tasques amb Vue

[Índex de la guia](README.MD)

Al [capítol 3](tema3.MD) hem vist com una ruta carrega una pàgina de Vue. Ho practicarem en una pàgina independent, `/tasks-vue`. Hi mostrarem dues tasques de prova i després afegirem els botons per crear tasques i treure-les de la llista. Laravel servirà la pàgina amb les dades inicials. A partir d’aquí, Vue gestionarà la llista al navegador.

## Creem la ruta i la pàgina buida

Dins del grup de rutes del `dashboard`, afegirem aquesta línia just a sota de la seva ruta. Quan obrim `/tasks-vue`, Inertia carregarà el component `TasksVue`.

Fitxer: `routes/web.php`

```php
Route::inertia('/tasks-vue', 'TasksVue');
```

Crearem el fitxer següent. El bloc `<script setup>` quedarà buit fins que hi afegim dades o funcions. Dins de `<template>`, deixarem un element `<main>` buit. Aquí hi anirà el contingut de la pàgina.

Fitxer: `resources/js/pages/TasksVue.vue`

```vue
<script setup lang="ts">
</script>

<template>
    <main></main>
</template>
```

Amb la sessió iniciada, obrirem `/tasks-vue`. De moment, la pàgina no mostrarà contingut propi.

## Maquetem la pàgina

Substituirem el bloc `<template>` per aquest. Hi posarem el títol, el camp de text, el botó «Afegir» i una llista amb una tasca escrita directament a l’HTML.

Fitxer: `resources/js/pages/TasksVue.vue`

```vue
<template>
    <main>
        <h1>Gestor de tasques</h1>

        <label for="new-task">Nova tasca</label>
        <input id="new-task" type="text" />
        <button type="button">Afegir</button>

        <ul>
            <li>Preparar la motxilla</li>
        </ul>
    </main>
</template>
```

Si ara escrivim al camp i cliquem «Afegir», la llista no canviarà. El botó encara no té cap acció associada.

## Rebem les tasques com a prop

Fins ara hem escrit la tasca dins del `<li>`. Ara farem que la pàgina rebi la llista des de Laravel mitjançant una *prop*, una dada que el component rep de fora. En aquest cas, Inertia passarà les tasques inicials al component. Substituirem la línia de la ruta per aquesta, que hi afegeix un tercer argument amb les dades de prova.

Fitxer: `routes/web.php`

```php
Route::inertia('/tasks-vue', 'TasksVue', [
    'tasks' => ['Preparar la motxilla', 'Revisar els apunts'],
]);
```

Dins de `<script setup>`, afegirem `defineProps()` per declarar quines dades espera el component. El nom `tasks` ha de coincidir amb la clau que hem posat a la ruta. El tipus `string[]` indica que esperem un array de textos. Guardarem les props a `props` per poder llegir `props.tasks`.

Fitxer: `resources/js/pages/TasksVue.vue`

```typescript
const props = defineProps<{
    tasks: string[];
}>();
```

## Mostrem una fila per a cada tasca

Substituirem el bloc `<ul>` de la plantilla. Amb `v-for`, Vue repetirà el `<li>` per cada element de `props.tasks`. A cada repetició, `task` serà el text de la tasca i `index`, la seva posició a l’array. En aquesta llista senzilla fem servir la posició com a `key`. Amb `{{ task }}` mostrem el text dins de la fila.

Fitxer: `resources/js/pages/TasksVue.vue`

```vue
<ul>
    <li v-for="(task, index) in props.tasks" :key="index">
        {{ task }}
    </li>
</ul>
```

Quan recarreguem la pàgina, veurem les dues tasques que hem escrit a la ruta. [Documentació de Vue sobre les props](https://vuejs.org/guide/components/props.html).

## Fem reactiu el text del camp

La llista ja mostra les dues tasques. Per afegir-n’hi una altra, primer cal que el component pugui llegir el text que escrivim al camp.

La **reactivitat** és el mecanisme amb què Vue manté la pantalla al dia quan canvien les dades que s’hi mostren. Quan Vue mostra el component, registra quines dades reactives fa servir la plantilla. Si alguna canvia, Vue actualitza la part de la pantalla que en depèn.

Començarem pel text del camp. `ref('')` crea una referència reactiva que guarda una cadena buida. Dins de `<script setup>`, llegirem o canviarem aquest text amb `newTask.value`. Dins de `<template>`, escriurem `newTask` perquè Vue hi accedeix automàticament al valor.

Afegirem l’import al començament de `<script setup>` i la declaració de `newTask` a sota de `defineProps()`.

Fitxer: `resources/js/pages/TasksVue.vue`

```typescript
import { ref } from 'vue';
```

Fitxer: `resources/js/pages/TasksVue.vue`

```typescript
const newTask = ref('');
```

Substituirem la línia de l’`<input>` per aquesta.

Fitxer: `resources/js/pages/TasksVue.vue`

```vue
<input id="new-task" v-model="newTask" type="text" />
```

`v-model` vincula el camp amb `newTask` en tots dos sentits. Quan hi escrivim «Comprar pa», `v-model` desa aquest text a `newTask.value`. Quan el codi assigni `''` a `newTask.value`, Vue detectarà el canvi i el camp es buidarà. Veurem aquest segon sentit en clicar «Afegir».

[Documentació sobre reactivitat](https://vuejs.org/guide/essentials/reactivity-fundamentals.html) i [camps amb `v-model`](https://vuejs.org/guide/essentials/forms.html).

## Afegim una tasca en clicar el botó

Les props són dades d’entrada. Per poder editar la llista des del component, en farem una còpia pròpia amb `[...props.tasks]` (la sintaxi de propagació, o *spread*, `...` desplega els elements de `props.tasks` dins d’un array nou). La posarem dins d’un `ref` perquè Vue actualitzi la llista quan en canviïn els elements.

A sota de `newTask`, afegirem la llista local i la funció `addTask()`. `push()` afegeix el text al final de l’array. Tot seguit, tornem a deixar el camp buit.

Fitxer: `resources/js/pages/TasksVue.vue`

```typescript
const tasks = ref([...props.tasks]);

function addTask() {
    tasks.value.push(newTask.value);
    newTask.value = '';
}
```

Un esdeveniment és una acció que el navegador ens comunica, com ara un clic. En Vue, `@click="addTask"` indica que cridarem la funció `addTask` quan es faci clic al botó. Substituirem el botó «Afegir» per aquest.

Fitxer: `resources/js/pages/TasksVue.vue`

```vue
<button type="button" @click="addTask">Afegir</button>
```

Finalment, canviarem la línia del `v-for` perquè llegeixi la llista local `tasks`. Fins ara llegia `props.tasks`, la llista inicial. Amb aquest canvi, la llista que mostrem és la mateixa que modifiquem amb `push()`.

Fitxer: `resources/js/pages/TasksVue.vue`

```vue
<li v-for="(task, index) in tasks" :key="index">
```

Quan cliquem «Afegir», l’esdeveniment executarà `addTask()`. La funció modificarà dues dades reactives. `push()` afegirà un element a `tasks` i Vue mostrarà una fila nova. L’assignació a `newTask.value` buidarà el text i Vue actualitzarà el camp vinculat amb `v-model`.

[Documentació de Vue sobre esdeveniments](https://vuejs.org/guide/essentials/event-handling.html).

## Marquem una tasca com a feta

En aquesta pràctica, marcar una tasca com a feta vol dir treure-la de la llista local. Afegirem aquesta funció dins de `<script setup>`, a sota de `addTask()`. `splice(index, 1)` elimina un element de l’array, començant a la posició `index`.

Fitxer: `resources/js/pages/TasksVue.vue`

```typescript
function completeTask(index: number) {
    tasks.value.splice(index, 1);
}
```

Dins del `<li>`, després de `{{ task }}`, afegirem un botó. En clicar-lo, `@click` cridarà `completeTask(index)` amb la posició de la tasca d’aquella fila. En eliminar l’element de l’array, Vue traurà la tasca de la llista.

Fitxer: `resources/js/pages/TasksVue.vue`

```vue
<button type="button" @click="completeTask(index)">
    Marcar com a feta
</button>
```

## Component complet

Fitxer: `resources/js/pages/TasksVue.vue`

```vue
<script setup lang="ts">
import { ref } from 'vue';

const props = defineProps<{
    tasks: string[];
}>();

const newTask = ref('');
const tasks = ref([...props.tasks]);

function addTask() {
    tasks.value.push(newTask.value);
    newTask.value = '';
}

function completeTask(index: number) {
    tasks.value.splice(index, 1);
}
</script>

<template>
    <main>
        <h1>Gestor de tasques</h1>

        <label for="new-task">Nova tasca</label>
        <input id="new-task" v-model="newTask" type="text" />
        <button type="button" @click="addTask">Afegir</button>

        <ul>
            <li v-for="(task, index) in tasks" :key="index">
                {{ task }}
                <button type="button" @click="completeTask(index)">
                    Marcar com a feta
                </button>
            </li>
        </ul>
    </main>
</template>
```

A `/tasks-vue`, afegirem una tasca i en marcarem una altra com a feta. Si recarreguem la pàgina, tornarem a veure només les dues tasques inicials, perquè la còpia local es torna a crear a partir de la prop.

## Exercici

1. Afegiu un llistat de tasques fetes sota el de tasques pendents.
2. Quan cliqueu «Marcar com a feta», feu que la tasca desaparegui del llistat de pendents i aparegui al de fetes.
3. Afegiu un botó «Tornar a marcar com a pendent» al costat de cada tasca feta.
4. Quan cliqueu aquest botó, feu que la tasca desaparegui del llistat de fetes i torni al de pendents.

---

[Torneu a les tasques pendents del capítol 3](tema3.MD#tasques-pendents) · [Índex de la guia](README.MD)
