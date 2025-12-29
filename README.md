# 📋 Meine Todo-App

Eine moderne, progressive Web-App zur Verwaltung deiner täglichen Aufgaben mit Google Drive Synchronisation.

## 🌟 Features

- ✅ **Tagesplanung**: Wähle täglich 5-10 wichtige Todos aus
- 📊 **Fortschrittsanzeige**: Behalte den Überblick über erledigte Aufgaben
- 🔄 **Wiederkehrende Todos**: Täglich, wöchentlich oder monatlich
- 📁 **Kategorien**: Organisiere Todos nach Themen
- ⚡ **Prioritäten**: Hoch, Mittel, Niedrig mit Farbcodierung
- 🔍 **Suche & Filter**: Finde schnell, was du brauchst
- 📦 **Archiv**: Speichere erledigte Aufgaben
- 🌙 **Dark Mode**: Schone deine Augen
- 💾 **Google Drive Sync**: Automatische Synchronisation zwischen Geräten
- 📱 **PWA**: Installierbar als native App auf Android/iOS
- 🔒 **Offline-fähig**: Funktioniert auch ohne Internet

## 🚀 Live-App

**URL:** [https://rainernees.github.io/todo-app](https://rainernees.github.io/todo-app)

## 📱 Als App installieren

### Android (Chrome):
1. Öffne die App-URL in Chrome
2. Tippe auf **⋮** (drei Punkte) → **"Zum Startbildschirm hinzufügen"**
3. Die App erscheint auf deinem Homescreen

### iOS (Safari):
1. Öffne die App-URL in Safari
2. Tippe auf das **Teilen-Symbol** → **"Zum Home-Bildschirm"**

### Desktop (Chrome/Edge):
1. Klicke auf das **⊕ Symbol** in der Adressleiste
2. Oder: Menü → **"App installieren"**

## 🔧 Google Drive Setup

### 1. Client ID erstellen

1. Gehe zur [Google Cloud Console](https://console.cloud.google.com/)
2. Erstelle ein neues Projekt (z.B. "Todo App")
3. Aktiviere die **Google Drive API**
4. Erstelle **OAuth 2.0 Client ID**:
   - Typ: **Webanwendung**
   - **Autorisierte JavaScript-Quellen**: `https://rainernees.github.io`
   - **Autorisierte Weiterleitungs-URIs**: `https://rainernees.github.io`

### 2. Client ID in der App eintragen

1. Öffne die App
2. Klicke auf **⚙️ Einstellungen**
3. Füge deine Client ID ein
4. Klicke auf **"Client ID speichern"**
5. Verbinde dich mit Google Drive

### 3. Auf mehreren Geräten nutzen

- Öffne die App auf allen Geräten (Tablet, Smartphone, PC)
- Trage überall die **gleiche Client ID** ein
- Melde dich mit dem **gleichen Google-Konto** an
- ✅ Daten werden automatisch synchronisiert!

## 💡 Tipps zur Nutzung

### Tagesplanung
- Wähle jeden Morgen 5-10 wichtige Todos aus
- Konzentriere dich nur auf diese Aufgaben
- Die Auswahl wird automatisch um Mitternacht zurückgesetzt

### Kategorien
- Nutze Kategorien wie: Arbeit, Privat, Sport, Einkaufen
- Filtere nach Kategorien für besseren Überblick

### Wiederkehrende Aufgaben
- Perfekt für: Sport, Medikamente, Routineaufgaben
- Wird automatisch für den nächsten Tag/Woche/Monat erstellt

### Archiv
- Erledigte Todos werden archiviert
- Du kannst das Archiv jederzeit leeren
- Oder alte Aufgaben zur Referenz behalten

## 🔒 Datenschutz & Sicherheit

- ✅ Alle Daten bleiben in **deinem persönlichen Google Drive**
- ✅ Keine Server, keine Datensammlung durch Dritte
- ✅ Du hast **volle Kontrolle** über deine Daten
- ✅ Lokale Speicherung im Browser als Backup
- ✅ Export/Import-Funktion für zusätzliche Sicherheit

## 🆓 Kosten

**Komplett kostenlos!**
- Keine versteckten Kosten
- Keine Premium-Features
- Keine Werbung
- Google Drive API ist kostenlos für persönliche Nutzung

## 🛠️ Technologie

- Pure HTML/CSS/JavaScript (keine Frameworks)
- Progressive Web App (PWA)
- Google Drive API v3
- Responsive Design
- Offline-First Architektur

## 📝 Lizenz

Dieses Projekt ist für den persönlichen Gebrauch erstellt.

## 🤝 Support

Bei Fragen oder Problemen:
- Überprüfe die Google Cloud Console Konfiguration
- Stelle sicher, dass die URIs korrekt eingetragen sind
- Prüfe die Browser-Konsole (F12) für Fehlermeldungen

---

**Viel Erfolg mit deiner Produktivität! 🎯**
