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

## Hakemistopalvelinroolin lisäys
ActiveDirectory-rooli lisätään koneen nimi ja IP-asetusmuutosten jälkeen. Roolin lisäksi ei valita muita roleja tai ominaisuuksia, joita ohjelma ei valitse automaatisesti. AD-roolin lisäyksen jälkeen voi valita asennetavaksi useampia rooleja samalla kertaa.

![AD-roolin valinta](https://github.com/HeikkiMaki/ActiveDirectorSetup/blob/main/docs/pictures/ADRole.png)

Kun rooli on valittu, ohjelma avaa automaattisesti ikkunan, jossa on listattu AD:n hallintaa liityvt työkalut. jotka asennetaan samalla. Muita ominaisuuksia ei valita näiden lisäksi.

Kun rooli ja siihen liityvä ominaisuudet on valitty on mahdollista tallentaa tehdyt valinnat tulevaisuuden automaattiasennuksia varten.

Palvelin voidaan käynnistää automaatisesti uudelleen roolin lisäyksien jälkeen. Tehdyt asetukset saadaan tallennttua XML-muodossa.

# Hakemistopalvelun asetukset
Roolin lisäyksen jälkeen käynnistetään palvelun konfigurointi-ohjelma.

![vmconnect_30iNUkaJDg](https://github.com/user-attachments/assets/86123ef1-ea83-47b3-8496-2998fae7ea36)

_Ohjelman voi käynnistää roolien lisäys -dialogista tai jos se on suljettu ilmoutuksista._

Konfigurointiohjelma tarjoaa mahdollisuuden kokonaan uuden AD-järjestelmän luomiseen ta uuden hakemistopalvelimen lisäämiseen olemassa olevaan järjestelmään.

![vmconnect_YfwRQ9BQe0](https://github.com/user-attachments/assets/8d62825d-497d-4606-a850-dbb8f8331f37)

_Ensin valitaan ollaanko lisäämässä palvelinta olemassa olevaan järjestelmään vai luodaanko uusi järjestelmä (forest) (1). Jos täydennetään olemassa olevaa järjestlemää annetaan toimialueen metsän nimi sekä käyttäjätunnus, jolla on oikeudet lisäämiseen (3)._

Kun luodaan kokonaisuudessa uusi järjestelmä luodaan **hakemistopuidenmetsä (forest)**. Hakemistopuut koostuvat **toimialueista (domain)**. Suurella yrityksellä saattaa olla useita toimialueita. Esim firma.com on metsä, jossa on toimialueena emea.firma.com, apac.firma.com ja latam.firma.com. Tarvittaessa toimialue voidaan myös vuodaan mös muodostaa pienemmistä osista, esim. finland.emea.firma.com. Pienissä ja keskisuurissa yrityksissä toimialue ja metsä ovat samoja.

![vmconnect_cjqivXLM37](https://github.com/user-attachments/assets/a09eae2d-602a-4c0b-96bb-4eef4ad0cc4d)

_Kuvassa luodaan uusi metsä ja samalla toimialue `firma.intra`. Toimialuepääte `intra` on tarkoitettu ainoastaan organisaation sisäiseen liikenteeseen._

Kun luodaan ensimmäinen hakemistopalvelin, samalla asennetaan DNS-palvelin ja koneesta tulee metsä hallitseva hakemistopalvelin **Global Catalog Server**.

 
![forestsettings](https://github.com/user-attachments/assets/83afe3d4-0b9f-4f8e-a168-66acd161e87c)

_Asetuksissa määritellän kuinka vanhoja Windows Server -versioita voi käyttää metsässä tai toimialueessa (1), asennetaanko DNS-palvelin (2) ja mikä on hakemistpalvelimen tietojen palautussalasana (3). Termi RODC viitta palvelimeen, jossa on tarvittavat tiedot, mutta jonka tietoja ei voi suoraan päivittää, vaan se saa tietonsa toiselta palvelimelta._

Koska toimialueen ja metsän verkkotyyppi on `intra`, sitä ei löydy internetin DNS-hierarkiasta. Tästä syystä saadaan varoitus siitä ettei ns. DNS-delegointia voida tehdä. Jos tyyppi olisi esim. `com` delegoinnissa kerrottaisiin com-päätteisestä vastaavlla internetin DNS-palvelimelle, mistä IP-osoite tämä organisaation DNS-palvelimet löytyvät. Verkkotyypit `intra` ja `local` on erityisesti tarkoitettu verkoille, joiden koneiden ei haluta missään tilanteessa näkyvän internetissä.

![Delegationwarning](https://github.com/user-attachments/assets/3f25d2e7-db6f-459d-9aa1-d72a3cf98b2a)



![Databasefolder](https://github.com/user-attachments/assets/ab151f1f-5592-4963-841b-8b962586cf1f)

Tehdyt asetukset kannata tallentaa, jolloin uudelleenasennus voidaan suorittaa PowerShell-skirpin avulla:

![Deploymenscript](https://github.com/user-attachments/assets/b2a0f907-01be-4284-8b07-c38f9ff2f0bb)



