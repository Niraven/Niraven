# Nino Amor

**AI Systems Architect & Strategic AI Consultant**  
Enterprise AI rollouts · Multi-agent infrastructure · Product engineering & growth  
Former Founding Growth Engineer at Fiber AI (YC S23) · Former Pokee AI consultant · PH100 2026 honoree

[Portfolio](https://ninoamor.com/) · [Fiber AI case study](https://ninoamor.com/projects/fiber-ai) · [LinkedIn](https://www.linkedin.com/in/niam-amor/)

I’m an AI engineer and former founding growth engineer. I like building the system and figuring out how people will actually use it. That can mean writing the agent runtime, getting an enterprise workflow running, or testing how to explain a technical product to its buyers.

## What I’ve built

- **Multi-agent infrastructure.** I built a three-node local/cloud runtime with isolated workers, reusable procedures, and hybrid retrieval. A typed action broker backed by PostgreSQL and pgvector checks state revisions and holds sensitive actions for human approval. In a bulk-triage benchmark, a warm HTTP/2 MCP layer cut latency from **505 ms to 190 ms**. Separately, I built a local 7B post-training and evaluation pipeline, from fine-tuning through held-out evaluation and GGUF export.
- **Founding growth engineering at Fiber AI (YC S23).** I worked with the CTO on which buyer problems to lead with, built and tested landing pages and lead-gen funnels, and turned live API data into research, charts, and campaign drafts the team could verify at the source. I also built the Sanity content model and editorial review workflow for technical articles and comparisons. [Read the case study](https://ninoamor.com/projects/fiber-ai).
- **AI product engineering and enterprise rollout.** I build and maintain AI products for medical students, residents, and physicians. I own the Next.js interface, backend APIs, model orchestration, evaluation, and release. At Pokee AI, I built enterprise agent integrations and helped customers get their workflows running through hands-on onboarding and troubleshooting.
- **Supply chain, distribution, and logistics.** I advise operating teams and build systems for their work. I’ve connected fleet and asset records across tools, flagged discrepancies, and routed dispatch and operational issues to the people who can resolve them. I also advise valuation and accounting teams on billing, work in progress, and senior review.

## Multi-agent swarms: 200 agents run, 1,000 within reach

I’ve run swarms of up to 200 agents, and I can scale that architecture to 1,000. At that scale, the hard part is coordination: keeping work off a single shared queue, letting workers recover independently, and verifying results before they’re accepted.

My approach is to separate task scheduling and shared coordination from worker execution, with isolated cloud workspaces on platforms such as [Boat.dev](https://boat.dev/). [Hugging Face’s PyBot field report](https://huggingfaceswarms-scaling-swarms.hf.space/) is a useful reference for how Legion and Msgboard handled coordination at 1,000 agents. I’d track queue time, tool wait, recovery after worker loss, and cost per accepted result rather than judging the system by worker count alone.

## Public repos to start with

| Project | What’s inside |
| --- | --- |
| [Myelin](https://github.com/Niraven/myelin) | Procedural memory for agents that need to pick up a workflow without relearning it every session. |
| [MCP Gateway](https://github.com/Niraven/mcp-gateway) | A local gateway for MCP tool calls with approval checks, rate limits, and audit logs. |
| [Growth Documentary](https://github.com/Niraven/growth-documentary) | An evidence trail for changes to public pages. Every change links to the Internet Archive snapshot that backs it up. |
| [PhilGEPS Scraper](https://github.com/Niraven/philgeps-scraper) | Tracks Philippine public procurement opportunities so suppliers can review which bids are worth pursuing. |
| [MCP Launch Lens](https://github.com/Niraven/mcp-launch-lens) | Launch-readiness scorecards for MCP apps, including their docs and integration paths. |
| [Fox Ferry](https://github.com/Niraven/fox-ferry) | A Mac menu bar app for opening a Linux desktop, transferring files, and getting back to a project. |

## Speaking

I led sessions with **SpaceX Super Intelligence (SpaceXSI)** in Vietnam and Cambodia on running agent teams across companies. I also spoke at **OpenClaw Manila at AWS Manila** about putting agents to work across a business. I’m based in Makati, Philippines.

