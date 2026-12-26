# Instal·lació

[Índex de la guia](README.MD)

Crearem el projecte Laravel i el posarem en marxa amb Sail i MySQL per tenir un entorn on provar els canvis dels capítols següents. En acabar, podrem obrir l’starter kit al navegador i veure els canvis de Vue amb Vite. Amb el primer commit guardareu aquest punt de partida. Més endavant caldrà preparar l’entorn de desplegament.

## Documentació

Podeu ampliar aquesta informació amb la [documentació oficial d'instal·lació de Laravel](https://laravel.com/docs/installation).

Si encara no tenim PHP instal·lat, l'instal·larem abans de continuar.

## Instal·lació del Laravel Installer

A Linux executarem:

```bash
curl -fsSL https://laravel.com/install.sh | sh
```

A Windows executarem:

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://laravel.com/install.ps1 | iex"
```

Comprovarem la instal·lació amb:

```bash
laravel --version
```

## Creació del projecte

Un cop comprovat que la comanda `laravel` està disponible, crearem el projecte amb Laravel Installer.

```bash
laravel new nom-del-projecte
```

Durant la creació, seguirem aquests passos:

1. Escollirem Laravel PHP.

   ![Selecció de Laravel PHP](images/laravel-new1.png)

2. Farem servir un starter kit.

   ![Selecció de l'starter kit](images/laravel-new2-starterkit.png)

3. Escollirem Vue.

   ![Selecció de Vue](images/laravel-new3-vue.png)

4. Farem servir l'autenticació de Laravel.

   ![Selecció de l'autenticació de Laravel](images/laravel-new4-auth.png)

5. No marcarem l'opció Teams.

   ![Opció Teams sense marcar](images/laravel-new5-team.png)

6. Iniciarem el procés d'instal·lació.

   ![Procés d'instal·lació del projecte](images/laravel-new6-install.png)

Un cop creat el projecte, tindrem una estructura de carpetes similar a aquesta:

![Estructura de carpetes d'un projecte Laravel](images/laravel-tree.png)

## Instal·lació de Laravel Sail

Instal·larem Sail per treballar amb un entorn local basat en Docker. Primer, accedirem al directori del projecte. En aquest exemple, el projecte es diu `todo`; si li hem donat un altre nom, l'utilitzarem a la comanda `cd`:

```bash
cd todo
```

Des del directori del projecte, executarem aquestes ordres:

```bash
composer require laravel/sail --dev
php artisan sail:install
```

En aquest cas, seleccionarem només el servei MySQL.

![Configuració de Laravel Sail](images/laravel-sail.png)

Abans d'iniciar Sail, configurarem el port de l'aplicació al fitxer `.env`:

```dotenv
APP_PORT=8000
```

Podem afegir aquesta variable al principi del fitxer.

Si volem utilitzar phpMyAdmin, afegirem el servei al fitxer `compose.yml`:

```yaml
phpmyadmin:
    image: phpmyadmin
    restart: always
    ports:
        - 8082:80
    environment:
        - PMA_ARBITRARY=1
    networks:
        - sail
```

Ajustarem la indentació del fragment perquè encaixi amb l'estructura del fitxer `compose.yml`.

Amb la configuració a punt, iniciarem Sail des del directori del projecte.

```bash
./vendor/bin/sail up -d
```

El primer inici pot trigar força. A més, a la xarxa de l'institut no sempre funciona.

Si volem escriure `sail` en lloc de `./vendor/bin/sail`, podem consultar la [documentació oficial de Laravel Sail](https://laravel.com/docs/sail).

Si hem configurat phpMyAdmin, ens connectarem a la base de dades amb `mysql` com a servidor, `root` com a usuari i la contrasenya definida al fitxer `.env`.

Ara podrem accedir a [http://localhost:8000](http://localhost:8000) i veure l'starter kit de Laravel en funcionament.

## Servidor de desenvolupament de Vite

Amb Sail en marxa, obrirem un terminal a l’arrel del projecte i executarem aquesta comanda:

```bash
sail composer run dev
```

Si no hem configurat l’àlies `sail`, executarem `./vendor/bin/sail composer run dev`.

Deixarem la comanda en execució mentre treballem. Així, quan desem canvis als components de Vue o als estils, Vite els actualitzarà al navegador.

## Tasques pendents

Des del directori del projecte, inicieu el repositori Git i feu el primer commit.

---

[Índex de la guia](README.MD) · [Capítol següent: Preparació de les dades →](tema2.MD)

