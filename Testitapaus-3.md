### Testitapaus ID  : 3

  * Testitapauksen suunnittelija: Sara Sallinen
  * Testitapauksen hyväksyjä: Pertti Perkkola
  * Luontipvm : 02.03.2017

### Päivityshistoria

* Versio 0.1 - 29.03.2017 - Pertti - Testitapaus luotu

### Testitapauksen kuvaus

Tällä testillä pyritään testamaan arvioinnin jättämistä järjestelmään.

### Lähde testille

Minkä pohjalta testi on suunniteltu?

* Testi on suunniteltu [Ominaisuus 3: Opinnäytetyön arviointi](https://github.com/sarasall/Ohjelmistotestaus--ja-suunnittelu/wiki/Ominaisuus-1-sis%C3%A4%C3%A4nkirjautuminen#ominaisuus-1-sis%C3%A4%C3%A4nkirjautuminen)-pohjalta

### Alkutilanne (Pre-state): 

* Käyttäjällä on voimassalolevat tunnukset palveluun
* Ohjaaja 1 on lisännyt arvioijille käyttöoikeudet arvioinnin antamiseen
* Ohjaaja 1 on lisännyt arvioijille käyttöoikeudet opinnäytetyön lukemiseen
* Käyttäjä on onnistuneesti kirjautunut palveluun
* Arvioijat ovat saaneet pyynnön arvioinnin suorittamiseen sähköpostiinsa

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