[![Alex Arceo · .NET Backend Developer · Systems integration and applied AI](assets/portfolio-cover.svg)](https://alexarceodeveloper.github.io/portfolio/)

[**Portfolio**](https://alexarceodeveloper.github.io/portfolio/?lang=en)　·　[**En español**](https://alexarceodeveloper.github.io/portfolio/?lang=es)　·　[**All projects**](https://github.com/AlexArceoDeveloper/portfolio)　·　[**LinkedIn**](https://www.linkedin.com/in/alejandro-alfonso-a-028949a7/)

I’m a **.NET backend developer** specialising in systems integration and applied AI. At PwC Spain, I design agent workflows for logistics operations. Previously, I developed .NET services for residents and staff at the Northern Ireland Housing Executive in Belfast.

[Experience and technical background →](https://alexarceodeveloper.github.io/portfolio/?lang=en#experience)

## Engineering decisions in code

Three personal projects, each with a design trade-off you can inspect in the implementation and its tests.

| Design question | Approach | Verification |
| :--- | :--- | :--- |
| [What happens if a payment response is lost?](https://alexarceodeveloper.github.io/portfolio/projects/intelligent-commerce-platform/) | A retry with the same idempotency key returns the original payment ID. The demo does not check for a change in amount. | [Replay test](https://github.com/AlexArceoDeveloper/portfolio/blob/main/04-intelligent-commerce-platform/tests/Commerce.Domain.Tests/Program.cs#L36) |
| [Who decides what an AI agent can do?](https://alexarceodeveloper.github.io/portfolio/projects/ai-automation-backend/) | A backend policy allows document lookup, requires approval for external notifications and blocks deletion. | [Policy test](https://github.com/AlexArceoDeveloper/portfolio/blob/main/08-ai-automation-backend/tests/AiAutomation.Tests/Program.cs#L19) |
| [Can alert rules be tested without a broker?](https://alexarceodeveloper.github.io/portfolio/projects/industrial-telemetry-platform/) | A C# domain rule classifies simulated readings independently of MQTT and the Blazor dashboard. | [Threshold tests](https://github.com/AlexArceoDeveloper/portfolio/blob/main/07-industrial-telemetry-platform/tests/Telemetry.Tests/Program.cs#L13) |

[Explore the cases and source code →](https://alexarceodeveloper.github.io/portfolio/?lang=en#cases)

## More projects

| Work | Example |
| :--- | :--- |
| **Search and retrieval** | [Knowledge Hub](https://alexarceodeveloper.github.io/portfolio/projects/agentic-knowledge-hub/) combines a .NET API with Python evaluation and retrieval adapters for pgvector and Qdrant. |
| **Client apps** | [Field Assistant](https://alexarceodeveloper.github.io/portfolio/projects/field-assistant-blazor-hybrid/) is a .NET MAUI Blazor Hybrid client that [queues work offline](https://github.com/AlexArceoDeveloper/portfolio/tree/main/10-field-assistant-blazor-hybrid) without saving access tokens in the queue. |
| **Power Platform** | [Service Requests](https://alexarceodeveloper.github.io/portfolio/projects/power-platform-service-requests/) shows the design of a Power Apps form, a SharePoint record and a Power Automate workflow. |
| **Financial reporting** | [OneStream Workspace Assemblies](https://alexarceodeveloper.github.io/portfolio/projects/onestream-workspace-assemblies/) shares a C# calculation engine across reporting channels. [Explore the sample report](https://alexarceodeveloper.github.io/portfolio/projects/onestream-workspace-assemblies/flash-2026M3.html). |

[Browse all projects →](https://alexarceodeveloper.github.io/portfolio/#projects)

<details>
<summary>More about my technical background</summary>

- **Backend and data:** .NET Core, ASP.NET MVC, SQL Server, T-SQL, SSMS, EF Core and PostgreSQL.
- **Automation and reporting:** Power Apps, Dataverse, Power Automate, Copilot Studio, Python, LLMs, retrieval-augmented generation and Power BI.
- **Web and desktop:** .NET MAUI, Blazor, WPF, Telerik, React, Angular, HTML, CSS and JavaScript.
- **Delivery and tools:** IIS, Azure DevOps, GitHub Actions, Git, Visual Studio, GitHub Copilot and Codex.

</details>

These examples use fictional data. They contain no employer or client code.
