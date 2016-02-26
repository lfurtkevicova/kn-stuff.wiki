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
existujúci modul a potvrdíme tlačislom ``OK``. Od tejto chvíle je plugin dostupný z hlavnej lišty alebo z *Plugins* ako **SKKN tool**. 

<sup>
Pokračovať na [Príklad použitia v praxi](wiki/Priklady-v-praxi).
</sup>
