## Vytvorenie schémy a jej naplnenie

Postup pri vytváraní schémy s názvom napríklad *kataster* a pridanie dát z `*.sql` súborov

* spustenie skriptu `kt-vytvor_db`, ktorý vytvorí schému `kataster`; pridanie dát z `*.sql` súborov `popisne_udaje.sql` a `graficke_udaje.sql` a export `*.log` súborov o akcii

```sh
$ cd kataster-import
$ kt-vytvor_db | psql kataster
$ PGOPTIONS="-c search_path=kataster,public" psql kataster -f data/sql/popisne_udaje.sql 2>info_pu.log
$ PGOPTIONS="-c search_path=kataster,public" psql kataster -f data/sql/graficke_udaje.sql 2>info_gu.log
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



