## **Woche 3 – Full-Stack-Entwicklung mit KI**

10 Stunden

**Lernziele**

- Eine vollständige Webanwendung entwickeln.
- Frontend, Backend und Datenbank verstehen.
- API-Schnittstellen erstellen.
- Authentifizierung implementieren.

**Werkzeuge**

ASP.NET Core Web API, EF Core, PostgreSQL (Docker), Next.js, TypeScript, React, VS Code Copilot.

**Theorie – 3 Stunden**

- React-Komponenten und State.
- Next.js-Grundarchitektur.
- REST APIs, HTTP und OpenAPI als Vertrag zwischen C# und TypeScript.
- Datenbanktabellen, Beziehungen und EF Core Migrations.
- Authentifizierung und Berechtigungen.

**Praxis – 6 Stunden**

Starte Projekt A im neuen Repo `projects/crm-app` (`backend/` mit ASP.NET Core, `frontend/` mit Next.js) und baue ein kleines CRM-System. Das Frontend bleibt bewusst schlank; Schwerpunkt ist das Zusammenspiel mit der C#-API.

1. Login und Registrierung (ASP.NET Core Identity/JWT).
2. Kunden anlegen und bearbeiten (API-Endpunkte und Formulare).
3. Kunden per EF Core in PostgreSQL speichern (lokal über Docker).
4. Kundenlisten im Next.js-Frontend anzeigen, mit typisiertem Client aus der OpenAPI-Beschreibung.
5. Such- und Filterfunktionen implementieren.
6. Benutzerberechtigungen berücksichtigen.

Lass den Coding-Agenten die Implementierung übernehmen, aber überprüfe selbst das Datenmodell und die Berechtigungslogik.

**Wochenabschluss**

Ergebnis

Ein funktionierendes Full-Stack-CRM mit Datenbank und Login.

**Selbsttest:** Kannst du erklären, wie eine Benutzeraktion vom Frontend über das Backend bis zur Datenbank verarbeitet wird?
