# Fleethail – Downloads

Hier liegen die Installer der Fleethail-Desktop-App und die Update-Dateien für den Rückfall.

Die App holt Updates zuerst von `updates.fleethail.com`. Ist der Server nicht erreichbar, nimmt sie die Releases aus diesem Repo:

| Release | Kanal |
|---|---|
| `kanal-stable` | Stabil, für alle |
| `kanal-beta` | Neues zuerst, kann Fehler enthalten |
| `kanal-alpha` | nur für freigeschaltete Tester |

An jedem Release hängen `latest.json` und der passende Installer. Alle Updates sind signiert: Die App installiert nur, was mit dem Fleethail-Schlüssel signiert ist.

Den Quellcode gibt es hier nicht, dieses Repo enthält nur die fertigen Dateien.
