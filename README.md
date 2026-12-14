# Jacob Ilagan

Full-stack developer in Toronto. C#/.NET, Angular, React, TypeScript, and a growing amount of production LLM work.

## What I'm working on

**VetMedTeam** at Kenilworth Media. I'm the only in-house developer on a continuing education platform for veterinary teams (about 192,000 registered users). I own the ASP.NET Core (.NET 10) API and work on the Angular 19 frontend: checkout and payments, Auth0 SSO, course provisioning through PathLMS, and the admin API for a platform rebuild we're doing with an outside agency. I've written 600+ of the platform's 870+ xUnit tests.

**VetMedPlus+**, an AI newsletter for Veterinary Practice News. It reads 53 feeds a day, tags each article with the Claude API using structured outputs, and builds a daily or weekly email for each subscriber from a library of about 2,700 articles. Built on n8n, Supabase/Postgres, and SendGrid.

A few things I learned building it:

- Similarity scores alone couldn't tell a repeat story from a follow-up. Vector search (pgvector + Voyage AI) now narrows the candidates and Claude makes the call. Repeat stories went from 18 in 976 sends to 0 in 525.
- A small recall@5 eval (31 labeled pairs) showed my queries didn't match how I'd indexed the articles. Fixing that took recall from 81% to 100%.
- The tagging prompt has its own eval harness: 52 frozen test cases, versioned prompts, and an emailed report after every run. It also caught that 22% of summaries were copying phrases straight from the source.

Next up: moving the pipeline logic out of n8n nodes and into tested code, with n8n left to schedule and run it.

## Write-ups

- [How I stopped sending the same story twice](https://jacobilagan.com/work/measuring-retrieval/): retrieval, a model as the judge, and the small evals that caught what spot checks missed
- [One enrollment, one order, no matter how many jobs run](https://jacobilagan.com/work/safe-retries/): making background job retries safe with an atomic database claim

## Stack

- **Backend:** C#, .NET 10, ASP.NET Core, EF Core, Hangfire, xUnit, Python, FastAPI, Node.js
- **Frontend:** Angular 19, React, Next.js, TypeScript, Tailwind
- **Data:** SQL Server, PostgreSQL, Supabase, pgvector, Cosmos DB
- **AI:** Claude API, RAG, retrieval and prompt evals, Voyage AI, Azure OpenAI, n8n
- **Infra and auth:** Azure, Docker, GitHub Actions, Auth0, OAuth2/JWT

Most of my work code lives in private repos. Happy to walk through any of it.

[jacobilagan.com](https://jacobilagan.com) · [LinkedIn](https://www.linkedin.com/in/jacob-ilagan) · jacob@jacobilagan.com
