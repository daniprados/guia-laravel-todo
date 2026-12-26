# Ampliació: els layouts de l’starter kit de Vue

[Índex de la guia](README.MD) · [El layout al capítol 3](tema3.MD#ajustem-el-layout)

Canviarem el text «Dashboard» del menú lateral per «Tauler». A partir d’aquest canvi, veurem com el menú es comparteix entre pàgines i com `app.ts` decideix quan es mostra.

## Canviem el nom d’una opció del menú

Amb la sessió iniciada, obrirem `/dashboard` i localitzarem l’opció «Dashboard» al menú lateral. Per canviar-ne el text, obrirem `resources/js/components/AppSidebar.vue`. Dins de `<script setup>` hi trobarem dues llistes. `mainNavItems` conté les opcions principals i `footerNavItems` agrupa els enllaços del peu de la barra lateral.

Dins de `mainNavItems`, substituirem el text «Dashboard» per «Tauler». El bloc quedarà així.

Fitxer: `resources/js/components/AppSidebar.vue`

```typescript
const mainNavItems: NavItem[] = [
    {
        title: 'Tauler',
        href: dashboard(),
        icon: LayoutGrid,
    },
];
```

`title` és el text que llegim al menú. La destinació depèn de `href`, que aquí es calcula amb la funció de ruta `dashboard()`. La propietat `icon` indica quina icona acompanya el text.

`AppSidebar` passa la llista a `NavMain`. Si obrim `resources/js/components/NavMain.vue`, hi reconeixerem el `v-for` que hem fet servir a la taula de tasques. Aquí genera un enllaç per cada opció.

## Per què el menú canvia en més d’una pàgina?

Obrirem `/dashboard` i `/tasks`. En totes dues pàgines hi veurem «Tauler», perquè comparteixen el mateix *layout*, el component de Vue que envolta el contingut de cada pàgina.

Si obrim `resources/js/layouts/AppLayout.vue`, veurem que importa `AppSidebarLayout.vue`. Seguirem aquest import fins a la plantilla que distribueix els elements a la pantalla.

Fitxer: `resources/js/layouts/app/AppSidebarLayout.vue`

```vue
<AppSidebar />
<AppContent variant="sidebar" class="overflow-x-hidden">
    <AppSidebarHeader :breadcrumbs="breadcrumbs" />
    <slot />
</AppContent>
```

`AppSidebar` mostra la barra lateral. Dins d’`AppContent`, `AppSidebarHeader` mostra la capçalera i `<slot />` indica on Vue col·locarà el contingut de la pàgina. Al dashboard hi veurem els blocs d’exemple i a `/tasks` hi veurem la taula. Ara que sabem què mostra el layout, seguirem l’enllaç «Tauler» per veure en quin moment s’aplica.

## Com escull el layout el fitxer `app.ts`?

Quan cliquem «Tauler», `dashboard()` dona a l’enllaç la destinació `/dashboard`. Laravel rep la petició i troba la ruta que vam veure al capítol 3.

Fitxer `routes/web.php`

```php
Route::inertia('dashboard', 'Dashboard')->name('dashboard');
```

En aquesta línia, el primer argument indica l’URL i el segon identifica la pàgina de Vue. Laravel comunica a Inertia que ha de mostrar `Dashboard`, que correspon a `resources/js/pages/Dashboard.vue`.

La configuració d’Inertia al navegador comença a `resources/js/app.ts`. Dins de `createInertiaApp()`, l’opció `layout` és una funció que rep el nom de la pàgina. En obrir el dashboard, `name` val `Dashboard`. El component que retorna aquesta funció és el que envoltarà la pàgina.

Fitxer `resources/js/app.ts`

```typescript
layout: (name) => {
    switch (true) {
        case name === 'Welcome' || name === 'quisom':
            return null;
        case name.startsWith('auth/'):
            return AuthLayout;
        case name.startsWith('settings/'):
            return [AppLayout, SettingsLayout];
        default:
            return AppLayout;
    }
},
```

Aquest és el fragment tal com queda després del capítol 3. Amb `switch (true)`, les condicions es comproven de dalt a baix. La primera que es compleix decideix el resultat. Si cap es compleix, s’executa el cas `default`.

| Nom de la pàgina | Què veurem |
| --- | --- |
| `Welcome` o `quisom` | El contingut de la pàgina tal com l’hem escrit al component. Amb `null`, Inertia no hi aplica cap layout general. |
| Comença per `auth/` | El formulari corresponent dins del layout `AuthLayout`. |
| Comença per `settings/` | La navegació general del layout `AppLayout` i, a dins, la navegació de configuració de `SettingsLayout`. |
| Qualsevol altre nom | La pàgina dins d’`AppLayout`. |

Amb `Dashboard`, arribem al cas `default` i obtenim `AppLayout`. Quan obrim `/tasks`, el controlador retorna la pàgina `tasks/index` i la mateixa funció torna a triar `AppLayout`. Així s’explica que el menú continuï mostrant «Tauler» quan canviem de pàgina. [Retorn de la pàgina del llistat](tema4.MD#retornem-la-pàgina-dinertia)

## Com personalitzem una sola pàgina?

Tornem a obrir «Tauler». Al menú hi veurem el text nou, però a la capçalera encara hi dirà «Dashboard». El menú llegeix el text de `mainNavItems`. La capçalera, en canvi, rep els *breadcrumbs* de la pàgina que estem visitant. Són les indicacions que ens mostren en quin lloc de l’aplicació som.

Obrirem `resources/js/pages/Dashboard.vue` i buscarem `defineOptions()` dins de `<script setup>`. Allà, a `layout.breadcrumbs`, trobarem el títol «Dashboard» i l’enllaç corresponent. Si volem que la capçalera també digui «Tauler», canviarem aquest `title`. En obrir el llistat, la capçalera mostrarà «Tasques», perquè aquell component aporta els seus propis *breadcrumbs*. [Configuració del component del llistat](tema4.MD#afegim-la-configuració-del-component)

| Què volem canviar? | On ho farem? |
| --- | --- |
| El títol de la pestanya | A `<template>`, buscarem `<Head title="Dashboard" />` i hi posarem el títol que volem que aparegui al navegador. |
| El contingut sota la capçalera | A la mateixa plantilla, trobarem els blocs amb `<PlaceholderPattern />`. Podem substituir aquests blocs pel contingut que volem mostrar al tauler. És la part de la pàgina que es col·loca al `<slot />` del layout. |

## Comprovació

Si hem canviat el text del menú a «Tauler», obrirem `/dashboard` i després `/tasks`. Comprovarem que el menú diu «Tauler» en totes dues pàgines i que la capçalera indica quina estem visitant. Després, obrirem «Qui som» des de la pàgina d’inici i comprovarem que es mostra amb la seva pròpia plantilla.

Podeu consultar el [codi de l’starter kit de Vue](https://github.com/laravel/vue-starter-kit/tree/main/resources/js) i la [documentació de Vue sobre els slots](https://vuejs.org/guide/components/slots.html).

---

[Índex de la guia](README.MD) · [Torneu al llistat de tasques](tema4.MD)
