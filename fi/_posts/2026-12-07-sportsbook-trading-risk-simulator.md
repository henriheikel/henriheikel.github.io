---
layout: post
title: "Vedonlyöntiyhtiön riskisimulaattori"
image: "/projects/sportsbook.svg"
tags: [SQL, PostgreSQL, Python, Risk]
lang: fi
ref: sportsbook-simulator
---

Tämä on oma projektini. Rakensin **riskiseurannan synteettiselle vedonlyöntiyhtiölle**. Simulaattori pelaa yhden jalkapallo- ja jääkiekkokauden, ja riskianalyytikon raportit lasketaan siitä SQL:llä PostgreSQL:ssä. Simulaattori tietää oikeat vastaukset, joten jokaisen raportin ja hälytyksen voi tarkistaa niitä vasten.

Simulaattorista on myös [selaimessa pelattava versio](/play/sportsbook/). Hinnoittelet otteluita, asetat panosrajoja ja arvioit asiakkaita, ja joka ilta peli näyttää, kuinka suuri osa tuloksesta johtui päätöksistäsi ja kuinka suuri tuurista.

Riskiseuranta koostuu viidestä osasta:

* generaattori, joka pelaa kauden ja tallentaa oikeat vastaukset
* riskiraportit: maksuvastuu, vedon arvo suhteessa sulkukertoimeen (CLV), marginaali verrattuna katteeseen ja tuloksen erittely
* sääntöihin perustuva pelaajien pisteytys ja hälytykset
* täsmäytys, joka etsii dataan istutetut virheet
* simulaatiotila, jossa teen päätökset päivä kerrallaan ja näen, mitä ne säästivät tai maksoivat.

# Sisällys

- [00. Projekti lyhyesti](#overview-main)
    - [Tausta](#overview-context)
    - [Mitä tein](#overview-actions)
    - [Tulokset](#overview-results)
    - [Jatkokehitys](#overview-growth)
- [01. Aineisto](#data-overview)
- [02. Riskiraportit](#risk-reports)
    - [Maksuvastuu](#report-liability)
    - [Vedon arvo suhteessa sulkukertoimeen](#report-clv)
    - [Tuloksen erittely](#report-pnl)
- [03. Pelaajien pisteytys ja hälytykset](#scoring)
    - [Indikaattorit](#scoring-indicators)
    - [Hälytyssääntö](#scoring-rule)
    - [Viritys ja testaus](#scoring-tuning)
- [04. Täsmäytys](#recon)
- [05. Simulaatiotila ja selainpeli](#desk)
- [06. Jatkokehitys](#growth-next-steps)

___

# 00. Projekti lyhyesti <a name="overview-main"></a>

### Tausta <a name="overview-context"></a>

Vedonlyöntiyhtiö on jokaisen vedon vastapuoli samaan tapaan kuin markkinatakaaja. Se ansaitsee kertoimiin rakennetun marginaalin ja kantaa kahta riskiä: yhteen lopputulokseen kasautuvaa maksuvastuuta ja pelaajia, jotka hinnoittelevat tapahtumat paremmin kuin se itse. Riskianalyytikko kysyy esimerkiksi:

* *Paljonko menetämme tässä kohteessa, jos väärä joukkue voittaa?*
* *Tuliko voitto marginaalista vai siitä, että ottelut päättyivät meille edullisesti?*
* *Ketkä pelaajat saavat jatkuvasti parempia kertoimia kuin markkinan viimeiset kertoimet?*

Oikea vedonlyöntiyhtiö ei näe todellisia todennäköisyyksiä eikä tiedä varmasti, ketkä pelaajat ovat taitavia. Se voi arvioida päätöksiään vain myöhempien kertoimien ja tulosten perusteella. Simulaattorissa voin lisäksi verrata jokaista hälytystä generaattorin antamiin pelaajatyyppeihin. Rakensin sen oppiakseni, miten riskityö sujuu päivästä toiseen, ja testatakseni seurantatyökaluja, joiden vastaukset voi tarkistaa.

### Mitä tein <a name="overview-actions"></a>

Rakensin riskiseurannan alusta loppuun. Se:

* generoi kauden keksityillä sarjoilla ja joukkueilla, todellisilla todennäköisyyksillä, noin 3 000 pelaajalla ja 50 000 vedolla
* laskee päivittäiset riskiraportit SQL:llä PostgreSQL:ssä
* pisteyttää pelaajat seitsemällä indikaattorilla ja selittää jokaisen hälytyksen indikaattori kerrallaan
* täsmäyttää raportit vetoihin, tilityksiin ja kirjanpitoon
* pelaa kauden päivä kerrallaan simulaatiotilassa.

Viritin hälytysrajat yhdellä kaudella (siemen 42) ja testasin ne kerran toisella kaudella, jonka generoin eri siemenellä (2027). Käsin lasketut SQL-tapaukset, generaattori, täsmäytys ja hälytysten tulokset on katettu testeillä, jotka ajetaan puhtaassa PostgreSQL 17 -tietokannassa.

### Tulokset <a name="overview-results"></a>

Viritetyllä kaudella:

* panoksia kertyi 1 529 607 euroa ja bruttopelikatetta (GGR) 68 493 euroa. Toteutunut kate (hold) oli 4,48 %, kun teoreettinen marginaali oli 5,88 %
* marginaali toi 90 016 euroa, pelaajien etu maksoi 59 481 euroa ja ottelutulokset toivat 37 958 euroa
* 87 pelaajaa, joiden CLV-pisteet olivat kauden lopussa positiiviset, selitti 96,6 % pelaajien edusta. Heitä oli alle 3 % kaikista pelaajista
* jalkapallon toiset sarjat tuottivat tappiota: lopputulosvedoissa 10 394 euroa ja yli/alle-vedoissa 29 763 euroa
* täsmäytys löysi kaikki 245 istutettua virhettä eikä merkinnyt yhtään virheetöntä vetoa.

Testikauden päättyessä 90 taitavasta pelaajasta 82:lla oli hälytys, eikä yhdelläkään harrastajalla. Tarkkuus (precision) oli siis 1,00 ja kattavuus (recall) 0,91. Pelaajan ensimmäisestä vedosta ensimmäiseen hälytykseen kului mediaanina 91 päivää. Oikealla vedonlyöntiaineistolla tarkkuus jäisi todennäköisesti pienemmäksi, koska simulaattorin pelaajaryhmät erottuvat toisistaan poikkeuksellisen selvästi.

Simulaatiotilassa automaattinen sääntö rajoitti jokaista hälytyksen saanutta pelaajaa. Se osui 90 taitavasta pelaajasta 83:een eikä yhteenkään harrastajaan, mutta tulos jäi silti 921 euroa heikommaksi kuin yhtiöllä, joka ei tehnyt päätöksiä.

![Mistä raha tulee: GGR ja kate lajin, kohdetyypin ja sarjatason mukaan](/img/posts/sportsbook/profitability.png)

### Jatkokehitys <a name="overview-growth"></a>

Data on synteettistä, joten tulokset osoittavat, että kyselyt ja tarkistukset toimivat, mutta eivät sitä, miten oikea vedonlyöntiyhtiö käyttäytyy. Seuraavaksi vuorossa ovat vaikeammin toisistaan erottuvat pelaajaryhmät, epätarkemmat sulkukertoimet sekä pelin englanninkielinen versio.

___

# 01. Aineisto <a name="data-overview"></a>

Generaattori pelaa kauden 1.8.2025–31.5.2026 neljässä keksityssä sarjassa: jalkapallossa ja jääkiekossa on kummassakin pääsarja ja toinen sarjataso, yhteensä noin 1 200 ottelua. Jokaisessa ottelussa on kaksi ennen ottelua pelattavaa kohdetta: lopputulos (1X2) ja maalimäärä yli/alle.

Kertoimet syntyvät kolmessa vaiheessa:

1. Joukkueet saavat voimaluvut, ja Poisson-maalimalli antaa jokaisen lopputuloksen todellisen todennäköisyyden.
2. Avauskertoimeen lisätään hinnoitteluvirhe ja marginaali.
3. Sulkukerroin liikkuu kohti totuutta: pääsarjoissa 90 % matkasta ja vähemmän pelatuissa toisissa sarjoissa 70 %.

Noin 3 % pelaajista on taitavia (sharp), ja he lyövät vetoa, kun yhtiön kerroin on väärä. Muut ovat harrastajia. Osa heistä muistuttaa taitavia pelaajia ja vaikeuttaa pisteytystä: osa lyö isoilla panoksilla aikaisin vähän pelattuihin kohteisiin, osa pelaa hyvin suurilla panoksilla.

Data on viidessä PostgreSQL-skeemassa:

* *book*: ottelut, kohteet, avaus- ja sulkukertoimet, pelaajat, vedot, tilitykset ja kirjanpito
* *truth*: oikeat vastaukset eli todelliset todennäköisyydet, pelaajatyypit ja istutetut virheet
* *risk*: maksuvastuun ylärajat, pisteytyksen raja-arvot ja hälytysloki
* *recon*: täsmäytyksen poikkeamat
* *desk*: simulaatiotilan istunnot, päätökset ja päivätulokset.

Raportit ja pisteytys lukevat vain skeemoja *book* ja *risk*. *truth*-skeemalla ne arvioidaan jälkikäteen.

___

# 02. Riskiraportit <a name="risk-reports"></a>

Kaikki raportit ovat SQL-näkymiä ja -funktioita. Päivittäisen ajon tarvitsemat raportit voi pyytää tietyltä hetkeltä, jolloin jokainen aamu näkee tilanteen sellaisena kuin se silloin oli.

## Maksuvastuu <a name="report-liability"></a>

Maksuvastuu kertoo, paljonko yhtiö menettää kohteessa pahimmassa tapauksessa. Jokaisen lopputuloksen kohdalla yhtiö pitää kaikki kohteen panokset ja maksaa panos × kerroin niille vedoille, jotka osuivat. Kysely valitsee jokaisesta kohteesta pahimman lopputuloksen:

```sql
worst_outcome AS (
    -- The outcome where the book's P&L is lowest. Ties: lowest selection_id.
    SELECT DISTINCT ON (market_id)
           market_id, selection_id, code, market_stakes, book_pnl_if_wins
    FROM outcomes
    ORDER BY market_id, book_pnl_if_wins, selection_id
)
SELECT w.market_id,
       GREATEST(0, -w.book_pnl_if_wins)                  AS liability,
       ll.limit_amount,
       GREATEST(0, -w.book_pnl_if_wins) / ll.limit_amount AS pct_of_limit
FROM worst_outcome AS w
JOIN risk.liability_limits AS ll ON ...
```

Kun maksuvastuuta verrataan kohteen ylärajaan, saadaan prosenttiosuus, jota trading-tiimi seuraa. Ottelutasolla raportti laskee ottelun kohteet yhteen. Lopputulos ja maalimäärä korreloivat, joten summa on ottelun maksuvastuun yläraja eikä tarkka luku. Ylärajat on asetettu lajin, sarjatason ja kohdetyypin mukaan. Toisissa sarjoissa ne on mitoitettu niin, että muutama kohde viikossa on rajan tuntumassa tai sen yli.

## Vedon arvo suhteessa sulkukertoimeen <a name="report-clv"></a>

Closing line value (CLV) kertoo, saiko pelaaja paremman kertoimen kuin markkinan viimeinen kerroin oli. Sulkukertoimista poistetaan ensin marginaali, jotta kohteen todennäköisyyksien summa on yksi:

```sql
-- p_close    = (1 / closing odds) / sum of (1 / closing odds) over the market
-- CLV of bet = decimal_odds x p_close - 1
```

Sattumanvaraisesti pelaava maksaa marginaalin, ja simulaattorin harrastajapelaajien CLV on noin −5 %. Jos CLV pysyy positiivisena monen vedon ajan, se on vahvin merkki pelaajasta, joka tietää enemmän kuin yhtiö.

## Tuloksen erittely <a name="report-pnl"></a>

Erittely vastaa kysymykseen, miksi yhtiö voitti tai hävisi. Jokaisen vedon bruttopelikate jakautuu kolmeen osaan, joiden summa täsmää:

```sql
SELECT sb.*,
       sb.stake - sb.payout                          AS ggr,
       sb.stake * sb.margin                          AS m_margin,
       -sb.stake * (sb.clv + sb.margin)              AS e_edge,
       sb.stake * (1 - sb.decimal_odds * sb.p_close) AS expected_ggr_at_close
FROM settled_bets AS sb
-- outcome variance = ggr - expected_ggr_at_close
```

* Marginaali: odotettu pelikate, jos pelaajilla ei olisi hinnoitteluetua, eli marginaali saaduilla kertoimilla
* Pelaajan etu: reiluilla sulkukertoimilla lasketun odotetun pelikatteen ja tuon marginaalin erotus. Pelaaja, jonka CLV on tasan nolla, maksaa yhtiölle silti koko marginaalin
* Ottelutulosten vaikutus: toteutuneen ja reiluilla sulkukertoimilla lasketun odotetun pelikatteen erotus eli tuuri siinä, miten ottelut päättyivät

![Tuloksen erittely: marginaali, pelaajien etu ja ottelutulosten vaikutus](/img/posts/sportsbook/pnl.png)

Erittelyllä on rajansa. Marginaalista puhdistettu sulkukerroin on vain arvio todellisesta todennäköisyydestä. Vähän pelatuissa kohteissa sulkukerroin kuvaa todellista todennäköisyyttä heikommin, joten osa siellä näkyvästä satunnaisuudesta on etua, jota sulkukerroin ei huomannut.

___

# 03. Pelaajien pisteytys ja hälytykset <a name="scoring"></a>

## Indikaattorit <a name="scoring-indicators"></a>

Pelaajat pisteytetään säännöillä eikä mallilla, jotta jokaisen hälytyksen voi selittää trading-tiimille. Seitsemän indikaattoria kolmessa ryhmässä antaa kukin +1, 0 tai −1:

* Hinta: CLV:n keskiarvo ja sen t-arvo, kun ratkaistuja vetoja on vähintään 30
* Käyttäytyminen: vedot pian kohteen avautumisen jälkeen, vähän pelattujen kohteiden osuus, panokset panosrajan tuntumassa ja sama valinta tunnin sisällä kuin pelaajalla, jonka CLV-pisteet ovat positiiviset
* Tulokset: tulos verrattuna sulkukertoimien mukaiseen odotukseen z-arvona

Pisteytys katsoo aina tiettyä hetkeä: pelaajan päivän pisteissä ovat mukana vain vedot ja tilitykset, jotka tiedettiin päivän alkaessa.

## Hälytyssääntö <a name="scoring-rule"></a>

```sql
CASE WHEN t.total_score >= cfg.alert_threshold AND t.price_family > 0 THEN 'alert'
     WHEN t.price_family > 0 OR t.behaviour_family > 0 OR t.results_family > 0 THEN 'watch'
     ELSE 'normal' END AS status
```

Hälytys edellyttää vähintään neljää pistettä yhteensä ja positiivista yhteistulosta kahdesta CLV-indikaattorista. Muutaman kymmenen vedon tulokset mittaavat lähinnä tuuria, ja käyttäytymismallit ovat peräisin generaattorin omasta suunnittelusta, joten kumpikaan ei yksin riitä hälytykseen. Ne nostavat pelaajan seurantalistalle.

Kohteilla on oma hälytyksensä. Kohde hälyttää, kun sen maksuvastuu on vähintään 80 % ylärajasta ja pahimman lopputuloksen panoksista vähintään 25 % tulee pelaajilta, joiden CLV-pisteet ovat positiiviset.

## Viritys ja testaus <a name="scoring-tuning"></a>

Raja-arvot valittiin hakemalla parhaat arvot ruudukosta siemenellä 42, ja ne arvioitiin kerran siemenellä 2027, jota ei käytetty virittämiseen:

| **kausi** | **tarkkuus** | **kattavuus** | **mediaani, päiviä ensimmäisestä vedosta hälytykseen** |
|---|---|---|---|
| 42 (viritetty) | 1,00 | 0,97 | 91,5 |
| 2027 (testi) | 1,00 | 0,91 | 91,0 |

<br>
Tarkkuus ja kattavuus lasketaan pelaajan tilasta kauden viimeisenä päivänä. Kauden lopussa ei ollut yhtään virheellistä hälytystä, koska generaattorin harrastajapelaajien CLV on noin −5 % ja hajonta pieni. Testikauden onnekkaimmillakaan harrastajilla, 100 pelaajalla, joiden tulosten z-arvo oli vähintään 2, ei ollut hälytystä kauden lopussa. Oikeassa yhtiössä sulkukertoimet ovat epätarkempia.

Kattavuus jää alle 1,00:n lähinnä siksi, että osa taitavista pelaajista pelaa enimmäkseen pääsarjoissa, joissa sulkukerroin ehtii omaksua lähes kaiken heidän tietonsa, tai lyö alle 30 vetoa. Hälytys tulee hitaasti, ja se on tarkoituksellista: CLV-indikaattorit tarvitsevat 30 ratkaistua vetoa, ja tyypillinen taitava pelaaja kerää ne noin kolmessa kuukaudessa.

___

# 04. Täsmäytys <a name="recon"></a>

Generaattori istuttaa noin 0,5 %:iin riveistä viidenlaisia virheitä:

* päällekkäiset rivit
* mitätöidyt vedot, jotka näkyvät yhä tuloksissa
* vedot, jotka ratkaistiin yli 48 tuntia ottelun alkamisen jälkeen
* korjatut tilitykset
* päiväraja, joka on otettu UTC-ajassa eikä Suomen ajassa.

Täsmäytys vertaa vetoja, tilityksiä, päiväsummia ja kirjanpitoa ja kirjaa jokaisen eron poikkeamataulukkoon. Siemenellä 42 se löysi kaikki 245 istutettua virhettä. Testi varmistaa, ettei yksikään jää löytymättä eikä yhtään virheetöntä vetoa merkitä.

___

# 05. Simulaatiotila ja selainpeli <a name="desk"></a>

Simulaatiotila tekee riskiseurannasta päivittäisen harjoituksen. Joka simuloitu aamu käyn läpi maksuvastuu- ja seurantalistat ja päätän perusteluineen, muutanko pelaajan panoskerrointa, siirränkö valinnan kerrointa, rajaanko kohteen maksuvastuuta vai jätänkö tilanteen ennalleen. Seuraavana aamuna vertaan tulosta passiiviseen yhtiöön, joka otti samat vedot ilman päätöksiäni. Oikeat vastaukset paljastuvat vasta kauden lopussa.

Automaattinen sääntö pienentää jokaisen hälytyksen saaneen pelaajan enimmäispanoksen 20 %:iin. Siemenellä 42 se rajoitti 90 taitavasta pelaajasta 83:a eikä yhtään harrastajaa, mutta päätyi silti 921 euroa passiivista yhtiötä huonompaan tulokseen. Sen torjumat panokset osuivat sattumalta vetoihin, jotka taitavat pelaajat hävisivät useammin kuin heidän kertoimensa ennustivat. Kumpikin yhtiö jäi teoreettisesta marginaalistaan noin prosenttiyksikön, ja sen suuruista kohinaa yhteen kauteen mahtuu. Yksi kausi ei ratkaise, oliko päätös hyvä.

[Selainpeli](/play/sportsbook/) on kevyempi versio samasta työstä, ja siinä riskijärjestelmä hoitaa selvät tapaukset.

___

# 06. Jatkokehitys <a name="growth-next-steps"></a>

Pelaajatyypit arvotaan muutamalla säännöllä, joten taitavat pelaajat ja harrastajat erottuvat toisistaan poikkeuksellisen selvästi. Oikealla vedonlyöntiaineistolla odotan hälytysten tarkkuuden jäävän pienemmäksi. Sulkukertoimet liikkuvat kohti totuutta kiinteällä osuudella eivätkä niihin lyötyjen panosten mukaan.

Mahdollisia jatkokehityksen kohteita:

* vaikeammin toisistaan erottuvat pelaajaryhmät ja epätarkemmat sulkukertoimet, jotta näkee, miten hälytykset kestävät
* sulkukertoimet, jotka liikkuvat lyötyjen panosten mukaan
* live-vedonlyönti, vedonrakentaja (bet builder), cash out ja kampanjat
* selainpelin englanninkielinen versio.

Tehty Pythonilla ja PostgreSQL:llä tekoälykoodausagentin avustamana.
