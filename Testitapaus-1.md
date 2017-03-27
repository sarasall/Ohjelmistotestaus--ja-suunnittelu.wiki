### Testitapaus ID  : 1

  * Testitapauksen suunnittelija: Sara Sallinen
  * Testitapauksen hyväksyjä: Pertti Perkkola
  * Luontipvm : 02.03.2017

### Päivityshistoria

* Versio 0.1 - 29.03.2017 - Pertti - Testitapaus luotu

### Testitapauksen kuvaus

Tällä testillä pyritään testamaan sisäänkirjautumisen onnistumista JAMKin tunnuksilla ja väliaikaisilla tunnuksilla.

### Lähde testille

Minkä pohjalta testi on suunniteltu?

* Testi on suunniteltu [Ominaisuus 1: Sisäänkirjautuminen](https://github.com/sarasall/Ohjelmistotestaus--ja-suunnittelu/wiki/Ominaisuus-1-sis%C3%A4%C3%A4nkirjautuminen#ominaisuus-1-sis%C3%A4%C3%A4nkirjautuminen)-pohjalta

### Alkutilanne (Pre-state): 

* Opiskelijalla on voimassaoleva opiskeluoikeus 
* Opiskelijalla/JAMKin työntekijällä tulee olla voimassaolevat tunnukset
* Ohjaaja 1 on tilannut työnantajalle/tilaajalle väliaikaiset tunnukset

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Step - Käyttäjä siirtyy järjestelmän sivustolle
 2. Step - Käyttäjä valitsee kirjautumistavan (JAMK-tunnukset tai väliaikaiset tunnukset)
 3. Step - Käyttäjä syöttää käyttäjätunnuksen
 4. Step - Käyttäjä syöttää salasanan
 5. Step - Käyttäjä klikkaa Kirjaudu-sisään painiketta
 6. Step - Järjestelmä tarkistaa tunnusten oikeellisuuden
 6. Step - Käyttäjä on kirjautunut sisälle palveluun

### Huomioitava testin aikana

* Mikäli käyttäjän tunnukset eivät ole aktiiviset tai salasanaa syötetään väärin, saa hän siitä virheilmoituksen

### Testin lopputilanne (End-State)

Kirjautuminen järjestelmään onnistui ongelmitta.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Onnistunut testi