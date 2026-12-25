![Manoj Mohite · NetSuite Developer and Integration Engineer](profile/cover.svg)

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-1264AC?style=for-the-badge)](https://www.linkedin.com/in/maheshmohite6520/) [![NetSuite notes](https://img.shields.io/badge/NetSuite_Notes-115765?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ManojMohite2002/NetSuite-Learning) [![AI series](https://img.shields.io/badge/AI_Series-413A92?style=for-the-badge&logo=claude&logoColor=white)](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/NetSuite%20AI%20Features)

</div>

I’m **Manoj**, a NetSuite developer working on fixed assets, approvals, and integrations with Slack and HR systems. I write about the business processes behind my code and what happens when those systems have to work together.

## 🧰 My toolkit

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

## 📚 [35 weeks of NetSuite field notes](https://github.com/ManojMohite2002/NetSuite-Learning)

| Milestone | What I explored | Read the notes |
| :--- | :--- | :--- |
| **01 – 11** | How records, scripts, and workflows fit together | [Automation architecture](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/Week-09%20Developer%20%26%20Automation%20Architecture) |
| **12 – 20** | How a purchase or sale moves through finance | [Procure to pay](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/Week-12%20Procure%20to%20Pay) · [Order to cash](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/Week-14%20Order%20to%20Cash%20Flow) |
| **21 – 28** | How to spot what slows down a report | [Saved search performance](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/Week-28%20Advance%20Saved%20Search) |
| **29 – 35** | Where AI fits into a developer’s workflow | [SuiteCloud Developer Assistant](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/NetSuite%20AI%20Features/Week%2035%20-%20%20Suite%20Cloud%20Developer%20Assistant) |

## 🤖 AI in NetSuite

**Connecting Claude to ERP data** 
Compare two integration paths in my notes on [Model Context Protocol](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/NetSuite%20AI%20Features/Week%2030%20NetSuite-Claude%20AI%20Integration%20%28MCP%29) and [REST web services](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/NetSuite%20AI%20Features/Week%2031%20Claude%20AI%20Integration%20through%20REST%20WEB%20Services).

**Building with NetSuite’s own AI tools** 
Explore [calling a model from SuiteScript with `N/llm`](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/NetSuite%20AI%20Features/Week%2032%20NEetSuite%20LLM%20Module) or [editing record text with Prompt Studio and Text Enhance](https://github.com/ManojMohite2002/NetSuite-Learning/tree/main/NetSuite%20AI%20Features/Week%2034%20-%20Prompt%20Studio%20%26%20Text%20Enhance).

## ⚙️ How I think about integrations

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

## 🎯 Professional development

- **Published** a 35-week [NetSuite learning series](https://github.com/ManojMohite2002/NetSuite-Learning) with diagrams, walkthroughs, and code examples.
- **Studying** for the SuiteCloud Developer certification, with a focus on script governance and deployment.
- **Exploring** how to give AI assistants useful ERP context while keeping approvals in human hands.

## 📈 GitHub activity

![93 public default-branch commits from May 1 through December 24, 2026](profile/activity.svg)

<div align="center">

[![GitHub contribution streak and total contributions](https://streak-stats.demolab.com/?user=ManojMohite2002&theme=tokyonight&hide_border=true)](https://github.com/ManojMohite2002?tab=overview)

### What’s one NetSuite task you still do by hand?

[Tell me on LinkedIn](https://www.linkedin.com/in/maheshmohite6520/) · [Browse the series](https://github.com/ManojMohite2002/NetSuite-Learning)

</div>

![Manoj Mohite](profile/footer.svg)
