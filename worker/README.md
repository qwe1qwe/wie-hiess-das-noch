# Ratedienst

Kleiner Cloudflare Worker, der die Fragen und Titelvorschläge mit Workers AI erzeugt. Im Gratis-Tarif sind 10.000 Neurons pro Tag enthalten. Es gibt keinen API-Schlüssel.

## Veröffentlichen

    cd worker
    npx wrangler deploy

Beim ersten Mal öffnet sich der Browser zur Anmeldung bei Cloudflare. Am Ende steht die Adresse `https://wie-hiess-das-noch.<name>.workers.dev`.

Erlaubte Webseiten, Modelle und das Limit pro Minute stehen oben in `worker.js`.
