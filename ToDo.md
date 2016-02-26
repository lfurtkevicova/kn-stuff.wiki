### ToDo

- v súboroch `sql/graficke_udaje.sql` sa tvorí ``END;COMMIT;``, čo nie je správne
- *kn_bpej, kn_nj, kn_uz* - doplniť **všetky** atribúty
- *kn_bp, kn_cs, kn_lv, kn_pa* - doplniť atribúty **crc, subor**
- *kn_ep* - doplniť **pcp, crc,subor**
- *kn_pk* - doplniť **npk, cpu, crc, subor**
- *kn_pv* - doplniť **idu,crc,subor**
- *kn_vl* - doplniť **tid,crc,subor**
- ošetriť to, aby adresár so vstupnými dátami mohol obsahovať aj medzery
- proces vytvorenia rôznych schém, nie iba 'kataster', napríklad podľa k.u.
- dokončiť veci ohľadom FPT; pri novej štruktúre vstupných adresárov, t.j. SPI* a VGI* - ak SPI obsahuje *.fpt, použi *.fpt, inak použi *.dbf
(to FPT mi nie je úplne jasné, zatiaľ je to ako *Comment*) 

### Poznámky

- prepojenie (reláciu) medzi SPI a SGI zabezpečujú identifikátory – údaje, ktoré ich jednoznačne spoja


