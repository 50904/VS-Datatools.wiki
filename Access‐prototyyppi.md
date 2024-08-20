# Protoilu
Silloin, kun halutaan näyttää asiakkaalle sovelluksen toimintaa, tehdään usein ns. 
prototyyppejä. Web-sovelluksissa käytetään usein Figmaa. C#-sovelluksiin se ei kuitenkaan sovellu,
jolloin voi käyttää Office-paketin Access-lomakkeita, käyttöliittymän suunnitteluun ja esittelyyn.

# SQL Server näkymät
Käyttöliittymässä tarvitaan usein useammasta taulusta saatavia tietoja tai joudutaan yhdistämään eri
sarakkeiden tietoja. Luomalla näkymiä  tietokantapalvelimeen saadaan tarvittavat tiedot. Seuraavassa
esimerkissä luodaan näkymä, jolla yhdistetään Sukunimi ja etunimi yhdeksi tiedoksi Access:n
yhdistelmäruutua (combo box) varten:
```sql
USE [Laite]
GO

/****** Object:  View [dbo].[LainaajaLista]    Script Date: 20/08/2024 9.53.33 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[LainaajaLista]
AS
SELECT        TOP (100) PERCENT LainaajaID, Sukunimi + ' ' + Etunimi AS Kokonimi
FROM            dbo.Lainaaja
GO

```
Näkymää hyödynnetään seuraavassa lomakkeessa:

![MSACCESS_OhUNFggX7B](https://github.com/user-attachments/assets/8e03e161-9eca-4c72-b02a-660e36ba298d)

Sovellusta varten tarvitaan seuraavat näkymät

* Lainassa olevat laitteet: lainauspäivä on määritelty, palautuspäivä puuttuu
* Vapaat laitteet, ei lainauspäivää, joka olisi tänään tai tulevaisuudessa ja palautuspäivä kirjaamatta
*Laitteet, joista varaus nyt tai tulevaisuudessa

:bulb: NULL-arvot, suurempi tai yhtäsuuri, joukko-opillinen erotus (EXCEPT)
