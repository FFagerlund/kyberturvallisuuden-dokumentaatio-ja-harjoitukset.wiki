# SQL server

Verkkoon on asennettu tietokantapalvelin **DBServer1**, joka käyttää microsoft SQL server standard 2019 tietokantamoottoria


```
Asennushakemisto: C:\Program Files\Microsoft SQL Server\
instanssi: MSSQLSERVER
järjestelmätietokannat: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
tavalliset tietokannat: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
tapahtumaloki:  C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Backup

analysis service
datahakemisto: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Data
lokihakemisto: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Data
väliaikaishakemisto: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Temp
varmuuskopiot: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Backup

asennuksen initalisaatio tiedosto: C:\Program Files\Microsoft SQL Server\150\Setup Bootstrap\Log\20220922_112534\ConfigurationFile.ini
```

Täydellinen konfiguraation löytyy [tästä](https://github.com/Raision-seudun-koulutuskuntayhtyma/Kyberturva2/blob/main/SQLServerConfiguration.txt)

## SQL server palvelutilit
Tietopalvelimien keskitettyä hallintaa varten luotiin seuraavat tunnukset: 

|Name          |   Type   | Description |
|--------------|----------|-------------|
| DBAgent      |  user    | Hallinta-agentti  |
|DBAnalysis    |  user    | SQL server analysis service|
|DBIntegration |  user    | SQL integration services (SIS)|
|DBserver      |  user    | SQL Server Database engine|

## Palomuuri
Tietokantapalvelimen paikalliseen palomuuriin on tehty sääntö `SQL Server`, joka sallii sisääntulevan liikenteen `TCP`-porttiin `1433`

| Name | Group | Profile | Enabled | Action | Override | Program | Local Address | Remote Address | Protocol | Local Port | Remote Port | Authorized Users | Authorized Computers | Authorized Local Principals | Local User Owner | Application Package |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SQL Server | | Domain | Yes |    Allow | No | Any | Any | Any | TCP | 1433 | Any | Any | Any | Any | Any | Any |  

## SQL server protokollat
palvelimella on käytössä seuraavat protokollat:

|Protocol Name | Status|
|----|---|
|Shared Memory | Enabled|
|Named Pipes | Enabled|
|TCP/IP | Enabled|

|Name | Order | Enabled|
|----|---|---|
|Shared Memory | 1 | Enabled|
|TCP/IP | 2 | Enabled|
|Named Pipes | 3 | Enabled|


