# Relacions entre models amb Eloquent

[← Capítol anterior: Marcar tasques com a fetes](tema6.MD) · [Índex de la guia](README.MD)

Definirem a Eloquent la relació entre `User` i `Task` per poder consultar les tasques a partir del seu propietari. Veurem com recuperar les pendents de l’usuari autenticat i com preparar una consulta reutilitzable. Després haureu d’aplicar aquest plantejament als dos llistats, mantenint el filtre per usuari i l’ordre cronològic.

## Definirem la relació entre usuaris i tasques

Un usuari pot tenir diverses tasques i cada tasca pertany a un usuari. Al model `User`, farem servir `hasMany()` per definir la relació amb les seves tasques. Eloquent farà servir la clau forana `user_id` de la taula `tasks`.

Afegirem aquest import al costat dels altres imports.

Fitxer `app/Models/User.php`

```php
use Illuminate\Database\Eloquent\Relations\HasMany;
```

Dins de la classe `User`, afegirem el mètode `tasks()`.

Fitxer `app/Models/User.php`

```php
public function tasks(): HasMany
{
    return $this->hasMany(Task::class);
}
```

Al model `Task`, definirem la relació inversa amb `belongsTo()`. Eloquent utilitzarà el camp `user_id` de la tasca per trobar-ne el propietari.

Afegirem aquest import al costat dels altres imports.

Fitxer `app/Models/Task.php`

```php
use Illuminate\Database\Eloquent\Relations\BelongsTo;
```

Dins de la classe `Task`, afegirem el mètode `user()`.

Fitxer `app/Models/Task.php`

```php
public function user(): BelongsTo
{
    return $this->belongsTo(User::class);
}
```

## Consultarem les dades relacionades

Si tenim una tasca a `$task`, podrem obtenir-ne el propietari amb `$task->user`. De la mateixa manera, si tenim un usuari a `$user`, podrem obtenir totes les seves tasques amb `$user->tasks`.

Per obtenir només les pendents, cridarem el mètode `tasks()` amb parèntesis. Això ens permetrà afegir condicions abans d’executar la consulta amb `get()`.

```php
$tasks = $user->tasks()->where('done', false)->get();
```

## Actualitzarem el llistat de tasques pendents

Al mètode `index()` de `TaskController`, obtindrem l’usuari autenticat amb `auth()->user()` i farem servir la seva relació `tasks()`. Substituirem el bloc que assigna les tasques a `$tasks` pel següent.

Fitxer `app/Http/Controllers/TaskController.php`

```php
$user = auth()->user();

$tasks = $user->tasks()
    ->where('done', false)
    ->orderBy('created_at')
    ->get();
```

La relació limita la consulta a les tasques de l’usuari autenticat. Amb `where()` seleccionarem les pendents i amb `orderBy('created_at')` les ordenarem de la més antiga a la més recent.

## Definirem una consulta al model

Si necessitem reutilitzar el filtre de tasques pendents, podem afegir un mètode `pendingTasks()` dins de la classe `User`.

Fitxer `app/Models/User.php`

```php
public function pendingTasks(): HasMany
{
    return $this->tasks()->where('done', false);
}
```

`pendingTasks()` ens retornarà la relació amb el filtre aplicat. Així podrem afegir l’ordenació abans d’executar la consulta.

Podeu ampliar aquesta informació amb la [documentació de relacions d’Eloquent](https://laravel.com/docs/eloquent-relationships).

## Tasques pendents

1. Modifiqueu el mètode `index()` de `TaskController` perquè el llistat de tasques pendents utilitzi `pendingTasks()` del model `User`.
2. Afegiu al model `User` un mètode que retorni la consulta de les tasques fetes. El podeu anomenar `completedTasks()`. Feu-lo servir al controlador del llistat de tasques fetes que vau crear al [capítol anterior](tema6.MD#tasques-pendents).

En tots dos llistats, mantingueu l’ordre de la tasca més antiga a la més recent i mostreu només les tasques de l’usuari autenticat.

---

[Índex de la guia](README.MD) · [Capítol següent: Edició de tasques amb un modal →](tema8.MD)
