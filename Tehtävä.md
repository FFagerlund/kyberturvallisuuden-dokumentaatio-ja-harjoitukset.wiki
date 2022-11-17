# 1. Mitä tarkoittaa kryptojärjestelmä? Millaisista erilaisista algoritmeista kryptojärjestelmä koostuu? Mikä on kunkin algoritmin tehtävä kryptosysteemissä? (engl. Cryptosystem)

Kryptojärjestelmä on malli/rakenne, joka salaa tietoa lähettäjältä vastaanottajalle. Se koostuu algoritmeistä: yksi salausavaimen generointiin (encrypt) ja viestin salaukseen ja yksi viestin purkamiseen (decryption).

Kryptaus muuntaa tekstin ns. salatekstiksi (ciphertext), eli tavallinen selkokielinen teksti salataan matemaattisen algoritmin avulla.


![Untitled Diagramm drawio](https://user-images.githubusercontent.com/111054156/202388019-bbe2b1cc-96c6-4a86-8536-a3fc91cae039.png)

![image](https://user-images.githubusercontent.com/111054156/202390801-3400aa1e-d79d-4695-9c7d-b2bc3851bba9.png)

# 2. Millaisia erilaisia kryptojärjestelmiä historian saatossa on ollut? Mitä samaa ja mitä eriä niissä on? Mitä eroa on esimerkiksi symmetrisessä ja epäsymmetrisessä salauksessa? 

### Caesar Shift

Rooman armeija käytti Caesar Shift -salausta eli kirjain korvataan toisella kirjaimella. Vastaanottajalla täytyy olla tieto siitä, että mikä kirjain korvataan milläkin kirjaimella.

Salakirjoitus on tavallinen aakkosto, jota on käännetty vasemmalle tai oikealle tietyn määrän. Esimerkiksi tässä on Caesar-salaus, joka käyttää kolmen paikan kiertoa vasemmalle, mikä vastaa 23:n siirtoa oikealle.

![image](https://user-images.githubusercontent.com/111054156/202394317-f4cb9c4c-ed5c-4934-aa0c-cd6bb9e62a1f.png)


### The Enigma Code

Enigma oli salauslaite, jota natsi-Saksan sotilaskomento käytti koodaamaan strategisia viestejä ennen toista maailmansotaa ja sen aikana.

Enigma-kone tuotti koodattuja viestejä. Kirjoituskoneen kaltaisen näppäimistön sähköiset signaalit ohjattiin useiden pyörivien pyörien sekä liitäntälevyn läpi, jotka salasivat lähtöä, mutta tekivät sen tavalla, joka oli tulkittavissa oikeilla asetuksilla. Kaikilla koneen käyttäjillä piti olla joka aamu samat asetukset sillä salausta muutettiin päivittäin.

Matemaatikko Marian Rejewski päätteli Enigman pyörien sisällä olevan johdotuskuvion Ranskan salaisen palvelun toimittamien Enigman käyttöohjeiden avulla.

![image](https://user-images.githubusercontent.com/111054156/202400221-a681d678-e85f-4362-bb4c-cc333f1ceac6.png)
![image](https://user-images.githubusercontent.com/111054156/202400293-f4450a9a-28d0-4065-841e-b33650d77cb9.png)

## Erot ja yhtäläisyydet

|Erot|yhtäläisyydet|
|---|---|
|salaustekniikka| pystyy murtamaan|
| Eri purkutapa | vastaanottajalla purkuavain|

* Symmetrinen avaimen salaus: Käyttää samaa avainta viestin salaukseen ja salauksen purkamiseen.
* Epäsymmetrisen avaimen salaus: Käyttää kahta eri avainta viestin salaamiseen ja salauksen purkamiseen.

> Vanhat salaustekniikat käyttävät yleensä symmetristä salausta.


# 3. Mihin perustuu väite, että jokin kryptosysteemi on turvallinen tai turvaton?

Väite perustuu siihen, että kryptosysteemi on turvaton, jos se on helppo murtaa (käytetään heikkoa salausta ja salausavaimia) ja turvallinen jos se on vaikea murtaa (käytetään esim. epäsymmetristä salausta).


# 4. Mitä tarkoittaa yksisuuntainen funktio ja miten se toimii? Miksi ja mihin yksisuuntaisia funktioita käytetään?

Yleisesti sanottuna funktio on yksisuuntainen, jos funktio X:n on helppo toteuttaa Y, mutta vaikea invertoida sitä.

Niitä käytetään viestien todentamisessa ja digitaalisissa allekirjoituksissa.




# 5. Millaisia erilaisia hyökkäyksiä kryptosysteemejä kohtaan voidaan tehdä? Mitä seuraavat hyökkäystyypit ovat? Mitä ja mihin niitä käytetään? (crypto-it.net/eng/attacks ja https://www.opensourceforu.com/2013/05/cyber-attacks-explained-cryptographic-attacks/ ) 

* known-plaintext attack

KPA on salausanalyysin hyökkäysmalli, jossa hyökkääjällä on pääsy sekä selkeään tekstiin että sen salattuun versioon (salateksti).Sitä käytetään paljastamaan lisää salaisia ​​tietoja, kuten salaisia ​​avaimia ja koodikirjoja.

* chosen-plaintext attack 

CPA on salausanalyysin hyökkäysmalli, joka olettaa, että hyökkääjä voi saada salaustekstit selväkielisille teksteille. Hyökkäyksen tavoitteena on saada tietoa, joka vähentää salausjärjestelmän turvallisuutta.

* ciphertext-only attack 

COA on salausanalyysin hyökkäysmalli, jossa hyökkääjällä oletetaan olevan pääsy vain salatekstien joukkoon.

* chosen-key attack 

* Brute force 

* DoS/DDoS 

* man-in-the-middle 

* attack on two-time pad 

* KRACK attack 

* Frequency analysis 

* Meet-in-the-middle attack 

* Replay attack 

* Homograph attack 

* Dictionary attack















### Sources

* [Salauksen historia](https://interestingengineering.com/innovation/11-cryptographic-methods-that-marked-history-from-the-caesar-cipher-to-enigma-code-and-beyond)
* [salakirjoitusmenetelmät](https://www.secmeter.com/salakirjoitusmenetelmat.html)









