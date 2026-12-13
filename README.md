![BugFactoryX](assets/banner.svg)

# Igor Nichenko

**Software Developer & AI Engineer**

I build .NET applications and LLM-powered workflows. My public work spans catalog search, model evaluation, and web application architecture.

[CV (PDF)](https://www.pumpcore.eu/cv) · [Project portfolio](#selected-projects)

## Selected projects

### [AICore](https://github.com/BugFactoryX/AICore)

**Modular LLM orchestration in .NET.** The catalog module turns natural-language requests into structured search criteria, checks them against user input and catalog rules, and queries Elasticsearch.

![AICore catalog search flow from extracting criteria to validating them and querying Elasticsearch.](assets/aicore-catalog-flow.svg)

OpenAI and Ollama share a model interface. A CLI and a stdio Model Context Protocol (MCP) server expose a shared runner for evaluating versioned benchmark cases.

[Architecture](https://github.com/BugFactoryX/AICore/blob/main/docs/architecture.md) · [Benchmarking and MCP](https://github.com/BugFactoryX/AICore/blob/main/docs/benchmarking.md)

### Additional projects

**[DesignPatterns](https://github.com/BugFactoryX/DesignPatterns)** · An offline console guide with 38 runnable C# examples, including all 23 Gang of Four patterns. Lessons pair code with diagrams and exercises.

**[UserManagement](https://github.com/BugFactoryX/UserManagement)** · A Blazor Interactive Server demo with cookie sign-in, user CRUD, CSV persistence, and XML export.

**[RecaptchaSpamDefense](https://github.com/BugFactoryX/RecaptchaSpamDefense)** · A .NET library and ASP.NET Core MVC demo for server-side Google reCAPTCHA v2 and v3 verification, with optional honeypot and rate limiting.

## Engineering focus

<img src="assets/dotnet.svg" width="26" height="26" alt=""> &nbsp; **Application architecture** · C# and .NET 10, Clean Architecture, CQRS with MediatR, and FluentValidation.

<img src="assets/elasticsearch.svg" width="26" height="26" alt=""> &nbsp; **Search and state** · Elasticsearch catalog queries and SQLite-backed conversation history.

<img src="assets/testing.svg" width="26" height="26" alt=""> &nbsp; **Automated testing** · xUnit integration tests and JavaScript tests that simulate the browser and reCAPTCHA APIs.
