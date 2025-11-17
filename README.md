# Blockwoche-17.11
# MVC Performance & Identity Projekt

## Beschreibung
Dieses C# MVC-Projekt dient zur Demonstration von:

- Debug- und Release-Build-Unterschieden
- Ausführungszeit- und Dateigrößenmessung
- Identity Authentifizierung (Login & Registration)
- Lizenzintegration (BSD 3-Clause)

Ziel des Projekts ist, die Unterschiede zwischen Debug- und Release-Builds zu dokumentieren und die Authentifizierung in einem MVC-Projekt zu demonstrieren.

---

## Build-Konfigurationen

| Build     | Ausführungszeit (ms) | Dateigröße |
|----------|--------------------|------------|
| Debug    | 188                | 38,1 MB    |
| Release  | 43,6               | 38,1 MB    |

**Analyse:**

- **Debug:** Enthält zusätzliche Debug-Informationen, daher langsamer.
- **Release:** Optimierter Code, daher schnellere Ausführung.
- **Dateigröße:** Bei diesem Projekt nahezu identisch, da es noch relativ klein ist. Bei größeren Projekten ist Release oft kleiner.

---

## Identity / Authentifizierung

Dieses Projekt verwendet **ASP.NET Core Identity** für die Authentifizierung:

- **Registrierung**: Benutzer können sich mit E-Mail und Passwort registrieren.
- **Login**: Benutzer können sich einloggen und auf geschützte Seiten zugreifen.
- **Database**: Standard Identity-Tabellen (`AspNetUsers`, `AspNetRoles`) werden verwendet.

**Ablauf:**

1. Benutzer registriert sich → Daten werden in der Datenbank gespeichert.
2. Benutzer loggt sich ein → Authentifizierung erfolgt über Identity.
3. Geschützte Controller verwenden `[Authorize]` Attribut.

**Screenshots (Platzhalter):**

- ![Login-Seite](pfad-zu-deinem-screenshot-login.png)
- ![Registrierung](pfad-zu-deinem-screenshot-register.png)

---

## Lizenz

Dieses Projekt verwendet die **BSD 3-Clause License**.

**Begründung:**  
Die BSD 3-Clause License erlaubt die freie Nutzung, Modifikation und Weitergabe, solange die Lizenzbedingungen eingehalten werden. Sie ist einfach und passt gut für öffentliche Projekte.

**License-Datei:** [LICENSE.txt](LICENSE.txt)

---

## Nutzung / Installation

1. Projekt von GitHub klonen:
   ```bash
   git clone <dein-repo-url>
