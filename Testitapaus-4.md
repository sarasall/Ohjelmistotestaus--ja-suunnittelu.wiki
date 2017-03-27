### Testitapaus ID  : 4

  * Testitapauksen suunnittelija: Sara Sallinen
  * Testitapauksen hyväksyjä: Pertti Perkkola
  * Luontipvm : 02.03.2017

### Päivityshistoria

* Versio 0.1 - 29.03.2017 - Pertti - Testitapaus luotu

### Testitapauksen kuvaus

Tällä testillä testataan kuinka oppilas hyväksyy lopullisen opinnäytetyönsä arvioitavaksi.

### Lähde testille


* Testi on suunniteltu toiminnallisen FR9-vaatimuksen pohjalta (Opiskelijan tunnuksilla tulee pystyä hyväksymään opinnäytetyö valmiiksi).

### Alkutilanne (Pre-state): 

* Käyttäjän tulee olla kirjautuneena onnistuneesti voimassaolevilla tunnuksilla järjestelmään
* Ohjaaja 1 on antanut arvioijille tarpeelliset käyttöoikeudet
* Kaikki ovat arvioineet opinnäytetyön
* Opinnäytetyö on valmis

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Step - Järjestelmän valikosta valitaan välilehti "Opinnäytetyö" 
 2. Step - Opinnäytetyön valikosta valitaan "Arvioinnit"
 3. Step - "Arviointi"-välilehdeltä valitaan "Opinnäytetyö valmis(ei voi kumota)"
 4. Step - Järjestelmä tarkistaa, että käyttäjä on varma opinnäytetyön merkitsemisestä valmiiksi
 5. Step - Valitaan "Kyllä"
 6. Step - Järjestelmä tallentaa tiedot 
 7. Step - Järjestelmä näyttää ilmoituksen onnistuneesta toimenpiteestä 
 8. Step - Ohjaaja 1 saa tiedon sähköpostiin valmiista opinnäytetyöstä
 
### Huomioitava testin aikana

* Opinnäytetyö voidaan kirjata valmiiksi ainostaan Opiskelijan ja Ohjaaja 1 oikeuksilla

### Testin lopputilanne (End-State)

Opiskelijan tunnuksilla opinnäytetyön merkitseminen valmiiksi onnistui. Ohjaaja 1 sai sähköpostiinsa tiedon valmistumisesta.
 
### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Testi onnistui oppilaan tunnuksilla opinnäytetyön hyväksymisen kannalta.