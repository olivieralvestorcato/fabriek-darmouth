# Fabriek Darmouth
### Student Experience Analytics in Microsoft Fabric

This team project combined student surveys and sensor observations with daily weather and COVID-19 records. The goal was to build a Power BI model that can explore sleep, stress, activity and campus presence without counting the same daily context once for every participant.

**Team outputs:** 8 Gold tables, a Power BI semantic model with 10 relationships and 19 DAX measures. The verified deliverable is the semantic model; a published dashboard or scheduled refresh was not verified.

## My contribution

I revised the team's Silver-to-Gold notebook. That notebook builds the analytical tables, checks keys and grain, reconciles row counts and derives a date-based lockdown flag. The pipeline and semantic model are presented here as team work, not as my individual implementation.

## From source to model

```mermaid
flowchart LR
    A["Surveys and sensing · participant observations"] --> C["Bronze · source-aligned data"]
    B["Weather and COVID-19 · daily context"] --> C
    C --> D["Silver · standardize and validate"]
    D --> E["Gold · facts and dimensions"]
    E --> F["Power BI semantic model · DAX"]
```

| Stage | What it does |
| --- | --- |
| Bronze | Ingests source files and context records into a Fabric lakehouse. |
| Silver | Standardizes dates and IDs, checks duplicates and prepares the inputs for analysis. |
| Gold | Validates facts and dimensions before writing Delta tables. Participant observations stay at participant-day grain; weather and COVID-19 stay at day grain. |
| Power BI | Connects the Gold tables to shared dimensions and exposes reusable DAX measures. |

One design choice mattered in particular: a missing observation before the COVID-19 source begins is not the same as a reported zero. The Gold model keeps that distinction, and the lockdown flag is a separate date rule.

## Scope

This repository is a portfolio case study, not a runnable copy of the Fabric workspace. It does not contain student records, credentials, workspace links or the team's original notebooks.

[Full portfolio case study](https://spotty-ink-888.notion.site/p/Fabriek-Darmouth-Student-Experience-Analytics-in-Microsoft-Fabric-42ca7eaeddd381adb179e41795e09b81?pvs=24)
