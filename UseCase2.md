## Use Case 2: Opinnäytetyön arviointi
![](https://github.com/sarasall/Ohjelmistotestaus--ja-suunnittelu/blob/master/UseCase2OPNarviointi.png)

### Laatija: Sara Sallinen

* Versio: 1.0 / 07.03.2017
* Prosessi: Opinnäytetyön arviointi

### Esitiedot/ehdot:

* Opiskelijalla on oltava JAMKissa opiskeluoikeus
* Oppilaalla oltava aihe minkä koulutusvastaava on hyväksynyt
* Koulutusvastaava on ilmoittanut hyväksytyn aiheen Ohjaaja 1:lle
* Arvioijilla on käyttäjätunnukset 
* Ohjaaja 1 on lisännyt arvioijille käyttöoikeudet opinnäytetyön arviointiin
* Ohjaaja 1 on ladannut opinnäytetyön arviointityökaluun

### Käyttäjät:

* [Unna Munakas (Opiskelija)](Asiakasprofiili1)
* [Jussi Jukanpoika (Vertaisopiskelija)](Asiakasprofiili2)
* [Jorma Jortikka (Ohjaaja 1)](Asiakasprofiili3)
* Ohjaaja 2
* [Seppo Sepittäjä (Tilaaja)](Asiakasprofiili5)
* [Minna Manninen (Koulutusvastaava)](Asiakasprofiili6)

### Käyttötapauksen kuvaus:
 
 1. Arviointityökalusta lähtee kaikille arvioijille sähköpostitse pyyntö opinnäytetyön arvioinnista ja linkki nettisivulle.
 2. Arvioijat jättävät arvioinnit.
 4. Opiskelija saa ilmoituksen sähköpostiinsa kun kaikki arvioinnit on jätetty.
 5. Opiskelija tekee muutokset opinnäytetyöhön ja päivittää uuden version työkaluun. 
 6. Opiskelija hyväksyy oppinnäytetyönsä valmiiksi kun kohdat 1-5 toistettu tarpeeksi monta kertaa.
 7. Ohjaaja 1 saa tiedon opinnäytetyön valmistumisesta.
 8. Opinnäytetyö lähtee kielitarkistukseen.
 9. Opinnäytetyöpalaveri pidetään ja arvosana annetaan.
 10. Arvosana kirjataan järjestelmään.

### Poikkeukset: 

 P1.1 Arvioija ei reagoi linkkiin - Järjestelmästä lähtee muistutus ajan x päästä 
 P6.1 Opiskelija ei käy hyväksymässä opinnäytetyötään valmiiksi - Järjestelmästä lähtee muistutus ajan x päästä

### Lopputulos:

* Opinnäytetyö on arvioitu ja se siirtyy Theseukseen. Tämän jälkeen opinnäytetyö poistuu arviointityökalusta.
