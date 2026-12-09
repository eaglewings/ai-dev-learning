# Die durchgängigen Praxisprojekte

Statt 16 unabhängiger Übungen baust du drei aufeinander aufbauende Projekte. Jedes Projekt bekommt ein eigenes Git-Repository (siehe `04-entwicklungsumgebung.md`, Abschnitt Repository-Strategie).

**Vorübung – `aufgaben-api` (Woche 1–2)**

Repo: `projects/aufgaben-api`. Kleine C#-Web-API als Spielwiese für Agent-Grundlagen, Git und `AGENTS.md`. Wird nicht erweitert, sondern in Woche 3 durch das CRM ersetzt.

**Projekt A – CRM und Projektmanagement**

Wochen 3–8. Repo: `projects/crm-app` (ein Repo mit `backend/` und `frontend/`).

**Technologien:** ASP.NET Core Web API, EF Core, PostgreSQL, Next.js, TypeScript, xUnit, Vitest, Playwright, Docker, GitHub Actions.

**Funktionen:**

- Kundenverwaltung
- Projektverwaltung
- Aufgaben und Status
- Dashboard
- Benutzerverwaltung
- Rollen und Berechtigungen

**Was du lernst:** KI-Coding, Softwarearchitektur, Datenbanken, Testing und Deployment.

**Projekt B – Dein virtuelles Softwareentwicklungsteam**

Wochen 9–12. Repo: `projects/agent-team`.

**Technologien:** C#, Microsoft Agent Framework, Microsoft.Extensions.AI, MCP (C# SDK), PostgreSQL.

**Funktionen:**

- Anforderungen analysieren
- Aufgaben planen
- Spezialisten aufrufen
- Ergebnisse zusammenführen
- Tests und Reviews durchführen
- Freigaben einholen

**Was du lernst:** Agentenentwicklung, Tool Calling, MCP, Multi-Agent-Orchestrierung und Human-in-the-Loop.

**Projekt C – Dein AI Development System**

Wochen 13–16. Repo: `projects/ai-dev-system`.

**Technologien:** GitHub (Issues, Actions, API), Copilot Coding Agent, Custom Agents und Skills, MCP, CI/CD; n8n optional.

**Funktionen:**

- GitHub-Issues analysieren
- Entwicklungspläne erstellen
- Coding-Agenten beauftragen
- Automatisierte Tests
- Pull Requests erstellen
- Reviews und Freigaben

**Was du lernst:** Automatisierte Softwareentwicklung und die Integration aller zuvor erlernten Fähigkeiten.

## Zielbild nach 16 Wochen

Du (Product Owner / Lead Developer) definierst Ziele und Freigaben. Ein Orchestrator steuert den Workflow mit Product, Architect, Developer und QA Agent. Ergebnis sind Code, Tests, Dokumentation und Pull Requests im Repository, danach Deployment und Betrieb.

Ein gut kontrolliertes System, das einen erheblichen Teil der Routinearbeit übernimmt, ist wertvoller als ein komplexes System, das unzuverlässig arbeitet.
