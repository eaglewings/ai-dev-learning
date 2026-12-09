# Werkzeuge und Stack (angepasst an VS Code + GitHub Copilot, C#, Next.js)

Der Originalvorschlag (`archive/vorschlag-original.md`) setzte auf Cursor, Claude Code, Codex, Python und Supabase. Dieser Plan ersetzt sie durch dein Setup. Die Wochenziele bleiben unverändert.

## 1. Werkzeuge: Original → dein Setup

| Original                          | Dein Äquivalent                                                                  |
| --------------------------------- | -------------------------------------------------------------------------------- |
| Cursor (Editor, Agent Mode)       | VS Code + GitHub Copilot Chat (Modi: Ask, Plan, Agent)                           |
| Cursor Rules                      | `AGENTS.md`, `.github/copilot-instructions.md`, `.github/instructions/*.instructions.md` |
| Claude Code (Terminal-Agent)      | GitHub Copilot CLI                                                               |
| OpenAI Codex (delegierte Aufgaben)| Copilot Coding Agent (Issue an Copilot zuweisen → Pull Request)                  |
| `CLAUDE.md`                       | `AGENTS.md`                                                                      |
| Slash-Befehle / Workflows         | Prompt Files in `.github/prompts/*.prompt.md`                                    |
| Subagents / Rollen                | Custom Agents `.github/agents/*.agent.md`                                        |
| Agent Skills                      | Skills in `.github/skills/<name>/SKILL.md` (Details in Woche 13 prüfen)          |
| MCP-Konfiguration                 | `.vscode/mcp.json`                                                               |
| ChatGPT                           | Copilot Chat; externe Chatbots nur optional                                      |

Wichtiger Grundsatz: Erst **einen** Workflow beherrschen (VS Code + Copilot Chat), Copilot CLI und Coding Agent kommen gezielt in Woche 1 und 4 dazu.

## 2. Technologiestack

| Bereich                | Technologie                                                   | Priorität |
| ---------------------- | ------------------------------------------------------------- | --------- |
| Backend-Sprache        | C# / .NET 10                                                  | Sehr hoch |
| Backend-Framework      | ASP.NET Core Web API                                          | Sehr hoch |
| Datenzugriff           | Entity Framework Core                                         | Sehr hoch |
| Datenbank              | PostgreSQL (lokal per Docker, später gehostet)                | Sehr hoch |
| Authentifizierung      | ASP.NET Core Identity / JWT                                   | Hoch      |
| Frontend-Sprache       | TypeScript                                                    | Sehr hoch |
| Frontend               | React / Next.js (App Router)                                  | Sehr hoch |
| API-Vertrag            | OpenAPI (C#-API → typisierter TypeScript-Client)              | Hoch      |
| Testing                | xUnit (Backend), Vitest und Playwright (Frontend/E2E)         | Sehr hoch |
| Agenten                | Microsoft Agent Framework (.NET), Microsoft.Extensions.AI     | Sehr hoch |
| Schnittstellen         | REST / MCP (offizielles C# SDK `ModelContextProtocol`)        | Sehr hoch |
| Deployment             | Docker, GitHub Actions; Hosting-Wahl in Woche 8               | Hoch      |
| Automatisierung        | GitHub Actions, Copilot Coding Agent; n8n optional            | Mittel    |

Entfallen bzw. optional: Supabase (ersetzt durch eigenes C#-Backend mit PostgreSQL), FastAPI und Pytest, LangGraph und OpenAI Agents SDK (Python nur zum Lesen von Beispielen, kein Pflichtteil).

Hinweis: Das Modell für eigene Agenten (Woche 9 ff.) ist frei wählbar (z. B. GitHub Models, OpenAI, Azure OpenAI). Die Wahl wird in Woche 9 getroffen.

## 3. TypeScript-Lernspur

TypeScript wird gezielt gelernt, weil du C# gut kennst: jeweils als Vergleich zu C#.

| Woche | Fokus                                                                                       |
| ----- | ------------------------------------------------------------------------------------------- |
| 2     | Grundlagen für C#-Entwickler: Typsystem, `interface`/`type`, Union Types, `async`/`await`, Module |
| 3     | React-Komponenten, Props/State, Next.js App Router, typisierter API-Client aus OpenAPI      |
| 4     | Fehlerbehandlung und Datenvalidierung (z. B. Zod), Refactoring mit Agent                    |
| 6     | Tests mit Vitest und Playwright                                                             |

Regel: TypeScript-Code vom Agenten erst erklären lassen und selbst nachvollziehen, bevor er committet wird.

## 4. Offizielle Quellen

- GitHub Copilot in VS Code: Dokumentation zu Custom Instructions, Prompt Files, Custom Agents, Skills, MCP.
- ASP.NET Core und EF Core: learn.microsoft.com
- Next.js und React: nextjs.org/docs, react.dev, typescriptlang.org
- Microsoft Agent Framework: learn.microsoft.com/agent-framework
- MCP: modelcontextprotocol.io und das offizielle C# SDK
