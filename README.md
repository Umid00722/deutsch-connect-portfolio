# Deutsch Connect – Projektportfolio

> Mehrsprachiges Full-Stack-Webportal für Beratungs- und Bewerbungsprozesse rund um Ausbildung, Arbeit und Studienkolleg in Deutschland.

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

## Überblick

Deutsch Connect vereinfacht strukturierte Bewerbungsprozesse für Interessierte, die in Deutschland arbeiten oder studieren möchten. Interessierte wählen einen Beratungsweg, füllen ein mehrstufiges Formular aus und können Dokumente hochladen. Mitarbeitende erhalten eine geschützte Verwaltungsoberfläche, um Anträge zu sichten und ihren Bearbeitungsstatus zu verwalten.

## Einblicke in die Benutzeroberfläche

Die folgenden Original-Screenshots zeigen die deutsche Oberfläche des Portals. Die gezeigten Formulare und Antragsübersichten enthalten ausschließlich Test- und Demodaten.

### Startseite

![Startseite von Deutsch Connect](screenshots/startseite.png)

### Beratungswege

Ausbildung, Arbeit und Studienkolleg stehen als getrennte Beratungswege zur Auswahl.

![Auswahl der Beratungswege](screenshots/beratungswege.png)

### Mehrstufiger Bewerbungsassistent

Fortschrittsanzeige, strukturierte Eingabefelder und sprachabhängige Formularschritte.

<details>
<summary>Formularschritte: Bildung, Sprachen und Studienziel anzeigen</summary>

![Formularschritt Bildung](screenshots/bewerbung-bildung.png)

![Formularschritt Sprachen](screenshots/bewerbung-sprachen.png)

![Formularschritt Studienziel](screenshots/bewerbung-studienziel.png)

</details>

### Administrationsbereich

Übersicht eingereichter Anträge mit Antragsnummer, Datum, Name, Beratungsweg, Land und Bearbeitungsstatus. Alle gezeigten Einträge sind Demodaten.

![Antragsübersicht im Administrationsbereich mit Demodaten](screenshots/admin-demo.png)

<details>
<summary>Dokumentenverwaltung mit Testdateien anzeigen</summary>

Hochgeladene Dokumente werden nach Kategorie angezeigt und lassen sich in der Verwaltungsoberfläche öffnen oder herunterladen. Die Abbildung enthält nur Testdateien; keine Dokumentinhalte sind veröffentlicht.

![Dokumentenübersicht mit Testdateien](screenshots/admin-dokumente.png)

</details>

## Funktionen

| Bereich | Beschreibung |
| --- | --- |
| Mehrsprachige Oberfläche | Deutsch, Englisch und Russisch |
| Bewerbungsassistent | Schrittweise Formulare für verschiedene Beratungswege |
| Dokumente | Validierte Uploads und geschützter Dokumentenzugriff |
| Administration | Authentifizierung, Übersicht, Suche, Filter und Statusverwaltung |
| Qualitätssicherung | Automatisierte Tests, Typprüfung und Linting |
| Datensicherung | Backup- und Wiederherstellungskonzepte mit Integritätsprüfung |

## Technischer Aufbau

```mermaid
flowchart LR
  A[Interessierte] --> B[Mehrsprachige Weboberfläche]
  E[Mitarbeitende] --> C[Geschützter Admin-Bereich]
  B --> D[Next.js / TypeScript]
  C --> D
  D --> F[Supabase Auth, PostgreSQL, Storage]
```

**Frontend:** React, Next.js, TypeScript, Tailwind CSS  
**Backend und Daten:** Next.js Route Handlers, Supabase, PostgreSQL  
**Entwicklung:** Git, Node.js, ESLint, automatisierte Tests

## Mein Beitrag

Eigenes Projekt, das ich KI-gestützt konzipiert und entwickelt habe. Es verbindet meine Grundlagen aus dem Informatikstudium mit der praktischen Arbeit an einer vollständigen Webanwendung, von Benutzeroberflächen über Datenverarbeitung und Authentifizierung bis zu Tests und Datensicherung.

## Projektstatus und Datenschutz

Dieses öffentliche Repository dient ausschließlich als Portfolio. Der ursprüngliche Quellcode, Konfigurationsdateien, Zugangsdaten und personenbezogene Kundendaten bleiben privat. Die dokumentierten Funktionen beschreiben das Projekt; dieses Repository enthält keine laufende Produktionsinstanz.

---

**Umidjon Abdimuradov** · Informatikstudent · [GitHub-Profil](https://github.com/Umid00722)
