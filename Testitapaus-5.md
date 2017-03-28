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
 3. Step - "Arviointi"-välilehdeltä tarkastellaan "Arviointien tila"-näkymää, alapuolella näkyvissä vastanneiden arviot

### Huomioitava testin aikana

* Mikäli järjestelmään on kirjauduttu vertaisarvioijan/tilaajan tunnuksilla, ei hän näe arviointien keskitettyä keskiarvoa

### Testin lopputilanne (End-State)

Virheellisesti merkityn käyttöoikeuden vuoksi myös tilaajan väliaikaisilla tunnuksilla oli näkyvissä arviointien tila. Korjataan.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* FAIL: Virheelliset käyttöoikeudet