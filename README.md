# Nikhil Baisoya

**Full-stack engineer · Node.js · Go · React · Python · LLM apps**
India · open to remote roles

I build production backends and the AI layer on top of them: LLM-powered conversational agents,
retrieval-grounded search with embeddings and pgvector, and the React front-ends that use them.
4+ years at startups, owning features from schema design to deploy.

## What I work on

- **Conversational AI (current role):** took an LLM agent from a prototype through three rewrites into a
  standalone Node.js service. Built semantic search on pgvector, a database-driven UI-block system rendered
  by React, and model tiering to keep inference cost down.
- **Chatbot flow engine & builder tools:** a flow engine with a versioned entry-point dispatcher for
  deterministic paths, JSON-driven flow and UI builders with versioning, a sandboxed coding agent on local
  Ollama models, and a ReAct website-exploring agent that streams each step live.
- **Backend systems:** REST APIs, multi-level caching (in-process + Redis), recurring payments with signed
  payloads, queues and schedulers, AWS (EC2, S3, Lambda).
- **Side projects:** native macOS/iOS audio, browser extensions, and an on-device macOS assistant
  (screen, voice, local LLM), which is private for now.

## Open-source projects

| Project | What it does | Stack |
|---|---|---|
| [shopping-assistant](https://github.com/nikhilbaisoya43/shopping-assistant) | AI shopping chat backend: streaming chat, RAG product search on pgvector, self-learning intent routing | Node.js, PostgreSQL + pgvector, MongoDB, Redis, Ollama |
| [ecommerce-semantic-search](https://github.com/nikhilbaisoya43/ecommerce-semantic-search) | Turns any store's product JSON into vector-search payloads: rules + LLM field categorization, schema cache, Pinecone upsert, webhooks | Node.js, LangChain, Ollama, Pinecone |
| [dev-inspector](https://github.com/nikhilbaisoya43/dev-inspector) | Localhost-only React inspector: hover any element and copy its exact source `file:line` | TypeScript, React, Vite / Babel |
| [iphone-audio-bridge](https://github.com/nikhilbaisoya43/iphone-audio-bridge) | Use an iPhone and wired earphones as a native Mac speaker and mic: Core Audio driver, menu-bar app and iOS app, over USB or Wi-Fi | Swift, C, Core Audio, Opus |
| [youtube-spotify-bridge](https://github.com/nikhilbaisoya43/youtube-spotify-bridge) | Browser extension that keeps YouTube's search and recommendations but plays songs in Spotify's player | JavaScript, Chrome MV3 |

## Stack

- **Languages:** JavaScript / TypeScript, Go, Python, Swift
- **Backend:** Node.js, Express, Gin, GORM, Sequelize, Mongoose
- **Frontend:** React, Redux
- **Data:** PostgreSQL + pgvector, MySQL, MongoDB, Redis, Kafka
- **AI / LLM:** embeddings, vector search, RAG, intent extraction, OpenAI / Ollama, prompt engineering
- **Infra:** AWS, Docker, GitHub Actions

## Contact

[LinkedIn](https://www.linkedin.com/in/nikhil-baisoya-819a661a8/)
