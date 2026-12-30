# Sahil Pal

AI & Backend Systems Engineer · Maharashtra, India  
[Portfolio](https://sahil-pal-portfolio-d147.vercel.app/) · [GitHub](https://github.com/saahilpal) · [LinkedIn](https://linkedin.com/in/sahiilpal) · [Hugging Face](https://huggingface.co/saahilpal17) · [Email](mailto:sahil.sp.sp.2003@gmail.com)

I build backend systems, developer tools, and harnesses for AI coding agents. I prefer local-first execution, explicit invariants, and small codebases over cloud bloat.

## What I've Built

### [Pilot](https://github.com/saahilpal/pilot)
Zero-dependency Python (`3.11+`) multi-agent harness for Claude Code, Codex CLI, and Antigravity (`agy`).
- Enforces a design-before-code state machine (`Discover -> Document -> Approve -> Build -> Verify -> Ship`) with human-only SHA-256 document approvals.
- Isolates writes via `PreToolUse`/`PostToolUse` hooks, single-writer locks, `git worktree` sandboxes, and `tests/` write blocks for implementation agents.
- Runs `pilot verify` in OS sandboxes (`sandbox-exec` on macOS, `bwrap` on Linux) with secret stripping and AST anti-slop checks (`150` tests passing, `1.0` mutation score on `pilot/security.py`).

### [Synapse](https://github.com/saahilpal/synapse) *(Favorite)*
Local, Git-aware AST code-graph and memory engine (CLI + MCP server) for AI coding agents.
- Compresses codebases into typed Tree-sitter AST skeletons (`85.2%` token reduction) instead of dumping raw files into prompts.
- Maps dirty Git lines to caller symbols and impacted tests, and ranks architectural hubs using Personalized PageRank.
- Runs offline on SQLite WAL with persistent behavioral memory across agent turns (`863.8 ms` cold index on 206 files, `0.10–0.14 ms` warm cached search).

### [Disha AI](https://github.com/saahilpal/disha-ai)
Voice and text lifestyle coach for hypertension and type-2 diabetes grounded in ICMR, NIN, and Ministry of Ayush clinical guidelines.
- Streams full-duplex WebSocket audio with client-side Voice Activity Detection (VAD).
- Uses an Aho-Corasick pattern matcher as a deterministic emergency breaker for clinical red flags before LLM generation.
- Retrieves clinical meals and guidance from PostgreSQL (`pg_trgm` + `tsvector`) through a FastAPI backend behind NGINX.

### [RAG-DOCAnalyzer](https://github.com/saahilpal/RAG-DOCAnalyzer)
Document Q&A workspace built with Next.js 16, Express 5, PostgreSQL (`pgvector`), Supabase Storage, and Firebase Auth.
- Indexes uploaded PDFs asynchronously via a database-backed worker with SHA-256 deduplication.
- Combines `pgvector` cosine similarity search with automatic fallback to PostgreSQL full-text search and delivers replies over SSE.

## Stack

- **Languages:** Python, TypeScript, JavaScript, SQL
- **Backend & Web:** FastAPI, Express 5, Next.js 16, Node.js, NGINX, Docker
- **Data & Search:** PostgreSQL (`pgvector`, `tsvector`, `pg_trgm`), SQLite (WAL), Redis
- **Agents & Protocols:** Model Context Protocol (MCP), Tree-sitter AST, WebSockets, Server-Sent Events (SSE)

## Chess

When I'm not coding, I play blitz on [Chess.com](https://www.chess.com/member/sahill17):

<div align="center">
  <a href="https://www.chess.com/member/sahill17">
    <img src="assets/chess-card.svg" alt="Sahil Pal — Chess.com stats" width="100%" />
  </a>
</div>
