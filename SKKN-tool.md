## Zásuvný modul SKKN tool

SKKN tool Plugin, resp. zásuvný modul pre QGIS umožňuje prácu s dátami slovenského katastra nehnuteľností. Ide o prvý prototyp pluginu.
Pracuje s dátami výmenného formátu súborov geodetických informácií``*.vgi`` pre grafické dáta a s popisnými dátami vo formáte ``*.dbf`` alebo ``*.fpt``. Tieto dáta v prvom kroku konvertuje na **CAD** súbory ``*.dgn``, **Shapefile** súbory ``*.shp`` a **SQL** súbory ``*.sql`` a následne ich importuje do databázy PostgreSQL.

![SKKN tool plugin](https://github.com/lfurtkevicova/kn-stuff/blob/master/doc/screen/skkntool.png?raw=true)

Zdrojový kód zásuvného modulu **SKKN tool** možno stiahnuť ako súčasť repozitára **kn-stuff** (dočasné riešenie).

```sh
$ git clone git@github.com:lfurtkevicova/kn-stuff.git
```

Adresár ``skkn-tool`` treba následne buď prekopírovať do zložky `` ~/.qgis2/python/plugins`` alebo vytvoriť link ako

```sh
$ cd .qgis2/python/plugins
$ ln -s <'kn-stuff' git repository>/skkn_tool skkn_tool
```

Potom je potrebné zásuvný modul prepojiť s nástrojom ``kataster-import``.

```sh
$ cd .qgis2/python/plugins/skkn_tool
$ ln -s <'kataster-import' git repository> kataster-import
```

Po spustení programu QGIS je zásuvný modul dostupný v *Plugins > Manage and install plugins*. Do lišty *Search* zadáme názov, zaškrtneme
existujúci modul a potvrdíme tlačislom ``OK``. Od tejto chvíle je plugin dostupný z hlavnej lišty alebo z *Plugins* ako **SKKN tool**. Navyše je v hlavnej lište nová ikona SKKN tool, viď. obrázok nižšie. 

![SKKN tool plugin - install plugin](https://github.com/lfurtkevicova/kn-stuff/blob/master/doc/screen/qgis_plugin.png?raw=true)

![SKKN tool plugin - plugin in toolbar](https://github.com/lfurtkevicova/kn-stuff/blob/master/doc/screen/qgis_workspace.png?raw=true)

### Spustenie zásuvného modulu

Po spustení sa otvorí diaógové okno, kde je potrebné nastaviť cestu k adresáru so vstupnými dátami ``SPI`` a ``VGI``. Môžu to byť buď adresáre alebo ``*.zip`` súbory.

![SKKN tool plugin - data selection](https://github.com/lfurtkevicova/kn-stuff/blob/master/doc/screen/plugin_1.png?raw=true)

Spustením *Convert all data* sa obsah zvoleného adresára prekonvertuje na **CAD** súbory ``*.dgn``, **Shapefile** súbory ``*.shp`` a **SQL** súbory ``*.sql``. Výstupy sú uložené v tom istom adresári ako vstupné dáta.

Následne je možné dáta importovať do schémy `kataster`, ktorá je súčasťou PostgreSQL databázy. Intuitívne možno použiť tlačidlá `Create Schema, Import data to Schema` a `Delete Schema`. Voľba `Test` slúži na spustenie testovania importu. 

![SKKN tool plugin - convert](https://github.com/lfurtkevicova/kn-stuff/blob/master/doc/screen/plugin_2.png?raw=true)

![SKKN tool plugin - import](https://github.com/lfurtkevicova/kn-stuff/blob/master/doc/screen/plugin_3.png?raw=true)

![SKKN tool plugin - test](https://github.com/lfurtkevicova/kn-stuff/blob/master/doc/screen/plugin_4.png?raw=true) 

Novú schému s názvom `kataster` premenujeme napríklad so zásuvným modulom *DB Manager*. Pri ďalšom použití luginu SKKN tool sú všetky schémy viditeľné v ComboBox-e schém.

![SKKN tool plugin - schemas](https://github.com/lfurtkevicova/kn-stuff/blob/master/doc/screen/plugin_4.png?raw=true)   

<sup>
Pokračovať na [Príklad použitia v praxi](Priklady-v-praxi).
</sup>
