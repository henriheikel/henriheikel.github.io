---
layout: post
title: "Vedonlyöntiyhtiön riskisimulaattori (kehitteillä)"
image: "/posts/sportsbook-simulator-title.webp"
tags: [SQL, PostgreSQL, Python, Risk]
lang: fi
ref: sportsbook-simulator
---

Projekti on kehitteillä, ja ensimmäinen versio on tarkoitus julkaista tammikuussa 2027. Tällä sivulla kerron, mitä rakennan ja miten aion testata sen. Koodi ja tulokset tulevat myöhemmin julkiseen repoon.

Pelin varhaisversiota voi jo [pelata selaimessa](/play/sportsbook/). Hinnoittelet otteluita, asetat panosrajoja ja arvioit asiakkaita, ja joka ilta peli näyttää, kuinka suuri osa tuloksesta johtui päätöksistäsi ja kuinka suuri tuurista.

![Piirros pelin vedonlyöntikioskista](/img/projects/sportsbook-kiosk.svg)

Vedonlyöntiyhtiö on jokaisen vedon vastapuoli samaan tapaan kuin markkinatakaaja. Se ansaitsee kertoimiin rakennetun marginaalin ja kantaa kahta riskiä: yhteen lopputulokseen kasautuvaa maksuvastuuta ja pelaajia, jotka hinnoittelevat tapahtumat paremmin kuin se itse. Rakennan simulaattoria vedonlyöntiyhtiön trading-tiimin työstä eli kertoimien hinnoittelusta ja riskienhallinnasta, jotta opin, miten riskityö sujuu päivästä toiseen, ja voin testata seurantatyökaluja, joita rakentaisin tiimille.

### Mitä simulaattori tekee

- Datana on synteettinen kausi jalkapallo- ja jääkiekko-otteluita, joihin vedot on lyöty ennen ottelun alkua: ottelut, avaus- ja sulkukertoimet, noin 3 000 pelaajaa ja 50 000 vetoa. Generaattori tietää todelliset todennäköisyydet, ammattimaiset pelaajat (sharp) ja dataan istutetut virheet, joten jokaisen hälytyksen ja tarkistuksen voi pisteyttää oikeaa vastausta vasten.
- Raportit ovat PostgreSQL-näkymiä: maksuvastuu lopputuloksittain, teoreettinen marginaali verrattuna toteutuneeseen katteeseen (hold), sulkukertoimen arvo (closing line value, CLV) pelaajittain sekä tuloksen jako marginaaliin, lopputulosten vaihteluun ja ammattimaisiin pelaajiin.
- Pelaajat pisteytetään kolmella signaaliryhmällä: hinta (CLV), käyttäytyminen (vedon ajoitus, vähän pelatut kohteet, panokset panosrajan tuntumassa) ja tulokset. Jokainen indikaattori antaa +1, 0 tai −1, joten jokaisen hälytyksen voi selittää trading-tiimille indikaattori kerrallaan. Hälytys vaatii positiivisen hintasignaalin, koska muutaman kymmenen vedon tulokset mittaavat lähinnä tuuria.
- Täsmäytys vertaa raportteja lähdedataan ja etsii päällekkäiset rivit, tuloksiin lasketut mitätöidyt vedot, myöhässä ratkaistut ja korjatut vedot sekä päivärajan virheet, kun UTC-aikaleimoista tehdään suomalaista päiväraporttia.
- Simulaatiotilassa käyn kauden läpi päivä kerrallaan, asetan panosrajoja tai maksuvastuun ylärajoja ja näen seuraavana päivänä, mitä kukin päätös säästi tai maksoi, sekä marginaalina että harrastajapelaajina, joita rajoitin turhaan.

### Miksi tällainen rakenne

Rakensin taktiseen allokaatioon riskisignaalimallin, jossa yksi indikaattori antoi liikaa vääriä signaaleja. Malli toimi paremmin, kun eri lähteistä tulevien mittareiden piti olla samaa mieltä, ja pelaajien pisteytys nojaa samaan ajatukseen. Täsmäytys tulee seurantatyöstäni, jossa salkkujen luvut tarkistetaan salkunhoitajien omaa dataa vasten ennen kuin ne menevät asiakkaalle.

### Rajat

Data on synteettistä. Se osoittaa, että kyselyt ja tarkistukset toimivat, mutta ei sitä, miten oikeat pelaajat ja vedonlyöntiyhtiö käyttäytyvät. Käyttäytymissignaalit ovat osin kehäpäätelmä, koska generaattori luo käyttäytymisen, jonka pisteytys myöhemmin tunnistaa. Siksi hinnan pitää vahvistaa ne. Ensimmäinen versio ei kata live-vedonlyöntiä eikä vedonrakentajia (bet builder).

Tehty Pythonilla ja PostgreSQL:llä tekoälykoodausagentin avustamana.
