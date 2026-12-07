---
layout: post
title: Tekoälyavustaja asiakaspalveluun RAG-menetelmällä (Retrieval Augmented Generation)
image: "/posts/gen-ai-rag-title-img.png"
tags: [GenAI, RAG, LLMs, Python, LangChain]
lang: fi
ref: rag-qa-bot
---

Tässä projektissa rakennamme päivittäistavarakauppaa edustavalle asiakkaallemme tuotantotyyppisen tekoälyavustajan, joka vastaa asiakaspalvelun kysymyksiin **hakuun perustuvalla tekstin tuottamisella (Retrieval Augmented Generation, RAG)**.

Aloitamme RAG-järjestelmän ytimestä: se lataa sisäiset dokumentit, pilkkoo ne mielekkäisiin osiin (chunk), muuntaa osat upotuksiksi (embedding) vektoritietokantaan (vector database), hakee kysymykseen liittyvän sisällön ja tuottaa vastaukset, jotka nojaavat haettuun aineistoon.

Sen jälkeen laajennamme avustajaa **keskustelumuistilla**. Malli pystyy käymään lyhyen, henkilökohtaisen keskustelun ja noudattaa silti tiukkoja sääntöjä siitä, mihin vastaukset saavat perustua.

# Sisällys

- [00. Projektin yleiskuva](#overview-main)
    - [Tausta](#overview-context)
    - [Toimenpiteet](#overview-actions)
    - [Tulokset](#overview-results)
    - [Jatkokehitys](#overview-growth)
- [01. Data](#data-overview)
- [02. Mikä RAG on](#rag-overview)
- [03. RAG-järjestelmän ydin](#rag-core)
    - [API-avainten turvallinen käsittely](#rag-api)
    - [Dokumenttien lataus](#rag-docs)
    - [Dokumenttien pilkkominen](#rag-chunking)
    - [Upotukset ja vektorivarasto](#rag-embeddings)
    - [Kielimallin asetukset](#rag-llm)
    - [Kehotepohja](#rag-prompt)
    - [Hakukomponentti](#rag-retriever)
    - [Koko RAG-putki](#rag-pipeline)
- [04. Avustajalle muisti](#rag-memory)
- [05. Käyttö ja esimerkit](#rag-application)
- [06. Haetun kontekstin tarkastelu](#rag-inspection)
- [07. Jatkokehitys](#growth-next-steps)

___

# 00. Projektin yleiskuva <a name="overview-main"></a>

### Tausta <a name="overview-context"></a>

Asiakkaamme on päivittäistavarakauppa, jonka asiakaspalveluun tulee paljon kysymyksiä aukioloajoista, tuotteiden saatavuudesta, kotiinkuljetuksesta, kanta-asiakaskorteista, maksamisesta ja myymälöiden toiminnasta.

Asiakas tarvitsee **tekoälyavustajan**, joka vastaa näihin kysymyksiin oikein, johdonmukaisesti ja turvallisesti ja käyttää vain hyväksyttyä sisäistä tietoa.

### Toimenpiteet <a name="overview-actions"></a>

Rakensimme kokonaisen RAG-järjestelmän, joka:

* lataa asiakaspalvelun sisäisen dokumentaation
* pilkkoo sen mielekkäisiin osiin
* muuntaa osat tiheiksi vektoriupotuksiksi
* tallentaa upotukset pysyvään vektoritietokantaan
* hakee kysymyshetkellä vain olennaisimman sisällön
* tuottaa vastaukset, jotka perustuvat tiukasti haettuun kontekstiin.

Laajensimme projektia myös **keskustelumuistilla**. Sen ansiosta usean viestin keskustelu sujuu luontevammin, eikä avustaja silti keksi tietoja (hallusinoi).

Kehityksen aikana lisäsimme sisäiseen käyttöön seurannan, jäljityksen ja arvioinnin LangSmithillä.

### Tulokset <a name="overview-results"></a>

Valmis avustaja:

* vastaa luotettavasti asiakaspalvelun kysymyksiin
* perustaa jokaisen vastauksen haettuun sisäiseen dokumentaatioon
* torjuu kysymykset, joihin aineisto ei anna vastausta, turvallisella oletusviestillä
* muistaa lyhyen keskusteluhistorian, mikä parantaa käyttökokemusta
* estää hallusinaatiot tiukoilla säännöillä.

### Jatkokehitys <a name="overview-growth"></a>

Mahdollisia jatkokehityksen kohteita:

* useiden dokumenttityyppien käsittely (PDF:t, tuoteluettelot)
* työkalut, kuten SQL-haut ajantasaiseen varastosaldoon, hintoihin tai kanta-asiakastietoihin
* oikea chat-käyttöliittymä (frontend ja backend)
* vastausten suoratoisto käyttökokemuksen parantamiseksi
* automaattiset päivittäiset dokumenttien latausputket.

___

# 01. Data <a name="data-overview"></a>

Aineistossa on **paljon kysymys–vastaus-pareja** ABC Groceryn asiakaspalvelun sisäisestä dokumentaatiosta.

Jokainen pari noudattaa samaa rakennetta. Alla on viisi esimerkkiä:

```md
### 0001
Q: What is ABC Grocery?
A: ABC Grocery is a family-run supermarket focused on fresh produce, household essentials, and friendly service.

### 0004
Q: What hours are you open on public holidays?
A: Most stores operate reduced hours on public holidays. Please check our store locator for updated hours.

### 0012
Q: Do you offer home delivery?
A: Yes. We offer home delivery 7 days a week. Delivery fees and times depend on location.

### 0020
Q: How do I update my loyalty card details?
A: You can update loyalty details online or by calling our customer support team.

### 0027
Q: Do you sell gluten-free products?
A: Yes. We carry a wide range of gluten-free products across bakery, frozen, snacks, and household aisles.
```

___

# 02. Mikä RAG on <a name="rag-overview"></a>

Suuret kielimallit (Large Language Models, LLM) ovat tehokkaita, mutta niillä on yksi keskeinen rajoite: **niiden tieto jäädytetään koulutushetkellä**, eivätkä ne pysty luotettavasti hakemaan ajantasaista, organisaatiokohtaista tai ohjeistukseen liittyvää tietoa.

Yksinkertainen ratkaisu olisi **syöttää koko asiakaspalvelun dokumentti mallille jokaisen kysymyksen yhteydessä**, mutta sillä on isoja haittoja:

* Se on hidasta.
* Se on kallista, koska token-kustannukset kasvavat dokumentin pituuden mukana.
* Se hukuttaa mallin epäolennaiseen tietoon.
* Se lisää hallusinaatioiden riskiä huomattavasti.
* Se ei skaalaudu, kun dokumentteja on satoja sivuja.

**RAG ratkaisee nämä ongelmat.**

RAG toimii näin:

1. Dokumentit upotetaan vektoritietokantaan.
2. Kun käyttäjä kysyy, haetaan *vain olennaisimmat osat*.
3. Tämä pieni ja rajattu konteksti annetaan kielimallille.
4. Kielimalli tuottaa vastauksen, joka perustuu pelkästään tarkistettuun sisäiseen sisältöön.

Näin vastaukset ovat **paikkansapitäviä, nopeita, edullisia ja hallittavia**.

___

# 03. RAG-järjestelmän ydin <a name="rag-core"></a>

<br>
## API-avainten turvallinen käsittely <a name="rag-api"></a>

Lataamme API-avaimet **.env**-tiedostosta, jotta tunnuksia ei kirjoiteta suoraan skriptiin.

```python
from dotenv import load_dotenv
load_dotenv()
```

---


## Dokumenttien lataus <a name="rag-docs"></a>

Tuomme asiakaspalvelun markdown-tiedoston LangChainin `TextLoader`-luokalla.

```python
from langchain_community.document_loaders import TextLoader

raw_filename = 'abc-grocery-help-desk-data.md'
loader = TextLoader(raw_filename, encoding="utf-8")
docs = loader.load()
text = docs[0].page_content
```

<br>
**Miksi tällä on väliä:** Dokumenttien lataajat muuntavat datan LangChainin yhtenäisiksi *Document*-olioiksi, joten myöhemmät vaiheet, kuten pilkkominen ja upotus, sujuvat ilman lisätyötä.

---

## Dokumenttien pilkkominen <a name="rag-chunking"></a>

Pilkomme markdownin kolmannen tason otsikoiden (`###`) kohdalta, koska jokainen otsikko aloittaa uuden kysymys–vastaus-parin.

```python
from langchain_text_splitters import MarkdownHeaderTextSplitter

splitter = MarkdownHeaderTextSplitter(
    headers_to_split_on=[("###", "id")],
    strip_headers=True
)

chunked_docs = splitter.split_text(text)
print(len(chunked_docs), "Q/A chunks")
```

<br>
**Miksi tällä on väliä:** Pilkkomisen ansiosta haku kohdistuu juuri siihen kysymys–vastaus-pariin, joka liittyy käyttäjän kysymykseen. Hyvä pilkkominen parantaa hakutarkkuutta huomattavasti.

---

## Upotukset ja vektorivarasto <a name="rag-embeddings"></a>

Upotukset (embedding) muuntavat tekstin **numeerisiksi vektoreiksi**, jotka kuvaavat merkitystä. Merkitykseltään samankaltaiset dokumentit päätyvät vektoriavaruudessa lähelle toisiaan.

Upotamme jokaisen kysymys–vastaus-osan ja tallennamme upotukset Chromaan:

```python
from langchain_openai import OpenAIEmbeddings
from langchain_chroma import Chroma

embeddings = OpenAIEmbeddings(model="text-embedding-3-small")

vectorstore = Chroma.from_documents(
    documents=chunked_docs,
    embedding=embeddings,
    collection_metadata={"hnsw:space": "cosine"},
    persist_directory="abc_vector_db_chroma",
    collection_name="abc_help_qa")
```

<br>
Kun varasto halutaan myöhemmin ladata uudelleen luomisen sijaan, käytetään tätä koodia:

```python
vectorstore = Chroma(
    persist_directory="abc_vector_db_chroma",
    collection_name="abc_help_qa",
    embedding_function=embeddings)
```

---

## Kielimallin asetukset <a name="rag-llm"></a>

Luomme mallin, joka tuottaa lopullisen vastauksen:

```python
from langchain_openai import ChatOpenAI

abc_assistant_llm = ChatOpenAI(model="gpt-5",
                               temperature=0,
                               max_tokens=None,
                               timeout=None,
                               max_retries=1)
```

<br>
Lämpötila (temperature) 0 on välttämätön asiakaspalvelujärjestelmässä, jossa johdonmukaisuus ja tarkkuus ovat tärkeämpiä kuin luovuus.

---

## Kehotepohja <a name="rag-prompt"></a>

Kehote ohjeistaa mallia vastaamaan **vain** haetun kontekstin perusteella ja välttämään hallusinointia.

```python
from langchain_core.prompts import ChatPromptTemplate

prompt_template = ChatPromptTemplate.from_template(
"""
System Instructions: You are a helpful assistant for ABC Grocery - your job is to find the best solutions & answers for the customer's query.
Answer ONLY using the provided context. If the answer is not in the context, say that you don't have this information and encourage the customer to email human@abc-grocery.com

Context: {context}

Question: {input}

Answer:
"""
)
```

<br>
**Miksi tällä on väliä:** Kehotepohjat (prompt template) ovat *ohjeet*, jotka määräävät kielimallin toiminnan. Niiden avulla avustaja pysyy turvallisena, aineistoon nojaavana ja johdonmukaisena.

Pidimme kehotteen tässä yksinkertaisena, mutta siinä on yksi tärkeä ohje: jos vastausta ei löydy kontekstista, mallin pitää sanoa, ettei sillä ole tätä tietoa, ja kehottaa asiakasta lähettämään sähköpostia osoitteeseen human@abc-grocery.com.

---

## Hakukomponentti <a name="rag-retriever"></a>

Määritämme, miten olennaiset osat valitaan vektoritietokannasta:

```python
retriever = vectorstore.as_retriever(
    search_type="similarity_score_threshold",
    search_kwargs={"k": 6, "score_threshold": 0.25})
```

<br>
Haku palauttaa *enintään* kuusi dokumenttia, mutta vain ne, joiden relevanssipistemäärä ylittää kynnyksen 0,25.
<br>
Näin konteksti pysyy rajattuna, eikä epäolennainen sisältö sekoita kielimallia.

---

## Koko RAG-putki <a name="rag-pipeline"></a>

Putki yhdistää järjestelmän keskeiset osat:

1. Ottaa vastaan käyttäjän kysymyksen.
2. Hakee olennaiset osat vektoritietokannasta.
3. Muotoilee ne.
4. Lisää ne kehotepohjaan järjestelmäohjeiden ja käyttäjän kysymyksen kanssa.
5. Välittää tiedot kielimallille.
6. Palauttaa vastauksen.

```python
from langchain_core.runnables import RunnableLambda
from operator import itemgetter

def format_docs(docs):
    return "\n\n".join(d.page_content for d in docs)

rag_answer_chain = (
    {
        "context": itemgetter("input") | retriever | RunnableLambda(format_docs),
        "input": itemgetter("input"),
    }
    | prompt_template
    | abc_assistant_llm
)
```
<br>
Tämä on järjestelmän *aivot*: mekanismi, joka hakee, käsittelee ja vastaa alusta loppuun.

___

# 04. Avustajalle muisti <a name="rag-memory"></a>

RAG-järjestelmän laajennetussa versiossa otimme käyttöön **keskustelumuistin**. Se mahdollistaa usean viestin keskustelun, ja vastaukset perustuvat silti tiukasti aineistoon.

Muisti lisätään näin:

```python

# set up the memory store (a unique session for each unique user)
from langchain_community.chat_message_histories import ChatMessageHistory

_session_store = {}
def get_session_history(session_id: str) -> ChatMessageHistory:
    if session_id not in _session_store:
        _session_store[session_id] = ChatMessageHistory()
    return _session_store[session_id]


# create an updated pipeline that feeds memory into the system prompt
from langchain_core.runnables.history import RunnableWithMessageHistory

chain_with_history = RunnableWithMessageHistory(
    runnable=rag_answer_chain,
    get_session_history=get_session_history,
    input_messages_key="input",
    history_messages_key="history"
)
```

Kun muisti lisätään, myös järjestelmäkehotteeseen lisätään paikka, johon keskusteluhistoria syötetään. Järjestelmäohjeissa on myös tärkeää kertoa, miten muistia käytetään: vain vastausten henkilökohtaistamiseen.

___

# 05. Käyttö ja esimerkit <a name="rag-application"></a>

Kysymys syötetään järjestelmään ja vastaus palautetaan tällä koodilla:

```python
query = "What hours are you open on Easter Sunday?"
response = rag_answer_chain.invoke({"input": query})
print(response)
```
<br>
Alla on kaksi esimerkkikysymystä, jotka syötimme järjestelmään, ja niiden vastaukset (alkuperäisellä kielellä):
<br><br>
**Query:** What time can I come into the store today?  
**Response:** Most locations are open 7am-10pm today.  If it's a holiday, hours may vary - please check the Store Locator for your specific store's hours  
<br>
**Query:** What is a baby dolphin called?  
**Response:** I don't have that information in the provided context. Please email human@abc-grocery.com and our team can help.  
<br>
Jälkimmäinen kysymys on tärkeä, koska se näyttää toivotun toiminnan, jonka kuvasimme järjestelmäohjeissa. Yrityksen omista dokumenteista ei löytynyt vastausta kysymykseen, joten malli ei keksinyt vastausta omasta muististaan vaan antoi oletusvastauksen.

___

# 06. Haetun kontekstin tarkastelu <a name="rag-inspection"></a>

Turvallisessa ja luotettavassa RAG-järjestelmässä on tärkeää pystyä **tarkastelemaan, mitä dokumentteja** vastauksen tuottamiseen käytettiin.

Näin voimme varmistaa, että:

* järjestelmä perustaa vastaukset oikeaan sisäiseen dokumentaatioon
* haku ei palauttanut epäolennaisia tai heikkolaatuisia osia
* malli ei hallusinoi sisältöä
* haku toimii odotetusti
* järjestelmän toiminta on selitettävissä ja auditoitavissa.

Tätä varten toteutimme rinnakkaisen ketjun, joka palauttaa **sekä** lopullisen vastauksen että haetun raakakontekstin (dokumentit).

Toiminnon koodi on alla:

```python
from langchain_core.runnables import RunnableParallel

# to also bring through context and user query for analysis
rag_with_context = RunnableParallel(answer=rag_answer_chain,
                                    context=itemgetter("input") | retriever,
                                    input=itemgetter("input"))

user_prompt = ("What time can I come into the store today?")

# invoke
response = rag_with_context.invoke({"input": user_prompt})
print(response["answer"].content)
```
<br>
*RunnableParallel* ajaa useita logiikan osia samanaikaisesti.

Tässä **answer** ajaa koko RAG-putken, **context** ajaa hakukomponentin erikseen, jolloin palautetut osat saadaan talteen, ja **input** palauttaa käyttäjän alkuperäisen kysymyksen.

Yksi **.invoke()**-kutsu palauttaa siis *sanakirjan* (dictionary), jossa on kaikki, mitä tarvitaan sen tarkasteluun, mihin kielimallin vastaus perustui.

Tarkastelimme haettuja dokumentteja *LangSmithissä* ja varmistimme, että vektorivarasto, hakukomponentti ja pilkkomistapa toimivat oikein.

Tämä on tärkeää todellisissa RAG-järjestelmissä, joissa selitettävyys, auditoitavuus ja hakuongelmien selvittäminen ovat välttämättömiä.

___

# 07. Jatkokehitys <a name="growth-next-steps"></a>

Mahdollisia jatkokehityksen kohteita:

* useiden datatyyppien käsittely (PDF:t, tuoteluettelot)
* SQL-työkalut reaaliaikaiseen myymälädataan, toimitusaikoihin tai kanta-asiakastietoihin
* tuotantotason verkkokäyttöliittymä (React ja FastAPI)
* automaattiset indeksointiputket, jotka tunnistavat uudet dokumentit
* vastausten suoratoisto reaaliaikaiseen chat-käyttöön.

Projekti on vahva pohja skaalautuvalle yritystason asiakaspalveluavustajalle, joka perustuu RAG-menetelmään.

___
