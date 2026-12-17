<div align="center">
  <img src="assets/hero.svg" alt="Akanksha Saini — analytics, data engineering and creative problem solving" width="100%" />

  <br />

  [Explore my work](#selected-work) &nbsp;·&nbsp; [See my approach](#how-i-think) &nbsp;·&nbsp; [Connect](#say-hello)
</div>

## Hi, I'm Akanksha 👋

I like the point where data work becomes useful: a finance number reconciles, a delayed project becomes visible, or a support ticket finds the right owner.

I'm an **Analyst – Visual Analytics at Perceptive Analytics**, working remotely from Mohali. My client work has covered operational reporting for a B2B SaaS business and financial, clinical and claims reporting for a US healthcare business. I build with **SQL, Snowflake, Power BI, Tableau and Python**. Lately, I've been taking that work further into data engineering through public projects that show the ingestion, validation and delivery steps behind the dashboard.

<div align="center">
  <img src="assets/data-flow.svg" alt="Animated flow from source data through validation and modelling to decisions" width="100%" />
</div>

## Selected work

<details open>
<summary><b>01 · CFPB Complaint Triage</b> &nbsp; | &nbsp; A complaint trend you can trace back to evidence</summary>

<br />

The [live dashboard](https://ash-030.github.io/cfpb-complaint-triage/) flags unusual weekly changes in consumer complaints and lets you open the underlying records. Behind it is a project pipeline that ingests CFPB data, keeps the original pages in Azure, prepares records in Databricks, merges them by complaint ID in Snowflake, and publishes a Plotly report through GitHub Actions.

The interesting part is the **seven-day overlapping fetch**: it catches complaints published after an earlier pull. The repo also documents the validation and replication steps.

**[Try the dashboard ↗](https://ash-030.github.io/cfpb-complaint-triage/)** &nbsp;·&nbsp; **[Read the implementation ↗](https://github.com/ASH-030/cfpb-complaint-triage)**

</details>

<details>
<summary><b>02 · Airline Analytics Platform</b> &nbsp; | &nbsp; An Azure pipeline with checks at every layer</summary>

<br />

An end-to-end **practice project using synthetic airline data**. Azure Data Factory ingests files, an HTTP source and Azure SQL data into a Bronze layer; Silver standardizes the data; Gold produces analytical tables. The repository includes incremental loading, Delta tables, monitoring, and reconciliation checks. The Power BI consumption layer is planned, so the published work focuses on the pipeline and its validation.

**[Explore the architecture and code ↗](https://github.com/ASH-030/azure-airline-data-platform)**

</details>

<details>
<summary><b>03 · OrbitWatch</b> &nbsp; | &nbsp; A different kind of data product</summary>

<br />

An **agentic satellite conjunction assessment prototype**. It screens orbital objects for close approaches, stores cases and observations, and presents them on an interactive Cesium globe. A Google ADK assistant uses retrieval to help review cases. I built it to explore what happens when data engineering, visual design and decision support meet in one product.

**[Explore OrbitWatch ↗](https://github.com/ASH-030/OrbitWatch)**

</details>

<details>
<summary><b>04 · Groovy Insure360</b> &nbsp; | &nbsp; Insurance analytics meets workflow design</summary>

<br />

A **Tableau hackathon project** bringing policy, claims, risk and agent data into a connected analytics experience using BigQuery, Salesforce Data Cloud and Tableau Next. It also explored pending-claim alerts in Slack.

**[See the project on Devpost ↗](https://devpost.com/software/groovy-insure360)**

</details>

### Work I cannot publish as code

Some of my most useful work lives inside client systems. For a B2B SaaS client, I developed Tableau reporting for onboarding, support, delivery and billability, including ticket-level views that clarified ownership and escalation. For a US healthcare client, I built nine Power BI dashboards across claims, clinical operations, staffing and finance, and reconciled reporting figures to QuickBooks statements. The client data and dashboards are private, so these are descriptions of the work rather than public demos.

## How I think

```text
An interesting question
        ↓
Where did this number come from?
        ↓
Can I reproduce and validate it?
        ↓
What decision can someone make with it?
```

I care about **the last two steps** as much as the first. A polished dashboard is only useful when its numbers can be trusted and someone knows what to do next.

<details>
<summary><b>What I use, and where</b></summary>

<br />

| Client reporting | Public project work |
| :--- | :--- |
| SQL, Snowflake, Power BI, DAX, Power Query | Python, Azure Data Factory, Databricks, PySpark |
| Tableau, Tableau Prep, Tableau Server | Azure storage, Delta Lake, BigQuery, GitHub Actions |
| Reconciliation, data modelling, KPI design | API ingestion, incremental loads, validation, Plotly |

</details>

## Beyond the dashboard

- **AgriZenix:** precision-agriculture research involving ML, IoT, pest detection and nutrient optimisation. Our team won **first place in the Maker Fair prelims** at IEEE YESIST12 2024. [IIT Jammu announcement ↗](https://www.iitjammu.ac.in/update/team-agrizenix-wins-ieee-yesist12-2024-prelims)
- **Invention Factory:** with a teammate, I developed an electricity-free terracotta concept for preserving perishables and purifying water, and we finished **first runner-up**. [See the implementation video ↗](https://www.youtube.com/watch?v=Q8GOKaqgeDE)
- **Education:** BTech, Mechanical Engineering, **IIT Jammu** (2024).

## Say hello

I enjoy talking about analytics that leads to action, reliable data pipelines, and products that make complex information easier to explore. I'm open to thoughtful conversations about **analytics, BI and data engineering opportunities**.

[LinkedIn](https://www.linkedin.com/in/akanksha-saini030/) &nbsp;·&nbsp; [Tableau Public](https://public.tableau.com/app/profile/akanksha.saini2909/vizzes) &nbsp;·&nbsp; [Behance](https://www.behance.net/akankshasaini7) &nbsp;·&nbsp; [Devpost](https://devpost.com/akankshas)

<sub>Built to be explored. The public projects use public or synthetic data; client work is described without sharing client material.</sub>
