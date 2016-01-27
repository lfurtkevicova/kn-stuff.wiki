## Súbor popisných informácií SPI KN 
<sup>WISKN (VÚGK), súbory `DBF`</sup>

* údaje o katastrálnych územiach
* údaje o nehnuteľnostiach
* údaje o pozemkoch
* údaje o stavbách
* údaje o rozostavaných stavbách
* údaje o bytoch a nebytových priestoroch
* údaje o rozostavaných bytoch a nebytových priestoroch
* údaje o právach k nehnuteľnostiam
* údaje o vlastníkoch a iných osobách oprávnených z práv k nehnuteľnostiam
* údaje o zmenách v súbore popisných informácií
* údaje o sídelných a nesídelných názvoch.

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

### Registre WISKN (tabuľky)

* RKR - register krajov (8)
    * CKR - číslo kraja 
    * NKR - názov kraja    
* ROK - register okresov (79)
    * COK - číslo okresu 
    * NOK - názov okresu 
    * CKR - číslo kraja     
* ROB - register obcí (2927)
    * COB - číslo obce 
    * NOB - názov obce 
    * COK - číslo okresu 
* RKU - register katastrálnych území (3559) 
    * CKU - číslo katastrálneho územia 
    * NKU - názov katastrálneho územia 
    * COB - číslo obce

### Číselníky WISKN

* CDE - kódy časti listu vlastníctva
* DON - kódy druhu chránenej nehnuteľnosti
* DNP - kódy druhu nebytového priestoru
* DPR - kódy druhu priestoru
* DRP - kódy druhu pozemku
* DRS - kódy druhu stavby
* DRV - kódy druhu právneho vzťahu
* IDU - kódy druhu identifikátora
* PKK - kódy spôsobu využívania pozemku
* SPN - kódy druhu spoločnej nehnuteľnosti
* UMP - kódy umiestnenia pozemku
* UMS - kódy umiestnenia stavby
* TUC - kódy typu účastníka
* TVL - kódy typu vlastníka

### Údajové tabuľky `DBF`

<sub>Objekty, nehnuteľnosti:</sub>

* `PA000000.dbf` - popisné údaje o parcelách registra C
* `EP000000.dbf` - popisné údaje o parcelách registra E
* `PK000000.dbf` - pôvodné katastrálne územia
* `CS000000.dbf` - popisné údaje o stavbách
* `BP000000.dbf` - popisné údaje o bytoch a nebytových priestoroch

<sub>Subjekty, účastníci právnych vzťahov:</sub>

* `VL000000.dbf` - údaje o vlastníkoch, správcoch, nájomcoch a iných oprávnených osobách z práv k nehnuteľnosti
* `UZ000000.dbf` - údaje o užívateľoch, nájomcoch a iných oprávnených osobách - zrušené (1.1.2005)

<sub>Právne vzťahy:</sub>

* `LV000000.dbf` - údaje o listoch vlastníctva (redundantné údaje)

<sub>Právne listiny:</sub>

* `PV000000.dbf` - údaje o listinách

<sub>História:</sub>

* `ZZ000000.dbf` - záznamy zmien údajov SPI KN

### Register katastrálnych konaní WRKN (CGS)

* V - údaje o konaní vo veci vkladu vlastníckeho práva alebo iného práva
* Z - údaje o konaní vo veci záznamu
* N - údaje o konaní vo veci nájmu
* X - údaje o konaní o oprave chýb v katastrálnom operáte
* Y - údaje o konaní o priestupkoch a o konaní o porušení poriadku na úseku GKK
* H - údaje o zmene hraníc k. ú.
* P - údaje na zápis poznámky
* G1 - údaje o overovaní GP
* G2 - údaje o overovaní geodetických činností na pozemkové úpravy
* G4 - údaje o overovaní zriadenia a aktualizácie PGB
* G5 - údaje o meraní alebo o digitalizácii a zobrazení predmetov, ktoré sa preberajú do základných štátnych mapových diel veľkej mierky, obsahuje údaje o overení ZPMZ
* R - listiny, ktoré súvisia s nehnuteľnosťou alebo s vlastníkom, najmä listina o zmene druhu pozemku, o zmene trvalého pobytu, o zmene priezviska fyzickej osoby, o zmene názvu právnickej osoby, žiadosť o zlúčenie listov vlastníctva a o zápis GP 
* O - námietky proti chybám v obnovenom katastrálnom operáte
* C - údaje o konaní ROEP
* UP - údaje o konaní o proteste prokurátora a upozornení prokurátora
