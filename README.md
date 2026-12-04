# Quotenradar · Erfolgsbilanz

Testphase · virtuelle Einsätze, 1 Einheit pro Tipp. Die Bilanz läuft seit 2026-12-04; frühere
Tipps werden nicht nachträglich veröffentlicht, weil sie nicht beweisbar wären.

## So funktioniert die Fälschungssicherheit (Commit-Reveal)

1. Jeder Tipp ist ein Datensatz: `sport, league, match, pick, odds, placed_utc, kickoff_utc` (alles Texte).
2. Der Datensatz wird als kanonisches JSON geschrieben (Schlüssel alphabetisch, keine Leerzeichen, UTF-8, Nicht-ASCII-Zeichen
   unverändert). Dazu kommt ein zufälliger Salt (32 Hex-Zeichen).
3. `hash = SHA-256(salt + kanonischer_json_text)`.
4. **Vor dem Anpfiff** wird nur `nr, hash, sport, kickoff_utc` veröffentlicht. **Nach dem Anpfiff** folgen Datensatz und Salt.
   **Nach der Abrechnung** folgen Ergebnis (`won` / `lost` / `void`) und Gewinn in Einheiten.
5. Den Zeitpunkt der Veröffentlichung belegt der Commit-Verlauf dieses Repositorys.

Prüfen: auf der Webseite im Prüf-Werkzeug, oder selbst:

```python
import hashlib, json
record = {...}  # Datensatz aus data.json
text = json.dumps(record, sort_keys=True, separators=(",", ":"), ensure_ascii=False)
print(hashlib.sha256((salt + text).encode("utf-8")).hexdigest())
```

`data.json` enthält alle Tipps maschinenlesbar, `pruefen.html` die ausführliche Erklärung samt Prüf-Werkzeug. Keine Gewinnversprechen. Vergangene Ergebnisse sind keine Garantie.
18+ · Wetten kann süchtig machen.
