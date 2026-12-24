# AUDIT

Stand: 2026-12-25 (lokal vorbereitet, noch nicht veröffentlicht).

## Dateiliste (20 Dateien + MANIFEST.json + docs/AUDIT.md, Summe ca. 4.77 MB)

| Datei | Bytes |
|---|---|
| `README.md` | 1.979 |
| `SOURCE-MAP.json` | 369 |
| `02-KATECHESE/KATECHESE-MERGE.html` | 39.361 |
| `02-KATECHESE/KATECHESE-QUELLENPRUEFUNG.md` | 2.315 |
| `03-BIG-BOOK-SERIEN/curated-files/BIG-BOOK.html` | 228.418 |
| `03-BIG-BOOK-SERIEN/curated-files/cum-ex-BIG-BOOK.html` | 81.256 |
| `03-BIG-BOOK-SERIEN/curated-files/deBeauvoir.html` | 246.152 |
| `03-BIG-BOOK-SERIEN/curated-files/dendemann.html` | 119.662 |
| `03-BIG-BOOK-SERIEN/curated-files/FOOTBALL-MERGE.html` | 591.385 |
| `03-BIG-BOOK-SERIEN/curated-files/hausmeister.html` | 256.002 |
| `03-BIG-BOOK-SERIEN/curated-files/KATH-MERGE.html` | 1.868.717 |
| `03-BIG-BOOK-SERIEN/curated-files/kempis.html` | 315.230 |
| `03-BIG-BOOK-SERIEN/curated-files/PeakValleyAI.html` | 47.942 |
| `03-BIG-BOOK-SERIEN/curated-files/PECUNIA-BIG.html` | 312.509 |
| `03-BIG-BOOK-SERIEN/curated-files/poetic-neural.html` | 136.527 |
| `03-BIG-BOOK-SERIEN/curated-files/reasoning-mode.html` | 157.927 |
| `docs/HANDOFF.md` | 970 |
| `pecunia-et-fides/DISCLAIMER.txt` | 3.254 |
| `pecunia-et-fides/pecunia-et-fides-FINAL-COMPLETE.html` | 344.638 |
| `pecunia-et-fides/pecunia-et-fides-FINAL.md` | 250.405 |

Größte Einzeldatei: ca. 1,8 MB (weit unter 100 MB); Gesamtgröße weit unter 1 GB.

## Secret-Scan

Geprüft auf: nvapi-, sk-, AIza, ghp_/gho_ usw., Bearer-Tokens, password=, api_key/secret/token-Zuweisungen, E-Mail-Adressen, private Schlüssel, lokale Pfade (C:\Users, E:\, Benutzername).
Ergebnis: **keine Treffer** auf Schlüssel, Tokens, Passwörter, E-Mail-Adressen oder lokale Pfade in den aufgenommenen Dateien (ein Treffer auf das Wort "odvagne" in kempis.html war ein Fehlalarm). README, MANIFEST, SOURCE-MAP und docs enthalten keine privaten Pfade oder Daten.
Hinweis: "Orbitron Books" kommt als Marken-/Reihenname und die Schriftart "Orbitron" in einigen HTML-Readern vor; es sind keine Finanz-/Trading-Inhalte.

## Bewusst weggelassen

- agent-memory (Agentengedächtnis) und interne Handoff-Dokumente (INDEX, EBOOKS, Portfolio, Deploy-Notizen, hrefs/docs): enthalten interne Pfade, Geschäfts- und Finanzbezüge. Ersatz: kurze docs/HANDOFF.md.
- Vatikan-Dokumentcache (ca. 13.200 Dateien) und Reader-Quellcode, statische Reader-Bundles, 04-KINDLE1-LIBRARY.
- Finanz-/Trading-Dateien: FINTECH-MERGE.html, RETAIL-TRADER.html.
- AI-DEV-MERGE.html (enthielt lokale Pfade, interne Finanz-Projektnamen, E-Mail-Adresse) und CASE-STUDIES-MERGE.html (DVAG-Material, Orbitron-Handelssuite).
- Original-MANIFEST.json (18.000 Einträge, interne Struktur), manifest.txt, Original-README (verwies auf weggelassene Ordner), LESEN-MICH.txt.
- Alles mit Schlüssel-/Token-/.env-/.replit-Namen: nicht im Quellbestand der Auswahl enthalten bzw. nicht kopiert.

## Offene Punkte

- dendemann.html lädt Bilder von einer externen Replit-Adresse (ebooks-auflag-2.replit.app); Bilder können ausfallen.
- Urheber-/Bildrechte Dritter in den Büchern nicht rechtlich geprüft.