# Wie hieß das noch?

**Live:** https://qwe1qwe.github.io/wie-hiess-das-noch/

Akinator für vergessene Film-, Serien- und Liedtitel. Eine statische Seite ohne Build-Schritt, die Fragen stellt eine KI.

## Auf GitHub Pages veröffentlichen

1. Alle Dateien in die oberste Ebene des Repositorys legen und nach `main` pushen.
2. Unter **Settings > Pages** als Quelle **Deploy from a branch** wählen, dann `main` und `/ (root)`.
3. Nach kurzer Zeit läuft die Seite unter `https://<name>.github.io/<repo>/`.

## Ratedienst

Die Fragen und Vorschläge kommen von einer offenen KI auf Cloudflare Workers AI. Besucher brauchen kein Konto und keinen Schlüssel. Der Quelltext und die Anleitung liegen in `worker/`. Wer die Seite unter einer anderen Adresse betreibt, trägt sie in `worker/worker.js` bei `ORIGINS` ein und passt in `index.html` die Konstante `API` und die Content-Security-Policy an.

## Sprachen

Deutsch und Englisch, umschaltbar oben rechts. Beim ersten Besuch entscheidet die Browsersprache. Links mit `#de` oder `#en` geben die Sprache vor, solange der Besucher noch keine gewählt hat. Die Texte stehen in `index.html` im Objekt `T`.

## Lokal testen

    python -m http.server 8000

## Schriften

Bagel Fat One und Figtree liegen in `fonts/` (Lizenz: `fonts/LICENSE.txt`). Es wird nichts von Google geladen.
