# Entwicklungsumgebung (Windows, VS Code, GitHub Copilot)

## 1. Grundausstattung

| Werkzeug            | Zweck                                         | Stand                                  |
| ------------------- | --------------------------------------------- | -------------------------------------- |
| VS Code             | Editor und Copilot Chat                       | vorhanden                              |
| GitHub Copilot + Chat | Agent-, Plan- und Ask-Modus                 | vorhanden                              |
| Git                 | Versionsverwaltung                            | 2.56 installiert                       |
| .NET SDK 10         | C#-Backend                                    | 10.0.405 installiert                   |
| Node.js + npm       | Next.js/TypeScript (`npm.cmd` verwenden)      | Node 26.15.0, npm 11.21.3 installiert  |
| Docker Desktop      | PostgreSQL lokal, Container-Builds            | ab Woche 3 installieren                |
| GitHub CLI (`gh`)   | Repos, Issues und PRs im Terminal             | optional ab Woche 1                    |

VS Code Erweiterungen: C# Dev Kit, GitHub Copilot und Copilot Chat, ESLint, Prettier, Playwright Test, REST Client (für `.http`-Dateien).

PowerShell: Skriptausführung ist deaktiviert, die Richtlinie wird nicht geändert. Deshalb `npm.cmd` und `npx.cmd` statt `npm` und `npx`.

WSL2 ist nicht nötig; Docker Desktop nutzt es im Hintergrund selbst.

## 2. Ordnerstruktur

```
ai-dev-learning/            Kurs-Repo (privat): Lehrplan, Fortschritt, Prompts, Agenten
├── AGENTS.md
├── .github/                agents/, prompts/ (später skills/, instructions/)
├── curriculum/
├── progress/
├── archive/
└── projects/               enthält die Projekt-Repos (nicht im Kurs-Repo versioniert)
    ├── aufgaben-api/       Vorübung, Woche 1–2
    ├── crm-app/            Projekt A (backend/ + frontend/), ab Woche 3
    ├── agent-team/         Projekt B, ab Woche 9
    └── ai-dev-system/      Projekt C, ab Woche 13
```

## 3. Repository-Strategie: Vorschlag

**Entscheidet und umgesetzt am 2026-12-09** (siehe `progress/fortschritt.md`).

### Option 1 – Ein einziges Repo für alles

- Vorteile: einfach, ein Backup, ein Clone, Lernstand und Code immer gemeinsam versioniert, keine verschachtelten `.git`-Ordner.
- Nachteile: persönliche Lernnotizen und Code vermischt; Projekte nicht einzeln vorzeigbar; GitHub-Funktionen (Issues, PRs, Actions, Branch-Schutz, Coding Agent) gelten pro Repo und lassen sich so nicht realistisch üben; CI-Läufe und Historie werden unübersichtlich. Das beißt besonders in Woche 4, 7, 8 und im Projekt C.

### Option 2 – Jedes Projekt ein eigenes Repo, Kurs-Material separat (Vorschlag)

- Vorteile: realistischer Workflow (Issues, PRs, Actions, Coding Agent pro Projekt), saubere Historie, Portfolio-fähig, jedes Projekt hat eine eigene `AGENTS.md` (das ist selbst Lernziel in Woche 2), Kurs-Repo bleibt privat.
- Nachteile: mehr Verwaltung, mehrere Repos in der Source-Control-Ansicht, verschachtelte Repos müssen im Kurs-Repo ignoriert werden, Projektstand erscheint nicht automatisch im Fortschritt, Push-Disziplin nötig, sonst fehlen Backups.

### Vorschlag: Option 2 mit diesen Regeln

1. **Kurs-Repo** `ai-dev-learning` (privat, GitHub): enthält alles außer `projects/*/`. In `.gitignore` steht `projects/*/`.
2. **Ein Repo pro Projekt** (`aufgaben-api`, `crm-app`, `agent-team`, `ai-dev-system`). Frontend und Backend des CRM liegen gemeinsam in `crm-app/`, weil Features beide Seiten betreffen. Das ergibt ein Issue, eine PR und eine `AGENTS.md`.
3. Keine Submodule: sie bringen hier nur Komplexität.
4. Jedes Projekt wird früh auf GitHub gepusht. `fortschritt.md` verlinkt jeweils Repo und letzten Commit.
5. Pro Chat arbeitest du in genau einem Repo. `AGENTS.md` im Projekt hat Vorrang für Projektregeln, `AGENTS.md` im Kurs-Repo regelt den Lernablauf.
6. Experimente ohne Wert für das Portfolio bleiben im Kurs-Material (`projects/sandbox`, ebenfalls ignoriert).

## 4. Arbeitsordnung pro Projekt

- Ein Branch pro Funktion, kleine Commits, Pull Request auch bei Solo-Arbeit (Übung für Review und Actions).
- Jede Agentenänderung: Diff lesen, erklären, testen, dann committen.
- `AGENTS.md` und `.github/copilot-instructions.md` im Projekt halten Konventionen, Testbefehle und Sicherheitsregeln fest.
