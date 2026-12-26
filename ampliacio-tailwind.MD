# Ampliació: primers passos amb Tailwind CSS

[Índex de la guia](README.MD)

Tailwind CSS proposa construir els estils combinant classes d’utilitat directament a l’HTML. Cada classe té una funció concreta. Per exemple, `text-xl` ajusta la mida del text i `font-semibold` en modifica el gruix. Si volem aplicar totes dues coses a un títol, escriurem `class="text-xl font-semibold"`. Podrem reutilitzar aquestes mateixes classes en altres elements.

Tailwind genera el CSS corresponent a les classes que detecta al projecte. També podem afegir prefixos per indicar quan s’aplica un estil. Per exemple, `hover:` l’aplica quan passem el ratolí per damunt de l’element.

Començarem amb un formulari sense classes i veurem què canvia cada cop que n’afegim una. Farem servir el Tailwind CSS 4.1 que ja incorpora el projecte. El formulari serà una maqueta per practicar en una pàgina de prova.

## Preparem la pàgina

Amb l’entorn del [capítol 1](tema1.MD) en marxa, afegirem una ruta dins del grup amb el middleware `auth`, al costat de la del `dashboard`, com al [capítol 3](tema3.MD).

Fitxer `routes/web.php`

```php
Route::inertia('/tasks-tailwind', 'TasksTailwind');
```

Crearem el component amb un títol, un camp de text i un botó.

Fitxer `resources/js/pages/TasksTailwind.vue`

```vue
<template>
    <section>
        <h1>Nova tasca</h1>

        <form>
            <label for="task-preview">Descripció</label>
            <div>
                <input id="task-preview" type="text" />
                <button type="button">Afegir</button>
            </div>
        </form>
    </section>
</template>
```

Amb la sessió iniciada, obrirem `/tasks-tailwind`. Fixeu-vos en la mida del títol i en la posició dels controls. El botó és de prova i encara no té cap acció associada.

## Afegim la primera classe

Substituirem la línia del títol per aquesta.

Fitxer `resources/js/pages/TasksTailwind.vue`

```html
<h1 class="text-xl">Nova tasca</h1>
```

`text-xl` és una classe d’utilitat de Tailwind que augmenta la mida del text respecte de la mida base. En guardarem el canvi i mirarem el títol al navegador. Ara afegirem `font-semibold` al mateix atribut `class`, separat per un espai. El títol conservarà la mida i guanyarà gruix. Cada classe aporta una regla que podem combinar amb les altres.

## Donem espai al formulari

Afegirem `class="p-4"` a l’etiqueta d’obertura de `<section>`. La lletra `p` indica *padding*: hi haurà espai entre la vora de la secció i el seu contingut. Després afegirem `mt-4` al `<form>`. `mt` indica *margin-top*: ara també hi haurà espai entre el títol i el formulari.

Provarem de canviar `p-4` per `p-8` i observarem quin espai ha augmentat. Després recuperarem `p-4`.

## Fem visibles el camp i el botó

Substituirem el bloc que conté el camp i el botó per aquest.

Fitxer `resources/js/pages/TasksTailwind.vue`

```html
<div>
    <input id="task-preview" type="text" class="rounded border px-3 py-2" />
    <button type="button" class="rounded bg-blue-700 px-3 py-2 text-white">
        Afegir
    </button>
</div>
```

`border` dibuixa la vora del camp i `rounded` arrodoneix les cantonades dels dos controls. `px-3` posa espai interior a l’esquerra i a la dreta, i `py-2` a dalt i a baix. Al botó, `bg-blue-700` dona color al fons i `text-white` posa el text en blanc.

Traurem momentàniament `px-3` del botó per veure com el text s’acosta als costats. Després recuperarem la classe.

## Separem i alineem els controls

Afegirem `class="flex"` al `<div>` que envolta el camp i el botó. Els dos controls quedaran en una fila. Afegirem `gap-2` per separar-los i, finalment, `flex-col` per posar-los un sota l’altre. Provarem cada canvi abans de fer el següent.

Fitxer `resources/js/pages/TasksTailwind.vue`

```html
<div class="flex flex-col gap-2">
```

Ara recuperarem la fila només quan hi hagi prou amplada. Afegirem `sm:flex-row` al mateix `<div>`.

Fitxer `resources/js/pages/TasksTailwind.vue`

```html
<div class="flex flex-col gap-2 sm:flex-row">
```

A Tailwind, les classes sense prefix defineixen l’estil de base. Amb els valors per defecte, `sm:` s’aplica a partir de `40rem` d’amplada. En una finestra estreta veurem els controls en columna. Quan l’eixamplem prou, els veurem en fila. `gap-2` els separarà en tots dos casos.

## Canviem l’aspecte del botó segons l’estat

Afegirem aquestes classes al botó, una cada vegada.

- `hover:bg-blue-800` enfosquirà el fons quan hi passem el ratolí.
- `focus-visible:outline-2` farà visible un contorn quan hi arribem amb el tabulador.
- `disabled:opacity-50` farà el botó més transparent quan estigui desactivat.

Fitxer `resources/js/pages/TasksTailwind.vue`

```html
<button
    type="button"
    class="rounded bg-blue-700 px-3 py-2 text-white hover:bg-blue-800 focus-visible:outline-2 disabled:opacity-50"
>
    Afegir
</button>
```

## Comprovació

1. Reduirem i ampliarem la finestra per comprovar que el camp i el botó passen de columna a fila.
2. Passarem el ratolí per damunt del botó i després hi arribarem amb el tabulador per observar els dos estats.
3. Afegirem temporalment l’atribut HTML `disabled` al botó. Comprovarem que canvia d’aspecte i el traurem en acabar. L’atribut desactiva el botó. La classe de Tailwind en canvia l’aspecte.

## Exercici

Modifiqueu les classes del `<div>` que envolta el camp i el botó. Amb els punts de ruptura per defecte de Tailwind, el resultat hauria de ser aquest.

- A **700 píxels** d’amplada, el camp i el botó encara es veuran un sota l’altre, amb la mateixa separació que ara.
- A **900 píxels** d’amplada, el camp i el botó es veuran de costat i hi haurà més espai entre ells.

Consulteu la taula de punts de ruptura de la documentació de disseny responsive. Un cop hàgiu triat el prefix, feu-lo servir per aplicar els dos canvis a la mateixa amplada. Comproveu el resultat amb el mode de disseny responsive de les eines del navegador.

[Classes d’utilitat](https://tailwindcss.com/docs/styling-with-utility-classes) · [Disseny responsive](https://tailwindcss.com/docs/responsive-design) · [Variants d’estat](https://tailwindcss.com/docs/hover-focus-and-other-states)
