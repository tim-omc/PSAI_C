# PSAI_3

Design a fully autonomous “Culture Current — Temporal KG” solution built in short order by a multi-agent overseer, with zero-cost infrastructure (Dust.tt orchestrator, Vercel, Render free tier, Neo4j Aura free, Ollama clusters). You are the 1.2 FTE responsible for setup and ongoing operations.

# Architecture Goals:

Overlord Agent manages dynamic prompts, spawns specialist agents (per-source harvesters, canonicalizer, graph-writer, temporal modeler, PS adjacency, reporter, bias auditor).
Data sources: 6–8 free/public feeds (News, Reddit, YouTube, Spotify, Google Trends via SERP API-free alternative, Letterboxd RSS, fashion blogs).
Temporal KG: store in Neo4j Aura free tier with weekly buckets, provenance ledger, and API published via Vercel Edge functions.
Forecasting: temporal embeddings using free notebooks + Ollama time-series models; predictions surfaced in watchlist cards.
Autonomy: agents schedule themselves (Dust orchestrations + Render worker) while respecting cost guardrails; include evaluation suite (precision@k, forecast lift) and RBAC-style approval.
Client portal: lightweight Next.js app on Vercel pulling from Builder control plane (Dust API) + Neo4j.
Deliverable timeline: phased release within 12 weeks, each increment shippable; include rollback plans and hotfix playbooks.
Upgrade path: optional ChatGPT Pro / Copilot Pro for higher-quality reporting or complex audits.

# Deliverables:

1. Comprehensive prompt kit (Overlord + specialists) with dynamic context injection, tool schemas, and self-healing instructions.
2. Infrastructure-as-code snippets (Docker compose for local Ollama cluster, Render deployment configs, Vercel edge handler templates).
3. Operational handbook covering monitoring, alerting, evaluation, and forecast verification.
