# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](Asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](Sidosryhmät ja profiilikuvaukset)
* [Sidosryhmäkuva](Sidosryhmäkuva)
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Tämän vaatimusmäärittelyn tarkoituksena on suunnitella mahdollisimman selkeästi tilaajan, eli Karo Saharisen pyynnöstä opinnäytetyön arviointiin tarkoitetuttu digitaalinen työkalu, mikä helpottaa kaikkien opinnäytetyön arviointiprosessiin osallistuvien henkilöiden työtaakkaa ja selkeyttää ja yhtenäistää arviointikriteerejä. 

### Palvelukuvaus

Tilaaja haluaa palvelun, eli opinnäytetyön arviointityökalun olevan digitaalinen työkalu, minkä avulla opinnäytetyön arvioiminen helpottuu eri osapuolten välillä verrattuna nykyiseen toimintatapaan. Opinnäytetyön arviointityökalun tulee toimia järjestelmänä, johon Ohjaaja 1 lataa viimeisimmän versionsa oppilaan tekemästä opinnäytetyöstä kun se on hyväksytty arvioitavaksi. Järjestelmästä lähtee sähköpostilla pyyntö kaikille opinnäytetyön arvioijille (ohjaaja 1, ohjaaja 2, tilaaja, vertaisarvioija ja itseisarvioija) arvioida opinnäytetyö ja linkki järjestelmään arviointia varten Järjestelmään pääsee kirjautumaan esimerkiksi opiskelijatunnuksella. 

Järjestelmässä kaikki arvioijat  pääsevät lukemaan opinnäytetyön ja jättämään omat arvionsa sisällöstä numeerisella kavakkeella sekä jättämään kommentteja vapaamuotoiseen tekstikenttään. Sivustolla on näkyvissä mikäli jokin arvioijista ei ole jättänyt arviotaan. Lisäksi sivustolta nähdään jätettyjen arviointejen keskitetty keskiarvo. Kun kaikki ovat tehneet opinnäytetyön arvioinnin, menee opiskelijalle tästä sähköpostilla tieto, ja hän voi tehdä kommenttien ja arviointien perusteella tarvittavat muutokset opinnäytetyöhönsä. Kun opiskelija on tehnyt muutokset, saavat kaikki osapuolet jälleen arviointipyynnön sähköpostiin. Tätä jatkuu niin pitkään, että opiskelija käy täppäämässä opinnäytetyönsä valmiiksi. Tämän jälkeen kaikki saavat tiedot valmistuneesta opinnäytetyöstä ja opinnäytetyöpalaveri sovitaan. Ennen palaveria opinnäytetyö käy kielitarkistuksessa. IT-instituutin henkilökunta tekee lopullisen arvioinnin ja kirjaa arvosanan arviointityökaluun. Valmis työ poistuu arviointityökalusta ja siirtyy Theseukseen.

### Vaatimusmäärittelytyön tilaaja

Vaatimusmäärittelyn tilaajana toimii Jyväskylän Ammattikorkeakoulun IT-Instituutin koulutusvastaava Karo Saharinen.

### Vaatimusmäärittelyn toimittaja

Vaatimusmäärittelyn toimittaa Jyväskylän Ammattikorkeakoulun opiskelija Sara Sallinen.

## Asiakastarina

Asiakastarina oppilaan Unna Munakas näkökulmasta

Oppilas on opinnoissaan siinä pisteessä, että aloittaa opinnäytetyön tekemisen. Hän saa työnantajaltaan opinnäytetyölle aiheen. Hän ilmoittaa koulutusvastaavalle aiheen ja saakin koulutusvastaavalta sähköpostiin tiedon aiheen hyväksymisestä. Koulutusvastaava siirtää opinnäytetyön Ohjaaja 1:lle, jonka opiskelija työstää opinnäytetyötään. Kun opiskelija on viimein saanut työnsä lähes valmiseen versioon, viedään opinnäytetyö arviointityökaluun Ohjaaja 1 toimesta. 

Opiskelija saa ilmoituksen sähköpostiinsa itsearviointia varten ja voi samalla tarkistaa ovatko muut arvioijat jo jättäneet arvionsa. Opiskelija voi käydä tarkistelemassa arvioiden keskiarvoa ja katsomassa jätettyjä kommentteja. Kun kaikki osapuolet ovat tehneet arvioinnin, saa opiskelija tästä tiedon sähköpostiinsa ja voi tehä arviointien perusteella muutoksia opinnäytetyöhönsä. Muutosten jälkeen tehdään taas arvioinnit uudelleen ja tarvittavat muutokset. Kun opiskelija on tyytyväinen opinnäytetyöhänsä, käy hän merkitsemässä työn valmiiksi arviointityökalusta ja jää odottamaan opinnäytetyöpalaverissa päätettyä arvosanaa.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

Alla linkit asiakasprofiileihin:

* [Unna Munakas](Asiakasprofiili1)
* [Jussi Jukanpoika](Asiakasprofiili2)
* [Jorma Jortikka](Asiakasprofiili3)
* [Lille Hacker Leskelä](Asiakasprofiili4)
* [Seppo Sepittäjä](Asiakasprofiili5)
* [Minna Manninen](Asiakasprofiili6)

## Sidosryhmäkuva (Stakeholder map)

![Tähän tulee kartta](https://github.com/sarasall/Ohjelmistotestaus--ja-suunnittelu/blob/master/sidosryhmakartta1.png)

## Asiakaspolku (Customer Journey)

![](https://github.com/sarasall/Ohjelmistotestaus--ja-suunnittelu/blob/master/Asiakaspolku.png)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 

## Yleiset käyttötapaukset (General Use Cases)

### Use Case 1: 

* [Opinnäytetyön lataaminen arviointityökaluun](UseCase1)

![](https://github.com/sarasall/Ohjelmistotestaus--ja-suunnittelu/blob/master/UseCaseOPNLataus.png)

### Use Case 2: 

* [Opinnäytetyön arviointi](UseCase2)

![](https://github.com/sarasall/Ohjelmistotestaus--ja-suunnittelu/blob/master/UseCase2OPNarviointi.png)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| FR1 | Järjestelmään pääsee kirjautumaan JAMKin tunnuksilla | Toiminnallinen | Kuka vastaa | 
| FR2 | Järjestelmästään voi muokata käyttöoikeuksia | Toiminnallinen | Kuka vastaa | 
| FR3 | Järjestelmä ilmoittaa sähköpostilla kun opinnäytetyö on valmis arvioitavaksi | Toiminnallinen | Kuka vastaa | 
| FR4 | Järjestelmä lähettää sähköpostilla muistutuksen mikäli arviointia ei ole tehty x-aikaan mennessä | Toiminnallinen | Kuka vastaa | 
| FR5 | Järjestelmään pitää pystyä jättämään vapaamuotoisia kommentteja arviointilomakkeeseen | Toiminnallinen | Kuka vastaa | 
| FR6 | Opinnäytetyötä voi selata pdf-muodossa nettiselaimen kautta| Toiminnallinen | Kuka vastaa | 
| FR7 | Järjestelmässä tulee näkyä arviointien keskitetty keskiarvo | Toiminnallinen | Kuka vastaa | 
| FR8 | Arviointeja suoraan voi nähdä Ohjaaja 1, Ohjaaja 2 ja Opiskelija | Toiminnallinen | Kuka vastaa | 
| FR9 | Opiskelijan-näkymässä tulee olla nappi, mistä hän voi hyväksyä opinnäytetyön valmiiksi | Toiminnallinen | Kuka vastaa | 

## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| NFR1 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| NFR2 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| NFR3 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| NFR4 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| NFR5 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 

### Suorituskyky? (Performance)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 

### Luotettavuus?


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 


### Tietoturva?


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 

### Käytettävyys



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi


qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

![](https://openclipart.org/image/800px/svg_to_png/236916/1452485143.png&disposition=attachment)


## Tärkeimmät tunnistetut ominaisuudet (Features)

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


