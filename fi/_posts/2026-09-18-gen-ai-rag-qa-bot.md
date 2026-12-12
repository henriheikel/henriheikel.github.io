---
layout: post
title: Asiakaspalvelun tekoälyavustaja RAG-menetelmällä
image: "/posts/gen-ai-rag-title-img.webp"
tags: [GenAI, RAG, LLMs, Python, LangChain]
lang: fi
ref: rag-qa-bot
---

Tämä on Data Science Infinity -kurssin projekti. Rakensin siinä kuvitteellisen päivittäistavarakaupan ABC Groceryn asiakaspalveluun tekoälyavustajan, joka vastaa asiakkaiden kysymyksiin yrityksen omien ohjeiden perusteella. Menetelmä on **RAG (Retrieval Augmented Generation)**: kielimalli ei vastaa muistinsa varassa, vaan sille haetaan ensin kysymykseen sopivat kohdat yrityksen dokumenteista.

Aloitin perusversiosta. Se lataa sisäiset dokumentit, jakaa ne osiin, muuntaa osat vektoreiksi (embedding) ja tallentaa ne vektoritietokantaan (vector database). Kysymyksen tullessa se hakee osuvimmat kohdat ja muodostaa vastauksen niiden pohjalta.

Sen jälkeen lisäsin avustajalle **keskustelumuistin**. Avustaja muistaa saman keskustelun aiemmat viestit, mutta vastaa edelleen vain dokumenttien perusteella.

# Sisällys

- [00. Projekti lyhyesti](#overview-main)
    - [Tausta](#overview-context)
    - [Mitä tein](#overview-actions)
    - [Tulokset](#overview-results)
    - [Jatkokehitys](#overview-growth)
- [01. Aineisto](#data-overview)
- [02. Miksi RAG](#rag-overview)
- [03. Perusversion rakentaminen](#rag-core)
    - [API-avaimet](#rag-api)
    - [Dokumenttien lataus](#rag-docs)
    - [Dokumenttien jakaminen osiin](#rag-chunking)
    - [Vektorit ja vektoritietokanta](#rag-embeddings)
    - [Kielimalli](#rag-llm)
    - [Kehote](#rag-prompt)
    - [Haku](#rag-retriever)
    - [Koko ketju](#rag-pipeline)
- [04. Keskustelumuisti](#rag-memory)
- [05. Käyttö ja esimerkit](#rag-application)
- [06. Mihin vastaus perustui](#rag-inspection)
- [07. Jatkokehitys](#growth-next-steps)

___

# 00. Projekti lyhyesti <a name="overview-main"></a>

### Tausta <a name="overview-context"></a>

ABC Grocery on kurssin kuvitteellinen päivittäistavarakauppa, jonka asiakaspalveluun tulee paljon kysymyksiä aukioloajoista, tuotteiden saatavuudesta, kotiinkuljetuksesta, kanta-asiakaskorteista, maksamisesta ja myymälöiden toiminnasta.

Kauppa halusi **tekoälyavustajan**, joka vastaa näihin kysymyksiin oikein ja aina samalla tavalla ja käyttää vain hyväksyttyä sisäistä tietoa.

### Mitä tein <a name="overview-actions"></a>

Rakensin RAG-järjestelmän alusta loppuun. Se:

* lataa asiakaspalvelun sisäiset ohjeet
* jakaa ne järkeviin osiin
* muuntaa osat vektoreiksi
* tallentaa vektorit pysyvään vektoritietokantaan
* hakee kysymyksen tullessa vain osuvimmat kohdat
* muodostaa vastauksen pelkästään niiden pohjalta.

Lisäsin myös **keskustelumuistin**, jotta usean viestin keskustelu sujuu luontevammin. Avustaja ei silti keksi tietoja (hallusinoi).

Kehityksen aikana seurasin ja arvioin ajoja LangSmithillä.

### Tulokset <a name="overview-results"></a>

Valmis avustaja:

* vastaa asiakaspalvelun kysymyksiin luotettavasti
* perustaa jokaisen vastauksen haettuihin ohjeisiin
* ohjaa kysymykset, joihin ohjeista ei löydy vastausta, asiakaspalvelun sähköpostiin
* muistaa saman keskustelun aiemmat viestit
* ei keksi vastauksia, koska kehote sallii vain dokumenteissa olevan tiedon.

### Jatkokehitys <a name="overview-growth"></a>

Avustajaa voisi kehittää esimerkiksi näin:

* muitakin dokumenttityyppejä, kuten PDF:iä ja tuoteluetteloita
* SQL-hakuja, joilla avustaja tarkistaa varastosaldon, hinnat tai kanta-asiakastiedot
* oikea chat-käyttöliittymä
* vastaus näkyviin sitä mukaa kuin se syntyy (streaming)
* uusien dokumenttien automaattinen lataus päivittäin.

___

# 01. Aineisto <a name="data-overview"></a>

Aineistossa on **paljon kysymys–vastaus-pareja** ABC Groceryn asiakaspalvelun sisäisistä ohjeista.

Kaikki parit ovat samassa muodossa. Alla on viisi esimerkkiä:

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

# 02. Miksi RAG <a name="rag-overview"></a>

Suuret kielimallit (Large Language Models, LLM) osaavat paljon, mutta **niiden tieto on jäänyt koulutushetkeen**. Ne eivät tunne yrityksen omia ohjeita eivätkä tuoreita muutoksia.

Helpoin ratkaisu olisi **antaa mallille koko asiakaspalvelun ohjeistus jokaisen kysymyksen mukana**. Siinä on kuitenkin monta ongelmaa:

* Se on hidasta.
* Se on kallista, koska hinta kasvaa tekstin pituuden mukana (token-kustannukset).
* Malli hukkuu epäolennaiseen tietoon.
* Keksittyjen vastausten riski kasvaa selvästi.
* Ratkaisu ei toimi, kun ohjeita on satoja sivuja.

**RAG välttää nämä ongelmat.** Se toimii näin:

1. Dokumentit muunnetaan vektoreiksi ja tallennetaan vektoritietokantaan.
2. Kun käyttäjä kysyy, tietokannasta haetaan *vain osuvimmat kohdat*.
3. Kielimalli saa vain nämä kohdat.
4. Malli vastaa pelkästään tarkistetun sisäisen tiedon perusteella.

Näin vastaukset ovat **oikeita, nopeita, edullisia ja hallittavia**.

___

# 03. Perusversion rakentaminen <a name="rag-core"></a>

<br>
## API-avaimet <a name="rag-api"></a>

Luen API-avaimet **.env**-tiedostosta, jotta ne eivät ole suoraan koodissa.

```python
from dotenv import load_dotenv
load_dotenv()
```

---


## Dokumenttien lataus <a name="rag-docs"></a>

Luen asiakaspalvelun markdown-tiedoston LangChainin `TextLoader`-luokalla.

```python
from langchain_community.document_loaders import TextLoader

raw_filename = 'abc-grocery-help-desk-data.md'
loader = TextLoader(raw_filename, encoding="utf-8")
docs = loader.load()
text = docs[0].page_content
```

<br>
**Miksi:** Lataaja muuttaa datan LangChainin *Document*-olioiksi, joten seuraavat vaiheet, kuten osiin jakaminen ja vektorointi, toimivat suoraan.

---

## Dokumenttien jakaminen osiin <a name="rag-chunking"></a>

Jaan markdownin osiin kolmannen tason otsikoiden (`###`) kohdalta, koska jokainen otsikko aloittaa uuden kysymys–vastaus-parin.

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
**Miksi:** Kun jokainen pari on oma osansa (chunk), haku löytää juuri sen parin, joka vastaa käyttäjän kysymykseen. Hyvä jako parantaa hakutulosta selvästi.

---

## Vektorit ja vektoritietokanta <a name="rag-embeddings"></a>

Vektorointi (embedding) muuttaa tekstin **numerovektoreiksi**, jotka kuvaavat sen merkitystä. Samaa tarkoittavat tekstit päätyvät vektoriavaruudessa lähelle toisiaan.

Muunnan jokaisen kysymys–vastaus-parin vektoriksi ja tallennan vektorit Chroma-tietokantaan:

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
Myöhemmin tallennetun tietokannan voi ladata uudelleen luomatta sitä alusta:

```python
vectorstore = Chroma(
    persist_directory="abc_vector_db_chroma",
    collection_name="abc_help_qa",
    embedding_function=embeddings)
```

---

## Kielimalli <a name="rag-llm"></a>

Valitsen mallin, joka muodostaa lopullisen vastauksen:

```python
from langchain_openai import ChatOpenAI

abc_assistant_llm = ChatOpenAI(model="gpt-5",
                               temperature=0,
                               max_tokens=None,
                               timeout=None,
                               max_retries=1)
```

<br>
Lämpötila (temperature) on 0, koska asiakaspalvelussa vastausten pitää olla tarkkoja ja samanlaisia joka kerta. Luovuutta ei tarvita.

---

## Kehote <a name="rag-prompt"></a>

Kehote (prompt) käskee mallia vastaamaan **vain** haettujen kohtien perusteella eikä keksimään mitään.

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
**Miksi:** Kehotepohja on mallin toimintaohje. Sen avulla avustaja pysyy asiassa ja vastaa johdonmukaisesti.

Pidin kehotteen yksinkertaisena, mutta siinä on yksi tärkeä ohje: jos vastausta ei löydy haetuista kohdista, mallin pitää kertoa, ettei sillä ole tietoa, ja neuvoa asiakasta lähettämään sähköpostia osoitteeseen human@abc-grocery.com.

---

## Haku <a name="rag-retriever"></a>

Määritän, miten osuvat kohdat haetaan vektoritietokannasta:

```python
retriever = vectorstore.as_retriever(
    search_type="similarity_score_threshold",
    search_kwargs={"k": 6, "score_threshold": 0.25})
```

<br>
Haku palauttaa *enintään* kuusi kohtaa, ja vain ne, joiden osuvuus ylittää rajan 0,25.
<br>
Näin malli saa vähän ja osuvaa tekstiä, eikä epäolennainen sisältö sekoita sitä.

---

## Koko ketju <a name="rag-pipeline"></a>

Ketju kokoaa osat yhteen. Se:

1. ottaa vastaan käyttäjän kysymyksen
2. hakee osuvat kohdat vektoritietokannasta
3. muotoilee ne
4. lisää ne kehotteeseen ohjeiden ja kysymyksen kanssa
5. lähettää kaiken kielimallille
6. palauttaa vastauksen.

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
Tämä ketju on järjestelmän ydin: se hakee, käsittelee ja vastaa.

___

# 04. Keskustelumuisti <a name="rag-memory"></a>

Laajemmassa versiossa lisäsin **keskustelumuistin**. Avustaja pystyy käymään usean viestin keskustelun, ja vastaukset perustuvat silti vain dokumentteihin.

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

Muistia varten kehotteeseen lisätään kohta, johon keskusteluhistoria tulee. Ohjeissa kerrotaan myös, mihin muistia saa käyttää: vain vastausten henkilökohtaistamiseen, ei tiedon lähteenä.

___

# 05. Käyttö ja esimerkit <a name="rag-application"></a>

Kysymys lähetetään järjestelmälle ja vastaus saadaan takaisin näin:

```python
query = "What hours are you open on Easter Sunday?"
response = rag_answer_chain.invoke({"input": query})
print(response)
```
<br>
Alla on kaksi kysymystä, jotka esitin järjestelmälle, ja sen vastaukset (alkuperäisellä kielellä):
<br><br>
**Query:** What time can I come into the store today?  
**Response:** Most locations are open 7am-10pm today.  If it's a holiday, hours may vary - please check the Store Locator for your specific store's hours  
<br>
**Query:** What is a baby dolphin called?  
**Response:** I don't have that information in the provided context. Please email human@abc-grocery.com and our team can help.  
<br>
Jälkimmäinen esimerkki näyttää juuri sen, mitä halusin. Kysymykseen ei löytynyt vastausta yrityksen dokumenteista, joten malli ei vastannut oman tietonsa varassa vaan antoi kehotteessa määritellyn vakiovastauksen.

___

# 06. Mihin vastaus perustui <a name="rag-inspection"></a>

Luotettavassa RAG-järjestelmässä pitää nähdä, **mihin dokumentteihin vastaus perustui**.

Siitä näkee, että:

* vastaus perustuu oikeisiin sisäisiin ohjeisiin
* haku ei tuonut mukaan epäolennaisia kohtia
* malli ei keksi sisältöä
* haku toimii niin kuin pitää
* järjestelmän toiminnan voi selittää ja tarkastaa jälkikäteen.

Tätä varten tein rinnakkaisen ketjun, joka palauttaa **sekä** vastauksen että haetut kohdat sellaisenaan.

Koodi on alla:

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
*RunnableParallel* ajaa useita osia yhtä aikaa.

Tässä **answer** ajaa koko RAG-ketjun, **context** ajaa pelkän haun, jolloin haetut kohdat jäävät talteen, ja **input** palauttaa käyttäjän alkuperäisen kysymyksen.

Yksi **.invoke()**-kutsu palauttaa siis *sanakirjan* (dictionary), josta näkee kaiken, mihin mallin vastaus perustui.

Tarkastelin haettuja kohtia *LangSmithissä* ja varmistin, että vektoritietokanta, haku ja osiin jako toimivat oikein.

Tuotantokäytössä tämä on välttämätöntä, koska vastausten pitää olla selitettävissä ja hakuvirheet pitää pystyä jäljittämään.

___

# 07. Jatkokehitys <a name="growth-next-steps"></a>

Avustajaa voisi kehittää esimerkiksi näin:

* muitakin tiedostomuotoja, kuten PDF:iä ja tuoteluetteloita
* SQL-työkalut, joilla avustaja näkee myymälöiden ajantasaiset tiedot, vapaat toimitusajat tai kanta-asiakastiedot
* verkkokäyttöliittymä (React ja FastAPI)
* uusien dokumenttien automaattinen tunnistus ja lisäys tietokantaan
* vastaus näkyviin sitä mukaa kuin se syntyy.

Projekti on hyvä pohja isommalle asiakaspalveluavustajalle, joka toimii samalla RAG-menetelmällä.

___
