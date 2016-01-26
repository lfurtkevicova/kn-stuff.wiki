## Vytvorenie schémy a jej naplnenie

Postup pri vytváraní schémy s názvom napríklad *kataster* a pridanie dát z `*.sql` súborov

* spustenie skriptu `kt-vytvor_db`, ktorý vytvorí schému `kataster`; pridanie dát z `*.sql` súborov `popisne_udaje.sql` a `graficke_udaje.sql`

```sh
$ cd kataster-import
$ kt-vytvor_db | psql kataster
$ PGOPTIONS="-c search_path=kataster,public" psql kataster -f <hlavny-adresar>/sql/popisne_udaje.sql
$ PGOPTIONS="-c search_path=kataster,public" psql kataster -f <hlavny-adresar>/sql/graficke_udaje.sql
```

* testovanie importu z hľadiska vzájomného prepojenia grafických a popisných údajov pomocou SQL skriptu `katastertools/sql/test-import.sql`
```sh
$ PGOPTIONS="-c search_path=kataster,public" psql kataster -f katastertools/sql/test-import.sql
```

