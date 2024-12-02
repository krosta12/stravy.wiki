# Stravy veebilehe projekti wiki

Stravy veebilehe projekti rühmatöö tegemisel lähtuvad rühmaliikmed järgnevatest põhimõtetest:

**Rühmaliige...**

1. teeb oma osa tööst
2. on kohal rühma kohtumistel
3. osaleb aktiivselt rühma aruteludes
4. saab oma ülesannetega kokkulepitud ajaks valmis
5. on avatud tagasisidele ja parandusettepanekutele
6. selgitab oma mõtteid arusaadavalt
7. on kursis tehtud tööde ja tähtaegadega

Rühma suhtluse jaoks eksisteerib messengeri kanal ning ülesannete ära jagamiseks on jagatud Google Sheets tabel, kuhu on võimalik märkida vastav ülesanne, tähtaeg ning selle eest vastutav rühmaliige.

**Praegune  tööjaotus**
- Kostiantyn: Esitab veebilehe ja repo lingi, tema githubis on kood
- Tristan: Esitab plaani, laeb enda kodulehele, teeb stiili
- Henri: Koostab veeblilehe vahearuande, teeb README.md faili.  
  
Lisaks sellele korraldab igaüks ühe koosoleku ning püüab tegeleda ühe lehega.


## Paigaldamine

1. **Kopeeri repositoorium oma arvutisse**  
   Terminalis liigu kataloogi, kuhu soovid projekti kloonida, ja klooni projekt järgmiselt:
    ```bash
    git clone https://github.com/krosta12/stravy.git
    ```  

2. **Mine projekti kausta**  
   Kui kloonimine on lõpetatud, liigu projekti kausta:
   ```bash
   cd stravy
   ```
   
3. **Veebilehe avamine brauseris**  
   Projekti vaatamiseks ava kaust, kuhu sa kloonisid projekti, ja ava fail nimega index.html. Projekti korrektseks vaatamiseks soovitame kasutada kohalikku serverit:
      *Kui kasutad VS Code'i, installi laiendus Live Server ja käivita see, paremklõpsates index.html ja valides Open with Live Server.
      *Alternatiivselt, kui sul on Python, saad käivitada lihtsa kohaliku serveri järgmise käsuga:
   ```bash
   python -m http.server
   ```
   Seejärel ava oma brauseris http://localhost:8000.

## Kasutamine
Veebileht sisaldab järgmisi kaustu:

- **CSS** - 
      Selles kaustas on kõik CSS failid, mis kujundavad veebilehe välimust. Iga fail on selgelt nimega, mis viitab selle kasutusalale.
   
- **pages** - 
      Selles kaustas on veebilehe HTML-lehed. Failide nimed viitavad sellele, millist lehte nad esindavad (nt menüü, ostukorv).
   
- **src** - 
      Selles kaustas on veebilehe erinevad ressursid, nagu JavaScripti failid ja pildid.
  
## Autorid
- [krosta 12](https://github.com/krosta12)
- [TristanSharashkin](https://github.com/TristanSharashkin)
- [henrilipping](https://github.com/henrilipping)
