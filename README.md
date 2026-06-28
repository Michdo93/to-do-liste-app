# ✅ To-Do-Liste-App

GitHub Pages Frontend für die To-Do-Liste-App mit FastAPI Backend auf Render.com.

🔗 **Frontend:** `https://Michdo93.github.io/to-do-liste-app/`  
🔗 **Backend-Repo:** `todo-backend` auf Render.com

## Setup

### 1. Backend deployen
Siehe `todo-backend/README.md`

### 2. Backend-URL eintragen
In `js/api.js`:
```javascript
const API_BASE = 'https://todo-backend.onrender.com'; // ← anpassen
```

### 3. Frontend deployen
```
Settings → Pages → Source: main / root
```

## Features
- **Login / Registrierung** – JWT, 7 Tage gültig
- **Mehrere Listen** – Erstellen, umbenennen, löschen, Farbe wählen
- **Aufgaben** – Hinzufügen, abhaken, bearbeiten, löschen
- **Prioritäten** – Hoch / Normal / Niedrig mit Farbcodierung
- **Fälligkeitsdatum** – mit Überfällig-Markierung
- **Filter** – Alle / Offen / Erledigt / Hohe Prio
- **Erledigte löschen** – Alle abgehakten mit einem Klick entfernen
- **Fortschrittsbalken** – Pro Liste
- **Admin-Panel** – Benutzerverwaltung, Statistiken
- **Responsiv** – Sidebar, Mobile Hamburger

## Hinweis: Cold Start
Render.com Free-Tier: erster Request nach Inaktivität dauert ~30 Sek.
