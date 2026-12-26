# Rutes, controladors i vistes

[← Capítol anterior: Preparació de les dades](tema2.MD) · [Índex de la guia](README.MD)

Abans de consultar les tasques de prova, seguirem el recorregut d’una petició des de la ruta fins al component de Vue. Personalitzarem la pàgina d’inici i farem servir un controlador per mostrar «Qui som». A partir d’aquest exemple, haureu de crear «Avís legal». L’accés al llistat quedarà pendent fins que en definim la ruta al [capítol 4](tema4.MD).

## Les rutes de Laravel

Una ruta indica com respondrà Laravel quan rebi una petició. Podem associar-la directament a una pàgina de Vue amb `Route::inertia()` si la pàgina no necessita cap consulta ni cap càlcul al servidor. Quan cal preparar dades, podem delegar aquesta feina a un mètode d’un controlador. També farem servir un controlador per practicar aquest recorregut amb la pàgina «Qui som».

Al fitxer de rutes de l’starter kit, `/` mostra la pàgina `Welcome` i té el nom `home`. La ruta del `dashboard` és dins del grup amb els middleware `auth` i `verified`.

Fitxer: `routes/web.php`

```php
<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\TaskController;

Route::inertia('/', 'Welcome')->name('home');

Route::middleware(['auth', 'verified'])->group(function () {
    Route::inertia('dashboard', 'Dashboard')->name('dashboard');
});

require __DIR__.'/settings.php';
```

Podeu ampliar aquesta informació amb la [documentació de rutes de Laravel](https://laravel.com/docs/routing) i la [documentació de rutes d’Inertia](https://laravel.com/inertia/docs/routing).

Per a aquesta pràctica, deixarem la verificació del correu fora del flux d’accés a l’aplicació. Així podrem entrar amb el compte de prova del seeder i amb els comptes que registrem localment sense preparar l’enviament de correus. Al fitxer `routes/web.php`, traurem `'verified'` del grup del `dashboard` i hi mantindrem `'auth'` perquè calgui iniciar sessió.

## Personalitzem la pàgina d’inici

### Estructura d’un component Vue

Un component és una peça de la interfície. Pot ser tan petit com un enllaç o tan gran com una pàgina sencera. La pàgina d’inici és un component que, al seu torn, en fa servir d’altres, com `Head` i `Link`.

En un fitxer `.vue` podem reunir el codi, la plantilla i els estils del component. Vue anomena aquest format *Single-File Component* (SFC).

- **`<script setup lang="ts">`** conté els imports i el codi del component. `lang="ts"` indica que hi escriurem TypeScript. Amb `setup`, la plantilla pot fer servir directament els components, les variables i les funcions que importem o declarem al nivell principal del bloc. Per exemple, importarem `Link` i `register` al bloc de codi i els farem servir a la plantilla.
- **`<template>`** descriu què mostrarà el component. Hi podem combinar etiquetes HTML, com `<main>` i `<h1>`, amb altres components de Vue, com `<Link>`. També hi podem fer servir expressions per calcular el valor d’un atribut.
- **`<style>`** és un bloc opcional per escriure CSS. En aquest exemple donarem estil a la pàgina amb classes de Tailwind dins dels atributs `class` de la plantilla.

Podeu ampliar aquesta informació amb la [documentació de Vue sobre els fitxers `.vue`](https://vuejs.org/api/sfc-spec.html) i [la sintaxi de `<script setup>`](https://vuejs.org/api/sfc-script-setup.html).

### Actualitzem el component d’entrada

La ruta `/` ja mostra `Welcome`. Modificarem aquest component per donar accés al llistat de tasques i al registre.

Fitxer: `resources/js/pages/Welcome.vue`

```vue
<script setup lang="ts">
import { Head, Link } from '@inertiajs/vue3';
import { register } from '@/routes';
</script>

<template>
    <Head title="Gestor de tasques" />

    <main class="flex min-h-screen flex-col items-center justify-center gap-6 bg-background text-foreground">

        <h1 class="text-4xl font-bold">
            Gestor de tasques
        </h1>

        <p class="text-muted-foreground">
            Organitza i gestiona les teves tasques.
        </p>

        <div class="flex gap-4">
            <Link
                href="/tasks"
                class="rounded-lg bg-primary px-6 py-3 text-primary-foreground hover:opacity-90"
            >
                Veure les teves tasques
            </Link>

            <Link
                :href="register()"
                class="rounded-lg border border-border px-6 py-3 hover:bg-muted"
            >
                Donar-se d'alta
            </Link>
        </div>

    </main>
</template>
```

`Head` estableix el títol de la pestanya. `Link` permet navegar entre pàgines de l’aplicació sense recarregar el document sencer. El text entre `<Link>` i `</Link>` és el que veurem a la pàgina. [Documentació del component Link d’Inertia](https://laravel.com/inertia/docs/links).

Els dos enllaços ens permeten veure com passem un valor a un component. Aquest valor d’entrada s’anomena *prop*. Amb `href="/tasks"` passem un text literal a la prop `href`. Amb `:href="register()"`, els dos punts indiquen a Vue que ha d’avaluar l’expressió i passar-ne el resultat. Així, la destinació del segon enllaç és la que retorna la funció `register()`. [Documentació de Vue sobre la sintaxi de les plantilles](https://vuejs.org/guide/essentials/template-syntax.html).

L’enllaç «Veure les teves tasques» apunta a `/tasks`. Funcionarà quan hi afegim la ruta i la pàgina al [capítol 4](tema4.MD).

### Afegim els enllaços al peu

Per afegir l’enllaç «Iniciar sessió», substituirem l’import de `register` per aquest.

Fitxer: `resources/js/pages/Welcome.vue`

```typescript
import { login, register } from '@/routes';
```

Just abans de tancar `</main>`, afegirem el peu amb els tres enllaços.

Fitxer: `resources/js/pages/Welcome.vue`

```vue
<footer class="absolute bottom-0 flex gap-4 p-4 text-sm text-muted-foreground">
    <Link :href="login()" class="hover:underline">
        Iniciar sessió
    </Link>

    <span>·</span>

    <Link href="/about" class="hover:underline">
        Qui som
    </Link>

    <span>·</span>

    <Link href="/legal" class="hover:underline">
        Avís legal
    </Link>
</footer>
```

Amb la sessió tancada, «Iniciar sessió» ens portarà al formulari d’accés. Què passarà si cliquem «Qui som» o «Avís legal» abans de definir-ne les rutes?

## Creem la pàgina «Qui som»

### Creem el controlador

Començarem per l’enllaç «Qui som». Crearem el controlador que indicarà quina pàgina s’ha de mostrar quan visitem `/about`. Des de l’arrel del projecte Laravel, executarem aquesta ordre d’Artisan.

```bash
sail artisan make:controller PublicController
```

Artisan crearà l’estructura inicial del controlador.

Fitxer: `app/Http/Controllers/PublicController.php`

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class PublicController extends Controller
{

}
```

A sota del `namespace`, al costat dels altres imports, afegirem `Inertia` per indicar quina pàgina volem mostrar i `Response` per declarar el tipus de retorn del mètode.

Fitxer: `app/Http/Controllers/PublicController.php`

```php
use Inertia\Inertia;
use Inertia\Response;
```

A dins de la classe, afegirem el mètode `quiSom()`. Amb `Inertia::render()`, indicarem que el mètode ha de retornar la pàgina `quisom`.

Fitxer: `app/Http/Controllers/PublicController.php`

```php
public function quiSom() : Response
{
    return Inertia::render("quisom");
}
```

### Creem el component Vue

Crearem el component `quisom` amb el text de presentació, un enllaç per tornar a l’inici i els dos enllaços del peu.

Fitxer: `resources/js/pages/quisom.vue`

```vue
<script setup lang="ts">
import { Head, Link } from '@inertiajs/vue3';
</script>

<template>

    <Head title="Qui som" />

    <main class="flex min-h-screen flex-col items-center justify-center gap-6 bg-background p-6 text-foreground">

        <h1 class="text-4xl font-bold">
            Qui som?
        </h1>

        <p class="max-w-xl text-center leading-relaxed text-muted-foreground">
            Som alumnes de DAW. De Laravel encara en sabem més aviat poc,
            però ens hi posem amb entusiasme. Fem servir PHP i Laravel,
            Vue, Inertia i Tailwind, intentem no destrossar el repositori
            amb Git-flow i confiem que Docker ho aguanti tot. Estem
            encantats d'aprendre qualsevol tecnologia que ens proposin
            a classe. I si alguna cosa peta, evidentment, és culpa de Vite.
        </p>


        <Link href="/" class="rounded-lg bg-primary px-6 py-3 text-primary-foreground hover:opacity-90">
            Tornar a l'inici
        </Link>

        <footer class="absolute bottom-0 flex gap-4 p-4 text-sm text-muted-foreground">
            <Link href="/about" class="hover:underline">
                Qui som
            </Link>

            <span>·</span>

            <Link href="/legal" class="hover:underline">
                Avís legal
            </Link>
        </footer>

    </main>
</template>
```

### Afegim la ruta

Ja tenim el component i el mètode que el retorna. Per connectar l’enllaç del peu amb `quiSom()`, al començament del fitxer de rutes afegirem l’import de `PublicController` al costat dels altres `use`.

Fitxer: `routes/web.php`

```php
use App\Http\Controllers\PublicController;
```

Afegirem una ruta pública de tipus GET fora del grup de middleware. Quan visitem `/about`, Laravel cridarà `quiSom()`. Amb `name('about')` donarem un nom a la ruta.

Fitxer: `routes/web.php`

```php
Route::get('/about', [PublicController::class, 'quiSom'])->name('about');
```

## Ajustem el layout

Volem que «Qui som» tingui la mateixa presentació que la pàgina d’inici. L’starter kit tria el layout segons el nom de la pàgina. El cas de `Welcome` retorna `null`, de manera que la pàgina d’inici es mostra sense el layout general.

Fitxer: `resources/js/app.ts`

```typescript
import { createInertiaApp } from '@inertiajs/vue3';
import { initializeTheme } from '@/composables/useAppearance';
import AppLayout from '@/layouts/AppLayout.vue';
import AuthLayout from '@/layouts/AuthLayout.vue';
import SettingsLayout from '@/layouts/settings/Layout.vue';
import { initializeFlashToast } from '@/lib/flashToast';

const appName = import.meta.env.VITE_APP_NAME || 'Laravel';

void createInertiaApp({
    title: (title) => (title ? `${title} - ${appName}` : appName),
    layout: (name) => {
        switch (true) {
            case name === 'Welcome':
                return null;
            case name.startsWith('auth/'):
                return AuthLayout;
            case name.startsWith('settings/'):
                return [AppLayout, SettingsLayout];
            default:
                return AppLayout;
        }
    },
    withApp: (app) => {
        app.directive('focus', {
            mounted: (el: HTMLElement, shouldFocus) => {
                if (shouldFocus.value !== false) {
                    el.focus();
                }
            },
        });
    },
    progress: {
        color: '#4B5563',
    },
});

// This will set light / dark mode on page load...
initializeTheme();

// This will listen for flash toast data from the server...
initializeFlashToast();
```

Substituirem la condició de `Welcome` per aquesta perquè la pàgina `quisom` també es mostri sense el layout general.

Fitxer: `resources/js/app.ts`

```typescript
case name === 'Welcome' || name === 'quisom':
```

## Enllacem a una ruta amb nom

Quan hem definit la ruta de «Qui som», li hem donat el nom `about`. Al peu de la pàgina d’inici encara hi tenim escrita la URL directament.

Fitxer: `resources/js/pages/Welcome.vue`

```vue
<Link href='/about'>
```

També podem referir-nos a la ruta pel nom que li hem donat. Així, si en canviem la URL, podrem mantenir l’enllaç tal com està. Wayfinder genera la funció TypeScript `about()` a partir del nom de la ruta. Vite actualitza aquestes funcions mentre executem el servidor de desenvolupament i quan tornem a compilar. A `<script setup>`, afegirem `about` al mateix import que `register`.

Fitxer: `resources/js/pages/Welcome.vue`

```typescript
import { login, register, about } from '@/routes';
```

Al peu de la pàgina, substituirem l’obertura de l’enllaç per aquesta. Farem servir `:href` com a l’enllaç de registre, ara amb la funció `about()`.

Fitxer: `resources/js/pages/Welcome.vue`

```vue
<Link :href='about()'>
```

## Ampliació de Vue

Si voleu practicar amb una llista de prova al navegador abans de consultar les tasques de MySQL, trobareu exemples de reactivitat, `v-model` i esdeveniments a l’[ampliació del gestor de tasques amb Vue](ampliacio-vue.MD).

## Tasques pendents

1. Creeu la pàgina «Avís legal».
2. Feu servir les funcions de rutes en tots els enllaços que ja tinguin una ruta definida. Deixarem pendent l’enllaç «Veure les teves tasques» fins al [capítol 4](tema4.MD#tasques-pendents).

---

[Índex de la guia](README.MD) · [Capítol següent: Llistat de tasques →](tema4.MD)
