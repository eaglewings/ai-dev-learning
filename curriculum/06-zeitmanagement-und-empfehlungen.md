# **9. Budget und Zeitmanagement**

Für deine Ausbildung benötigst du nicht unbedingt viele kostenpflichtige Abonnements.

Ich würde das Budget bewusst klein halten und erst dann zusätzliche Werkzeuge abonnieren, wenn du tatsächlich an Nutzungsgrenzen stößt.

| Bereich              | Empfehlung                             |
| -------------------- | -------------------------------------- |
| Entwicklungsumgebung | VS Code (kostenlos)                    |
| Coding-Agent         | GitHub Copilot (vorhanden)             |
| KI-API               | Separates, begrenztes API-Budget (ab Woche 9) |
| GitHub               | Kostenloser Einstieg                   |
| Datenbank            | PostgreSQL lokal per Docker; gehostet erst in Woche 8 |
| Hosting              | Vercel Free (Frontend), kostenarmer Container-Hoster (API) |
| Testing              | Open-Source-Werkzeuge                  |
| Automatisierung      | GitHub Actions; n8n optional           |

**Wichtiger Hinweis:** API-Kosten und Abonnementkosten sind nicht zwingend identisch. Die Nutzung von Modellen über APIs kann zusätzlich zu einem bestehenden KI-Abonnement abgerechnet werden. Prüfe auch die Copilot-Kontingente (z. B. Premium-Anfragen), bevor du lange Agentenläufe startest.

Ich würde ein anfängliches monatliches Experimentierbudget von etwa 30–80 CHF ansetzen. Das ist eine Planungsgröße, keine garantierte Kostenschätzung. Agenten mit langen Aufgaben und parallelen Ausführungen können deutlich mehr verbrauchen.

## **9.1 So nutzt du deine zehn Stunden optimal**

Meine Empfehlung ist, jede Woche möglichst an drei Terminen zu arbeiten:

| Termin   | Dauer     | Schwerpunkt                    |
| -------- | --------- | ------------------------------ |
| Termin 1 | 3 Stunden | Theorie und geführte Übungen   |
| Termin 2 | 3 Stunden | Praktische Entwicklung         |
| Termin 3 | 4 Stunden | Projekt, Testing und Reflexion |

Damit hast du ausreichend Zeit, um auch einmal ein Problem selbst zu analysieren, statt sofort die KI nach einer Lösung zu fragen.

# **10. Meine fünf wichtigsten Empfehlungen für deinen Erfolg**

**1. Entwickle von Anfang an echte Anwendungen.**

Verliere dich nicht in Tutorials. Ein eigenes Projekt bringt dich wesentlich schneller voran.

**2. Lerne die technischen Grundlagen gezielt.**

Du musst nicht zum Experten in jeder Programmiersprache werden. Aber du solltest Architektur, APIs, Datenbanken, Sicherheit und Testing verstehen.

**3. Lerne zunächst einen Coding-Agenten richtig.**

Nicht gleichzeitig fünf verschiedene Tools ausprobieren. Beherrsche erst einen Workflow (VS Code + Copilot Chat) und vergleiche später Copilot CLI und Coding Agent.

**4. Baue Multi-Agent-Systeme erst auf einer soliden Grundlage.**

Ein gut funktionierender Einzelagent ist häufig effizienter als fünf schlecht koordinierte Agenten. Delegation lohnt sich insbesondere bei unabhängigen, klar abgegrenzten Aufgaben.

**5. Dokumentiere alles, was funktioniert.**

Deine Prompts, Projektregeln, Skills, Architekturentscheidungen und Agenten-Workflows werden mit der Zeit zu deinem persönlichen Entwicklungssystem.

# **11. Das Ziel nach 16 Wochen**

Ich möchte die Erwartungen bewusst realistisch halten: Mit 160 Stunden kannst du eine sehr gute praktische Grundlage aufbauen und mehrere funktionierende Systeme entwickeln. Du wirst danach aber noch kein Experte für sämtliche Bereiche der professionellen Softwareentwicklung sein.

Dein angestrebtes Kompetenzniveau sollte ungefähr so aussehen:

# **Dein Kompetenzziel**

KI-gestützte Softwareentwicklung

90% Zielniveau

Prompt und Context Engineering

85% Zielniveau

Full-Stack-Entwicklung mit KI

80% Zielniveau

Softwarearchitektur

65% Zielniveau

Testing und Qualitätssicherung

75% Zielniveau

Eigene KI-Agenten entwickeln

70% Zielniveau

MCP und Integrationen

70% Zielniveau

Multi-Agent-Orchestrierung

65% Zielniveau

Automatisierte Entwicklungsprozesse

70% Zielniveau

Illustrative Ausbildungsziele, keine gemessenen Kompetenzwerte.

**Das eigentliche Ergebnis sollte sein:** Du hast ein eigenes, wiederverwendbares KI-Entwicklungssystem, mit dem du neue Softwareprojekte wesentlich effizienter konzipieren, implementieren und überprüfen kannst.

## **12. Mein Vorschlag für den konkreten Start**

Ich würde jetzt nicht versuchen, alle 16 Wochen gleichzeitig vorzubereiten.

Wir sollten die Ausbildung tatsächlich Woche für Woche durchführen.

Für Woche 1 würde ich dir ein vollständiges Starterpaket erstellen, bestehend aus:

1. Installation von VS Code, .NET SDK, Node.js und Git unter Windows (erledigt).
2. Einrichtung von Copilot Chat, Git und GitHub.
3. Einrichtung des Coding-Agenten (Copilot Agent-Modus).
4. Einem ersten Softwareprojekt inklusive Ausgangscode (`aufgaben-api`).
5. Konkreten Prompts für die ersten Übungen.
6. Praktischen Aufgaben mit Erfolgskriterien.
7. Einem kleinen Abschlusstest.

Danach können wir jede Woche auf den Ergebnissen der vorherigen Woche aufbauen.

**Meine Empfehlung:** Beginne mit VS Code und Copilot Chat als primärer Umgebung und lerne Copilot CLI und den Coding Agent anschließend als Ergänzung kennen. Backend-Agenten bauen wir später in C#.

So entwickelst du nicht nur theoretisches Wissen, sondern Schritt für Schritt deine eigene Kompetenz als KI-gestützter Softwareentwickler.
