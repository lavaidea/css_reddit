# css_reddit
# Reddit Audience & Discourse Analytics

**Computational Social Science | NaUKMA | 2026**

**Project status:** Ongoing — final research report and model validation in progress.

## Research Overview

This team research project examines how Reddit discussions surrounding the Russia–Ukraine war evolved between 2022 and 2026, focusing on audience behaviour, participation patterns, thematic shifts, and expressed positions across three online communities:

- r/ukraine
- r/europe
- r/worldnews

The research combines large-scale exploratory data analysis, natural language processing, machine learning, and data journalism.

## Dataset

| Parameter | Description |
|---|---|
| Data source | Reddit comment archive |
| Original records | 17,336,939 |
| Unique comments | 17,321,439 |
| Main comparison period | March–August of both years |


## Data Processing

The team used Databricks and Apache Spark for large-scale data preparation, following a Medallion Architecture:

- Bronze layer — original source data.
- Silver layer — cleaned and validated analytical data.

Data preparation included duplicate detection, identifier validation, text availability checks, and conversion from CSV to Parquet.

## Exploratory Data Analysis

### Part I — Audience Behaviour and Activity

- Temporal activity patterns and discussion volume
- Active users and commenting intensity
- Concentration of user participation
- Audience retention and returning users
- Cross-community audience overlap
- Event-driven activity spikes
- Shared information sources
- Comment length distributions

### Part II — Content and Discourse

- War-related discussion prevalence
- Thematic distribution across communities
- Changes in thematic attention between 2022 and 2026
- Model-predicted war positions and stance
- Language patterns in war-related discussions

## Personal Contribution

My primary responsibilities within the team include:

- Research question and hypothesis formulation
- Analytical narrative and research structure
- Behavioural exploratory data analysis (Part I)
- Development of a consistent visualisation style
- ML label validation and error analysis
- Robustness checks against data noise and artefacts
- Data journalism report design

## Current Research Stage

The project is currently focused on:

- Manual validation of model-generated labels
- Classification metrics and confusion matrix analysis
- Investigation of potential data artefacts
- Assessment of the robustness of analytical findings
- Preparation of the final data journalism report
