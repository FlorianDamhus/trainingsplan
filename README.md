# Trainingsplan

Web-App (PWA) für den 5-Tage-Trainingsplan. Läuft offline. Die Daten liegen nur im Browser des Geräts (localStorage). Backup über „Regeln → Backup“.

## Veröffentlichen (GitHub Pages)

```bash
git init
git add .
git commit -m "Trainingsplan-App"
git branch -M main
gh repo create trainingsplan --public --source=. --push
gh api -X POST repos/{owner}/trainingsplan/pages -f "source[branch]=main" -f "source[path]=/"
```

Nach 1–2 Minuten ist die App unter `https://<github-name>.github.io/trainingsplan/` erreichbar.

## Aufs iPhone

Die URL in **Safari** öffnen → Teilen → **Zum Home-Bildschirm**.

## Updates

Dateien ändern, in `sw.js` die `VERSION` erhöhen, committen und pushen. Die App lädt das Update beim nächsten Öffnen mit Internet.
