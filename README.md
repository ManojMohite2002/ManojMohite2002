[![Mahesh Mohite · NetSuite Developer](profile/portfolio.svg)](https://manojmohite2002.github.io/mahesh-portfolio/)

<div align="center">

<!-- **[Portfolio](https://manojmohite2002.github.io/mahesh-portfolio/)** &nbsp; · &nbsp; [Case studies](https://manojmohite2002.github.io/mahesh-portfolio/#/projects) &nbsp; · &nbsp; [NetSuite & AI Lab](https://manojmohite2002.github.io/mahesh-portfolio/#/lab) &nbsp; · &nbsp; [Journal](https://manojmohite2002.github.io/mahesh-portfolio/#/journal) &nbsp; · &nbsp; [Résumé](https://manojmohite2002.github.io/mahesh-portfolio/#/resume) -->

</div>

I’m **Mahesh**, a NetSuite developer based in Maharashtra, India. I build integrations that keep employee records in sync and automate financial workflows. My first development role was in Java. These days, I spend most of my time writing SuiteScript and exploring where AI can help with debugging.

## Selected work

| Project | Engineering question | Explore |
| :--- | :--- | :--- |
| **Employee data sync** | How do you process a day’s worth of HR updates within NetSuite’s usage limits? | [Map/Reduce case study](https://manojmohite2002.github.io/mahesh-portfolio/#/projects/0) |
| **NetSuite to Slack** | How can a record change trigger a Slack notification? | [RESTlet prototype](https://manojmohite2002.github.io/mahesh-portfolio/#/projects/1) |
| **SuiteScript batch planner** | How many records can a script process if it reserves units for logging? | [Try the calculator](https://manojmohite2002.github.io/mahesh-portfolio/#/lab) |
| **Travel Advisor** | How do you keep nearby results and a map in sync? | [Case study](https://manojmohite2002.github.io/mahesh-portfolio/#/projects/2) |

[Portfolio source](https://github.com/ManojMohite2002/mahesh-portfolio) · [All six case studies](https://manojmohite2002.github.io/mahesh-portfolio/#/projects)

## Explore the code

Follow one business question across three public repositories.

| Question | Example |
| --- | --- |
| What happens when an order is paid in installments? | [Reconcile orders and receipts in SQL](https://github.com/ManojMohite2002/SQL-Learning/tree/main/business-scenarios/reconciliation) |
| Who can create an employee record? | [Compare reader and manager permissions in Spring](https://github.com/ManojMohite2002/Spring-Framework-Learning/blob/main/projects/employee-api/src/test/java/dev/manoj/staff/StaffTest.java) |
| Which quantities should a form accept? | [Test the edge cases in Java](https://github.com/ManojMohite2002/Java-Learning/blob/main/modules/20-testing/BoundaryTest.java) |

## What I’m learning

I’ve organized my [NetSuite learning repository](https://github.com/ManojMohite2002/NetSuite-Learning) into **35 lessons across six tracks**. Here are four starting points.

| Lessons | What I explored | Read the notes |
| :--- | :--- | :--- |
| **01 – 11** | How records, scripts, and workflows fit together | [Automation architecture](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/Week-09%20Developer%20%26%20Automation%20Architecture) |
| **12 – 20** | How a purchase or sale moves through finance | [Procure to pay](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/Week-12%20Procure%20to%20Pay) · [Order to cash](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/Week-14%20Order%20to%20Cash%20Flow) |
| **21 – 28** | How to spot what slows down a report | [Saved search performance](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/Week-28%20Advance%20Saved%20Search) |
| **29 – 35** | Where AI fits into a developer’s workflow | [SuiteCloud Developer Assistant](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/NetSuite%20AI%20Features/Week%2035%20-%20%20Suite%20Cloud%20Developer%20Assistant) |

**My current AI experiment** explores what happens when a search result has no department. Can a debugging assistant explain the error and identify which business rule it needs before suggesting a fix? [Read the test plan](https://manojmohite2002.github.io/mahesh-portfolio/#/journal/1).

<details>
<summary><strong>More notes on NetSuite AI</strong></summary>

**Connecting Claude to ERP data**
Compare two integration paths in my notes on [Model Context Protocol](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/NetSuite%20AI%20Features/Week%2030%20NetSuite-Claude%20AI%20Integration%20%28MCP%29) and [REST web services](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/NetSuite%20AI%20Features/Week%2031%20Claude%20AI%20Integration%20through%20REST%20WEB%20Services).

**Building with NetSuite’s own AI tools**
Explore [calling a model from SuiteScript with `N/llm`](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/NetSuite%20AI%20Features/Week%2032%20NEetSuite%20LLM%20Module) or [editing record text with Prompt Studio and Text Enhance](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/NetSuite%20AI%20Features/Week%2034%20-%20Prompt%20Studio%20%26%20Text%20Enhance).

</details>

## How I design for retries

*If a request times out, did the transaction go through?* Here’s how I’d handle a retry when an external system sends an order twice.

```mermaid
flowchart LR
    A[Incoming order] --> B[RESTlet]
    B --> C{External ID exists?}
    C -->|Yes| D[Return existing ID]
    C -->|No| E[Save with unique ID]
    E --> F[Return new ID]
    classDef edge fill:#0b2346,color:#eaf4ff,stroke:#499eff,stroke-width:2px
    classDef core fill:#084947,color:#dcfff9,stroke:#2dd4bf,stroke-width:2px
    class A,B,E edge
    class C,D,F core
```

<details>
<summary><strong>What if both requests arrive at once?</strong></summary>

Both requests could pass the lookup. I’d enforce uniqueness when saving the order, then look up the saved record if the second write reports a duplicate. If the order details differ, I’d flag the mismatch for review.

</details>

## Tools I use

<div align="center">

![SuiteScript 2.1](https://img.shields.io/badge/SuiteScript_2.1-06666B?style=for-the-badge&logo=javascript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-835600?style=for-the-badge&logo=javascript&logoColor=white) ![Oracle SQL](https://img.shields.io/badge/Oracle_SQL-AB3434?style=for-the-badge&logo=database&logoColor=white) ![SuiteCloud SDF](https://img.shields.io/badge/SuiteCloud_SDF-1658A4?style=for-the-badge&logo=icloud&logoColor=white)

![REST APIs](https://img.shields.io/badge/REST_APIs-126758?style=for-the-badge&logo=openapiinitiative&logoColor=white) ![OAuth 2.0](https://img.shields.io/badge/OAuth_2.0-523EA3?style=for-the-badge&logo=auth0&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-BA4216?style=for-the-badge&logo=postman&logoColor=white) ![Git](https://img.shields.io/badge/Git-963427?style=for-the-badge&logo=git&logoColor=white) ![Claude MCP](https://img.shields.io/badge/Claude_MCP-83472E?style=for-the-badge&logo=claude&logoColor=white)

</div>

<details>
<summary><strong>Explore my NetSuite capabilities</strong></summary>

| Area | Tools and techniques |
| :--- | :--- |
| Scripting | SuiteScript 2.1, User Events, Client Scripts, Suitelets, Map/Reduce, scheduled scripts |
| Integration | RESTlets, REST APIs, OAuth 2.0, JSON, XML, Postman |
| Finance and reporting | Fixed Asset Management, saved searches, SQL, PDF and email automation |
| Delivery | SuiteCloud Development Framework (SDF), VS Code, environment-specific configuration, script governance and logging |

</details>

Outside of work, I play chess and cricket, keep a journal and explore new hiking trails. [More about me](https://manojmohite2002.github.io/mahesh-portfolio/#/about) · [GitHub activity](https://github.com/ManojMohite2002/ManojMohite2002?tab=overview)
