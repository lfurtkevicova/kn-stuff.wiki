## Vytvorenie schémy a jej naplnenie

Postup pri vytváraní schémy s názvom napríklad *kataster* a pridanie dát z `*.sql` súborov

* spustenie skriptu `kt-vytvor_db`, ktorý vytvorí schému `kataster`; pridanie dát z `*.sql` súborov `popisne_udaje.sql` a `graficke_udaje.sql` a export `*.log` súborov o akcii

```sh
$ cd kataster-import
$ kt-vytvor_db | psql kataster
$ PGOPTIONS="-c search_path=kataster,public" psql kataster -f data/sql/popisne_udaje.sql 2>info_p.log
$ PGOPTIONS="-c search_path=kataster,public" psql kataster -f data/sql/graficke_udaje.sql 2>info_g.log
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

Atribúty 19 tabuliek 

(``SELECT * FROM kataster.<tabulka> WHERE false;``):

**kn_bp**:

<sup> row_id, ku, icp, clv, pcs | bnp | cip | cib | cnp | civ | vym | pec | mss | cit | men | pvz | kpv | cen | oce | cas | crc | naz_suboru </sup> 

**kn_bpej**:

<sup> gid | o_id | ku | bj | stav_k | subor | geom </sup> 

**kn_cs**:

<sup> row_id | parckey | ku | ics | clv | cel | cpa | pec | mss | vym | pkk | ums | drs | pvz | kpv | don | cen | oce | cas | zcs | crc | naz_suboru </sup> 

**kn_ep**:

<sup> row_id | parckey | ku | cpa | cpu | vym | kvv | drp | don | pkk | mss | pec | cel | clv | kpv | ump | pvz | miv | clm | drv | ndp | prp | spn | mlm | cen | oce | pcp | cas | crc | naz_suboru </sup> 

**kn_katuz**:

<sup> gid | o_id | ku | ku_cislo | ku_nazov | g_k | stav_k | subor | geom </sup> 

**kn_kladpar**:

<sup> gid | o_id | ku | parckey | parcela | kmen | podlomenie | t | g_s | stav_k | subor | geom </sup> 

**kn_linie**:

<sup> gid | o_id | ku | g_k | stav_k | subor | geom </sup> 

**kn_lv**: (pridaný `slv` a `dst`)

<sup>row_id | ku | clv | psv | rzs | kpv | rzp | pvz | pep | ppl | slv | dst | crc | naz_suboru</sup> 

**kn_nj**:

<sup> row_id | ku | cel | ico | naj | pvz | sek | sip | tid | crc | naz_suboru</sup> 

**kn_pa**:

<sup> row_id | parckey | ku | cpa | vym | kvv | drp | don | pkk | mss | pec | cel | clv | kpv | ump | pvz | miv | clm | drv | prp | spn | ndp | dn1 | dn2 | dn3 | dn4 | dn5 | dn6 | dn7 | dn8 | mlm | cen | oce | cas | crc | naz_suboru </sup> 

**kn_pk**:

<sup> row_id | ku | ump | cpk | npk | cpu | crc | naz_suboru</sup> 

**kn_popis**:

<sup> gid | o_id | ku | text | g_k | g_u | g_h | g_f | g_d | stav_k | subor | geom 
</sup> 

**kn_pv**:

<sup> row_id | ku | idc | clv | pcs | idt | idn | cde | drf | poz | pvz | kpv | idu | crc | naz_suboru</sup> 

**kn_uov**:

<sup> gid | o_id | ku | parckey | parcela | kmen | podlomenie | t | stav_k | subor | geom</sup> 

**kn_uz**:

<sup> row_id | ku | cel | sip | sek | pks | pvz | rzp | kpv | ppe | ico | uzi | tid | naj | crc | naz_suboru</sup> 

**kn_vl**: (pridané `psc`)

<sup>  row_id | ku | clv | pcs | cit | men | pvz | kpv | ico | pcz | sta | rci | stb | vla | tvl | tuc | dru | pri | mno | rod | tip | prv | mev | rov | tiz | ulc | cpo | mst | psc | dop | stt | tid | crc | naz_suboru </sup> 

**kn_zappar**:

<sup> gid | o_id | ku | g_k | stav_k | subor | geom</sup> 

**kn_znacky**:

<sup> gid | o_id | ku | g_s | g_u | g_m | stav_k | subor | geom</sup> 

**kn_zuob**:

<sup> gid | o_id | ku | stav_k | subor | geom </sup> 