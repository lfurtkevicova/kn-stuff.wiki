## Konverzia všetkých dát

**kt-sql** - skript slúži ako wrapper nad ostatnými špecializovanými nástrojmi a umožňuje vykonať konverziu SGI a SPI v jednom kroku. 

* spustenie skriptu z adresára *kataster-import*

```sh
$ kt-sql data
```

Po jeho spustení sa skonvertuje:

* `DBF` do `SQL` 
    * v adresári `sql_p` ako súbory `*.sql` s pôvodným názvom
* `KN` do `SQL`, `SHP` a `DGN`    
  `UO` do `SQL`, `SHP` a `DGN` 
    * v adresári `sql_g` adresáre s pôvodným názvom

## Import dát do PostGIS

Dáta získané konverziou je možné importovať do PostGIS z vytvorených SQL súborov - adresár `<hlavny-adresar>/sql`. Predpokladá sa, že už existuje **user**, napr. *ludka* - najlepšie rovnaký ako názov PC, potom nechce heslo :)
    
### Vytvorenie geodatabázy

* viď. [vytvorenie geodatabázy](https://github.com/lfurtkevicova/kn-stuff/wiki/Databaza)

### Vytvorenie schémy a jej naplnenie

Postup pri vytváraní schémy s názvom napríklad *kataster* a pridanie dát z `*.sql` súborov

* spustenie skriptu `kt-vytvor_db`, ktorý vytvorí schému `kataster`; pridanie dát z `*.sql` súborov `popisne_udaje.sql` a `graficke_udaje.sql` a export `*.log` súborov o akcii

```sh
$ cd kataster-import
$ kt-vytvor_db | psql kataster
$ PGOPTIONS="-c search_path=kataster,public" psql kataster -f data/sql/popisne_udaje.sql 
$ PGOPTIONS="-c search_path=kataster,public" psql kataster -f data/sql/graficke_udaje.sql 
```

* testovanie importu z hľadiska vzájomného prepojenia grafických a popisných údajov pomocou SQL skriptu `katastertools/sql/test-import.sql`
```sh
$ PGOPTIONS="-c search_path=kataster,public" psql kataster -f katastertools/sql/test-import.sql
```

Výstup môže vyzerať takto:

```
 reg | c. KU  | p. celkom | p. platny LV | p. bez LV | p. bez popis. u. | p. duplicitne 
-----+--------+-----------+--------------+-----------+------------------+---------------
 C   | 858099 |     26414 |        79242 |         0 |                0 |         13207
(1 row)

 reg | c. KU  | p. celkom | p. platny LV | p. bez LV | p. bez popis. u. | p. duplicitne 
-----+--------+-----------+--------------+-----------+------------------+---------------
 E   | 858099 |      9436 |        24744 |      1188 |                0 |         13207

```

Po prihlásení do databázy *kataster* možno vypísať zoznam relácií:

```
$ psql kataster
\dt kataster.*
```
```
           List of relations
  Schema  |    Name    | Type  | Owner 
----------+------------+-------+-------
 kataster | kn_bp      | table | ludka 
 kataster | kn_bpej    | table | ludka
 kataster | kn_cs      | table | ludka
 kataster | kn_ep      | table | ludka
 kataster | kn_katuz   | table | ludka
 kataster | kn_kladpar | table | ludka
 kataster | kn_linie   | table | ludka
 kataster | kn_lv      | table | ludka
 kataster | kn_nj      | table | ludka
 kataster | kn_pa      | table | ludka
 kataster | kn_pk      | table | ludka
 kataster | kn_popis   | table | ludka
 kataster | kn_pv      | table | ludka
 kataster | kn_uov     | table | ludka
 kataster | kn_uz      | table | ludka
 kataster | kn_vl      | table | ludka
 kataster | kn_zappar  | table | ludka
 kataster | kn_znacky  | table | ludka
 kataster | kn_zuob    | table | ludka
```

Zoznam atribútov: viď. [atribúty tabuliek](https://github.com/lfurtkevicova/kn-stuff/wiki/Tabulky)

## Ukončenie

* vymazanie schémy *kataster*

```sql
$ psql kataster
drop schema kataster cascade;
\q
```

<sup>
Pokračovať na [Príklad použitia v praxi](wiki/Priklad-v-praxi).
</sup>