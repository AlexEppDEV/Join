<div align="center">

<img src="./assets/icons/join-logo.svg" height="90" alt="Join Logo" />

# Join – Kanban Project Management Tool

![Teamprojekt](https://img.shields.io/badge/Teamprojekt-4_Entwickler-00939b?style=for-the-badge)
<img width="12" />
![Status](https://img.shields.io/badge/Status-abgeschlossen-2ea44f?style=for-the-badge)

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" height="40" alt="HTML5" />
<img width="12" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" height="40" alt="CSS3" />
<img width="12" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" height="40" alt="JavaScript" />
<img width="12" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/firebase/firebase-original.svg" height="40" alt="Firebase" />

### 🔗 [Live Demo](https://alexeppdev.github.io/Join/)

[Deutsch](#-deutsch) · [English](#-english)

</div>

<!-- Screenshot: Bild z. B. unter docs/preview.png ablegen und hier einbinden:
<div align="center"><img src="./docs/preview.png" width="800" alt="Join Board" /></div>
-->

---

## 🇩🇪 Deutsch

Ein Kanban-Board zur Aufgabenverwaltung mit Benutzerkonten, Kontakten und Firebase-Backend, gebaut mit **Vanilla JavaScript** als Multi-Page-App. Entstanden als **Teamprojekt mit 4 Entwicklern nach Scrum** in meiner Weiterbildung zum Frontend Developer bei der Developer Akademie. Abgegeben und nach der offiziellen Definition of Done **bestanden**.

> **Ausprobieren ohne Konto:** In der [Live Demo](https://alexeppdev.github.io/Join/) einfach **„Guest Log in"** wählen.

**Inhalt:** [Funktionen](#-funktionen) · [Mein Beitrag](#-mein-beitrag) · [Code-Beispiel](#-code-beispiel) · [Team & Arbeitsweise](#-team--arbeitsweise) · [Technologien](#-technologien) · [Projektstruktur](#-projektstruktur) · [Lokal starten](#-lokal-starten) · [Was ich gelernt habe](#-was-ich-gelernt-habe)

### ✨ Funktionen

| Bereich           | Was die App kann                                                                                                                             |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Benutzerkonto** | Registrierung mit Datenschutz-Checkbox, Login, Gast-Login, Logout, Begrüßung nach Tageszeit                                                  |
| **Summary**       | Dashboard mit Anzahl der Tasks pro Status und nächster Deadline                                                                              |
| **Board**         | 4 Spalten (To do, In progress, Await feedback, Done), Drag & Drop, Live-Suche, Detailansicht mit Bearbeiten und Löschen, Subtask-Fortschritt |
| **Add Task**      | Formular mit Priorität, Kategorie, Fälligkeitsdatum, zugewiesenen Kontakten und Subtasks                                                     |
| **Kontakte**      | alphabetisch gruppiert, anlegen, bearbeiten, löschen                                                                                         |
| **Legal & Hilfe** | Impressum, Datenschutzerklärung und Hilfe-Seite, auch ohne Login erreichbar                                                                  |

Die ganze App ist responsiv ab 320 px.

### 🙋 Mein Beitrag

- **Firebase-Projekt fürs ganze Team** aufgesetzt und während des Projekts verwaltet: Realtime Database, Sicherheitsregeln, Testaccounts
- **Benutzerkonto komplett:** Login, Gast-Login (anonyme Anmeldung), Registrierung, Logout und Greeting-Seite über das Firebase Auth SDK. Profildaten liegen in der Realtime Database und werden mit dem ID-Token des Nutzers abgefragt.
- **Eigene Formular-Validierung** im Signup ohne HTML5 `required`: Meldung pro Feld, Live-Markierung, der Register-Button wird erst aktiv, wenn alle Pflichtfelder und die Datenschutz-Checkbox passen
- **Gemeinsamer Header und Navbar** für alle Seiten (eingeloggt, Gast, ausgeloggt). Da jede Seite diese Dateien nutzt, habe ich Änderungen daran mit dem Team abgestimmt.
- **Impressum und Datenschutzerklärung**
- **Fehlerbehandlung auf meinen Seiten:** `response.ok`-Prüfung, `try/catch`, eigene Meldungen je Firebase-Fehlercode (falsches Passwort, keine Verbindung, zu viele Versuche), Anbindung des gemeinsamen Fehlerdialogs und der Ladeanimation des Teams
- **Bugfixing**, z. B. ein Splash-Screen, der bei langsamem Netz (3G) hängen blieb, ein Flexbox-Fehler im Add-Task-Formular und horizontale Scrollbalken bei bestimmten Breiten. Die Add-Task-Bugfixes habe ich übernommen, als der zuständige Kollege ausgefallen ist.

### 🧩 Code-Beispiel

Login mit Firebase Auth und anschließender geschützter Datenbank-Abfrage ([`js/auth-service.js`](./js/auth-service.js)):

```javascript
async function loginWithEmail(email, password) {
  const userCredential = await window.signInWithEmailAndPassword(
    window.auth,
    email,
    password,
  );
  const user = userCredential.user;
  const idToken = await user.getIdToken();
  const profile = await fetchProfile(user.uid, idToken);
  return { uid: user.uid, name: profile.name, email: user.email };
}
```

Die Anmeldung läuft über das Firebase Auth SDK. Danach wird das Profil per REST aus der Realtime Database geladen, mit dem ID-Token des Nutzers. So schützen die Datenbank-Regeln die Daten. Fehler gibt der Service weiter, und die Oberfläche zeigt je nach Fehlercode die passende Meldung.

### 👥 Team & Arbeitsweise

|                                                      | Schwerpunkte                                                                                                                                                              |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Alex Epp** (ich)                                   | Firebase-Projekt, Benutzerkonto, Header/Navbar, Legal-Seiten (Details siehe [Mein Beitrag](#-mein-beitrag))                                                               |
| [Elena Hiener](https://github.com/ElenaH-2026)       | **Scrum Master** (Trello-Board, Organisation), Merge-Checks auf GitHub, Board mit Drag & Drop und Live-Suche, Task-Overlay, globale Design-Variablen und Responsive-Basis |
| [Roman Buchmüller](https://github.com/RomanbuchDev)  | Add Task, Summary, Reset- und Font-Basis, Repository und Deployment                                                                                                       |
| [Timo Indlekofer](https://github.com/TimoIndlekofer) | Kontakte, Hilfe-Seite, gemeinsame UI-Bausteine (Buttons, Toast, Ladeanimation), **Testing und Fehlersuche in verschiedenen Browsern**                                     |

**So haben wir gearbeitet:**

- **Scrum:** User Stories, Trello-Board, regelmäßige Team-Meetings mit gemeinsamen Regeln
- **Git-Workflow:** ein Issue pro Aufgabe, Feature-Branches, Pull Requests mit Review
- **Automatische Qualitätsprüfung** bei jedem Push über GitHub Actions: ESLint, Stylelint, html-validate, Prettier und eigene Checks
- **Vorgaben der Definition of Done:** keine Frameworks, max. 14 Zeilen pro Funktion, max. 400 Zeilen pro Datei, JSDoc für alle Funktionen, eigene Formular-Validierung, Design nach Figma

Das Original-Repository liegt bei [RomanbuchDev/Join](https://github.com/RomanbuchDev/Join). Dieses Repo ist eine Kopie mit der vollständigen Git-Historie des Teams.

### 🧰 Technologien

- **HTML5, CSS3:** Custom Properties, Flexbox, Grid, Media Queries
- **Vanilla JavaScript:** ES6+, async/await, Fetch API
- **Firebase:** Authentication (SDK) und Realtime Database (REST)
- **Qualität:** ESLint, Stylelint, html-validate, Prettier, GitHub Actions

### 📁 Projektstruktur

```text
Join/
├── index.html            Login (Startseite)
├── script.js             gemeinsame Funktionen (Header, Navbar, Auth-Status)
├── style.css
├── html/                 alle weiteren Seiten (Signup, Summary, Board, Add Task, Kontakte, Legal, Hilfe)
├── css/                  ein Stylesheet pro Seite + gemeinsame Basis (Variablen, Reset, Assets)
├── js/                   Logik pro Seite, Services (Auth, Firebase) und Templates
├── assets/               Icons und Schriften
├── quality/              Konfiguration der Code-Checks
└── .github/workflows/    GitHub Actions
```

### 🚀 Lokal starten

```bash
git clone https://github.com/AlexEppDEV/Join.git
cd Join
npm install
```

Danach `index.html` mit einem lokalen Server öffnen, z. B. mit Live Server in VS Code. Einen Build-Step gibt es nicht. `npm install` braucht es nur für die Code-Checks.

### 📌 Was ich gelernt habe

- **Teamarbeit mit Git im echten Ablauf:** Branches, Pull Requests, Merge-Konflikte und Absprachen über gemeinsam genutzte Dateien
- **Authentifizierung und Datenhaltung trennen:** Auth SDK für die Anmeldung, REST mit Token für die Daten
- **Fehlerfälle von Anfang an mitdenken:** langsames Netz, keine Verbindung, ungültige Eingaben
- **Sauberer Code nach festen Regeln:** kurze Funktionen, klare Struktur, JSDoc

---

## 🇬🇧 English

A Kanban board for task management with user accounts, contacts and a Firebase backend, built with **vanilla JavaScript** as a multi-page app. Created as a **team project with 4 developers using Scrum** during my Frontend Developer training at Developer Akademie. Submitted and **passed** against the official Definition of Done.

> **Try it without an account:** in the [live demo](https://alexeppdev.github.io/Join/), just choose **"Guest Log in"**.

**Contents:** [Features](#-features) · [My Contribution](#-my-contribution) · [Code Example](#-code-example) · [Team & Workflow](#-team--workflow) · [Tech Stack](#-tech-stack) · [Project Structure](#-project-structure) · [Getting Started](#-getting-started) · [What I Learned](#-what-i-learned)

### ✨ Features

| Area             | What the app does                                                                                                                  |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **User account** | Sign-up with privacy checkbox, login, guest login, logout, time-of-day greeting                                                    |
| **Summary**      | Dashboard with the number of tasks per status and the next deadline                                                                |
| **Board**        | 4 columns (To do, In progress, Await feedback, Done), drag & drop, live search, detail view with edit and delete, subtask progress |
| **Add task**     | Form with priority, category, due date, assigned contacts and subtasks                                                             |
| **Contacts**     | Grouped alphabetically, create, edit, delete                                                                                       |
| **Legal & help** | Legal notice, privacy policy and help page, also available without login                                                           |

The whole app is responsive from 320 px.

### 🙋 My Contribution

- **Firebase project for the whole team:** set it up and managed it throughout the project (Realtime Database, security rules, test accounts)
- **Complete user account:** login, guest login (anonymous sign-in), sign-up, logout and greeting page via the Firebase Auth SDK. Profile data lives in the Realtime Database and is requested with the user's ID token.
- **Custom form validation** on sign-up without HTML5 `required`: per-field messages, live highlighting, the register button only becomes active once all required fields and the privacy checkbox are valid
- **Shared header and navbar** for all pages (logged in, guest, logged out). Since every page uses these files, I coordinated changes to them with the team.
- **Legal notice and privacy policy**
- **Error handling on my pages:** `response.ok` checks, `try/catch`, specific messages per Firebase error code (wrong password, no connection, too many attempts), integration of the team's shared error dialog and loading animation
- **Bug fixing**, e.g. a splash screen that got stuck on slow networks (3G), a flexbox bug in the add-task form and horizontal scrollbars at certain widths. I took over the add-task bug fixes when the responsible teammate became unavailable.

### 🧩 Code Example

Login with Firebase Auth followed by a protected database request ([`js/auth-service.js`](./js/auth-service.js)):

```javascript
async function loginWithEmail(email, password) {
  const userCredential = await window.signInWithEmailAndPassword(
    window.auth,
    email,
    password,
  );
  const user = userCredential.user;
  const idToken = await user.getIdToken();
  const profile = await fetchProfile(user.uid, idToken);
  return { uid: user.uid, name: profile.name, email: user.email };
}
```

Sign-in runs through the Firebase Auth SDK. The profile is then loaded from the Realtime Database via REST using the user's ID token, so the database rules protect the data. The service passes errors on, and the UI shows the matching message for each error code.

### 👥 Team & Workflow

|                                                      | Focus                                                                                                                                                                    |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Alex Epp** (me)                                    | Firebase project, user account, header/navbar, legal pages (details in [My Contribution](#-my-contribution))                                                             |
| [Elena Hiener](https://github.com/ElenaH-2026)       | **Scrum Master** (Trello board, organization), merge checks on GitHub, board with drag & drop and live search, task overlay, global design variables and responsive base |
| [Roman Buchmüller](https://github.com/RomanbuchDev)  | Add task, summary, reset and font base, repository and deployment                                                                                                        |
| [Timo Indlekofer](https://github.com/TimoIndlekofer) | Contacts, help page, shared UI components (buttons, toast, loading animation), **testing and bug hunting across browsers**                                               |

**How we worked:**

- **Scrum:** user stories, Trello board, regular team meetings with shared rules
- **Git workflow:** one issue per task, feature branches, pull requests with review
- **Automated quality checks** on every push via GitHub Actions: ESLint, Stylelint, html-validate, Prettier and custom checks
- **Definition of Done rules:** no frameworks, max. 14 lines per function, max. 400 lines per file, JSDoc for every function, custom form validation, design based on Figma

The original repository is [RomanbuchDev/Join](https://github.com/RomanbuchDev/Join). This repo is a copy with the team's full Git history.

### 🧰 Tech Stack

- **HTML5, CSS3:** custom properties, Flexbox, Grid, media queries
- **Vanilla JavaScript:** ES6+, async/await, Fetch API
- **Firebase:** Authentication (SDK) and Realtime Database (REST)
- **Quality:** ESLint, Stylelint, html-validate, Prettier, GitHub Actions

### 📁 Project Structure

```text
Join/
├── index.html            login (start page)
├── script.js             shared functions (header, navbar, auth status)
├── style.css
├── html/                 all other pages (sign-up, summary, board, add task, contacts, legal, help)
├── css/                  one stylesheet per page + shared base (variables, reset, assets)
├── js/                   page logic, services (auth, Firebase) and templates
├── assets/               icons and fonts
├── quality/              configuration of the code checks
└── .github/workflows/    GitHub Actions
```

### 🚀 Getting Started

```bash
git clone https://github.com/AlexEppDEV/Join.git
cd Join
npm install
```

Then open `index.html` with a local server, e.g. Live Server in VS Code. There is no build step. `npm install` is only needed for the code checks.

### 📌 What I Learned

- **Real-world Git teamwork:** branches, pull requests, merge conflicts and agreements on shared files
- **Separating authentication from data storage:** Auth SDK for sign-in, REST with token for the data
- **Planning for failure cases from the start:** slow network, no connection, invalid input
- **Clean code under fixed rules:** short functions, clear structure, JSDoc

---

<div align="center">

Learning project from the [Developer Akademie](https://developerakademie.com) training · [MIT License](./LICENSE.md) · © 2026 Alex Epp, Elena Hiener, Roman Buchmüller, Timo Indlekofer

</div>
