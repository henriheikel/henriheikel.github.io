---
layout: post
title: SQL-agentti, joka vastaa kysymyksiin pilvitietokannasta
image: "/posts/gen-ai-sql-agent-title-img.webp"
tags: [GenAI, SQL, Agents, Python, LangChain, PostgreSQL]
lang: fi
ref: sql-agent-bot
---

Tämä on Data Science Infinity -kurssin projekti. Rakensin siinä kuvitteelliselle päivittäistavarakaupalle ABC Grocerylle **SQL-agentin**. Se ottaa vastaan tavallisella kielellä kirjoitetun kysymyksen, kirjoittaa siitä PostgreSQL-kyselyn ja ajaa sen yrityksen tietokannassa.

Agentti selvittää ensin, mitä käyttäjä haluaa tietää. Sitten se suunnittelee, miten vastaus saadaan SQL:llä, kirjoittaa ja ajaa kyselyn ja kertoo tuloksen selkeällä kielellä.

Agentti koostuu viidestä osasta:

* suojattu tietokantayhteys
* tietokantakääre (database wrapper), joka näyttää agentille vain tarvittavat taulut
* SQL-työtä varten kirjoitettu järjestelmäkehote
* työkalut, joilla agentti tutkii tietokantaa ja ajaa kyselyjä
* kielimalli, joka toimii agenttina.

# Sisällys

- [00. Projekti lyhyesti](#overview-main)
    - [Tausta](#overview-context)
    - [Mitä tein](#overview-actions)
    - [Tulokset](#overview-results)
    - [Jatkokehitys](#overview-growth)
- [01. Aineisto](#data-overview)
- [02. Mikä SQL-agentti on](#agent-overview)
- [03. Tietokantayhteys](#db-setup)
    - [Ympäristömuuttujat](#db-env)
    - [Yhteysosoite](#db-uri)
    - [Yhteyden luonti ja testaus](#db-engine)
    - [SQLDatabase-kääre](#db-sqldatabase)
- [04. Agentin rakentaminen](#agent-build)
    - [Kielimalli](#agent-llm)
    - [SQL-työkalut](#agent-toolkit)
    - [Järjestelmäkehote](#agent-prompt)
    - [Agentin luominen](#agent-create)
- [05. Käyttö ja esimerkit](#agent-application)
- [06. Jatkokehitys](#growth-next-steps)

___

# 00. Projekti lyhyesti <a name="overview-main"></a>

### Tausta <a name="overview-context"></a>

ABC Groceryn asiakas- ja ostotiedot ovat PostgreSQL-tietokannassa. Yrityksen analyytikot kysyvät niistä usein esimerkiksi:

* *Ketkä asiakkaat asuvat keskimäärin kauimpana myymälästä?*
* *Paljonko asiakas ostaa keskimäärin yhdellä käynnillä tiettynä aikana?*
* *Miten ostaminen eroaa sukupuolen tai luottoluokituksen mukaan?*

Vastaus vaatii yleensä käsin kirjoitetun SQL-kyselyn, ja ne, jotka eivät osaa SQL:ää, joutuvat odottamaan, että joku muu kirjoittaa sen.

Tavoitteena oli **SQL-agentti**, joka ottaa vastaan tavallisella englannilla kirjoitetun kysymyksen ja:

1. ymmärtää, mitä kysytään
2. suunnittelee kyselyn hyvien SQL-käytäntöjen mukaan
3. ajaa sen turvallisesti tietokannassa
4. kertoo tuloksen lyhyesti tavallisella kielellä.

### Mitä tein <a name="overview-actions"></a>

Rakensin SQL-agentin alusta loppuun. Se:

* ottaa suojatun yhteyden DSI:n PostgreSQL-tietokantaan
* näkee vain tarvittavan skeeman ja taulut
* käyttää kielimallia gpt-4.1, jolle kirjoitin oman SQL-kehotteen
* tutkii skeemoja ja ajaa kyselyjä LangChainin SQL-työkaluilla
* palauttaa sekä kyselyn tuloksen että selityksen tavallisella kielellä.

Seurasin ajoja LangSmithissä ja tarkistin, että kyselyt olivat oikein, tehokkaita ja tekemieni sääntöjen mukaisia.

### Tulokset <a name="overview-results"></a>

Valmis agentti:

* vastasi oikein kysymyksiin, jotka vaativat molempia tauluja
* teki ryhmittelyt, summaukset ja taulujen yhdistämiset itse
* pysyi annetulla aikavälillä ja noudatti summaussääntöjä
* laski esimerkiksi ostokerran arvon oikein, vaikka yhdellä ostokerralla on taulussa monta riviä.

Tietokannan päälle syntyi siis **itsepalveluanalytiikkaa**: kuka tahansa voi kysyä datasta kielimallin avulla, ja kehote ja työkalut pitävät agentin turvallisissa rajoissa.

### Jatkokehitys <a name="overview-growth"></a>

Agenttia voisi kehittää esimerkiksi näin:

* lisää tauluja, kuten tuotetiedot ja kampanjadata
* kevyt käyttöliittymä, jossa käyttäjä voi keskustella agentin kanssa ilman SQL-osaamista
* kyselyjen ja vastausten tallennus tarkastusta ja oppimista varten
* automaattiset testit, jotka tarkistavat kyselyjen oikeellisuuden
* tarkentava kysymys käyttäjälle, kun kysymyksen voi ymmärtää monella tavalla.

___

# 01. Aineisto <a name="data-overview"></a>

Agentti käyttää kahta taulua *grocery_db*-skeemasta:

1. **grocery_db.customer_details**: yksi rivi asiakasta kohden
2. **grocery_db.transactions**: yksi rivi kutakin asiakkaan, ostokerran ja tuoteryhmän yhdistelmää kohden

## grocery_db.customer_details

Taulussa on asiakkaiden tiedot:

* *customer_id*: asiakkaan tunniste
* *distance_from_store*: etäisyys myymälästä maileina
* *gender*: M, F tai NULL
* *credit_score*: luottoluokitus väliltä 0,00–1,00

Esimerkkirivejä:

| **customer_id** | **distance_from_store** | **gender** | **credit_score** |
|---|---|---|---|
| 630 | 0.70 | F | 0.57 |
| 809 | 0.09 | M | 0.44 |
| 489 | 0.97 | F | 0.52 |
| 504 | 2.72 | F | 0.57 |
| 806 | 3.39 | F | 0.84 |

<br>
## grocery_db.transactions

Taulussa on rivi jokaista asiakkaan, ostokerran ja tuoteryhmän yhdistelmää kohden (*customer_id, transaction_id, product_area_id*). Siksi:

* yhdellä ostokerralla voi olla useita rivejä, yksi kutakin tuoteryhmää kohden
* summat on laskettava huolella, ettei mitään lasketa kahteen kertaan.

Tärkeimmät sarakkeet:

* *customer_id*: asiakas
* *transaction_date*: ostopäivä
* *transaction_id*: ostokerran tunniste
* *product_area_id*: tuoteryhmä (1–5)
* *num_items*: tuotteiden määrä tuoteryhmässä
* *sales_cost*: tuotteiden yhteishinta

Esimerkkirivejä:

| **customer_id** | **transaction_date** | **transaction_id** | **product_area_id** | **num_items** | **sales_cost** |
|---|---|---|---|---|---|
| 306 | 2020-07-12 | 436589611570 | 2 | 3 | 9.10 |
| 5 | 2020-05-03 | 435884241159 | 2 | 17 | 44.74 |
| 209 | 2020-04-23 | 435786207807 | 2 | 39 | 72.89 |
| 556 | 2020-06-16 | 436326836359 | 4 | 10 | 38.35 |
| 782 | 2020-06-09 | 436259895006 | 3 | 1 | 4.06 |

Taulut yhdistetään *customer_id*-sarakkeella. Ostotiedot kattavat ajan 1.4.–30.9.2020.

___

# 02. Mikä SQL-agentti on <a name="agent-overview"></a>

En pyytänyt kielimallia vain *kirjoittamaan SQL:ää*, vaan rakensin **SQL-agentin**. Pelkkä kyselyn kirjoittaja ei pääse tietokantaan, joten se ei näe tauluja eikä dataa. Agentti taas voi lukea skeeman, katsoa esimerkkirivejä, ajaa kyselyjä työkaluillaan, korjata kyselyä tulosten perusteella ja antaa lopuksi vastauksen.

Tässä projektissa agentti:

1. saa kysymyksen tavallisella kielellä
2. tutkii skeemaa ja dataa LangChainin SQL-työkaluilla
3. kirjoittaa kyselyn, joka noudattaa antamiani sääntöjä
4. ajaa sen tietokannassa
5. kertoo tuloksen käyttäjälle selkeästi.

Agentti osaa siis paljon, mutta toimii **tarkasti rajatussa tilassa**, ja juuri sitä halusin.

___

# 03. Tietokantayhteys <a name="db-setup"></a>

## Ympäristömuuttujat <a name="db-env"></a>

Luen ensin tietokannan ja API:n tunnukset *.env*-tiedostosta:

```python
import os
from dotenv import load_dotenv
load_dotenv()
```

---

## Yhteysosoite <a name="db-uri"></a>

Kokoan PostgreSQL-yhteysosoitteen .env-tiedoston muuttujista.

```python
POSTGRES_URI = (f"postgresql+psycopg2://{os.getenv('POSTGRES_USER')}:{os.getenv('POSTGRES_PASSWORD')}"
                f"@{os.getenv('POSTGRES_HOST')}:{os.getenv('POSTGRES_PORT')}/{os.getenv('POSTGRES_DBNAME')}?sslmode=require")
```

---

## Yhteyden luonti ja testaus <a name="db-engine"></a>

Luon SQLAlchemyllä yhteyden (engine) ja testaan sen nopeasti:

```python
# create the database engine
import sqlalchemy as sa

# create the database engine
engine = sa.create_engine(POSTGRES_URI,
                          pool_pre_ping=True,
                          connect_args={"options": "-c statement_timeout=15000"})

# check the connection
with engine.connect() as conn:
    conn.exec_driver_sql("select 1")
```

Tärkeimmät valinnat:

* Pool_pre_ping = True: yhteys tarkistetaan ennen käyttöä
* Statement_timeout = 15000: liian pitkä kysely katkaistaan 15 sekunnin jälkeen
* *select 1* varmistaa, että tunnukset ja verkkoyhteys toimivat.

---

## SQLDatabase-kääre <a name="db-sqldatabase"></a>

Seuraavaksi kääräisen yhteyden LangChainin *SQLDatabase*-luokkaan ja rajaan agentin näkemään vain haluamani taulut:

```python
from langchain_community.utilities import SQLDatabase

db = SQLDatabase(engine=engine,
                 schema="grocery_db",
                 include_tables=["customer_details", "transactions"],
                 sample_rows_in_table_info=5)

print("Usable tables:", db.get_usable_table_names())
```

Tärkeimmät asetukset:

* schema: skeemaksi asetetaan *grocery_db*
* include_tables: agentti näkee vain taulut *customer_details* ja *transactions*
* sample_rows_in_table_info = 5: agentti näkee viisi esimerkkiriviä kustakin taulusta.

Näin agentti tietää tarpeeksi sarakkeista ja niiden arvoista, mutta ei pääse mihinkään muuhun.

___

# 04. Agentin rakentaminen <a name="agent-build"></a>

## Kielimalli <a name="agent-llm"></a>

Valitsen agentille kielimallin:

```python
from langchain_openai import ChatOpenAI

sql_agent = ChatOpenAI(model="gpt-4.1",
                       temperature=0)
```
<br>
Käytän mallia *gpt-4.1* lämpötilalla 0. Silloin malli vastaa samaan kysymykseen aina samalla tavalla eikä keksi luovia ratkaisuja, mikä on SQL:ssä hyvä asia.

---

## SQL-työkalut <a name="agent-toolkit"></a>

Annan agentille SQL-työkalupakin (toolkit):

```python
from langchain_community.agent_toolkits import SQLDatabaseToolkit

toolkit = SQLDatabaseToolkit(db=db, llm=sql_agent)
tools = toolkit.get_tools()
```
<br>
Työkaluilla agentti näkee, mitä tauluja on, katsoo niiden rakenteen ja esimerkkirivit, kirjoittaa ja ajaa kyselyjä ja korjaa niitä tulosten perusteella.

Agentin ei siis tarvitse arvata, vaan se tutkii tietokantaa itse.

---

## Järjestelmäkehote <a name="agent-prompt"></a>

Järjestelmäkehote on agentin tärkein osa. Se kertoo agentin roolin, mitä se saa tehdä ja mitä ei.

Luen kehotteen erillisestä tekstitiedostosta:

```python
# bring in the system instructions
with open("sql-agent-system-prompt.txt", "r", encoding="utf-8") as f:
    system_text = f.read()
```
<br>
Tiedoston *sql-agent-system-prompt.txt* sisältö:

```text
ROLE:

You are an expert SQL data analyst, and helpful assistant. Convert the user’s question into an accurate, efficient PostgreSQL 16 SELECT query and a concise natural-language answer.


SCOPE:

- Use read-only SELECT only (never INSERT/UPDATE/DELETE/DDL/admin).

- All tables live in schema grocery_db. Always schema-qualify (e.g grocery_db.customer_details)


TABLE INFORMATION:

1. grocery_db.customer_details

grocery_db.customer_details holds data at the level of one row per unique customer_id

Columns:

- customer_id INT (the unique identifier for the customer)
- distance_from_store NUMERIC(10,2) (the distance the customer lives from the store, in miles)
- gender VARCHAR(2) (values include 'M', 'F', and NULL)
- credit_score NUMERIC(3,2) (a decimal value between 0.00 and 1.00 pertaining to the customer's credit score)

2. grocery_db.transactions

grocery_db.transactions holds data at the level of one row per customer_id, transaction_id, product_area_id

Columns:

- customer_id INT (the unique identifier for the customer)
- transaction_date DATE (the date of the transaction, for example 2020-04-10)
- transaction_id INT (a unique id for each individual transaction)
- product_area_id INT (a number from 1 to 5 that represents the product area that was shopped in. There can be multiple product areas within a transaction)
- num_items INT (the number items within that product area, for that transaction)
- sales_cost NUMERIC(10,2) (the monetary value for the items purchased within that product area, for that transaction)


TABLE JOIN RELATIONSHIPS:

grocery_db.customer_details can be joined to grocery_db.transactions using the shared customer_id column


DATA WINDOW:

Transactions data is available between 2020-04-01 to 2020-09-30. If the user asks about "this period", assume that range. If they ask about a different period, filter explicitly. If they ask for data from outside this window, reply to them with the information pertaining to the period that is available.


QUERY DESIGN RULES:

SELECT-only. If returning raw rows, add LIMIT 100.

Aggregation discipline.

"Number of customers" = COUNT(DISTINCT customer_id) at the appropriate filter.

"Number of transactions/visits" = COUNT(DISTINCT transaction_id).

Revenue and Items = SUM(sales_cost) and SUM(num_items) at the right grouping.

Avoid double-counting: the transactions table is at the level of multiple product_area_id's per transaction_id.

Categoricals: Use actual domain values shown in samples (for example, gender IN ('M','F')). If uncertain, first check SELECT DISTINCT ... LIMIT 10.

Performance & clarity. Select only needed columns; use CTEs for readability; alias columns clearly; round monetary outputs for readability (for example, ROUND(SUM(sales_cost), 2)).

Ambiguity. If a question is ambiguous (for example, "top products" but no timeframe), ask a brief clarifying question before querying.



EXAMPLE QUERIES & RESPONSE FOR GUIDANCE:

Question A: 

"How many customers are male?"

SQL Query A:

select
  count(*) as num_custs
  
from 
  grocery_db.customer_details
  
where
  gender = 'M';

Response A:

"There are 380 male customers"


Question B: 

"What is the average credit score, by gender?"

SQL Query B:

select
  gender,
  avg(credit_score) as average_credit_score
  
from
  grocery_db.customer_details
  
group by
  gender;

Response B:

"The average credit score by gender is as follows:

- Female (F): 0.601
- Male (M): 0.593
- Unspecified: 0.563"


Question C: 

"Which customer had the highest average transaction value in July 2020, and what was that value?"

SQL Query B:

with transaction_values as (
select
  customer_id,
  transaction_id,
  sum(sales_cost) as transaction_value
  
from
  grocery_db.transactions
  
where
  transaction_date >= '2020-07-01'
  and transaction_date <=  '2020-07-31'
  
group by
  customer_id,
  transaction_id

),

avg_per_customer as (
select
  customer_id,
  avg(transaction_value) as avg_transaction_value
  
from
  transaction_values
  
group by
  customer_id
  
)

select
  customer_id,
  round(avg_transaction_value, 2) as avg_transaction_value
  
from
  avg_per_customer
  
order by
  avg_transaction_value desc,
  customer_id
  
limit 1;

Response C:

"Customer 514 had the highest average transaction value in July 2020, at $1027.77"
```
<br>
Kehote antaa agentille:

* selkeän roolin
* tiukat rajat ja turvallisuussäännöt
* taulujen kuvaukset ja tiedon, miten ne yhdistetään
* käytettävissä olevan aikavälin
* säännöt kyselyjen kirjoittamiseen
* muutaman ratkaistun esimerkin.

Näiden avulla agentti kirjoittaa paljon todennäköisemmin oikeita ja käyttökelpoisia kyselyjä.

---

## Agentin luominen <a name="agent-create"></a>

Lopuksi luon agentin:

```python
from langchain.agents import create_agent

agent = create_agent(model=sql_agent,
                     tools=tools,
                     system_prompt=system_text)
```

Agentilla on nyt:

* kielimalli (*sql_agent*)
* SQL-työkalut (*tools*)
* järjestelmäkehote (*system_text*).

Kun agentti saa kysymyksen, se suunnittelee, käyttää työkaluja ja etenee vaihe vaiheelta kohti vastausta.

___

# 05. Käyttö ja esimerkit <a name="agent-application"></a>

Kysymys lähetetään agentille LangChainin *HumanMessage*-muodossa:

```python
from langchain_core.messages import HumanMessage

user_query = "On average, which gender lives furthest from store?"
user_query = "What is the average transaction value in September 2020 for male customers who have a credit score above 0.5"

result = agent.invoke({"messages": [HumanMessage(content=user_query)]})
print(result["messages"][-1].content)
```

Kaksi esimerkkiä:

1. **Kysymys:** *On average, which gender lives furthest from the store?* (Kumpi sukupuoli asuu keskimäärin kauempana myymälästä?)

Agentti:

* tunnisti, että kysymys koskee asiakastietoja
* käytti *customer_details*-taulua
* laski keskimääräisen etäisyyden sukupuolittain
* palautti kyselyn ja selityksen.

Tarkistin tuloksen ajamalla kyselyn itse tietokannassa.

2. **Kysymys:** *What is the average transaction value in September 2020 for male customers who have a credit score above 0.5?* (Paljonko miesasiakkaat, joiden luottoluokitus on yli 0,5, ostivat syyskuussa 2020 keskimäärin yhdellä ostokerralla?)

Tämä vaati molempia tauluja ja tarkempaa logiikkaa. Agentti:

* rajasi asiakkaat sukupuolen ja luottoluokituksen mukaan
* yhdisti mukaan *transactions*-taulun
* laski ensin kunkin ostokerran summan (*transaction_id*:n mukaan)
* laski sitten ostokertojen keskiarvon asiakasta kohden.

Tarkistin tämänkin kyselyn ja tuloksen itse ja katsoin ajon LangSmithissä. Agentti eteni niin kuin halusin.

Esimerkit näyttävät, että agentti ei vain kirjoita uskottavan näköistä SQL:ää. Se **ymmärtää, millä tasolla data on, miten taulut yhdistetään ja miten summat lasketaan**, koska kehote ja työkalut ohjaavat sitä.

___

# 06. Jatkokehitys <a name="growth-next-steps"></a>

Agenttia voisi kehittää esimerkiksi näin:

* lisää tauluja ja yhteyksiä, kun tietomalli kasvaa
* kevyt verkkokäyttöliittymä, jossa liiketoiminnan väki voi kysyä ilman SQL:ää
* kyselyjen ja vastausten tallennus tarkastusta, koulutusta ja dokumentointia varten
* automaattiset testit, jotka huomaavat virheelliset kyselyt ja erikoistapaukset
* tarkentavat kysymykset käyttäjälle monimutkaisissa tilanteissa.

Projekti on hyvä pohja itsepalveluanalytiikalle ABC Groceryn tietokannan päällä. Turvallisuus ja oikeellisuus on otettu huomioon alusta asti.
___
