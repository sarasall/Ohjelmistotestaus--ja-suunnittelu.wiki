### Testitapaus ID  : 5

  * Testitapauksen suunnittelija: Sara Sallinen
  * Testitapauksen hyväksyjä: Pertti Perkkola
  * Luontipvm : 02.03.2017

### Päivityshistoria

* Versio 0.1 - 29.03.2017 - Pertti - Testitapaus luotu

### Testitapauksen kuvaus

Tällä testillä pyritään testamaan keskitetyn keskiarvon näkymistä järjestelmässä.

### Lähde testille

Minkä pohjalta testi on suunniteltu?

* Testi on suunniteltu toiminnallinen vaatimus FR7-pohjalta (Järjestelmässä tulee näkyä arviointien keskitetty keskiarvo)

### Alkutilanne (Pre-state): 

* Käyttäjällä on voimassalolevat tunnukset palveluun
* Vähintään kaksi arvioijaa on jättänyt arvionsa järjestelmään
* Järjestelmään on kirjauduttu Ohjaaja 1, Ohjaaja 2 tai Opiskelijan tunnuksilla

### Testiaskeleet (Test Steps)

Askel ja odotettu tulos

 1. Step - Järjestelmän valikosta valitaan välilehti "Opinnäytetyö" 
 2. Step - Opinnäytetyön valikosta valitaan "Arvioinnit"
 3. Step - "Arviointi"-välilehdeltä valitaan "Aloita arviointi"
 4. Step - Jätetään arvioinnit 1-5 asteikoilla kaikkiin kohtiin
 5. Step - Jätetään vapaamuotoinen kommentti opinnäytetyöstä
 6. Step - Valitaan "Tallenna arvio"
 7. Step - Järjestelmä tallentaa jätetyn arvion järjetestelmään 
 8. Step - Käyttäjä saa ilmoituksen opinnäytetyön onnistuneesta arvioinnista
 9. Step - Järjestelmä ilmoittaa automaattisesti jätetystä arvioinnista Opiskelijalle sähköpostitse

### Huomioitava testin aikana

* Mikäli arvioinnissa tapahtuu virhe, saa käyttäjä tästä ilmoituksen

### Testin lopputilanne (End-State)

Arvioinnin jättäminen onnistui suunnitelman mukaan.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Onnistunut testi