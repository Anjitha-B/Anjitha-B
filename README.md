# Anjitha Balachandran

**Full Stack Engineer · Implementation and Forward Deployed Engineering**
[LinkedIn](https://www.linkedin.com/in/anjitha-balachandran-673b62146/) · [Email](mailto:2011anjitha@gmail.com)

---

## What I do

I build software for enterprise customers and work directly with the people who use it.

I spent 5+ years at Xerox as a full stack developer on C#, ASP.NET, and SQL Server. On the division's highest-revenue client account (50,000+ active users), I was the sole technical point of contact. I ran discovery with client stakeholders, wrote PRDs, handled production incidents, and led a team of 3 engineers. I also cut deployment-related incidents by about 80%, from 1 to 2 a week down to 1 to 2 a month.

I finished an MS in Management Information Systems at the University at Buffalo in 2026. Since then I have been building AI applications with LLM tool calling and live data.

---

## Featured Project

### WanderMind: AI travel planner with live web grounding
[View Repo](https://github.com/Anjitha-B/WanderMind)

WanderMind turns a destination, dates, and interests into a day-by-day itinerary. LLMs tend to plan around restaurants that have closed or events that have moved, so I gave the model a search tool. Gemini calls Tavily during generation to check opening hours, venue status, and local events for the actual travel dates.

- Agentic tool calling: the model decides what to look up and how many searches it needs
- If search fails, generation keeps going with the model's own knowledge
- Output is parsed and validated against a Pydantic schema before it reaches the client
- Users can save, edit, and delete trips, stored as JSONB in Supabase Postgres with RLS policies

| Layer | Stack |
|---|---|
| AI | Google Gemini (function calling), Tavily search API |
| Backend | Python, FastAPI, Pydantic |
| Frontend | Next.js, React, Tailwind CSS |
| Auth and DB | Supabase Auth, Postgres, Row Level Security |

---

## Technical Stack

**Backend and APIs:** C# · ASP.NET · Python · FastAPI · REST APIs · OAuth · Webhooks
**Frontend:** React · Next.js · JavaScript · HTML5 · CSS
**AI and LLM:** Gemini API · Claude API · Tool calling · Tavily · Prompt engineering
**Databases:** SQL Server (T-SQL, stored procedures, query tuning) · MySQL · PostgreSQL · Supabase
**Cloud and DevOps:** Azure · Azure DevOps · CI/CD · Git

---

## Education and Certifications

- MS, Management Information Systems, University at Buffalo (2026)
- Building with the Claude API, Anthropic
- Google Project Management Professional Certificate

---

## Currently

Looking for **Forward Deployed Engineer**, **Implementation Engineer**, and **Technical Consultant** roles at companies bringing AI products to enterprise customers. Open to relocating anywhere in the US.

The best way to reach me is [2011anjitha@gmail.com](mailto:2011anjitha@gmail.com).
