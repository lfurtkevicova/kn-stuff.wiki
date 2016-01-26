## Import dát do PostGIS

Dáta získané konverziou je možné importovať do PostGIS z vytvorených SQL súborov - adresár `<hlavny-adresar>/sql`. Predpokladá sa, že už existuje **user**, napr. *ludka* - najlepšie rovnaký ako názov PC, potom nechce heslo :)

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

* spustenie skriptu `kt-vytvor_db`, ktorý vytvorí schému `kataster`; pridanie dát z `*.sql` súborov `popisne_udaje.sql` a `graficke_udaje.sql`

```sh
$ psql kataster;
$ kt-vytvor_db | psql kataster
$ PGOPTIONS="-c search_path=kataster,public" psql kataster -f <hlavny-adresar>/sql/popisne_udaje.sql
$ PGOPTIONS="-c search_path=kataster,public" psql kataster -f <hlavny-adresar>/sql/graficke_udaje.sql
```

* testovanie importu z hľadiska vzájomného prepojenia grafických a popisných údajov pomocou SQL skriptu `katastertools/sql/test-import.sql`
```sh
$ PGOPTIONS="-c search_path=kataster,public" psql kataster -f katastertools/sql/test-import.sql
```