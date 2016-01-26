## Súbor geodetických informácií SGI tvoria:

* katastrálne mapy
* mapy určeného operátu
* geometrické plány
* záznamy podrobného merania zmien
* zoznamy súradníc
* údaje o spojení lomových bodov
* ďalšia geodetická dokumentácia.

<u>Katastrálna mapa</u> je polohopisná mapa veľkej mierky, ktorá zobrazuje všetky nehnuteľnosti a katastrálne územia evidované v katastri; pozemky sa v katastrálnej mape zobrazujú priemetom svojich hraníc do zobrazovacej roviny a označujú sa parcelnými číslami a spravidla značkami druhov pozemkov. Jedná sa o parcely registra `C`; vektorová katastrálna mapa obsahuje vrstvy

* **KATUZ** - hranica katastrálneho územia
* **ZUOB** - hranica zastavaného územia obce
* **KLADPAR** - hranice a čísla parciel registra C, symboly druhov pozemkov
* **ZAPPAR** - hranica druhov pozemkov, ktoré nie sú v KLADPAR
* **ZNACKY** - mapové značky okrem značiek druhov pozemkov
* **LINIE** - ďalšie prvky polohopisu (inžinierske siete, hranica CHKO ...)
* **POPIS** - sídelné a nesídelné názvy
* **TARCHY** - hranica vecného bremena
* **OBVODOKO** - hranica obvodu obnovy katastrálneho operátu
* **OBVODPPU** - hranica obvodu projektu pozemkových úprav

Iné:

* **POLYGON** - body podrobného polohového bodového poľa                     
* **BPEJ** - hranice areálov bonitovaných pôdno-ekologických jednotiek

<u>Mapa určeného operátu</u> je mapa veľkej mierky, ktorá zobrazuje hranice pôvodných pozemkov evidované v katastri nehnuteľností ako parcely registra `E`; jedná sa o pozemky, ktoré nie sú v teréne zreteľné a ktoré sú spravidla zlúčené do väčších celkov; vektorová mapa určeného operátu obsahuje vrstvu 

* **UOV** - hranice a čísla parciel registra E

### ATRIBÚTY

*KLADPAR*, súbor `kn_kladpar`

 * o_id (integer)       - ID objektu vo VGI subore
 * ku (integer)         - cislo katastralneho uzemia
 * parckey (string)     - jedinecny identifikator parcely
 * parcela (string)     - lomene cislo parcely
 * kmen (integer)       - kmenove cislo parcely
 * podlomenie (integer) - podlomenie parcely
 * t (string)           - umiestnenia cisiel parciel v tvare Y;X;H;U|X;Y;H;U|..., kde:
                          * Y a X su suradnice referencneho bodu textu
                          * H je vyska pisma v mm pre mierku uvedenu vo vete rozsahu vykresu
                          * U je uhol stocenia textu
 * g_s (string)         - umiestnenie symbolov spolu s ich atributmi v tvare Y;X;S;U;M|X;Y;S;U;M|..., kde:
                          * Y a X su suradnice symbolu
                          * S je kod symbolu
                          * U je uhol stocenia symbolu
                          * M je mierka zmensenia symbolu
 * stav_k (timestamp with timezone) - datum a cas aktualnosti udajov
 * subor (string)       - nazov suboru
 * geom (MULTIPOLYGON)


*UOV*, súbor `kn_uov`

 * o_id (integer)       - ID objektu vo VGI subore
 * parckey (string)     - jedinecny identifikator parcely
 * ku (integer)         - cislo katastralneho uzemia
 * parcela (string)     - lomene cislo parcely
 * kmen (integer)       - kmenove cislo parcely
 * podlomenie (integer) - podlomenie parcely
 * t (string)           - umiestnenia cisiel parciel v tvare Y;X;H;U|X;Y;H;U|..., kde:
                          * Y a X su suradnice referencneho bodu textu
                          * H je vyska pisma textu v mm pre mierku uvedenu vo vete rozsahu vykresu
                          * U je uhol stocenia textu
 * stav_k (timestamp with timezone) - datum a cas aktualnosti udajov
 * subor (string)       - nazov suboru
 * geom (MULTIPOLYGON)


*ZAPPAR*, súbor `kn_zappar`

 * o_id (integer)       - ID objektu vo VGI subore
 * ku (integer)         - cislo katastralneho uzemia
 * g_k (integer)        - kresliaci kluc linie. Linie musia mat K uvedenu na prvom bode. Vsetky nasledujuce spojenia preberaju
                          tuto hodnotu atributu. Pokial je na bode uvedena nova hodnota atributu K, je potrebne liniu
                          na tomto bode ukoncit a zacat dalsiu liniu s novou hodnotou K.
 * stav_k (timestamp with timezone) - datum a cas aktualnosti udajov
 * subor (string)       - nazov suboru
 * geom (LINESTRING)


*KATUZ*, súbor `kn_katuz`

 * o_id (integer)       - ID objektu vo VGI subore
 * ku (integer)         - cislo katastralneho uzemia
 * ku_cislo (integer)   - cislo katastralneho uzemia KU
 * ku_nazov (string)    - nazov susedneho kat. uzemia HKU
 * g_k (integer)        - kresliaci kluc linie. Linie musia mat K uvedenu na prvom bode. Vsetky nasledujuce spojenia preberaju
                          tuto hodnotu atributu. Pokial je na bode uvedena nova hodnota atributu K, je potrebne liniu
                          na tomto bode ukoncit a zacat dalsiu liniu s novou hodnotou K.
 * stav_k (timestamp with timezone) - datum a cas aktualnosti udajov
 * subor (string)       - nazov suboru
 * geom (LINESTRING)


*LINIE*, súbor `kn_linie`

 * o_id (integer)       - ID objektu vo VGI subore
 * ku (integer)         - cislo katastralneho uzemia
 * g_k (integer)        - kresliaci kluc linie. Linie musia mat K uvedenu na prvom bode. Vsetky nasledujuce spojenia preberaju
                          tuto hodnotu atributu. Pokial je na bode uvedena nova hodnota atributu K, je potrebne liniu
                          na tomto bode ukoncit a zacat dalsiu liniu s novou hodnotou K.
 * stav_k (timestamp with timezone) - datum a cas aktualnosti udajov
 * subor (string)       - nazov suboru
 * geom (LINESTRING)

*ZNACKY*, súbor `kn_znacky`

 * o_id (integer)       - ID objektu vo VGI subore
 * ku (integer)         - cislo katastralneho uzemia
 * g_s (integer)        - kod znacky (hodnota atributu S vo VGI)
 * g_u (real)           - uhol stocenia znacky
 * g_m (real)           - mierka zmensenia znacky
 * stav_k (timestamp with timezone) - datum a cas aktualnosti udajov
 * subor (string)       - nazov suboru
 * geom (POINT)


*POPIS*, súbor `kn_popisy`

 * o_id (integer)       - ID objektu vo VGI subore
 * ku (integer)         - cislo katastralneho uzemia
 * text (string)        - text
 * g_k (integer)        - kresliaci kluc textu
 * g_u (real)           - uhol stocenia textu
 * g_h (real)           - vyska pisma textu v mm pre mierku uvedenu vo vete rozsahu vykresu
 * g_f (integer)        - typ fontu
 * g_d (integer)        - vztazny bod textu
 * stav_k (timestamp with timezone) - datum a cas aktualnosti udajov
 * subor (string)       - nazov suboru
 * geom (POINT)


*ZUOB*, súbor `kn_zuob`

 * o_id (integer)       - ID objektu vo VGI subore
 * ku (integer)         - cislo katastralneho uzemia
 * stav_k (timestamp with timezone) - datum a cas aktualnosti udajov
 * subor (string)       - nazov suboru
 * geom (MULTIPOLYGON)


*BPEJ*, súbor `kn_bpej`

 * o_id (integer)       - ID objektu vo VGI subore
 * ku (integer)         - cislo katastralneho uzemia
 * bj (string)          - bonitna jednotka
 * stav_k (timestamp with timezone) - datum a cas aktualnosti udajov
 * subor (string)       - nazov suboru
 * geom (MULTIPOLYGON)


**parckey**, formát KKKKKKCCAAAAABBBD

 * KKKKKK               - kod katastralneho uzemia
 * CC                   - cislo povodneho uzemia (u parciel registra C vzdy 00)
 * AAAAA                - kmenove cislo parcely
 * BBB                  - podlomenie parcely
 * D                    - diel parcely

<sub>
-číslo s menším počtom cifier je zľava doplnené nulami
</sub>

