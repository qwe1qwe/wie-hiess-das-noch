# Wie hieß das noch?

**Live:** https://qwe1qwe.github.io/wie-hiess-das-noch/

Akinator für vergessene Film-, Serien- und Liedtitel. Eine statische Seite ohne Build-Schritt, die Fragen stellt Claude.

## Auf GitHub Pages veröffentlichen

1. Alle Dateien in die oberste Ebene des Repositorys legen und nach `main` pushen.
2. Unter **Settings > Pages** als Quelle **Deploy from a branch** wählen, dann `main` und `/ (root)`.
3. Nach kurzer Zeit läuft die Seite unter `https://<name>.github.io/<repo>/`.

## Zugang zu Claude

Jeder Besucher trägt unter **Zugang** seinen eigenen Anthropic-API-Schlüssel ein. Der Schlüssel bleibt im Browser und geht nur an `api.anthropic.com`. Er gehört nie in dieses Repository.

Alle Seiten unter derselben `github.io`-Adresse teilen sich den Browserspeicher. Wer den Schlüssel dauerhaft merkt, sollte also auch den anderen Projekten dort vertrauen.

## Sprachen

Deutsch und Englisch, umschaltbar oben rechts. Beim ersten Besuch entscheidet die Browsersprache. Links mit `#de` oder `#en` geben die Sprache vor, solange der Besucher noch keine gewählt hat. Die Texte stehen in `index.html` im Objekt `T` (Spiel) sowie in `X` und `XE` (Zugang und Fehler).

## Lokal testen

    python -m http.server 8000

## Schriften

Bagel Fat One und Figtree liegen in `fonts/` (Lizenz: `fonts/LICENSE.txt`). Es wird nichts von Google geladen.
