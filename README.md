<img src="./assets/commit-grid.svg" width="100%" alt="Saif Lotfy, .NET backend engineer in Cairo, Egypt. Founder and team lead of SUENO. About 70% less manual dispatch work at Azka, 20,000+ users on EGC LMS, and about 40% lower query latency on my e-commerce platform." />

<p align="center">
  <a href="https://saif-lotfydev.vercel.app/"><strong>Portfolio</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/saif-lotfy-769451310/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="mailto:saiflotfy26@gmail.com">Email</a> &nbsp; · &nbsp;
  <a href="https://github.com/sefffo?tab=repositories">Repositories</a>
</p>

I'm **Saif Lotfy**, a .NET backend engineer based in Cairo and the **founder and team lead of SUENO**. I work part-time at **SELECT Software Solutions** while finishing my Computer Science degree at **Benha National University**.

I build identity, payment and real-time collaboration systems. I especially enjoy designing APIs that handle failure well. When a payment provider retries a callback or a reviewer resubmits a comment, the service should recognize the retry and perform the action only once.

## SUENO · Founder & Team Lead

**Which code implements this story, and what still needs review?** I founded SUENO to help teams answer that question directly from their sprint backlog. I lead our ten-person graduation project team, set the technical direction, plan sprints and coordinate API and frontend work.

When a developer names a branch `feature/APP-42-reset-password`, SUENO can link it to **APP-42**. A teammate can trace the story through commits, pull requests, review threads and CI checks. If someone corrects a link, the next sync respects that decision.

**My engineering contributions**

- **Architecture** · I designed the database foundation and the contracts between work tracking and GitHub integration. We organize our ASP.NET Core backend by use case, combining Clean Architecture, vertical slices and CQRS.
- **Identity and access** · I built password, Google and GitHub sign-in, refresh token rotation and session controls. I separated the GitHub App's read access from actions that require a team member's authorization.
- **Code review** · I implemented pull request and review synchronization. Before posting an inline comment, SUENO checks that the reviewer is looking at the same revision so feedback lands on the intended code.
- **Developer workflow** · I reworked GitHub Actions to build the solution once and distribute integration tests across parallel jobs.

**On the roadmap** · We're designing AI-assisted planning that turns requirements into draft backlog items and sprint proposals. Teams will be able to review and edit suggestions before applying them.

## Technical expertise

| Area | How I use it |
| :--- | :--- |
| Backend architecture | C#, ASP.NET Core and EF Core for modular monoliths and microservices. |
| Identity and APIs | OpenID Connect and OAuth 2.0 for sign-in and delegated access, REST and GraphQL for integrations, SignalR for live updates. |
| Data and messaging | PostgreSQL and SQL Server for transactional data, Redis for caching, RabbitMQ and MassTransit for asynchronous processing. |
| Frontend and delivery | React, TypeScript and Angular for web apps. Docker, Azure, GitHub Actions and Jenkins for builds, tests and deployment. |

## Code you can explore

| Project | Engineering highlights |
| :--- | :--- |
| **[Azka Field Operations](https://github.com/sefffo/Azka-field-ops-api)** | Automated engineer scheduling with conflict and capacity checks. Assignment time fell from **about 8 minutes to under 2**, cutting manual dispatch work by roughly 70%. |
| **[ConnectO](https://github.com/sefffo/ConnectO)** | Built SignalR chat with typing indicators and read receipts. My [browser testing tool](https://github.com/sefffo/ConnectO-SignalR-Testing-Tool) shows chat and notification events side by side. |
| **[E-Commerce API](https://github.com/sefffo/E-Commerce-dotnet-API)** | Cut query latency by **about 40%** with EF Core query tuning and Redis cache invalidation. Integrated Fawaterak and Stripe payments and built a [React admin dashboard](https://github.com/sefffo/ecommerce-dashboard). |

## Professional experience

**SELECT Software Solutions · Software Engineer**  
I led architecture decisions on the three-engineer team that built **OneGate**, a single sign-on platform for STC. I also designed **Delivery Hub** as an eight-module application for gathering and reviewing requirements, and contributed to the frontend, API and deployment of **Petty Cash**.

**Azka Technology · Software Engineer Intern**  
I built a field scheduling API and designed a multi-tenant service for email, SMS and push notifications. I used transactional inboxes and outboxes to prevent lost or duplicate messages, and Polly retries and circuit breakers to handle provider outages.

**Code Way · .NET Backend Developer Intern**  
I owned the course, content, certificate and payment services for **EGC LMS**, a platform with **20,000+ users**. I made Paymob callbacks safe to retry and cut deployment time by **71%** with Docker and Jenkins.

## Teaching and education

I've taught programming to students aged 10–18 at Savvy School. I also write about design patterns in Egyptian Arabic, using practical examples like switching image processing algorithms with the Strategy pattern.

- **Benha National University** · B.Sc. Computer Science, expected June 2027 · 3.72/4.00 GPA · 3rd in class
- **Route Academy** · Full-stack web development with ASP.NET Core and Angular · Top 1%
- **ICPC 2024** · My team placed 14th out of 50 teams in the regional contest.

<details>
<summary><strong>Side projects</strong></summary>

I built **DevPulse**, a Windows widget for GitHub activity, and **PixelLab**, a Python image processing project. My [portfolio](https://github.com/sefffo/saif-portfolio) uses React, TypeScript and Three.js. I also built an [Angular storefront](https://github.com/sefffo/E-commApp).

</details>
