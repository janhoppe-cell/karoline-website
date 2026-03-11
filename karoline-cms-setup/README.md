# Karoline Website – Netlify + Decap CMS Setup

## Was ist in diesem Paket?

```
karoline-cms/
├── index.html          ← Die fertige Website
├── netlify.toml        ← Netlify-Konfiguration
├── admin/
│   ├── index.html      ← CMS-Admin-Panel
│   └── config.yml      ← CMS-Konfiguration (Felder, Collections)
├── content/            ← Alle editierbaren Inhalte
│   ├── hero.json
│   ├── stats.json
│   ├── story.json
│   ├── contact.json
│   ├── events/         ← Event-Formate (Markdown-Dateien)
│   ├── spaces/         ← Räume (Markdown-Dateien)
│   └── features/       ← Ausstattung (Markdown-Dateien)
└── images/             ← Ordner für hochgeladene Bilder
```

---

## Schritt-für-Schritt Anleitung

### Schritt 1: GitHub Repository erstellen

1. Gehe auf **github.com** und logge dich ein (oder erstelle einen Account)
2. Klicke auf **"New Repository"** (grüner Button)
3. Name: `karoline-website`
4. Sichtbarkeit: **Public** (wichtig für Decap CMS!)
5. Klicke **"Create repository"**
6. Lade alle Dateien aus diesem ZIP hoch:
   - Klicke **"Upload files"**
   - Ziehe den gesamten Inhalt des ZIP per Drag & Drop rein
   - Klicke **"Commit changes"**

### Schritt 2: Netlify verbinden

1. Gehe auf **app.netlify.com** und logge dich ein (oder erstelle Account – kostenlos)
2. Klicke **"Add new site"** → **"Import an existing project"**
3. Wähle **"GitHub"** als Provider
4. Autorisiere Netlify für deinen GitHub Account
5. Wähle das Repository **"karoline-website"**
6. Bei den Build-Settings: Alles leer lassen, einfach **"Deploy site"** klicken
7. Warte ca. 30 Sekunden – deine Site ist live!
8. Netlify gibt dir eine URL wie `random-name-123.netlify.app`

### Schritt 3: Netlify Identity aktivieren (für CMS-Login)

Das ist der wichtigste Schritt – damit sich das Marketing-Team einloggen kann:

1. In Netlify: Gehe zu **Site settings** → **Identity**
2. Klicke **"Enable Identity"**
3. Unter **Registration**: Wähle **"Invite only"** (damit sich nur eingeladene Leute anmelden können)
4. Unter **External providers**: Optional GitHub als Login-Methode hinzufügen
5. Gehe zu **Site settings** → **Identity** → **Services** → **Git Gateway**
6. Klicke **"Enable Git Gateway"**

### Schritt 4: Team-Mitglieder einladen

1. In Netlify: Gehe zum **Identity**-Tab
2. Klicke **"Invite users"**
3. Gib die E-Mail-Adressen des Marketing-Teams ein
4. Sie bekommen eine Einladungs-E-Mail mit Link zum Passwort-Setup

### Schritt 5: CMS testen

1. Öffne `deine-site.netlify.app/admin/`
2. Logge dich ein mit den Zugangsdaten aus Schritt 4
3. Du siehst das CMS-Dashboard mit allen Sektionen:
   - **Hero-Bereich** – Überschriften und Untertitel
   - **Zahlen & Fakten** – Die Statistiken-Leiste
   - **Geschichte** – Timeline-Einträge
   - **Event-Formate** – Neue hinzufügen oder bestehende bearbeiten
   - **Räume** – Neue Räume anlegen, Beschreibungen ändern
   - **Ausstattung** – Features bearbeiten
   - **Kontakt & CTA** – E-Mail, Telefon, Adresse

### Schritt 6 (Optional): Eigene Domain verbinden

1. In Netlify: **Site settings** → **Domain management**
2. Klicke **"Add custom domain"**
3. Gib die gewünschte Domain ein (z.B. `location.kosmoskaroline.de`)
4. Folge den DNS-Anweisungen von Netlify
5. SSL-Zertifikat wird automatisch erstellt

---

## Für das Marketing-Team

### Wie bearbeite ich Inhalte?

1. Öffne `deine-site.netlify.app/admin/`
2. Logge dich ein
3. Wähle links die Sektion, die du bearbeiten willst
4. Ändere Texte, lade Bilder hoch, füge neue Einträge hinzu
5. Klicke **"Publish"** (oben rechts)
6. Die Änderungen sind in ca. 1-2 Minuten live

### Was kann ich bearbeiten?

| Bereich | Was änderbar ist |
|---------|-----------------|
| Hero | Überschriften, Untertitel, Button-Texte |
| Zahlen | Alle Statistiken (Zahl + Label) |
| Geschichte | Timeline-Einträge hinzufügen/ändern |
| Events | Neue Event-Formate anlegen, bestehende bearbeiten |
| Räume | Räume hinzufügen, Beschreibungen, Tags, Bilder |
| Ausstattung | Features ändern oder neue hinzufügen |
| Kontakt | E-Mail, Telefon, Adresse, Social Links |

---

## Wichtige Hinweise

- **Änderungen brauchen 1-2 Min** bis sie live sind (Netlify muss neu deployen)
- **Bilder** können direkt im CMS hochgeladen werden (landen im `/images`-Ordner)
- **Backup**: Alles liegt in GitHub – jede Änderung ist versioniert und rückgängig machbar
- **Kosten**: Komplett kostenlos (Netlify Free Tier + GitHub Free)
- **Limits**: 100 GB Bandwidth/Monat, 300 Build-Minuten/Monat (mehr als genug)

---

## Technischer Hinweis

Die index.html ist aktuell eine statische Seite. Die JSON/Markdown-Dateien in `/content/` werden vom CMS verwaltet, aber die index.html liest diese noch nicht dynamisch aus. 

Für den nächsten Schritt gibt es zwei Optionen:

**Option A: Static Site Generator** (z.B. Eleventy oder Hugo)
- Baut die HTML automatisch aus den Content-Dateien
- Empfohlen für langfristige Wartung

**Option B: Client-Side JavaScript**
- Ein kleines Script in der index.html, das die JSON-Dateien lädt
- Schneller zu implementieren, aber weniger performant

Aktuell könnt ihr das CMS nutzen, um Content zentral zu verwalten. Die Verbindung zwischen CMS-Content und der angezeigten Seite kann im nächsten Schritt gebaut werden.
