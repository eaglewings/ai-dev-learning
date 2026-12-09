## **Woche 11 – Multi-Agent-Systeme**

10 Stunden

**Lernziele**

- Spezialisierte Agenten entwickeln.
- Agenten Aufgaben delegieren lassen.
- Ergebnisse zusammenführen.
- Fehlerhafte Agentenentscheidungen erkennen.

**Werkzeuge**

Microsoft Agent Framework (.NET) mit Workflows und Handoff; Python-Frameworks nur als Vergleich.

**Theorie – 3 Stunden**

- Orchestrator-Pattern.
- Agent Handoffs.
- Agents as Tools.
- Shared State und getrennte Kontexte.
- Parallele und sequenzielle Ausführung.
- Fehlerbehandlung und Abbruchbedingungen.

**Praxis – 5 Stunden**

Entwickle ein kleines virtuelles Softwareteam mit vier Agenten:

| Agent           | Verantwortung                                      |
| --------------- | -------------------------------------------------- |
| Product Agent   | Anforderungen analysieren                          |
| Architect Agent | Technische Lösung planen                           |
| Developer Agent | Implementierungsaufgaben formulieren und ausführen |
| Reviewer Agent  | Ergebnisse überprüfen                              |

Der Product Agent erhält eine Anforderung. Der Architect erstellt einen technischen Plan. Der Developer bearbeitet eine kleine Aufgabe. Der Reviewer kontrolliert das Ergebnis.

Wichtig: Die Agenten müssen nicht alle eigenständig Code verändern. Beginne mit einem kontrollierten Ablauf und klar definierten Übergaben.

**Wochenabschluss**

Ergebnis

Ein funktionierendes Multi-Agent-System mit vier spezialisierten Rollen.

**Selbsttest:** Kannst du erklären, warum eine Aufgabe an einen Spezialisten delegiert werden sollte und wann ein einzelner Agent effizienter ist?
