## **Phase 1 – AI-Assisted Development**

*Wochen 1–4: KI als produktiven Entwicklungspartner beherrschen.*

## **Woche 1 – Deine AI-Development-Umgebung**

10 Stunden

**Lernziele**

- Eine professionelle Entwicklungsumgebung einrichten.
- Coding-Agenten verstehen und bedienen.
- KI direkt auf bestehende Projekte anwenden.
- Git und GitHub sicher verwenden.

**Werkzeuge**

VS Code, GitHub Copilot Chat (Ask, Plan, Agent), Copilot CLI, Git, GitHub, .NET SDK.

**Theorie – 2 Stunden**

- Unterschied zwischen Chatbot, Coding-Assistent und Agent.
- Wie ein Agent auf Dateien, Terminal und Code zugreift.
- Grundprinzipien von Git und Branches.
- Projektstruktur und Paketverwaltung.

**Praxis – 6 Stunden**

1. VS Code für Copilot und C# einrichten (Copilot Chat, C# Dev Kit) und das Projekt `projects/aufgaben-api` öffnen.
2. Das bestehende kleine Projekt im Ask-Modus von Copilot analysieren und erklären lassen (ohne Änderungen).
3. Eine neue Funktion im Agent-Modus implementieren lassen.
4. Den generierten Code selbst überprüfen (Diff lesen, erklären, testen).
5. Die Änderungen mit Git committen und das Repo auf GitHub pushen.
6. Dasselbe Problem einmal im Copilot Chat (Agent-Modus) und einmal mit Copilot CLI auf getrennten Branches lösen und vergleichen.

**Übungsaufgabe**

Entwickle eine kleine Aufgabenverwaltung als C#-Web-API (Test über `.http`-Datei oder OpenAPI-Oberfläche) mit:

- Aufgaben erstellen und bearbeiten.
- Aufgaben als erledigt markieren.
- Aufgaben nach Status filtern.
- Daten lokal speichern (JSON-Datei oder SQLite).

**Wochenabschluss**

Ergebnis

Eine funktionierende C#-API im GitHub-Repository `aufgaben-api`.

**Selbsttest:** Kannst du einem Agenten eine Aufgabe geben, seine Änderungen nachvollziehen und bei einem Fehler auf den vorherigen Stand zurückkehren?
