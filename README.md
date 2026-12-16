[![Alex Arceo · Senior .NET Backend Developer · Systems integration, AI and OneStream](assets/portfolio-cover.svg)](https://alexarceodeveloper.github.io/portfolio/)

[**Portfolio**](https://alexarceodeveloper.github.io/portfolio/?lang=en)　·　[**En español**](https://alexarceodeveloper.github.io/portfolio/?lang=es)　·　[**All projects**](https://github.com/AlexArceoDeveloper/portfolio)　·　[**LinkedIn**](https://www.linkedin.com/in/alejandro-alfonso-a-028949a7/)

My work spans two sides of enterprise software: the services that run business operations and the calculations finance teams rely on. At PwC Spain, I design logistics workflows with AI agents and develop **C# Workspace Assemblies for OneStream**. Previously, I built .NET applications for residents and staff at the Northern Ireland Housing Executive.

[Experience and technical background →](https://alexarceodeveloper.github.io/portfolio/?lang=en#experience)

## Engineering decisions in code

Three personal projects, each with a design trade-off you can inspect in the implementation and its tests.

| Design question | Approach | Verification |
| :--- | :--- | :--- |
| [What happens if a payment response is lost?](https://alexarceodeveloper.github.io/portfolio/projects/intelligent-commerce-platform/) | A retry with the same idempotency key returns the original payment ID. The demo does not check for a change in amount. | [Replay test](https://github.com/AlexArceoDeveloper/portfolio/blob/main/04-intelligent-commerce-platform/tests/Commerce.Domain.Tests/Program.cs#L36) |
| [Who decides what an AI agent can do?](https://alexarceodeveloper.github.io/portfolio/projects/ai-automation-backend/) | A backend policy allows document lookup, requires approval for external notifications and blocks deletion. | [Policy test](https://github.com/AlexArceoDeveloper/portfolio/blob/main/08-ai-automation-backend/tests/AiAutomation.Tests/Program.cs#L19) |
| [How do two reporting channels stay consistent?](https://alexarceodeveloper.github.io/portfolio/projects/onestream-workspace-assemblies/) | The OneStream dataset and the HTML report use the same C# calculation engine. Percentages are calculated from totals. | [Reporting tests](https://github.com/AlexArceoDeveloper/portfolio/blob/main/12-onestream-workspace-assemblies/tests/routing/Program.cs#L33) |

[Explore the cases and source code →](https://alexarceodeveloper.github.io/portfolio/?lang=en#cases)

## OneStream · From C# to a financial report

[![OneStream Workspace Assemblies · Q1 2026 operating result: €130,600 against a €117,000 budget, a favorable variance of €13,600. Fictional data.](assets/financial-preview.svg)](https://alexarceodeveloper.github.io/portfolio/projects/onestream-workspace-assemblies/)

How did March finish **€6,100 above budget** despite higher costs? The sample report separates the €8,500 in extra revenue from the €2,400 in extra expenses. Switch between monthly and year-to-date results to see how they add up.

[Explore the chart](https://alexarceodeveloper.github.io/portfolio/projects/onestream-workspace-assemblies/)　·　[Open the report](https://alexarceodeveloper.github.io/portfolio/projects/onestream-workspace-assemblies/flash-2026M3.html)　·　[C# source](https://github.com/AlexArceoDeveloper/portfolio/tree/main/12-onestream-workspace-assemblies)　·　[Dynamic Cube Views](https://github.com/AlexArceoDeveloper/OneStream-Workspace-Assemblies/blob/main/docs/dynamic-views.md)

## Business applications

| Work | Example |
| :--- | :--- |
| **Power Platform** | [Service Requests](https://alexarceodeveloper.github.io/portfolio/projects/power-platform-service-requests/) shows the design of a Power Apps form, a SharePoint record and a Power Automate workflow. |
| **Client apps** | [Field Assistant](https://alexarceodeveloper.github.io/portfolio/projects/field-assistant-blazor-hybrid/) is a .NET MAUI Blazor Hybrid client that [queues work offline](https://github.com/AlexArceoDeveloper/portfolio/tree/main/10-field-assistant-blazor-hybrid) without saving access tokens in the queue. |

[Browse all projects →](https://alexarceodeveloper.github.io/portfolio/#projects)

<details>
<summary>More about my technical background</summary>

- **Backend and data:** .NET Core, ASP.NET MVC, SQL Server, T-SQL, SSMS, EF Core and PostgreSQL.
- **Automation and reporting:** Power Apps, Dataverse, Power Automate, Copilot Studio, Python, LLMs, Power BI and OneStream Workspace Assemblies.
- **Web and desktop:** .NET MAUI, Blazor, WPF, Telerik, React, Angular, HTML, CSS and JavaScript.
- **Delivery and tools:** IIS, Azure DevOps, GitHub Actions, Git, Visual Studio, GitHub Copilot and Codex.

</details>

These examples use fictional data. They contain no employer or client code.
