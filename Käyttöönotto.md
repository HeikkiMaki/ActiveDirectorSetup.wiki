# Käyttöönotto

## Valmistelut ennen käyttöönottoa
Hakemistopalvelimella pitää olla kiinteä IP-osoite, eikä sen nimeä voi muuttaa enää hakemistopalvelun käyttöönoton jälkeen. Kun käyttöjärjestelmä on asennettu, **Server Manager**-ohjelmalla määritellään palvelimen nimi, IP-asetukset, aikavyöhyke ja tarvittaessa otetaan IE Enhacced Configuration -asetus pois käytöstä pääkäyttäjältä.

![Server Manager sovelluksen ikkuna](https://github.com/HeikkiMaki/ActiveDirectorSetup/blob/main/docs/pictures/ServerManager.png)

_Server Manager -ohjelmalla tehdää käyttöönotto valmistelu ja varsinainen ActiveDirectory-roolin lisäys_

Ensimmäisessä vaiheesa vaihdetan tietokoneen nimi ja IP-osoite

![Computer Settings](https://github.com/HeikkiMaki/ActiveDirectorSetup/blob/main/docs/pictures/ComputerSettings.png)

_Tietokoneen nimi (1) ja IP-osoite (2) sekä aikavyöhyke (3) on muutettava ennen AD-roolin lisäystä.
Tarvitaessa muutetaan sallituja selainsivujen asetuksia (4) ja etäkäyttöasetukset (5)._

Seuraavassa kuvassa on päivitetyt asetukset, jotka toimivat luokan A253 HyperV-ympäristössä.

![HyperV-ympäristön vaatimat asetusmuutokset](https://github.com/HeikkiMaki/ActiveDirectorSetup/blob/main/docs/pictures/CorrectedSettings.png)

