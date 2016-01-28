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