---
layout: post
title: Tekoälyn SQL-agentti pilvessä toimivaan tietokantaan
image: "/posts/gen-ai-sql-agent-title-img.png"
tags: [GenAI, SQL, Agents, Python, LangChain, PostgreSQL]
lang: fi
ref: sql-agent-bot
---

Tässä projektissa rakennamme päivittäistavarakauppaa edustavalle asiakkaallemme käytännöllisen **tekoälyn SQL-agentin** (SQL AI Agent), joka muuntaa luonnollisella kielellä esitetyt kysymykset tarkoiksi PostgreSQL-kyselyiksi asiakkaan tietokantaan.

Agentti tulkitsee käyttäjän tarkoituksen, suunnittelee, miten kysymykseen vastataan SQL:llä, kirjoittaa sopivan kyselyn, ajaa sen tietokannassa ja palauttaa selkeän vastauksen luonnollisella kielellä.

Tämä onnistuu yhdistämällä:

* turvallinen tietokantayhteys
* tarkasti rajattu tietokantakääre (database wrapper)
* SQL:ää varten laadittu järjestelmäkehote
* joukko SQL:ää ymmärtäviä työkaluja
* moderni kielimalli, joka on määritetty agentiksi.

# Sisällys

- [00. Projektin yleiskuva](#overview-main)
    - [Tausta](#overview-context)
    - [Toimenpiteet](#overview-actions)
    - [Tulokset](#overview-results)
    - [Jatkokehitys](#overview-growth)
- [01. Data](#data-overview)
- [02. Mikä SQL-agentti on](#agent-overview)
- [03. Tietokantayhteys](#db-setup)
    - [Ympäristömuuttujat](#db-env)
    - [Postgresin yhteysmerkkijono](#db-uri)
    - [Moottori ja yhteyden tarkistus](#db-engine)
    - [SQLDatabase-kääre](#db-sqldatabase)
- [04. SQL-agentin rakentaminen](#agent-build)
    - [Kielimallin asetukset](#agent-llm)
    - [SQL-työkalupakki ja työkalut](#agent-toolkit)
    - [Järjestelmäkehote](#agent-prompt)
    - [Agentin luominen](#agent-create)
- [05. Käyttö ja esimerkit](#agent-application)
- [06. Jatkokehitys](#growth-next-steps)

___

# 00. Projektin yleiskuva <a name="overview-main"></a>

### Tausta <a name="overview-context"></a>

ABC Groceryllä on kattava asiakas- ja ostotapahtumadata PostgreSQL-tietokannassa. Data science- ja analytiikkatiimit kysyvät usein esimerkiksi:

* *Ketkä asiakkaat asuvat keskimäärin kauimpana myymälästä?*
* *Mikä on ostotapahtuman keskiarvo tietyllä jaksolla?*
* *Miten ostokäyttäytyminen eroaa sukupuolen tai luottopisteiden mukaan?*

Tällaisiin kysymyksiin vastaaminen vaatii yleensä SQL-kyselyjen kirjoittamista käsin, mikä hidastaa sidosryhmiä, joilla ei ole teknistä osaamista.

Projektin tavoite on rakentaa **tekoälyn SQL-agentti**, joka ottaa vastaan tavallisella englannilla esitetyn kysymyksen ja:

1. ymmärtää, mitä kysytään
2. suunnittelee kyselyn hyvien SQL-käytäntöjen mukaan
3. ajaa sen turvallisesti tietokannassa
4. palauttaa tiiviin yhteenvedon luonnollisella kielellä.

### Toimenpiteet <a name="overview-actions"></a>

Rakensimme kokonaisen SQL-agentin, joka:

* muodostaa turvallisen yhteyden DSI:n PostgreSQL-tietokantaan
* näyttää agentille vain tarvittavan skeeman ja taulut
* käyttää modernia kielimallia (gpt-4.1), jolla on oma SQL-järjestelmäkehote
* tarkastelee skeemoja ja ajaa kyselyjä LangChainin SQL-työkaluilla
* palauttaa sekä SQL-tulokset että ihmisen luettavan selityksen.

Jäljitimme ja tarkastelimme ajoja myös LangSmithissä ja varmistimme, että kyselyt olivat oikeita, tehokkaita ja suunnittelusääntöjemme mukaisia.

### Tulokset <a name="overview-results"></a>

Valmis SQL-agentti:

* vastasi oikein luonnollisen kielen kysymyksiin, jotka koskivat molempia tauluja
* hoiti ryhmittelyt, aggregoinnit ja liitokset itse
* noudatti rajoituksia, kuten sallittua aikaväliä ja aggregointisääntöjä
* noudatti hyviä käytäntöjä, esimerkiksi aggregoi ostotapahtumatason oikein.

Lyhyesti: SQL-tietokannan päällä on nyt kielimallin varassa toimiva **itsepalveluanalytiikan kerros**, joka pysyy turvallisena ja hallittuna huolellisen kehotteen ja työkalujen ansiosta.

### Jatkokehitys <a name="overview-growth"></a>

Mahdollisia jatkokehityksen kohteita:

* lisää tauluja (esimerkiksi tuotteiden metatiedot, kampanjadata)
* kevyt käyttöliittymä, jossa käyttäjät ilman teknistä osaamista voivat keskustella agentin kanssa
* kyselyjen ja vastausten lokitus auditointia ja oppimista varten
* arviointiympäristö, joka tarkistaa kyselyjen oikeellisuuden automaattisesti
* tarkentavat kysymykset, kun kysymys on monitulkintainen.

___

# 01. Data <a name="data-overview"></a>

Tässä projektissa SQL-agentti käyttää kahta *grocery_db*-skeeman päätaulua:

1. **grocery_db.customer_details**: yksi rivi asiakasta kohden
2. **grocery_db.transactions**: yksi rivi jokaista asiakkaan, ostotapahtuman ja tuoteryhmän yhdistelmää kohden

## grocery_db.customer_details

Taulussa on asiakastason tiedot:

* *customer_id*: asiakkaan yksilöivä tunniste
* *distance_from_store*: etäisyys myymälästä maileina
* *gender*: M, F tai NULL
* *credit_score*: desimaaliluku välillä 0,00–1,00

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

Taulun tarkkuustaso on *customer_id, transaction_id, product_area_id*, mikä tarkoittaa, että:

* yhdellä ostotapahtumalla voi olla useita rivejä (yksi tuoteryhmää kohden)
* aggregoinnit on tehtävä huolellisesti, ettei mitään lasketa kahteen kertaan.

Tärkeimmät sarakkeet:

* *customer_id*: linkki asiakkaaseen
* *transaction_date*: ostotapahtuman päivämäärä
* *transaction_id*: ostotapahtuman yksilöivä tunniste
* *product_area_id*: tuoteryhmä, johon ostos kuuluu (1–5)
* *num_items*: tuotteiden määrä kyseisessä tuoteryhmässä
* *sales_cost*: tuotteiden arvo

Esimerkkirivejä:

| **customer_id** | **transaction_date** | **transaction_id** | **product_area_id** | **num_items** | **sales_cost** |
|---|---|---|---|---|---|
| 306 | 2020-07-12 | 436589611570 | 2 | 3 | 9.10 |
| 5 | 2020-05-03 | 435884241159 | 2 | 17 | 44.74 |
| 209 | 2020-04-23 | 435786207807 | 2 | 39 | 72.89 |
| 556 | 2020-06-16 | 436326836359 | 4 | 10 | 38.35 |
| 782 | 2020-06-09 | 436259895006 | 3 | 1 | 4.06 |

Taulut liitetään toisiinsa *customer_id*-sarakkeella, ja ostotapahtumataulu kattaa jakson 1.4.–30.9.2020.

___

# 02. Mikä SQL-agentti on <a name="agent-overview"></a>

Sen sijaan, että pyytäisimme kielimallia vain *kirjoittamaan SQL:ää*, rakennamme kokonaisen **SQL-agentin**. Ero on siinä, että pelkkä *SQL-kirjoittaja* tuottaa vain kyselyn eikä pääse tietokantaan, joten se ei voi tarkastella skeemoja tai dataa. SQL-agentti sen sijaan voi lukea skeeman, katsoa esimerkkirivejä, valita työkaluja kyselyjen ajamiseen, korjata kurssia työkalujen tulosten perusteella ja tietysti palauttaa lopullisen vastauksen.

Tässä projektissa agentti:

1. vastaanottaa kysymyksen luonnollisella kielellä
2. selvittää skeeman ja datan LangChainin SQL-työkalupakin työkaluilla
3. muodostaa kyselyn, joka noudattaa suunnittelusääntöjämme
4. ajaa sen tietokannassa
5. tiivistää tulokset käyttäjälle selkeästi luonnollisella kielellä.

Näin agentti on sekä **kyvykäs** että **rajattu**, ja juuri sitä tavoittelemme.

___

# 03. Tietokantayhteys <a name="db-setup"></a>

## Ympäristömuuttujat <a name="db-env"></a>

Aloitamme lataamalla tietokannan ja API:n tunnukset *.env*-tiedostosta:

```python
import os
from dotenv import load_dotenv
load_dotenv()
```

---

## Postgresin yhteysmerkkijono <a name="db-uri"></a>

Muodostamme PostgreSQL-yhteysmerkkijonon .env-tiedoston ympäristömuuttujista.

```python
POSTGRES_URI = (f"postgresql+psycopg2://{os.getenv('POSTGRES_USER')}:{os.getenv('POSTGRES_PASSWORD')}"
                f"@{os.getenv('POSTGRES_HOST')}:{os.getenv('POSTGRES_PORT')}/{os.getenv('POSTGRES_DBNAME')}?sslmode=require")
```

---

## Moottori ja yhteyden tarkistus <a name="db-engine"></a>

Seuraavaksi luomme SQLAlchemy-moottorin (engine) ja tarkistamme yhteyden nopeasti:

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

* Pool_pre_ping = True: tarkistaa yhteydet ennen käyttöä
* Statement_timeout = 15000: estää pitkiä kyselyjä jäämästä jumiin
* *select 1* -tarkistus varmistaa, että tunnukset ja verkkoyhteys toimivat.

---

## SQLDatabase-kääre <a name="db-sqldatabase"></a>

Sitten käärimme moottorin LangChainin *SQLDatabase*-apuluokkaan ja rajaamme agentin vain haluamiimme tauluihin:

```python
from langchain_community.utilities import SQLDatabase

db = SQLDatabase(engine=engine,
                 schema="grocery_db",
                 include_tables=["customer_details", "transactions"],
                 sample_rows_in_table_info=5)

print("Usable tables:", db.get_usable_table_names())
```

Tärkeät kohdat:

* schema: asetettu nimenomaisesti arvoon *grocery_db*
* include_tables: rajaa pääsyn vain tauluihin *customer_details* ja *transactions*
* sample_rows_in_table_info = 5: antaa agentille pienen otoksen todellista dataa.

Näin agentilla on tarpeeksi kontekstia päätellä sarakkeiden tyypit ja arvot, ja rajaus pysyy tiukkana ja turvallisena.

___

# 04. SQL-agentin rakentaminen <a name="agent-build"></a>

## Kielimallin asetukset <a name="agent-llm"></a>

Määritämme SQL-agentille oman kielimallin:

```python
from langchain_openai import ChatOpenAI

sql_agent = ChatOpenAI(model="gpt-4.1",
                       temperature=0)
```
<br>
Käytämme mallia *gpt-4.1* lämpötilalla 0. Asetus painottaa deterministisyyttä ja johdonmukaisuutta ja vähentää luovuutta, mikä sopii SQL:ään parhaiten.

---

## SQL-työkalupakki ja työkalut <a name="agent-toolkit"></a>

Seuraavaksi luomme työkalupakin (toolkit), joka antaa agentille SQL-kohtaiset kyvyt:

```python
from langchain_community.agent_toolkits import SQLDatabaseToolkit

toolkit = SQLDatabaseToolkit(db=db, llm=sql_agent)
tools = toolkit.get_tools()
```
<br>
Työkaluilla agentti voi tarkistaa, mitä tauluja on olemassa, katsoa taulujen tiedot ja esimerkkirivit, muodostaa ja ajaa SQL-kyselyjä sekä tarkentaa tai korjata kyselyjä palautteen perusteella.

Agentti ei arvaa SQL:ää tyhjästä, vaan *työskentelee* tietokannan kanssa.

---

## Järjestelmäkehote <a name="agent-prompt"></a>

Järjestelmäkehote on ratkaiseva. Se määrittää agentin roolin, rajauksen ja suojaukset.

Luemme sen erillisestä tekstitiedostosta:

```python
# bring in the system instructions
with open("sql-agent-system-prompt.txt", "r", encoding="utf-8") as f:
    system_text = f.read()
```
<br>
Tiedoston *sql-agent-system-prompt.txt* sisältö on alla:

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
* tiukat rajaus- ja turvallisuussäännöt
* taulujen kuvaukset ja niiden väliset suhteet
* aikarajaukset
* kyselyjen suunnittelusäännöt
* muutaman ratkaistun esimerkin.

Kaikki nämä lisäävät selvästi todennäköisyyttä, että kyselyt ovat oikeita ja tuotantotasoisia.

---

## Agentin luominen <a name="agent-create"></a>

Lopuksi luomme itse agentin:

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

Kun agentti saa käyttäjän kysymyksen, se suunnittelee, kutsuu työkaluja ja päättelee vaihe vaiheelta kohti lopullista vastausta.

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

Alla on kaksi esimerkkikysymystä:

1. **Kysymys:** *On average, which gender lives furthest from the store?* (Kumpi sukupuoli asuu keskimäärin kauempana myymälästä?)

Agentti:

* tunnisti, että kysymys koskee asiakastason dataa
* käytti *customer_details*-taulua
* laski keskimääräisen etäisyyden sukupuolittain
* palautti sekä SQL:n että selkeän selityksen.

Tarkistimme tuloksen käsin SQL-tietokannasta ja varmistimme, että kysely oli oikea.

2. **Kysymys:** *What is the average transaction value in September 2020 for male customers who have a credit score above 0.5?* (Mikä oli syyskuussa 2020 ostotapahtuman keskiarvo miesasiakkailla, joiden luottopisteet ovat yli 0,5?)

Tämä vaati molempia tauluja ja huolellisempaa logiikkaa. Agentti:

* suodatti asiakkaat sukupuolen ja luottopisteiden mukaan
* liitti mukaan *transactions*-taulun
* aggregoi myynnin oikein ostotapahtumatasolla (summasi ensin *transaction_id*:n mukaan)
* laski sitten näiden ostotapahtumien keskiarvon asiakasta kohden.

Tarkistimme jälleen SQL:n ja tulokset ristiin ja tarkastelimme ajoa LangSmithissä varmistaaksemme, että agentti toimi halutulla tavalla.

Esimerkit osoittavat, että agentti ei vain kirjoita uskottavan näköistä SQL:ää, vaan **päättelee oikein tarkkuustasosta, liitoksista ja aggregoinneista** järjestelmäkehotteen ja työkalujen ohjaamana.

___

# 06. Jatkokehitys <a name="growth-next-steps"></a>

Mahdollisia jatkokehityksen kohteita:

* lisää tauluja ja suhteita tietomallin kasvaessa
* kevyt verkkokäyttöliittymä, jossa liiketoiminnan käyttäjät voivat kysyä ilman SQL:ää
* kyselyjen ja vastausten lokitus auditointia, koulutusta ja dokumentointia varten
* automaattiset arvioinnit, jotka havaitsevat virheelliset kyselyt ja reunatapaukset
* mahdollisuus esittää tarkentavia kysymyksiä monimutkaisemmissa tilanteissa.

Projekti on vahva pohja tekoälyä hyödyntävälle itsepalveluanalytiikan kerrokselle ABC Groceryn SQL-datan päällä, ja turvallisuus ja oikeellisuus on rakennettu siihen alusta asti.
___
