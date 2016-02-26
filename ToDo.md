### Poznámky

- prepojenie (reláciu) medzi SPI a SGI zabezpečujú identifikátory – údaje, ktoré ich jednoznačne spoja.
- pri pôvodnom importe (starý kataster-import) tabuľky **kn_vl**, **kn_uz**, **kn_nj**, **kn_lv** a **kn_bpej** prázdne 

### ToDo

- *kn_bp, kn_cs, kn_lv, kn_pa* - doplniť atribúty **crc, subor**
- *kn_bpej, kn_nj, kn_uz* - doplniť **všetky** atribúty
- *kn_ep* - doplniť **pcp, crc,subor**
- *kn_pk* - doplniť **npk, cpu, crc, subor**
- *kn_pv* - doplniť **idu,crc,subor**
- *kn_vl* - doplniť **tid,crc,subor**

- ošetriť to, aby adresár so vstupnými dátami mohol obsahovať aj medzery
- test LOG (formát)
- proces vytvorenia rôznych schém, nie iba 'kataster'
- dokončiť 'stuff' ohľadom FPU; pri novej štruktúre vstupných adresárov, t.j. SPI* a VGI*; 
  ak SPI obsahuje *.fpt, použi *.fpt, inak použi *.dbf
- zmeniť screenshot
- ?umožniť aj zip files?
- 'subor' v tabuľkách SPI


