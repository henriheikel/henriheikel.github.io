---
layout: post
title: "Vedonvälittäjän riskisimulaattori (kehitteillä)"
image: "/posts/sportsbook-simulator-title.png"
tags: [SQL, PostgreSQL, Python, Risk]
lang: fi
ref: sportsbook-simulator
---

Projekti on kehitteillä, ja ensimmäinen versio on tarkoitus julkaista tammikuussa 2027. Tällä sivulla kerron, mitä rakennan ja miten aion testata sen. Koodi ja tulokset tulevat myöhemmin julkiseen repoon.

Vedonvälittäjä on jokaisen vedon vastapuoli samaan tapaan kuin markkinatakaaja. Se ansaitsee kertoimiin rakennetun marginaalin ja kantaa kahta riskiä: yhteen lopputulokseen kasautuvaa vastuuta ja asiakkaita, jotka hinnoittelevat tapahtumat paremmin kuin se itse. Rakennan simulaattoria vedonvälittäjän trading-pöydästä, jotta opin, miten sen riskityö sujuu päivästä toiseen, ja voin testata seurantatyökaluja, joita rakentaisin sille.

### Mitä simulaattori tekee

- Data on yksi synteettinen kausi jalkapallon ja jääkiekon vetoja, jotka on lyöty ennen ottelun alkua: tapahtumat, avaus- ja sulkukertoimet, noin 3 000 asiakasta ja 50 000 vetoa. Generaattori tietää todelliset todennäköisyydet, terävät asiakkaat (sharp) ja dataan istutetut virheet, joten jokaisen hälytyksen ja tarkistuksen voi pisteyttää oikeaa vastausta vasten.
- Raportointi tehdään PostgreSQL:ssä: näkymät vastuusta lopputuloksittain, teoreettisesta marginaalista toteutunutta pitoa (hold) vasten, sulkukertoimen arvosta (closing line value, CLV) asiakkaittain sekä tuloksen jaosta marginaaliin, lopputulosten vaihteluun ja teräviin asiakkaisiin.
- Asiakkaat pisteytetään kolmella signaaliryhmällä: hinta (CLV), käyttäytyminen (vedon ajoitus, ohuet markkinat, panokset rajan tuntumassa) ja tulokset. Jokainen indikaattori antaa +1, 0 tai −1, joten jokaisen hälytyksen voi selittää traderille indikaattori kerrallaan. Hälytys vaatii positiivisen hintasignaalin, koska muutaman kymmenen vedon tulokset mittaavat lähinnä tuuria.
- Täsmäytys tarkistaa raportit lähdedataa vasten: päällekkäiset rivit, tuloksiin lasketut mitätöidyt vedot, myöhästyneet ja korjatut tilitykset sekä rajaus UTC-aikaleimojen ja suomalaisen päiväraportin välillä.
- Pöytätilassa pelaan kauden päivä kerrallaan, asetan panosrajoja tai vastuukattoja ja näen seuraavana päivänä, mitä kukin päätös säästi tai maksoi, sekä marginaalina että virheellisesti rajoitettuina harrastajapelaajina.

### Miksi tällainen rakenne

Rakensin taktiseen allokaatioon riskisignaalimallin, jossa yksi indikaattori antoi liikaa vääriä signaaleja. Malli toimi paremmin, kun eri lähteistä tulevien mittareiden piti olla samaa mieltä, ja asiakaspisteytys nojaa samaan ajatukseen. Täsmäytys tulee seurantatyöstäni, jossa salkkujen luvut tarkistetaan salkunhoitajien omaa dataa vasten ennen kuin ne menevät asiakkaalle.

### Rajat

Data on synteettistä. Se osoittaa, että kyselyt ja tarkistukset toimivat, mutta ei sitä, miten oikea vedonvälittäjä käyttäytyy. Käyttäytymissignaalit ovat osin kehäpäätelmä, koska generaattori luo käyttäytymisen, jonka pisteytys myöhemmin tunnistaa. Siksi hinnan pitää vahvistaa ne. Ensimmäinen versio ei kata live-vedonlyöntiä eikä vedonrakentajia (bet builder).

Tehty Pythonilla ja PostgreSQL:llä tekoälykoodausagentin avustamana.
