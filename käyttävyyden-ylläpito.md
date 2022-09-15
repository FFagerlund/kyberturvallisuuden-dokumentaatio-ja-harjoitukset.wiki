# Käytettävyyden ylläpitö
***
## Varmuuskopiot
varmuuskopioinnin suunnittelussa huomioitava:

1. Media, johon varmistetaan: nauhat, levyt, pilvipalvelut
2. Miten usein varmuuskopiot tehdään, kuina kauan varmistaminen kestää -> varmuuskopiointistrategiat

* täysvarmistus (fullbackup): kaikki tiedot varmistetaan ja kaikkien tiedostojen arkistointiatribuutti asetetaan
* Differentiaalivarmistus (differential backup): kaikki edellisen täysvarmistuksen jälkeen muuttuneet tiedot varmistetaan, muttei merkitä varmistetuiksi
* Inkrementaalivarmistus (incremental backup): edellisen varmistuksen jälkeen muuttuneet tai lisätyt tiedostot varmistetaan ja merkitään varmistetuiksi

Palauttaminen

Differentaalivarmistusstrategiassa palautetaan ensin täysvarmistus ja sitten viimeinen differentiaalivarmistus. Ajan myötä diferentiaalivarmistuksen ottamiseen tarvittava aika kasvaa ja kaikki järjestelmiä ei voi käyttää silloin kun varmistusta ollaan ottamassa

Inkrementaalivarmistuksessa palautetaan ensin täysvarmistus ja kaikki inkrementaalivarmistukset samassa järjestyksessä kun ne on otettu. Päivittäisen inkrementaalivarmistuksen vaatima aika pysyy "lyhyenä", mutta palautus aika yleenä pidempi kuin viimeisin differentiaalivarmistuksen tekniikassa.


