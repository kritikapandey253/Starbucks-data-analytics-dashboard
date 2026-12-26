# ☕ Starbucks Beverage Analysis — Power BI Dashboard

[![GitHub stars](https://img.shields.io/github/stars/kritikapandey253/Starbucks-data-analytics-dashboard?style=social)](https://github.com/kritikapandey253/Starbucks-data-analytics-dashboard/stargazers)

**[▶ Open the live dashboard](https://kritikapandey253.github.io/Starbucks-data-analytics-dashboard/)**

[![Live dashboard preview](assets/live-dashboard.png)](https://kritikapandey253.github.io/Starbucks-data-analytics-dashboard/)

An interactive Power BI report that explores the **Starbucks beverage nutrition dataset** — calories, caffeine, sugar and protein across beverage categories and preparation types.

---

## Table of Contents

- [Preview](#preview)
- [Project Overview](#project-overview)
- [Data Model](#data-model)
- [Report Design](#report-design)
- [Questions the Dashboard Answers](#questions-the-dashboard-answers)
- [Typical Insights](#typical-insights)
- [File Structure](#file-structure)
- [License](#license)
- [What This Project Demonstrates](#what-this-project-demonstrates)
- [Limitations](#limitations)

---

## Preview

![Starbucks Power BI Dashboard](starbucks.png)

**KPIs shown:** Total Beverages `15` · Average Sugar `31.0` · Average Calories `218` · Average Caffeine `77`

---

## Project Overview

| Item | Detail |
|---|---|
| Tool | Microsoft Power BI (project format: `.pbip` / PBIR) |
| Report pages | 2 (`Page 1`, `Page 2`) |
| Data model | Import mode (VertiPaq / XPress9 compressed) |
| Theme | Custom `CY26SU05` theme + Starbucks palette (`#006241`, `#70958B`, `#DCEEE8`, `#FDFBF3`) |
| Created from | Power BI Service (release 2026.06) |

---

## Data Model

Three tables, modelled in a simple star-style layout:

| Table | Role | Notes |
|---|---|---|
| `starbucks` | Fact / main table | One row per beverage variant with its nutrition values |
| `directory` | Dimension | Supporting lookup table for beverage listing |
| `measures (2)` | Measure table | Holds all DAX measures (no data columns) |

### Key columns (`starbucks`)

- `Beverage` — beverage name
- `Beverage_category` — e.g. Classic Espresso, Frappuccino Blended Coffee, Frappuccino Light Blended Coffee, Iced Beverages, Coffee
- `Beverage_prep` — preparation / size variant (Short, Tall, Grande, Venti, Soymilk, 2% milk …)
- `Calories`
- `Protein (g)`

### Measures used in the report

| Measure | Purpose |
|---|---|
| `total beverages` | Count of beverages in the current filter context |
| `Average calories` | Mean calories per beverage |
| `Average caffines` | Mean caffeine (mg) per beverage |
| `Average sugar` | Mean sugar (g) per beverage |

---

## Report Design

Visuals used across the two pages:

- **KPI cards** — total beverages, average calories, average caffeine, average sugar
- **Bar chart** — calories by beverage
- **Clustered column chart** — nutrition comparison across categories
- **Donut chart** — share of beverages by category
- **Line chart** — trend of nutrition values across preparation sizes
- **Slicer (dropdown)** — filter by beverage category / preparation
- **Textboxes, rounded shapes & category images** — branded Starbucks-style layout with logo and category artwork

---

## Questions the Dashboard Answers

1. Which beverage categories are the highest in calories and sugar?
2. How does caffeine change with preparation type and size?
3. Which drinks are the "lighter" options (low calorie, low sugar)?
4. How is the beverage portfolio distributed across categories?
5. Which drinks give the best protein-to-calorie balance?

---

## Typical Insights

- Frappuccino Blended Coffee variants sit at the top of the calorie and sugar range; **Frappuccino Light** variants cut that sharply.
- **Classic Espresso** drinks stay lowest in calories while carrying the strongest caffeine per serving.
- Calories scale mostly with **size and milk choice**, not with the base coffee itself.
- Iced beverages vary widely — sweetened versions behave like desserts, unsweetened ones are near zero calorie.

---

## File Structure

```
StarbucksAnalysis/
├── Version                 # project format version (1.28)
├── Metadata                # model metadata
├── Settings                # query / report settings
├── DataModel               # compressed VertiPaq data model
├── DiagramLayout           # model view table positions
├── SecurityBindings        # RLS bindings (none applied)
└── Report/
    ├── Layout              # visuals, pages, formatting
    ├── StaticResources/    # logo + beverage category images
    └── BaseThemes/
        └── CY26SU05.json   # report theme
```

---

## License

Educational / portfolio use. Starbucks name, logo and nutrition data belong to their respective owners.

---

## What This Project Demonstrates

Data modelling · DAX measures · Report design & UX · Custom theming · Interactive filtering · Data storytelling

---

## Limitations

- A portfolio project on a beverage nutrition dataset
- Opening the report needs Power BI Desktop
- KPI values in the screenshot reflect the filters selected at that moment

---

**⭐ If you find this project useful, please give it a star.**

---

## Contact & Profile

**Kritika Pandey**  
Email: [kritika.pandey253@gmail.com](mailto:kritika.pandey253@gmail.com)  
LinkedIn: https://www.linkedin.com/in/kritika-pandey-25b387420  
Portfolio: https://kritikapandey253.github.io/portfolio-hr-analytic/
