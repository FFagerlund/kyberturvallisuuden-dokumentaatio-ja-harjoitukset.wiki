# Käytettävyyden ylläpitö
***
## Varmuuskopiot
varmuuskopioinnin suunnittelussa huomioitava:
***
1. Media, johon varmistetaan: nauhat, levyt, pilvipalvelut
2. Miten usein varmuuskopiot tehdään, kuina kauan varmistaminen kestää -> varmuuskopiointistrategiat

* täysvarmistus ([Fullbackup](https://en.wikipedia.org/wiki/Backup)): kaikki tiedot varmistetaan ja kaikkien tiedostojen arkistointiatribuutti asetetaan
* Differentiaalivarmistus ([Differential backup](https://en.wikipedia.org/wiki/Differential_backup)): kaikki edellisen täysvarmistuksen jälkeen muuttuneet tiedot varmistetaan, muttei merkitä varmistetuiksi
* Inkrementaalivarmistus ([Incremental backup](https://en.wikipedia.org/wiki/Incremental_backup)): edellisen varmistuksen jälkeen muuttuneet tai lisätyt tiedostot varmistetaan ja merkitään varmistetuiksi

### Palauttaminen
***
**Differentaalivarmistusstrategiassa** palautetaan ensin täysvarmistus ja sitten viimeinen differentiaalivarmistus. Ajan myötä diferentiaalivarmistuksen ottamiseen tarvittava aika kasvaa ja kaikki järjestelmiä ei voi käyttää silloin kun varmistusta ollaan ottamassa

Inkrementaalivarmistuksessa palautetaan ensin täysvarmistus ja kaikki inkrementaalivarmistukset samassa järjestyksessä kun ne on otettu. Päivittäisen inkrementaalivarmistuksen vaatima aika pysyy "lyhyenä", mutta palautus aika yleenä pidempi kuin viimeisin differentiaalivarmistuksen tekniikassa.

### Miten hoidetaan varmistuksen välillä lisätyt tai muutetut tiedot
***
Varmistuksen välillä muuttuneet tiedot eivät sisälly varmuuskopioihin. Niiden säilymistä voidaan turvata:
1. Vikasietoisilla levysalijärjestelmillä -> **RAID** ([Redundant array of inexpensive Disks](https://en.wikipedia.org/wiki/RAID)), esim. peilaus (mirroring) tai kahdennus ([duplexing](https://en.wikipedia.org/wiki/Duplex_(telecommunications)))

2. Ryvästämällä palvelimia  ([clustering](https://en.wikipedia.org/wiki/Cluster_analysis)): samat tiedot tallennetaan useampaan eri palvelimen muodostamaan ryväkseen eli klusteriin. Tiedot voidaan tallentaa samanaikaisesti tai siten, että päivitys tapahtuu yhteen palvelimeen, josta tiedot kopioidaan muihin palvelimiin (replikointi, [replication](https://en.wikipedia.org/wiki/Replication_(computing)))

3. Tapahtumankäsittelyä ([transaction](https://en.wikipedia.org/wiki/Database_transaction)) tukevia tietokantoja käyttämällä: Tietokantaan tehdyt muutkoset (CUD, Create, Update, Delete) kirjoitetaan tietokantatiedoston ([database](https://en.wikipedia.org/wiki/Database) file) lisäksi erilliseen tapahtumalokitiedostoon ([transaction log](https://en.wikipedia.org/wiki/Transaction_log)), joka sijoitetaan eri fyysiselle levylle tai palvelimelle kuin varsinainen tietokanta

Palautus: täysvarmistus + viimeinen differentaalikopio / kaikki intekrementaalikopiot + häntäloki ([tail log](https://www.mezmo.com/learn-log-management/what-is-a-tail-log))

**Palauttamista pitää säännöllisesti testata testiympäristössä**, varmistusmedian sisältö pitää myös verrata alkuperäiseen mediaan -> verify.
