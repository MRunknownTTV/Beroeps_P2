# Testrapport

Dit rapport bevat de resultaten van **Testronde 1** (Figma-prototype, week 1) en **Testronde 2**
(live app op Plesk, week 7). Test met **externe proefpersonen**, dus niet met je eigen groepsleden,
en altijd op een **telefoon**.

## Testprotocol

- Leg het doel uit: je test de app, niet de proefpersoon.
- Vraag de proefpersoon **hardop te denken**.
- **Niet voorzeggen** en niet helpen: noteer waar iemand vastloopt.
- Eén teamlid begeleidt, een ander noteert.
- Vraag toestemming voor eventuele opnames en bewaar geen namen als dat niet nodig is (AVG).

## Testscenario's

<!-- Neem de scenario's T1–T5 over uit het projectplan. -->

| Code | Scenario | Bijbehorende eis |
| --- | --- | --- |
| T1 |  | E |
| T2 |  | E |
| T3 |  | E |
| T4 |  | E |
| T5 |  | E |

---

## Testronde 1: Figma-prototype

**Datum:** <!-- 03-12-26 -->
**Afgenomen door:** <!-- Sven -->

### Proefpersonen

| # | Leeftijd / achtergrond | Apparaat | Extern? |
| --- |------------------------|----------| --- |
| P1 | 17                     | telefoon | ja |
| P2 | 17                     | laptop   | ja |
| P3 | 17                     | telefoon | ja |

### Resultaten per scenario

| Scenario | Geslaagd? (P1/P2/P3) | Tijd    | Observaties (letterlijke quotes)    |
| --- |----------------------|---------|-------------------------------------|
| T1 | p1/p2/p3             | te lang | waarom kan ik niet overl op klikken |

### Bevindingen en vervolgacties

| Bevinding                                          | Ernst (hoog/laag) | Actie of ontwerpbesluit                       | Issue / PR                 |
|----------------------------------------------------|-------------------|-----------------------------------------------|----------------------------|
| je kan geen keuze maken tussen bezorgen of afhalen | hoog              | ik ga zorrgen dat dit in de website wel werkt | dit is nog niet aangemaakt |

### Conclusie en gemaakte keuzes

<!-- Welke eisen (E-codes) zijn aangepast of aangescherpt op basis van deze ronde? -->

    ik ga focussen dat alles werkt voordat het er goed uit ziet zodat het makkelijker is om het te voltooien en als dat niet lukt hebben we wel een werkent product.
---

## Testronde 2: live app op echte telefoons

**Datum:** <!--  -->
**URL:** <!-- live Plesk-URL -->
**Afgenomen door:** <!-- -->
**Netwerk-throttling gecontroleerd in Chrome DevTools:** ja / nee

### Proefpersonen (5–6, extern)

| # | Leeftijd / achtergrond | Telefoon + browser | Extern? |
| --- | --- | --- | --- |
| P1 | 17 | Op telefoon, met browser | ja |

### Resultaten per scenario

| Scenario | Geslaagd? | Tijd | Observaties |
| --- | --- | --- | --- |
| T1 | Ja | 5-10 Min | Niet werkende knoppen |

### Bevindingen, triage en verbeteringen

| Bevinding | Prioriteit | Verbetering in code | Issue / PR |
| --- | --- | --- | --- |
| Je heb geen verwijder knop wanneer je bij de winkelmand ben | Hoog | Dat gaat komen, zal niet moeilijk wezen | Niet aan begonnen |

### Conclusie
Visueel is het beter, back-end kan nog wat aan gewerkt worden aagezien dat niet veel was veranderd.
<!-- Wat is er aantoonbaar beter geworden tussen Testronde 1 en 2? -->
