# Tapahtumakalenteri

Tapahtumia voi tarkastella valitsemalla "Kalenteri" yläpalkista. Sivulla voi listata kaikki, menneet tai tulevat tapahtumat. Klikkaamalla tapahtuman nimeä pääsee tapahtuman sivulle, jossa on tarkempia tietoja. Tapahtumasivulla kirjautunut käyttäjä voi ilmoittautua tapahtumaan tai perua ilmoittautumisensa, jos ajanhetki on oikea.

# Huutopussi

### Huutopussisivuja voi testata käyttäjätunnuksella tunnus: test, salasana: test
Tietojen näkyvyys tälläkin tunnuksella on hieman rajoitettua, sillä rating-systeemi on oikeasti kerhon käytössä. Kuitenkin tällä tunnuksella varmastikin pääsee monien oikeiden pelaajien tietoihin käsiksi ja pyytäisin, ettei niihin kajota.

Valitsemalla yläpalkista "Toiminta" -kohdan alasvetovalikosta "Kerhot", ja siellä klikkaamalla "Jätkäntappajat", pääsee Jätkäntappajien (huutopussikerhon) pääsivulle. Sieltä löytyy pelaajien ratingit ja mahdollisuus aloittaa uusia pelejä, jatkaa keskeneräisiä pelejä, lisätä uusi pelaajia ja lisätä pelituloksia suoraan. Ratingit lasketaan [Trueskill](http://research.microsoft.com/en-us/projects/trueskill/)-systeemin avulla ja paremmuusjärjestys perustuu "Vahvuus"-kenttään (Odotusarvo - 3*Keskihajonta).

Käyttäjät ja pelaajan luominen

Sivuston ylläpitäjän täytyy erikseen aktivoida sivun uudet käyttäjät, jotta he pääsevät käyttämään Jätkäntappajien sivuja. Aktivoitu käyttäjä voi liittyä ratingeihin luomalla pelaajan etusivulta. Tämä pelaaja linkittyy pelaajan käyttäjätunnukseen. Jos pelaajalinkitys on jo, lisätään vain uusi pelaaja ratinglistoille. Ylläpitäjä voi myöhemmin linkittää tämän pelaajan käyttäjälle. Uudella pelaajalla on aina odotusarvo 1500 ja keskihajonta 500.

Uusi peli aloitetaan valitsemalla pelaajat ja klikkaamalla "Aloita peli". Seuraavalla sivulla syötetään jokaisessa jaossa saadut pisteet ja jaon tiedot lomakkeeseen. Lyhyesti sanottuna sarakkeisiin, joissa lukee pelaajien nimet, laitetaan jaossa saadut pisteet, joita sivu laskee koko ajan yhteen, kunnes jommalla kummalla parilla on 500 pistettä. Loput kentät ovat vain tilastoja varten. Peliin saa rajattomasti lisää jakoja (Hand) napista "Lisää käsi".

Pelin tallennus

Jos kummallakaan parilla ei ole 500 pistettä, niin peli tallentuu "Keskeneräisiin peleihin", josta sitä voi myöhemmin jatkaa. Jos jommallakummalla parilla on 500 pistettä, niin tallennuksen yhteydessä ratingit päivittyvät automaattisesti.

Pääsivulla kohdasta "Lisää pelkkä pelitulos" voi jättää kirjoittamatta jakojen pisteet ja suoraan kertoa, ketkä voitti kenet ja päivittää ratingit.