# PostgreSQL
Web-palvelimen taustapalveluiden tuottamiseen tarvitaan tietokantapalvelin.
**PostgreSQL** ja sen **PostGIS**- laajennus ovat useimpien paikkatietoja tarjoavien sovellusten taustalla. PostreSQL-palvelimen voi asentaa Webmin-hallintasovelluksen avulla. Ainoastaan pääkäyttäjän salasana pitää määritellä erikseen joko komentoriviltä tai Usermin-työkalulla.

Palvelimen asennus käynnistetään avaamalla `UN-used Modules` ja valitsemalla sieltä PostgreSQL Server. Asennuksen jälkeen lisätään vielä mahdolliset puuttuvat `Perl`-moduulit, jos asennus ilmoittaa niiden puuttuvan. Ilmoituskentässä on painike, joka suorittaa niiden asennuksen.

Tämän jälkeen annetaan pääkäyttäjälle `postgres` salasanaksi esim. `Q2werty` ja tallennetaan käyttäjätiedot. Ulkopuoliset yhteydey sallitaan `Allowed Hosts`-painikkeella lisäämällä 192.168.222.0/24 Sallittujen koneiden listaan. 



![image](https://github.com/user-attachments/assets/06c1b7be-3445-441a-9d04-a2f2bdc44d2a)



Kaikki käyttäjät pääsevät näistä osoitteista kaikkiin tietokantoihin. Tämä luo rivin host all all 192.168.222.0/24 md5 tiedostoon pg_hba.conf. PostgreSQL v.15 ei kuitenkaan kuuntele oletuksena muita verkkokortteja kuin 127.0.0.1-korttia. Jos halutaan, että kone kuuntelee kaikkia verkkokortteja, lisätään rivi listen_addresses =  '*' tiedostoon postgresql.conf. Debian-asennuksessa tiedosto löytyy etc/postgresql/15/main-hakemistosta.

Kun `.conf`-tiedostoja on muokattu, palvelin on käynnistettävä uudelleen Webminin stop ja start-painikkeiden avulla tai annettava komentoriviltä komento `systemctl restart postgresql`.

# Hallintatyökalujen asentaminen

Windows-työasemaan asennetaan **PG Admin 4** - ohjelma [Pg Admin.org](https://www.pgadmin.org/download/pgadmin-4-windows/):n sivuilta. Jos koneessa on ennestään hallintaohjelma, se kannattaa poistaa kokonaisuudessaan ennen uuden version asentamista. Tietokantojen suunnittelua varten asennetaan **SQL Power Architect**-sovellus [Best of Bi](https://bestofbi.com/architect-download/):n sivuilta. Koska itse palvelin on asennettu Debian-alustalle, tarvitaan Windows-ajurit. **Java Database Connector (JDBC)** ajurit mahdollistavat SQL Power Architect-sovelluksen ja **DBeaver**-monitietokantasovelluksen käyttämisen. Ajurit ladataan [Postgresql.org](https://jdbc.postgresql.org/download/):n sivulta.

## PG Admin
PG Admin on ilmainen hallintatyökalu PostgreSQL-tietokantapalvelinten ylläpitoon. Sovelluksessa on runsaasti virheitä ja siitä syystä sitä kannattaa päivittää aina, kun ohjelma ilmoittaa uudesta päivityksestä. Tietokantayhteyden määrittely näyttää seuraavalta:


![kuva](https://github.com/user-attachments/assets/a6a63509-fb2a-42d9-bf52-767b544e4dfa)

Hallintaohjelma piilottaa hakemistopuun oletuksena. Sitä tarvitaan kuitenkin kyselyissä tietokantaobjektien tuomisessa kyselyikkunaan. Sen saa näkyviin muuttamalla asetuksia: `File - Preferences - Miscellaneous - User Interface - Layout - Classic`

## SQL Power Architect
Sovellukseen alussa lisättävä JDBC-ajurit. Ajurit lisätään. `.jar`-tiedostoina. Lisäys tapahtuu valikkoriviltä `Connections - Connection Manager - JDBC Drivers`. Ajureiden lisäyksen jälkeen luodaan yhteys tietokantapalvelimeen Connection Manager-työkalulla:


![kuva](https://github.com/user-attachments/assets/e8a9a54e-e89c-477d-ac29-596b7d8d2524)

Yhteyden luomisen jälkeen on aina syyt testata yhteyden toiminta. `Test Connection`-painikkeella.


## DBeaver
Yhteys tietokantaan luodaan painikevalikosta "pistoke"-painikkeen avulla. Tietokannan tyypiksi valitaan PostgreSQL, ja annetaan tietokannan yhteystiedot:


![kuva](https://github.com/user-attachments/assets/a42c04d4-4c69-467c-9113-4c336fc3ff63)

Valitsemalla `Show all databases`-ruudun, yhteys näyttää palvelimen kaikki tietokannat. Yhteyden toiminta varmistetaan `Test Connection`-painikkeella.

## Käyttöoikeudet
Tietokantoihin liittyviä käyttöoikeuksia voidaan määritellä sekä komentopohjaisesti, että PG Admin ja DBeaver-sovelluksien graafisista käyttöliittymistä. PostgreSQL:n käyttäjähallinta on erittäin pelkistetty. Käyttäjästä ja käyttäjäryhmästä käytetään termiä **rooli** (role). Jos roolin avulla voi kirjautua, kyseessä on käyttäjätunnus (user, login). jos roolilla ei ole kirjautumisominaisuutta, se on ryhmä.


![kuva](https://github.com/user-attachments/assets/d56f9e43-0fe8-45a2-b4b6-642c9bda6427)

Kuvan yläosassa olevat oikeudet mahdollistavat pääkäyttöoikeuksien antamisen (Super User). Create role oikeuden omaava käyttäjä voi tehdä uusia käyttäjätunnuksia ja ryhmiä. Create Database-oikeuden omaava käyttäjä voi luoda itse omia tietokantoja palvelimelle. Tietokannan luoja on ns.`OWNER`, jolla on tietokantaan täydet oikeudet. Replication-oikeuden omaava käyttäjä voi tehdä tietokannasta kopioita toiselle tietokantapalvelimelle. Yleensä tämä oikeus antaa myös oikeuden tehdä varmuuskopioita tietokannasta. Bypass RLS-oikeus mahdollistaa rivikohtaisten (Row Level Security) käyttöoikeusasetusten ohittamisen.

Sekä käyttäjälle, että ryhmälle voidaan määritellä käyttöoikeuksia eri tietokantoihin. Oikeudet ilmenevät seuraavasta taulukosta:

| Nimitys | Oikeus |
|---|---|
`SELECT` | Lukea tiedot
`USAGE` | Proseduurin ja funktioiden suoritus
`INSERT` | Lisätä tietoa
`UPDATE` | Muokata tietoa
`DELETE` | Poistaa tietoa
`TRUNCATE` | Poistaa kaikki tiedot
`CREATE` | Luoda tietokantaobjekteja
`GRANT` | Myöntää oikeuksia
`REFERENCES` | Määritellä relatioviittauksia
`TRIGGER` | Käyttää liipaisimia


> :bulb: Termi `TRUNCATE` voi virheilmoituksissa myös tarkoittaa sitä, että syötetty tieto ei mahdu sille varattuun tilaan taulussa. Truncate -> katkaista

Käyttöoikeudet kannattaa ensisijaisesti määritellä käyttäjäryhmille (rooleille, joilla ei ole Login-oikeutta) ja liittää sitten yksittäiset käyttäjät näihin ryhmiin. DBeaver ei kuitenkaan tarjoa mahdollisuutta käyttäjien ryhmään lisäämiseen, vaan se on tehtävä PGAdmin-sovelluksessa.


![kuva](https://github.com/user-attachments/assets/069b8458-08e7-472b-a731-979df6304d3e)

Jos käyttäjä on jo luotu DBeaver-ohjelmassa, käyttäjätunnus avataan PGAdmin-sovelluksessa ja sitä päästään muokkaamaan valitsemalla ominauuudet (properties) hiiren 2-painikkeella. Ryhmäjäsenyydet ovat muokattavissa **Membership**-välilehdessä.

### Harjoitus
Laiterekisteriä käyttävät sekä organisaation tietotekniset palvelut, johto ja taloushallinto. Luo ryhmät näitä osastoja varten. Tarvittavat käyttöoikeudet ilmenevät seuraavasta taulukosta:

| Rooli | Kohde | Oikeudet |
|---|---|---|
Tietotekniset palvelut | Kaikki taulut | RWM
Johto | Kaikki taulut | R
Taloushallinto | Laite-taulu, Laitetyyppi-taulu | R
Liisa Lipevä | Kaikki taulut | RD

Oikeuslyhenteet:
* R (read) lukuoikeus
* W (write) tallennusoikeus
* M (Modify) muokkausoikeus
* D (delete) poisto-oikeus

Joissakin yhteyksissä käytetään myös lyhennettä CRUD, jossa C on Create, R Read, U Update (päivitys/muokkaus), D Delete (poisto)

Luo seuraavat käyttäjät:

| Käyttäjä | Ryhmät joihin kuuluu |
|---|---|
Jakke Jäynä | Tietotekniset palvelut
Calle Keckelberg | Tietotekniset palvelut, Johto
Harri Herkkäusko | Johto
Assi Kalma | Taloushallinto, Johto
Tuittu Kiukkunen | Taloushallinto
Liisa Lipevä | Osastosihteerit, Tietotekniset palvelut