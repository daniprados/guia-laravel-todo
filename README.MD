# Guia de desenvolupament d'una aplicació TODO

En aquesta guia desenvoluparem un gestor de tasques senzill per tenir un primer contacte amb Laravel, Inertia, Vue, Tailwind CSS i Laravel Sail. Cada usuari podrà registrar-se, crear i editar les seves tasques i moure-les entre els llistats de pendents i fetes.

Amb Laravel definirem les rutes, validarem les dades i treballarem amb la base de dades. Vue ens servirà per construir la interfície i fer que respongui a les accions de l’usuari. Inertia connectarà les pàgines de Vue amb Laravel. Farem servir Tailwind CSS per donar estil a la interfície i Sail per posar en marxa l’entorn de desenvolupament amb Docker i MySQL.

Laravel prioritza la **convenció per sobre de la configuració**. Això vol dir que, si seguim la seva manera d’anomenar i organitzar el codi, Laravel pot deduir com encaixen algunes peces. Per exemple, quan creem el model `Task`, Laravel l’associarà a la taula `tasks` pel nom. Al principi, amb tants fitxers i conceptes nous, pot costar veure com es relaciona tot. A mesura que avancem, retrobarem les mateixes idees en passos diferents i cada cop ens serà més fàcil saber on va cada canvi i què fa.

Quan treballem amb Laravel, Vue o Tailwind CSS, ens convé entendre com està pensada cada eina i quins mecanismes ens ofereix. Si resolem pel nostre compte allò que l’eina ja sap fer, sovint acabem escrivint més codi i afegint complexitat que pot provocar errors. Al projecte aprofitarem, per exemple, l’autenticació que ja incorpora l’starter kit. Així podrem dedicar més temps a les necessitats dels usuaris, com ara afegir una tasca ràpidament, recuperar-ne una que hem marcat com a feta per error o editar-la des del mateix llistat.

Completeu les tasques pendents de cada capítol abans de passar al següent. Els passos dels capítols següents donen per fet que ja les heu fet.

## Capítols

- [Instal·lació](tema1.MD)
- [Preparació de les dades](tema2.MD)
- [Rutes, controladors i vistes](tema3.MD)
- [Llistat de tasques](tema4.MD)
- [Formularis per afegir tasques](tema5.MD)
- [Marcar tasques com a fetes](tema6.MD)
- [Relacions entre models amb Eloquent](tema7.MD)
- [Edició de tasques amb un modal](tema8.MD)

## Ampliacions

- [Consultes amb Eloquent](ampliacio-consultes.MD)
- [Un gestor de tasques amb Vue](ampliacio-vue.MD)
- [Els layouts de l’starter kit de Vue](ampliacio-layout.MD)
- [Primers passos amb Tailwind CSS](ampliacio-tailwind.MD)

---

Institut Cendrassos · Curs 26/27

Versió 0.1 de la guia per a Laravel 13.7, Inertia 3.0, Vue 3.5 i Tailwind CSS 4.1. El projecte es basa en l’starter kit de Vue.
