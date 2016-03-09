_Dokumentácia k nástroju na konverziu a import grafických a popisných katastrálnych dát Slovenskej republiky do GIS, viď. [lfurtkevicova/kataster-import](https://github.com/lfurtkevicova/kataster-import) a [SKKN tool ako nový zásuvný modul v QGIS](https://github.com/lfurtkevicova/kn-stuff/wiki/SKKN-tool)._

#### English short description

_This tool helps users to use Slovak land registry data (cadastral data) in exchange formats created by The Geodesy, Cartography and Cadastre Authority of Slovak republic, in QGIS. Exchange formats ``*.vgi`` and ``*.dbf`` are firstly converted to **CAD** files ``*.dgn``, **Shapefile** files ``*.shp`` and **SQL** files ``*.sql`` and then they are imported to PostgreSQL database. Plugin is based on shell tool created by Marcel Dancak, Peter Hyben and Ivan Mincik, see [original repository](https://github.com/imincik/kataster-import). It is only useful and dedicated for processing in Slovak republic for people having access to Cadastre data. There is no reason to use it for other purposes. For more information, see [lfurtkevicova/kataster-import](https://github.com/lfurtkevicova/kataster-import) and [SKKN tool as new QGIS plugin](https://github.com/lfurtkevicova/kn-stuff/wiki/SKKN-tool)._

<p style="text-align: center;"><a href="http://i.imgur.com/JSjmtVm.png"><img class="aligncenter wp-image-765" src="http://i.imgur.com/JSjmtVm.png" alt="SKKN tool" width="700" /></a></p>

### OBSAH

* [Nasadenie](wiki/Nasadenie) - postup pri nasadení, inštalácii nástroja
* [Vstupné dáta](wiki/Vstupne-data) - požiadavky na uloženie vstupných dát
* [Použitie](wiki/Pouzitie) - návod na použitie nástroja
* [Vysvetlivky ku grafickým dátam KN](wiki/SGI)
* [Vysvetlivky k popisným dátam KN](wiki/SPI)
* [Príklady v praxi](wiki/Priklady-v-praxi)

Užitočné linky:

* [Úrad](http://www.skgeodesy.sk/sk/) geodézie, kartografie a katastra SR
* [Metodický návod](http://svf.uniza.sk/kgd/materialy/KN2/MN74.20.73.21.00.pdf) na tvorbu VKM
* [Usmernenie](http://www.skgeodesy.sk/files/slovensky/ugkk/kataster-nehnutelnosti/technicke-predpisy-ine-akty-riadenia/usm_ugkk-sr_13_2013.pdf) Úradu geodézie, kartografie a katastra Slovenskej republiky z 23. 04. 2013, ktorým sa ustanovuje používanie mapových značiek v mape katastra, v súbore prevzatých meraní a v operáte geometrického plánu (značkový kľúč)
* [Automatizované poskytovanie informácií](http://www.skgeodesy.sk/files/slovensky/ugkk/kataster-nehnutelnosti/aktuality/berg_vasek_tlac.pdf) z katastrálneho operátu oprávneným vykonávať geodetické a kartografické činnosti a zabezpečenie rutinnej prevádzky informačných systémov rezortu na softvérovej úrovni
* [Smernica](http://svf.uniza.sk/kgd/materialy/KN2/S74.20.73.84.00.pdf) na prevádkovanie automatizovaného infrmačného systému geodézie, kartografie a katastra z 22. novembra 1999, rep. S 74.20.73.84.00 Úradu geodézie, kartografie a katastra Slovenskej republiky
* [Spracovanie dát slovenského katastra](http://gis.vsb.cz/GISacek/GISacek_2011/papers/kisztner.pdf) pre webgistechnológie a ich implementácia 

#### Dáta z katastra pre konkrétne katastrálne územie (príklad):

* SPI000000
    * `BP000000.dbf`
    * `CS000000.dbf`
    * `EP000000.dbf`
    * `LV000000.dbf`
    * `PA000000.dbf`
    * `PK000000.dbf`
    * `PV000000.dbf`
    * `PV000000.fpt`
    * `VL000000.log`
* VGI000000
    * `BJ000000.vgi`
    * `KN000000_0_0.vgi`
    * `sgi000000.log`
    * `UO000000_0_0.vgi` 
    
    -prípadne aj `KN000000_0_0_I.vgi`