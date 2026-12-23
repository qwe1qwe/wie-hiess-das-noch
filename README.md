# Wie hieß das noch?

**Live:** https://qwe1qwe.github.io/wie-hiess-das-noch/

Akinator für vergessene Film-, Serien- und Liedtitel. Eine statische Seite ohne Build-Schritt, die Fragen stellt Claude.

## Auf GitHub Pages veröffentlichen

1. Alle Dateien in die oberste Ebene des Repositorys legen und nach `main` pushen.
2. Unter **Settings > Pages** als Quelle **Deploy from a branch** wählen, dann `main` und `/ (root)`.
3. Nach kurzer Zeit läuft die Seite unter `https://<name>.github.io/<repo>/`.

## Verbindung zu Claude

Der Knopf **Verbinden** meldet den Besucher bei [OpenRouter](https://openrouter.ai) an (OAuth mit PKCE, ohne Server und ohne Geheimnis im Code). Danach laufen die Anfragen über sein OpenRouter-Konto und dessen Guthaben. Alternativ kann er einen eigenen Anthropic-API-Schlüssel eintragen, dann gehen die Anfragen direkt an `api.anthropic.com`.

Der Schlüssel bleibt im Browser des Besuchers und gehört nie in dieses Repository. Alle Seiten unter derselben `github.io`-Adresse teilen sich den Browserspeicher. Wer verbunden bleibt, sollte also auch den anderen Projekten dort vertrauen.

## Sprachen

Deutsch und Englisch, umschaltbar oben rechts. Beim ersten Besuch entscheidet die Browsersprache. Links mit `#de` oder `#en` geben die Sprache vor, solange der Besucher noch keine gewählt hat. Die Texte stehen in `index.html` im Objekt `T` (Spiel) sowie in `X` und `XE` (Verbindung und Fehler).

## Lokal testen

    python -m http.server 8000

## Schriften

Bagel Fat One und Figtree liegen in `fonts/` (Lizenz: `fonts/LICENSE.txt`). Es wird nichts von Google geladen.
