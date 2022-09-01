# Tietoturvan määritelmä
Tietoturvan klassiseen määritelmään kuuluu 3 osa-aluetta:
1. Luottamuksellisuus (Confidentality)
2. Eheys (Integrity)
3. Käytettävyys (Availability)

Nykyisin ajateellan että näiden lisäksi on huolehdittava myös

4. Pääsynvalvonnasta (Access control)
5. Kiistämättömyydestä (Nonrepudiation)

## Luottamuksellisuus
Tiedot ovat vain niihin oikeutettujen henkilöiden käytössä. -> käyttöoikeuksien hallinta

## Eheys
Tiedot ovat paikkaansa pitäviä ja liittyvät toisiinsa oikealla tavalla.

## Käytettävyys
Tiedot ovat  tarvitsijan saatavilla järjellisessä ajassa. Tiedot eivät pääse häviämään tai yhteydet
tietovarastoihin eivät katkea liian pitkäksi ajaksi.

## Pääsynvalvonta
Ulkopuoliset henkilöt eivät pääse luvatta käyttämään laitteistoja tai tietoverkkoja.

## Kiistämättömyys
Tiedetään kuka tietojärjestelmiä käyttää ja voidaan osoittaa kuka teki muutoksia tietoihin tai katseli niitä. -> lokijärjestelmä ja
sähköinen tunnistus eli autentikaatio (authentication).

# Riskien hallinta
Tietoturvallisuuden ylläpito on osa riskien hallintaa. Siihen kuuluu riskien tunnistaminen(etsiminen, assesment), niiden vaikutusten arviointi (mitä
vaikuttaa, jos vahinko tapahtuu, evaluation) sekä miten riskeihin reagoidaan (counter measures).

## Riskikartoitus
Mitä vahinkoja on tapahtunut ja mitä voisi tapahtua -> realisoituneet riskit sekä tulevaisuus eli uhkakuvat.

## Vaikutusten arviointi
Mitä vahingon tapahtumien aiheuttaa organisaatiolle. Luokitus apuna:

*Hyväksyttävä riski -> ei vaikutusta toimintaan
*Tavanomainen riski -> haittaa toimintaa, taloudellisia menetyksiä
*Sietämätön riski -> toiminta keskeytyy tai päätös kokonaan, suuria taloudellisia menetyksiä, kenties konkurssi

Luokitus voi olla moniportainen tai yksinkertaistettu, kuten edellä.

## Riskin realisoitumisen todennäköisyys
Miten usein riski todennäköisesti realisoituu esim.

* Äärimmäisen harvoin 1 pistettä
* N. viiden vuoden sisällä 2 pistettä
* Vuoden parin välein 3 pistettä
* Useammin 4 pistettä

![Riskienevaluointi](https://user-images.githubusercontent.com/88777556/187872499-4cd6bc92-c53e-40aa-9207-c7ee7f02cfc9.png)

Organisaation ylin johto määrittää hyväksyttävän riskin rajat eli kuinka yleinen tai vaikutuksiltaan suuri riski voidaan hyväksyä.

## Riskeihin varautuminen

Riskeihin voi (ainakin 150 standardin mukaan) reagoida ainoastaan 3:lla tavalla

* Hyväksytään riski, otetaan tietoisesti riski, koska vahinko on vaaraton tai äärimmäisen harvinainen
* ""Pienennetään riskiä"", tehdään varotoimenpiteitä, ettei vahinkoa sattuisi -> varaudutaan
* Siirretään riski jonkun muun kannettavaksi -> ulkoistaminen tai vastavakuutukset

# RASEKO:n tietojärjestelmät

Rasekolla on n. 400 yksittäistä työasemaa, joitakin omia palvelimia sekä pilveen sijoitettuja tietojärjestelmiä. RASEKOn tietotekniset palvelut
ylläpitävät kampusalueen verkkoja. Internet-yhteyksistä  vastaa 3 vuoden välein kilpailutettava operaattori.

![Tietoturvallisuus Raseko](https://user-images.githubusercontent.com/88777556/187895183-dadde531-3885-45f8-a777-7f6d4cc04b71.png)

# Riskikartoitus
Tehtävänäsi on lähteä ryhmäsi kanssa miettimään riskejä:
* "Mikä tapahtuma voisi vaarantaa tietoturvallisuuden?"
* "Mihin tietoturvallisuuden osa-alueeseen tai -alueisiin se vaikuttaisi?"

Kartoituksen apuvälineenä käytetään miellekarttoja (mind map), jolloin tapahtumien (incident) väliset yhteydet saadaan näkyviin.
