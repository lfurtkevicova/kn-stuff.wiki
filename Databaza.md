## Vytvorenie geodatabázy

Postup pri vytváraní geodatabázy s názvom napríklad *kataster*

* prihlásenie do databázy `postgres`, výpis zoznamu databáz a vytvorenie databázy *kataster*, prepnutie sa do novej databázy

```sql
$ psql postgres
\l
createdb kataster;
\connect kataster;
```

* vytvorenie geodatabázy z databázy `kataster`, rozšírenie pre topologické vektorové dáta, upgrade na vyššiu verziu PostGIS, pridanie vlastného súradnicového systému do tabuľky `spatial_ref_sys`, napr. 5514

```sql
CREATE EXTENSION postgis;
CREATE EXTENSION postgis_topology;
\q
```
```sh
$ wget http://epsg.io/5514.sql
$ psql -f 5514.sql kataster
```
<sup>
Pokračovať na [Zásuvný modul SKKN tool](SKKN-tool).
</sup>