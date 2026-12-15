# Geschichtenwerk

Eine App, die Geschichten schreibt. Das Sprachmodell läuft direkt im Browser des Handys (WebGPU, Bibliothek WebLLM).
Es gibt keinen Server, kein Konto und keine Statistik. Geschichten werden nur in der IndexedDB des Browsers gespeichert.
Eine Content-Security-Policy erlaubt Netzwerkzugriffe ausschließlich zum Herunterladen der Modelldateien
(huggingface.co, raw.githubusercontent.com).

Dieses Repository enthält nur den App-Code, niemals Geschichten.

## Benutzung
1. Die GitHub-Pages-Adresse dieses Repositorys im WLAN öffnen.
2. „Modell & Einstellungen“ → „Modell laden“ (einmaliger Download, 1,6–3,4 GB).
3. Teilen → „Zum Home-Bildschirm“. Danach läuft die App auch offline.

Voraussetzungen: iPhone mit iOS 26+ (Safari) oder Android mit aktuellem Chrome, mindestens 6 GB Arbeitsspeicher.
