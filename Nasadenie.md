## Nasadenie

Stiahnutie zdrojového kódu nástroja 'kataster-import'

```sh
$ git clone https://github.com/imincik/kataster-import.git
```

### Vytvorenie Python `venv` 

*venv* - virtuálne prostredie v podobe fyzického adresára, ktorý obsahuje unix-ovú štruktúru s binárkami, atď.

```sh
$ virtualenv --system-site-packages $HOME/venvs/kataster-import
$ source $HOME/venvs/kataster-import/bin/activate
```

### Inštalácia pomocou `setup.py`

```sh
$ cd kataster-import
$ sudo python ./setup.py install
$ pip install -r requirements.txt
```

* bez inštalácie

```sh
$ cd kataster-import
$ pip install -r requirements.txt
$ source ./env-setup.sh
```

<sup>
Pokračovať na [Vstupné dáta](wiki/Vstupne-data).
</sup>
