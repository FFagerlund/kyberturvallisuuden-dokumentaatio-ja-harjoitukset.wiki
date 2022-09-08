# Tietoturvan määritelmä
***
Tietoturvan klassiseen määritelmään kuuluu 3 osa-aluetta:
1. Luottamuksellisuus (confidetality)
2. Eheys (integrity)
3. Käytettävyys (availability)


Nykyisinajatellaan, että näiden lisäksi on huolehdittava myös 

4. Pääsynvalvonnasta (access control)
5. Kiistämättömyydestä (nonrepudiation)

## Luottamuksellisuus
Tiedot ovat vain niihin oikeutettujen henkilöiden käytössä. -> käyttöoikeuksien hallinta 

## Eheys 
Tiedot ovat vain paikkaansa pitäviä ja liittyvät toisiinsa oikealla tavalla.

## Käytettävyys
Tiedot ovat tarvitsijan saataviööa järjellisessä ajassa. Tiedot eivät pääse häviämään tai yhteydet
tietovarastoihin eviät katkea liian pitkäksi ajaksi.

## Pääsynvalvonta
Ulkopuoliset henkilöt eivät pääse luvatta käyttämään laitteistoja tai tietoverkkoja.

## Kiistämättömyys
Tiedetään kuka tietojärjestelmiä kayttää ja voidaan osoittaa kuka teki muutoksia tietoihin tai katseli niitä. -> lokijärjestelmät ja sähköinen tunnistus
eli autentikaatio (authentication). 

# Riskienhallinta
***
Tietoturvallisuuden ylläpitö on osa riskienhallintaa. siihen kuuluu riskien tunnistaminen (etsiminen), niiden vaikutusten arviointi (mitä vaikuttaa, jos vahinko tapahtuu)  sekä miten riskeihin reagoidaan.

## Riskitarkoitus
Mitä vahinkoja on tapahtunut ja mitä voisi tapahtua -> realisoituneet riskit ja potentiaaliset riskit sekä tulevaisuus eli uhkakuvat. 

## vaikutusten arviointi
mitä vahingon tapahtuminen aiheuttaa organisaatiolle. luokitus apuna:

* Hyväksyttävä riski -> ei vaikutusta toimintaan
* Tavanomainen riski -> haittaa toimintaa, taloudellisia menetyksiä
* Sietämätön riski -> toiminta keskeytyy tai päättyy kokonaan, suuria taloudellisia menetyksiä, kenties konkurssi

Luokitus voi olla moniportainen tai yksinkertaistettu, kuten edellä.

## Riskin realisoitumisen todennäköisyys
Miten usein riski todennäkoisetsi realisoituu esim.

* Äärimmäisen harvoin 0 pistettä 
* N. viiden vuoden sisällä 1 pistettä
* Vuoden-parin välein 2 pistettä
* Useammin 3 pistettä

![riskien evaluonti drawio](https://user-images.githubusercontent.com/111054156/187885342-2a6003e4-9308-4e5c-9c34-d6c36ee24619.png)

:cherry_blossom::cherry_blossom::cherry_blossom::cherry_blossom::cherry_blossom::cherry_blossom::cherry_blossom::cherry_blossom::cherry_blossom:

Organisaation ylin johto määrittelee hyväksyttävän riskin rajat eli kuinka yleinen tai vaikutuksiltaan suuri riski voidaan hyväksyä.

## Riskeihin varautuminen
Riskeihin voi (ainakin ISO standardien mukaan) reagoida ainoastaan 3:lla tavalla

* Hyväksytään riski, otetaan tietoisesti riski, koska vahinko on vaaraton tai äärimmäisen harvinainen
* Pienennetään riskiä, tehdään varotoimenpiteitä, ettei vahinkoa sattuisi -> varaudutaan
* Siirretään riski jonkun muun kannettavaksi -> ulkoistaminen tai vastuuvakuutukset

# RASEKO:n tietojärjestelmät
***

Rasekolla on n.400 yksittäistä työasemaa, joitakin omia alvelimia sekä pilveen sijoitettuja tietojärjestelmiä. RASEKO:n tietotekniset palvelut ylläpitävät kampuksalueen verkkoja. Internet-yhteyksistä vastaa 3 vuoden välein kilpailutettava operaattori.


![rasekon tieto järjestelmä](https://user-images.githubusercontent.com/111054156/187895130-0f49233c-37bd-48d5-8759-8a5fc5f7bdcd.png)

## Riskikartoitus
Tehtävänä on lähteä ryhmän kanssa miettimään riskejä
* "mikä tapahtuma voisi vaarantaa tietoturvallisuuden"
* "Mihin tietoturvallisuuden osa-alueiseen tai - alueisiin se vaikuttaisi?"

Kartoituksen apuvälineenä käytetään miellekarttoja (mind map), jolloin tapahtumien (incident) väliset yhteydet saadaan näkyviin

[mindmap](https://github.com/eeroleppalehto/Kyberturvallisuus/blob/main/docs/Pictures/TietoturvaMindMap.png)







