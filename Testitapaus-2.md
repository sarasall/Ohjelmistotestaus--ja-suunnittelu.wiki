### Testitapaus ID  : 2

  * Testitapauksen suunnittelija: Sara Sallinen
  * Testitapauksen hyväksyjä: Pertti Perkkola
  * Luontipvm : 02.03.2017

### Päivityshistoria

* Versio 0.1 - 29.03.2017 - Pertti - Testitapaus luotu

### Testitapauksen kuvaus

Tällä testillä pyritään testamaan opinnäytetyön lataamista arviointityökaluun

### Lähde testille


* Testi on suunniteltu Ominaisuus 2: Opinnäytetyön lataaminen arviointityökaluun](https://github.com/sarasall/Ohjelmistotestaus--ja-suunnittelu/wiki/Ominaisuus-2-Opinn%C3%A4ytety%C3%B6n-lataaminen-arviointity%C3%B6kaluun) -pohjalta

### Alkutilanne (Pre-state): 

* Käyttäjän tulee olla kirjautuneena onnistuneesti voimassaolevilla tunnuksilla järjestelmään


### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Järjestelmän menu valikosta valitaan välilehti Opinnäytetyö 
 1. Opinnäytetyön valikosta valitaan "Lataa"
 1. Järjestelmästä painetaa +-merkin kuvaa ja valitaan haluttu tiedosto
 1. Järjestelmä skannaa tiedoston virusten varalta
 1. Opinnäytetyö latautuu palveluun
 1. Käyttäjä saa ilmoituksen opinnäytetyön onnistuneesta lisäämisestä
 
### Huomioitava testin aikana

* Mikäli järjestenkö havaitsee viruksen tiedostossa, saa käyttäjä ilmoituksen
* Mikäli tiedosto on liian suuri, saa käytäjä ilmoituksen
* Mikäli lataaminen epäonnistuu, käyttäjä saa ilmoituksen

### Testin lopputilanne (End-State)

Suurikokoisen tiedoston lataaminen onnistui ilman ongelmia. 

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Testi onnistui