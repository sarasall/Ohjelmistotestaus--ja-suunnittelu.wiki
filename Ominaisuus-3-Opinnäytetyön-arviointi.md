# Ominaisuus 3: Opinnäytetyön arviointi

* Ominaisuuden vastuuhenkilö: Sara Sallinen
* Status: Ehdotus

### Kuvaus

Opinnäytetyön arviointi tapahtuu arviointityökalun kautta kirjautumisen jälkeen. Arviointityökalun arvioinnissa noudatetaan JAMkin yhteisiä arviointikriteerejä, joiden yhdenmukaisuus varmistetaan tekemällä sivustolle yhtenäisen osion, missä valitaan arvioit opinnäytetyön eri osa-alueista arvoasteikolla 1-5. Tämän lisäksi arviointiin on mahdollista jättää vapaamuotoinen kommentti, jotta opiskelija voi tarvittaessa muokata opinnäytetyötään ennen lopullista palautusta.

### Tärkeimmät ominaisuusten liittyvät käyttötapaukset (Use Cases)

Tätä käyttötapausta voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Use Case 2 Arviointi](https://github.com/sarasall/Ohjelmistotestaus--ja-suunnittelu/wiki/UseCase2)


### Mahdolliset käyttäjätarinat (User Storys)

* _Oppilaana haluan arvioinnin olevan selkeästi muotoiltu, että arviointien tekeminen on helpompaa_
* _Ohjaajana haluan jättää vapaamuotoisia kommentteja, että palaute on moniulotteisempaa_

### Ominaisuuteen liittyvät käyttöliittymänäkymät tai mockup

![](https://github.com/sarasall/Ohjelmistotestaus--ja-suunnittelu/blob/master/ominaisuus3.png)


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Käyttäjä näkee ilmoituksen onnistuneesta arvioinnin jättämisestä
* Käyttäjä näkee ilmoituksen epäonnistuneesta arvioinnin jättämisestä
* Käyttäjän on pakko jättää jokaiseen kohtaan arviointi
* Käyttäjä voi ohittaa vapaamuotoisen kommentin jättämisen
* Mikäli arvioija ei ole reagoinut sähköpostiin tulleeseen arviointipyyntöön, saa hänmuistutuksen X-ajan kuluttua automaattisesti

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Opiskelijalla tulee olla voimassaolevat tunnukset
* Arvioijilla tulee olla käyttöoikeus arvioinnin jättämiseen

### Ominaisuuteen liittyvät rajaukset

* Jätettyjä arviointeja ei pysty muokkamaan toisen henkilön tunnuksilla


### Ominaisuuuteen liittyävät testitapaukset

| Testi  | Testin lähde  | Kuka vastaa  |
|:-: | :-:|:-:|
| [Testitapaus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  | Use Case 1  |  |
| [Testitapaus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  |  |  |
| [Testitapaus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  | Use Case 2 |  |
| [Testitapaus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  | Vaatimus REQ001 |  |
| [Testitapaus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  |  |  |
| [Testitapaus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  |  |  |


###  Aikataulu

| Status | |
|:----:|:----:|
| Hyväksytty/ Hylätty | Hyväksytty |
