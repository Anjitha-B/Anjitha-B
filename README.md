# Anjitha Balachandran

**Software Engineer, Forward Deployed** · Python · SQL · API integrations

[LinkedIn](https://www.linkedin.com/in/anjitha-balachandran-673b62146/) · [Email](mailto:2011anjitha@gmail.com)

---

## About

I'm a software engineer who works best close to the people using what I build.

I spent five and a half years at Xerox building and supporting enterprise software. For my last two and a half years there, I owned the division's largest account, a platform with more than 50,000 users. I ran the client conversations, wrote the requirements, led a team of three engineers, and handled production issues when they came up.

After Xerox, I finished an MS in Management Information Systems at the University at Buffalo. Since then I've been building in Python, mostly LLM applications that call external tools and work with live data.

---

## Work I'm proud of

- **Fewer bad deploys.** Cut deployment-related incidents on our largest account from one or two a week to one or two a month.
- **Products without custom builds.** Co-built a configuration-driven product page that serves an entire product category. Launching a new product went from about 40 hours of custom development to a database script and a template.
- **Prototype over paperwork.** When a client requirement stalled, I built a working prototype in 2 days and demoed it live. The stuck decision got made in one call.
- **The data layer.** Wrote and tuned the T-SQL behind a 50,000+ user platform: stored procedures, CTEs, views, window functions, and query optimization.

---

## Featured project

### [WanderMind](https://github.com/Anjitha-B/WanderMind): AI travel planner that checks its own facts

WanderMind turns a destination, dates, and interests into a day-by-day itinerary. LLMs like to recommend restaurants that have closed and events that already happened, so I gave the model a search tool. During generation, Gemini calls Tavily to check opening hours, venue status, and local events for the actual travel dates.

- The model decides what to look up and how many searches it needs
- If search fails, generation continues on the model's own knowledge instead of erroring out
- Every response is validated against a Pydantic schema before it reaches the client or the database
- Users can save, edit, and delete trips, stored as JSONB in Supabase Postgres with row level security

**Built with:** Python, FastAPI, Pydantic, Gemini function calling, Tavily, Next.js, Supabase (Postgres, Auth, RLS)

---

## What I work with

**Languages:** Python, SQL (T-SQL, PostgreSQL)
**Backend and APIs:** FastAPI, Pydantic, REST APIs
**AI:** Gemini function calling, tool use, structured output validation
**Databases:** SQL Server, PostgreSQL, Supabase
**Also used:** C# and ASP.NET (Xerox), Next.js (WanderMind), Git, Azure DevOps

---

## Education

- MS, Management Information Systems, University at Buffalo (2026)
- Building with the Claude API, Anthropic

---

## Currently

Looking for forward deployed and software engineering roles where I write code and work directly with customers. Open to relocating anywhere in the US.

Best way to reach me: 2011anjitha@gmail.com
