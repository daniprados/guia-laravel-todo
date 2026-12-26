# Ampliació: consultes amb Eloquent

[Índex de la guia](README.MD)

Al [capítol 4](tema4.MD) hem recuperat les tasques d’un usuari amb Eloquent. Ara veurem com es construeix aquesta consulta, com en podem comptar els resultats i com podem crear o actualitzar registres.

## Del model a la consulta

El model `Task`, definit a `app/Models/Task.php`, representa la taula `tasks`. Cada instància de `Task` representa una fila i ens permet llegir-ne els atributs, com ara `$task->id` i `$task->done`.

Al capítol 4 construïm i executem la consulta en una mateixa cadena.

Exemple per al mètode `index()` d’`app/Http/Controllers/TaskController.php`

```php
$tasks = Task::where('user_id', auth()->id())->get();
```

`Task::where()` inicia una consulta sobre `tasks` i hi afegeix el filtre per usuari. Ens retorna un objecte `Builder` d’Eloquent, sobre el qual podem encadenar més filtres o criteris d’ordre. Quan cridem `get()`, Eloquent executa la consulta i retorna una col·lecció de models `Task`. També podem iniciar un `Builder` sense filtres amb `Task::query()`, per exemple si les condicions depenen d’un filtre opcional.

## Afegirem filtres i criteris d’ordre

Cada `where()` afegeix una condició que s’ha de complir. Amb dos arguments, compara la columna amb el valor per igualtat. Si volem indicar un altre operador, el posarem entre el nom de la columna i el valor. Amb `orderBy()` indicarem la columna i la direcció, `asc` o `desc`.

En aquest exemple de lectura, obtindrem les tasques pròpies amb un ID superior a `7` i les ordenarem alfabèticament pel text de la tasca.

Exemple per a `app/Http/Controllers/TaskController.php`

```php
$tasks = Task::where('user_id', auth()->id())
    ->where('id', '>', 7)
    ->orderBy('task', 'asc')
    ->get();
```

## Obtindrem una tasca o comptarem els resultats

A partir de la consulta, triarem el mètode segons el resultat que necessitem.

| Mètode | Resultat |
| --- | --- |
| `get()` | Una col·lecció amb tots els models que compleixen les condicions. |
| `first()` | El primer model que compleix les condicions, o `null`. |
| `firstOrFail()` | El primer model que compleix les condicions, o un `404` en una petició web. |
| `find($id)` | El model amb aquesta clau primària, o `null`. |
| `findOrFail($id)` | El model amb aquesta clau primària, o un `404` en una petició web. |
| `count()` | El nombre de registres que compleixen les condicions. |

Al [capítol 6](tema6.MD#cercarem-la-tasca-al-controlador), `Task::findOrFail($id)` cerca la tasca pel seu ID. Després, el controlador comprova si pertany a l’usuari autenticat. Amb el *route model binding*, Laravel s’encarrega de la cerca abans de cridar el controlador.

Per comptar totes les tasques de l’usuari, executarem `count()` directament sobre el `Builder`. La base de dades ens retornarà el recompte. Si ja tenim la col·lecció carregada, podem fer `$tasks->count()` per comptar-ne els elements en memòria.

Exemple per a `app/Http/Controllers/TaskController.php`

```php
$total = Task::where('user_id', auth()->id())->count();
```

## Desarem un model amb `save()`

Al [capítol 5](tema5.MD) creem una instància amb `new Task()`, assignem els atributs un a un i cridem `save()` per inserir la fila. Si el model ja existeix a la base de dades, `save()` en desa els canvis. Al capítol 6 assignem `$task->done = true` i cridem `$task->update()` sense arguments per desar aquest canvi.

## Passarem els atributs a `create()` i `update()`

També podem passar diversos atributs en un array. En diem *mass assignment*. Al cos de la classe `Task`, podem declarar `$fillable` per indicar quins atributs acceptarà Eloquent en aquests arrays. Per als exemples següents, hi inclourem `task` i `user_id`. L’assignació directa a una propietat, com `$task->done = true`, no requereix afegir-la a aquesta llista.

Fitxer `app/Models/Task.php`

```php
protected $fillable = ['task', 'user_id'];
```

### Crearem una tasca

`Task::create()` insereix una fila i retorna el model creat. Passarem el text ja validat i agafarem el propietari de la sessió amb `auth()->id()`.

Exemple per al mètode `store()` d’`app/Http/Controllers/TaskController.php`, després de validar la petició

```php
$task = Task::create([
    'task' => $request->input('task'),
    'user_id' => auth()->id(),
]);
```

Al [seeder del capítol 2](tema2.MD#seeders), `Task::factory()->count(10)->create([...])` crea deu tasques a partir de la factory. En aquesta cadena, `count(10)` indica quants models es generaran i `create()` els desa.

### Actualitzarem una tasca

En una instància existent, `update([...])` assigna els atributs de l’array i desa el canvi. En aquest exemple, `$task` és una tasca que ja hem recuperat i que l’usuari té permís per modificar. Haurem validat el text abans de passar-lo al model.

Exemple per a `app/Http/Controllers/TaskController.php`

```php
$task->update([
    'task' => $request->input('task'),
]);
```

`$fillable` controla quins atributs es poden assignar en bloc. La validació de les dades i la comprovació dels permisos es fan abans de desar. Per això construirem els arrays amb els camps que necessita cada acció.

### Actualitzarem o crearem amb `updateOrCreate()`

Al [seeder del capítol 2](tema2.MD#seeders) creem un usuari de prova. Si volem poder tornar a executar el seeder amb el mateix correu, podem cercar l’usuari per correu i actualitzar-lo si ja existeix.

Exemple per al mètode `run()` de `database/seeders/DatabaseSeeder.php`

```php
$user = User::updateOrCreate(
    ['email' => 'test@example.com'],
    [
        'name' => 'Test User',
        'password' => \Illuminate\Support\Facades\Hash::make('password'),
    ],
);
```

El primer array indica com cercarem l’usuari. El segon conté els valors que desarem. Si el correu ja existeix, actualitzarem el nom i restablirem la contrasenya del compte de prova. Si encara no existeix, Eloquent combinarà els dos arrays per crear el compte. En tots dos casos, `$user` contindrà el model desat. Aquest exemple és per a dades de desenvolupament.

Si tornem a executar el seeder complet, `Task::factory()->count(10)->create(...)` afegirà deu tasques més al mateix usuari. Per recuperar el conjunt inicial de deu tasques, en una base de dades de proves podem repetir els [passos del capítol 2](tema2.MD#tasques-pendents) amb `migrate:fresh` i `db:seed`. Això esborrarà les dades existents i tornarà a generar les dades de prova.

Podeu ampliar aquests exemples amb la [documentació oficial d’Eloquent](https://laravel.com/docs/eloquent) i la [documentació del Query Builder](https://laravel.com/docs/queries).

---

[Índex de la guia](README.MD)
