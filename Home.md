# Synobs - weather observations RoR application
Sovelluksen tarkoitus on kerätä ilmatieteen laitoksen avoimesta rajapinnasta säähavaintoasemat ja niiden dataa sekä näyttää näistä kiinnostavia arvoja kuten päivän ylin ja alin lämpötila. Kaikkea haluaami toiminnallisuutta en kerennyt vielä toteuttamaan. Sovellukseen voi myös rekisteröityä, jolloin käyttäjä voi lisätä haluamansa havaintoasemat suosikiksi. Käyttäjän omalla sivullä näytetään nämä suosikkiasemat ja niiden kuluvan päivän lämpötilan ääriarvot.

## Käyttöohje
Observations stations -sivulta voi katsoa kaikki havaintoasemat ja nimeä klikkaamalla näkee tarkempaa tietoa asemasta. Sisäänkirjautunut käyttäjä voi päivittää asemalista, jolloin tarkastetaan IL:n rajapinnasta olisiko uusia asemia tarjolla. Myöhemmin tuo toiminnallisuus siirretään vain admin-käyttjille

Daily observations sivulla näkyy kuluvan päivän lämpötilojan ääriarvot jokaiselta asemalta. Update todays temperatures nappulasta saa päivitetyt lukemat. Sivun kehitys on vielä pahasti kesken.

Lisäksi sovelluksessa on toiminnat käyttäjätilin luomiseen, sisäänkirjautumiseen sekä omien suosikkiasemien katseluun omalta sivulta, ym.

Ns. raakahavainnot eivät ole tällä hetkellä käytössä, koska kaikkien havaintojen tallentaminen tietokantaan oli liian hidasta. Tämän projektin puitteissa ei ollut tarpeeksi aikaa hoitaa tallennusta taustalla, mutta tämänkin voisi toteuttaa myöhemmin.

## Datamalli
5 tietokantataulua:
User, Observation station, Observation, Daily observation, Favourite station.
Favourite station taulu on many-to-many yhteyden yhdistävä taulu.

![Datamalli](https://raw.githubusercontent.com/joomoz/synobs/master/Datamalli.png)

## Testausperiaate
Testattu rspecillä kattavasti kaikki toiminnallisuudet. Ainoastaan havaintojen haun tesi ei toimi oikein. Ongelma on stubaamisessa, koska muuten koodi toimii oikein. Tappelin tämän kanssa loppuun asti, koska tästä on kiinni se onko kattavuus yli 90% vai nykyinen n. 53%. Koodissa on lisäksi paljon kommentoituja koodirivejä, joissa on valmista toiminnallisuutta jotka otan myöhemmin käyttöön kun kerkeän.

## Työaikakirjanpito
* 19.03.2017 - 2h - Projektin alustus, aiheen valinta ja railsin asennus uuteen ympäristöön.
* 24.03.2017 - 3h - Testailua Ilmatieteen laitoksen avoimen datan rajapinnan kanssa ja tulevien tietokantataulujen suunnittelua.
* 25.03.2017 - 2h - Luotu havaintoasemille MVC -härpäkkeet ja alustettu hieman fmi_apia.
* 27.03.2017 - 2h - Luotu raakile fmi:n asemadata parserille.
* 02.04.2017 - 6h - Sovellus hakee havaintoasemat ja osan niiden tiedoista FMI:n avoimesta rajapinnasta tietokantaan. Sovellus on nyt myös Herokussa.
* 09.04.2017 - 2h - Sovellus hakee havaintoasemille koordinaatit. Konffattu Travis, putki Herokuun ja CodeClimate käyttöön.
* 18.04.2017 - 2h - Tietokantataulu havainnoille. Lisäksi aloitettu havaintojen hakuskriptin teko.
* 19.04.2017 - 3h - Lisää säätöä Nokogirin kanssa, mutta havaintojen parsiminen ei ole vielä valmis.
* 23.04.2017 - 4h - Havaintojen linkkaus havaintoasemiin saatu toimimaan itsemääritellyllä id:llä.
* 24.04.2017 - 2h - Ulkoasua hiottu, lisätty linkkejä, infoa yms.
* 29.04.2017 - 10h - Lisätty käyttäjä(user) salasanalla sekä sessiot. Lisätty myös käyttäjälle mahdollisuus lisätä lempiasemia. 
* 30.04.2017 - 6h - Rspec specejä modeleille ja feature-testejä havaintoasemille. Lisäksi Coveralls konffattu toimimaan.
* 01.05.2017 - 5h - Lisää testejä ja kattavuus jo varsin hyvä. Lisäksi otettu käyttöön sivutus (pagination) asemat listaavalla sivulla.
* 02.05.2017 - 1h - Havaintoasemat päivitetään linkkiä painamalla eikä enää joka kerta kun indeksisivu ladataan.
* 10.05.2017 - 4h - Painimista havaintojen parsimisen kanssa.
* 11.05.2017 - 5h - Lämpötilojen haku toimii, kaikkien havaintojen haku ja näppärä tallentaminen työstössä.
* 13.05.2017 - 8h - Kaikkien havaintojen haku onnistui, mutta tietokantaan tallentaminen on liian hidasta. Pitää hieman miettiä uudelleen toteutusta.
* 14.05.2017 - 10h - Lisää testausta, asematiedoissa googlen kartta, bootstrappia muotoiluun, daily_observations taulu päivän havaintoarvoilla, ym.

Yhteensä 77 tuntia.