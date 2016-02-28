Atribúty 19 tabuliek:

(``SELECT * FROM kataster.<tabulka> WHERE false;``):

**kn_bp**: byty a nebytové priestory (nehnuteľnosť)

<sup> row_id, ku, icp, clv, pcs | bnp | cip | cib | cnp | civ | vym | pec | mss | cit | men | pvz | kpv | cen | oce | cas | crc | naz_suboru </sup> 

- ``BNP`` - kód priestoru (byt, nebytový priestor a pod.)
- ``CIB`` - číslo bytu / kód nebytového priestoru
- ``CIP`` - číslo poschodia
- ``CIV`` - označenie vchodu
- ``CIT`` - čitateľ zlomku podielu na spoločnom priestore (parcele, stavbe)
- ``CLV`` - číslo listu vlastníctva
- ``CNP`` - číslo nebytového priestoru
- ``MEN`` - menovateľ zlomku podielu na spoločnom priestore (parcele, stavbe)
- ``PCS`` - poradové číslo spoluvlastníka
- ``PEC`` - súpisné číslo
- ``PVZ`` - číslo zmeny
- ``VYM`` - úžitková plocha bytu alebo nebytového priestoru v m2

**kn_bpej**:

<sup> gid | o_id | ku | bj | stav_k | subor | geom </sup> 

**kn_cs**: stavby na pozemku (nehnuteľnosť)

<sup> row_id | parckey | ku | ics | clv | cel | cpa | pec | mss | vym | pkk | ums | drs | pvz | kpv | don | cen | oce | cas | zcs | crc | naz_suboru </sup> 

- ``CEL`` - číslo evidenčného listu
- ``CLV`` - číslo listu vlastníctva
- ``CPA`` - číslo parcely
- ``DRS`` - kód druhu stavby
- ``PEC`` - súpisné číslo
- ``PKK`` - popis stavby
- ``PVZ`` - číslo zmeny
- ``VYM`` - výmera stavby na pozemku v m2

**kn_ep**: parcela registra E evidovaná na mape určeného operátu (nehnuteľnosť)

<sup> row_id | parckey | ku | cpa | cpu | vym | kvv | drp | don | pkk | mss | pec | cel | clv | kpv | ump | pvz | miv | clm | drv | ndp | prp | spn | mlm | cen | oce | pcp | cas | crc | naz_suboru </sup> 

- ``CEL`` - číslo evidenčného listu
- ``CLM`` - číslo listu mapy
- ``CLV`` - číslo listu vlastníctva
- ``CPA`` - číslo parcely (kmeňové číslo, poddelenie, diel)
- ``CPU`` - číslo pôvodného katastrálneho územia
- ``DON`` - kód druhu chránenej nehnuteľnosti
- ``DRP`` - kód druhu pozemku
- ``DRV`` - kód druhu vlastníckeho vzťahu
- ``MSS`` - miestna časť
- ``PCP`` - počet častí parciel určeného operátu
- ``PEC`` - súpisné číslo
- ``PKK`` - kód spôsobu využívania nehnuteľnosti
- ``PVZ`` - číslo zmeny
- ``UMP`` - príslušnosť parcely k zastavanému územiu obce
- ``VYM`` - výmera parcely v ml

**kn_katuz**:

<sup> gid | o_id | ku | ku_cislo | ku_nazov | g_k | stav_k | subor | geom </sup> 

**kn_kladpar**:

<sup> gid | o_id | ku | parckey | parcela | kmen | podlomenie | t | g_s | stav_k | subor | geom </sup> 

**kn_linie**:

<sup> gid | o_id | ku | g_k | stav_k | subor | geom </sup> 

**kn_lv**: (pridaný `slv` a `dst`)

<sup>row_id | ku | clv | psv | rzs | kpv | rzp | pvz | pep | ppl | slv | dst | crc | naz_suboru</sup> 

**kn_nj**: držiteľ, nájomca a iná oprávnená osoba

<sup> row_id | ku | cel | ico | naj | pvz | sek | sip | tid | crc | naz_suboru</sup>

- ``CEL`` - číslo evidenčného listu
- ``ICO`` - identifikačné číslo organizácie alebo rodné číslo
- ``NAJ`` - meno (názov) a adresa
- ``PKS`` - poznámka k sektoru
- ``VZK`` - číslo zmeny
- ``SEK`` - číslo sektora
- ``SIP`` - kód sídla

**kn_pa**: parcela registra C evidovaná na katastrálnej mape (nehnuteľnosť)

<sup> row_id | parckey | ku | cpa | vym | kvv | drp | don | pkk | mss | pec | cel | clv | kpv | ump | pvz | miv | clm | drv | prp | spn | ndp | dn1 | dn2 | dn3 | dn4 | dn5 | dn6 | dn7 | dn8 | mlm | cen | oce | cas | crc | naz_suboru </sup> 

- ``CEL`` - číslo evidenčného listu
- ``CLM`` - číslo listu mapy KN-CLV - číslo listu vlastníctva
- ``CPA`` - číslo parcely (kmeňové číslo, poddelenie, diel)
- ``DON`` - kód druhu chránenej nehnuteľnosti
- ``DRP`` - kód druhu pozemku
- ``DRV`` - kód druhu vlastníckeho vzťahu
- ``MSS`` - miestna časť
- ``PEC`` - súpisné číslo
- ``PKK`` - kód spôsobu využívania nehnuteľnosti
- ``PVZ`` - číslo zmeny
- ``UMP`` - príslušnosť parcely k zastavanému územiu obce
- ``VYM`` - výmera parcely v m2

**kn_pk**:

<sup> row_id | ku | ump | cpk | npk | cpu | crc | naz_suboru</sup> 

**kn_popis**:

<sup> gid | o_id | ku | text | g_k | g_u | g_h | g_f | g_d | stav_k | subor | geom 
</sup> 

**kn_pv**: právne vzťahy

<sup> row_id | ku | idc | clv | pcs | idt | idn | cde | drf | poz | pvz | kpv | idu | crc | naz_suboru</sup> 

- ``CDE`` - označenie časti listu vlastníctva
- ``CLV`` - číslo listu vlastníctva
- ``PCS`` - poradové číslo spoluvlastníka
- ``POZ`` - znenie časti listu vlastníctva
- ``PVZ`` - číslo zmeny

**kn_uov**:

<sup> gid | o_id | ku | parckey | parcela | kmen | podlomenie | t | stav_k | subor | geom</sup> 

**kn_uz**:

<sup> row_id | ku | cel | sip | sek | pks | pvz | rzp | kpv | ppe | ico | uzi | tid | naj | crc | naz_suboru</sup> 

**kn_vl**: vlastník (pridané `psc`)

<sup>  row_id | ku | clv | pcs | cit | men | pvz | kpv | ico | pcz | sta | rci | stb | vla | tvl | tuc | dru | pri | mno | rod | tip | prv | mev | rov | tiz | ulc | cpo | mst | psc | dop | stt | tid | crc | naz_suboru </sup> 

- ``CIT`` - čitateľ zlomku spoluvlastníckeho podielu
- ``CLV`` - číslo listu vlastníctva
- ``ICO`` - identifikačné číslo organizácie, rodné číslo, dátum narodenia alebo iný identifikátor
- ``MEN`` - menovateľ zlomku spoluvlastníckeho podielu
- ``PCS`` - poradové číslo spoluvlastníka
- ``PVZ`` - číslo zmeny
- ``RCI`` - rodné číslo alebo dátum narodenia partnera pri bezpodielovom spoluvlastníctve manželov
- ``VLA`` - meno (názov) a adresa

**kn_zappar**:

<sup> gid | o_id | ku | g_k | stav_k | subor | geom</sup> 

**kn_znacky**:

<sup> gid | o_id | ku | g_s | g_u | g_m | stav_k | subor | geom</sup> 

**kn_zuob**:

<sup> gid | o_id | ku | stav_k | subor | geom </sup> 