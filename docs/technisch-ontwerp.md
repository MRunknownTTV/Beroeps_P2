# Technisch Ontwerp

> **Deeloplevering 1 (einde week 2).** Houd dit document actueel: bij elke wijziging in tabellen,
> routes of rollen werk je het bij in dezelfde Pull Request.

**Team:** <!-- teamnaam en leden -->
**Projectcase:** <!-- Yume Ramen / Music Magnet Magazine / GLR Modellenbureau / GLR Crowdfunding -->

## 1. Architectuur in het kort

<!-- Eén alinea: welke onderdelen zijn er en hoe praten ze met elkaar?
Bijv. browser → public/*.php → src/ (logica) → MySQL (PDO). -->

## 2. ERD (database)

Het ERD moet overeenkomen met `database/schema.sql`. Vervang het voorbeeld door jullie eigen model.

```mermaid
erDiagram
    KLANT {
        int klant_id PK
        string naam
        string adres
    }
    BESTELLING {
        int bestelling_id PK
        int klant_id FK
        datetime datum
        string bezorg_of_afhalen
        string bestelstatus
        float totaalprijs
    }
    GERECHT {
        int gerecht_id PK
        string naam
        string beschrijving
        float prijs
        boolean pittig
        string foto
    }
    WINKELMAND {
        int winkelmand_id PK
        int bestelling_id FK
    }
    TOPPING {
        int topping_id PK
        string naam
        float prijs
    }
    BETALING {
        int betaling_id PK
        int bestelling_id FK
        float bedrag
        string status
    }
    KLANT ||--o{ BESTELLING : plaatst
    BESTELLING ||--|| WINKELMAND : bevat
    WINKELMAND }o--o{ GERECHT : bevat
    GERECHT }o--o{ TOPPING : heeft
    BESTELLING ||--|| BETALING : heeft
```

### Toelichting op de keuzes

<!-- Waarom deze tabellen/relaties? Welke gegevens zijn persoonsgegevens (AVG) en hoe zijn die beveiligd? -->

## 3. Bestands- en paginastructuur

```
public/
  index.php
  assets/css/style.css
  assets/js/app.js
src/
  config/database.php
```

<!-- Vul aan met jullie eigen pagina's, classes en endpoints. -->

## 4. Routes en endpoints

| Pad | Methode | Doel | Rol / toegang | Eis |
| --- | --- | --- | --- | --- |
| `/index.php` | GET | Startpagina | publiek | E1 |
|  |  |  |  |  |

## 5. Rollen en rechten

| Rol | Mag | Mag niet |
| --- | --- | --- |
|  |  |  |

## 6. Goedgekeurde scope-afwijkingen

| Datum | Afwijking van het projectplan | Reden | Goedgekeurd door |
| --- | --- | --- | --- |
|  |  |  |  |

## 7. Wijzigingslog

| Datum | Wijziging | PR |
| --- | --- | --- |
|  |  |  |
