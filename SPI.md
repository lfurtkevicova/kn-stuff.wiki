## Súbor popisných informácií SPI tvoria údaje o:

* katastrálnych územiach
* nehnuteľnostiach
* pozemkoch
* stavbách
* rozostavaných stavbách
* bytoch a nebytových priestoroch
* rozostavaných bytoch a nebytových priestoroch
* právach k nehnuteľnostiam
* vlastníkoch a iných osobách oprávnených z práv k nehnuteľnostiam
* zmenách v súbore popisných informácií
*sídelných a nesídelných názvoch.

Údaje sú usporiadané v 9 databázových súboroch (`*.dbf`):

1. súbor parciel registra C - `pa000000.dbf`
2. súbor parciel registra E - `ep000000.dbf`
3. súbor stavieb - `cs000000.dbf`
4. súbor bytových a nebytových priestorov - `bp000000.dbf`
5. súbor vlastníkov - `vl000000.dbf`
6. súbor užívateľov - `uz000000.dbf` (**!!!** zrušené ?)
7. súbor právnych vzťahov - `pv000000.dbf`
8. súbor listov vlastníctva - `lv000000.dbf`
9. súbor pôvodných katastrálnych území - `pk000000.dbf`

## Štruktúra súborov SPI - obsah:

*Údaje o __katastrálnom území__*

* kód a názov katastrálneho územia
* kód a názov obce
* kód a názov okresu
* kód a názov kraja
* výmeru katastrálneho územia
* ďalšie identifikačné údaje

<sup>
-nutnou výberovou podmienkou je kód resp. názov katastrálneho územia, prípadne kód a názov vyššieho územného celku
</sup>

*Údaje o pozemku evidovanom ako __parcela registra `C`__* 

* parcelné číslo,
* výmeru parcely,
* kód druhu pozemku,
* kód spôsobu využívania pozemku,
* kód druhu chránenej nehnuteľnosti,
* kód právneho vzťahu,
* kód umiestnenia pozemku,
* kód spoločnej nehnuteľnosti,
* číslo listu vlastníctva,
* ďalšie identifikačné údaje.

<sup>
-nutnou výberovou podmienkou je kód resp. názov katastrálneho územia a parcelné číslo
</sup>

*Údaje o pozemku evidovanom ako __parcela registra `E`__*

* parcelné číslo,
* výmeru parcely,
* kód druhu pozemku,
* kód právneho vzťahu,
* kód umiestnenia pozemku,
* kód spoločnej nehnuteľnosti,
* údaj o pôvodnom katastrálnom území,
* číslo listu vlastníctva,
* ďalšie identifikačné údaje.

<sup>
-nutnou výberovou podmienkou je kód resp. názov katastrálneho územia, parcelné číslo a kód pôvodného katastrálneho územia
</sup>

*Údaje o __stavbe__ evidovanej v katastri* 

* súpisné číslo stavby, ak je ním stavba označená,
* parcelné číslo pozemku, na ktorom je stavba postavená,
* kód druhu chránenej nehnuteľnosti,
* kód druhu stavby a opis stavby,
* kód umiestnenia stavby,
* číslo listu vlastníctva,
* ďalšie identifikačné údaje.

<sup>
-nutnou výberovou podmienkou je kód resp. názov katastrálneho územia a súpisné číslo stavby, prípadne parcelné číslo
</sup>

*Údaje o __rozostavanej stavbe__ evidovanej v katastri*

* parcelné číslo pozemku, na ktorom bude stavba postavená,
* kód druhu stavby a opis stavby,
* kód umiestnenia stavby,
* číslo listu vlastníctva,
* ďalšie identifikačné údaje.

<sup>
-nutnou výberovou podmienkou je kód resp. názov katastrálneho územia a parcelné číslo
</sup>

*Údaje o __byte alebo nebytovom priestore__* 

* súpisné číslo stavby,
* číslo vchodu,
* číslo poschodia,
* číslo bytu alebo nebytového priestoru,
* kód druhu priestoru,
* kód druhu nebytového priestoru,
* podiel na spoločných častiach domu, spoločných zariadeniach domu, na príslušenstve a úpravu práv k pozemku alebo spoluvlastnícky podiel k pozemku alebo k priľahlému pozemku,
* číslo listu vlastníctva,
* poradové číslo vlastníka bytu alebo nebytového priestoru,
* ďalšie identifikačné údaje.

<sup>
-nutnou výberovou podmienkou je kód resp. názov katastrálneho územia, číslo vchodu, číslo poschodia, číslo bytu, číslo nebytového priestoru, druh priestoru, súpisné číslo stavby
</sup>

*Údaje o __rozostavanom byte alebo rozostavanom nebytovom priestore__* 

* súpisné číslo stavby, ak je ním stavba označená,
* číslo vchodu,
* číslo poschodia,
* číslo bytu alebo nebytového priestoru,
* kód druhu priestoru,
* kód druhu nebytového priestoru,
* podiel na spoločných častiach domu, spoločných zariadeniach domu, na príslušenstve a úpravu práv k pozemku alebo spoluvlastnícky podiel k pozemku alebo k priľahlému pozemku,
* číslo listu vlastníctva,
* poradové číslo vlastníka rozostavaného bytu alebo rozostavaného nebytového priestoru,
* ďalšie identifikačné údaje

<sup>
-nutnou výberovou podmienkou je kód resp. názov katastrálneho územia, číslo vchodu, číslo poschodia, číslo bytu, číslo nebytového priestoru, druh priestoru, súpisné číslo stavby, ak je ním stavba označená
</sup>

*Údaje o __právach k nehnuteľnostiam, bytom a nebytovým priestorom,rozostavaným bytom a rozostavaným nebytovým priestorom__*

* číslo listu vlastníctva,
* poradové číslo vlastníka,
* označenie práva k nehnuteľnosti alebo skutočnosti súvisiace s nehnuteľnosťou,
* ďalšie identifikačné údaje.

<sup>
-nutnou výberovou podmienkou je kód resp. názov katastrálneho územia, číslo listu vlastníctva, prípadne poradové číslo vlastníka
</sup>

*Pri údajoch o __vlastníkovi__ alebo inej oprávnenej osobe sa eviduje*

* číslo listu vlastníctva,
* poradové číslo vlastníka,
* kód účastníka právneho vzťahu,
* spoluvlastnícky podiel,
* ďalšie identifikačné údaje.

<sup>
-nutnou výberovou podmienkou je kód resp. názov katastrálneho územia, meno, priezvisko, prípadne rodné priezvisko alebo názov vlastníka nehnuteľnosti alebo inej oprávnenej osoby, dátum narodenia, rodné číslo alebo identifikačné číslo organizácie
</sup>

### KN
 * CDE - casti listu vlastnictva 
 * DNP - druh nebytoveho priestoru 
 * DON - druh ochrany nehnutelnosti 
 * DRP - druh pozemku 
 * DRF - druh poznamky
 * DRV - druh pravneho vztahu 
 * BNP - druh priestoru 
 * DRS - druh stavby 
 * PRP - prislusnost pozemku 
 * SNP - spolocne nehnutelnosti 
 * TUC - typ ucastnika 
 * TVL - typ vlastnika 
 * UMP - umiestnenie pozemku 
 * UMS - umiestnenie stavby 
 * PKK - sposob vyuzivania pozemku 

### Register katastralnych uzemi
 * CKU - cislo katastralneho uzemia 
 * NKU - nazov katastralneho uzemia 
 * COB - cislo obce

### Register obci
 * COB - cislo obce 
 * NOB - nazov obce 
 * COK - cislo okresu 

### Register okresov
 * COK - cislo okresu 
 * NOK - nazov okresu 
 * CKR - cislo kraja 

### Register krajov
* CKR - cislo kraja 
* NKR - nazov kraja 