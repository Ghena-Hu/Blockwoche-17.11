# Blockwoche-17.11
# MVC Performance & Identity Projekt

## Beschreibung
Dieses C# MVC-Projekt dient zur Demonstration von:

- Debug- und Release-Build-Unterschieden
- Ausführungszeit- und Dateigrößenmessung
- Identity Authentifizierung (Login & Registration)
- Lizenzintegration (BSD 3-Clause)

Ziel des Projekts ist es, die Unterschiede zwischen Debug- und Release-Builds zu dokumentieren und die Authentifizierung in einem MVC-Projekt zu demonstrieren.

---

## Build-Konfigurationen

### Debug vs Release

- **Debug:**  
  - Wird beim Entwickeln und Testen verwendet  
  - Enthält zusätzliche Informationen für den Debugger  
  - Läuft langsamer, da Optimierungen deaktiviert sind  

- **Release:**  
  - Für die fertige Version des Programms gedacht  
  - Optimierter Code → läuft schneller  
  - EXE-Datei ist kleiner, da Debug-Informationen entfernt werden  

---

## Ausführgeschwindigkeit

| Build     | Zeit (ms) |
|----------|------------|
| Debug    | 188        |
| Release  | 43,63      |

**Analyse:**  
- Debug enthält zusätzliche Debug-Informationen → langsamer.  
- Release-Build optimiert den Code → schnellere Ausführung.  

---

## Dateigröße

| Build     | Größe    |
|----------|----------|
| Debug    | 38,1 MB  |
| Release  | 38,1 MB  |

**Hinweis:** Bei diesem Projekt ist die Dateigröße identisch, da das Projekt klein ist. Bei größeren Projekten wird der Release-Build oft kleiner.

---

## Identity / Authentifizierung

Dieses Projekt verwendet **ASP.NET Core Identity** für die Authentifizierung:

- **Registrierung:** Benutzer können sich mit E-Mail und Passwort registrieren.  
- **Login:** Benutzer können sich einloggen und auf geschützte Seiten zugreifen.  
- **Database:** Standard Identity-Tabellen (`AspNetUsers`, `AspNetRoles`) werden verwendet.  

**Ablauf:**

1. Benutzer registriert sich → Daten werden in der Datenbank gespeichert.  
2. Benutzer loggt sich ein → Authentifizierung erfolgt über Identity.  
3. Geschützte Controller verwenden das `[Authorize]`-Attribut.  

**Screenshots (Platzhalter):**

- ![Login-Seite](Screenshots/Login.png)  
- ![Registrierung](Screenshots/Register.png)  

---

## Lizenz

Dieses Projekt verwendet die **BSD 3-Clause License**.

**Begründung:**  
Die BSD 3-Clause License erlaubt die freie Nutzung, Modifikation und Weitergabe, solange die Lizenzbedingungen eingehalten werden. Sie ist einfach und passt gut für öffentliche Projekte.

**License-Datei:** [LICENSE.txt](LICENSE.txt)

---


