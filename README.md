# COT Watchlist

Live-Watchlist für die CFTC Commitments of Traders (Futures Only: Legacy, Disaggregated, TFF).
Die Seite lädt die Daten bei jedem Aufruf direkt von `publicreporting.cftc.gov` und berechnet die
Watchlist im Browser – kein Server, keine Datenbank.

**Online:** https://wittyspecific.github.io/cot-watchlist/

Logik: Nachbau der COTLab-Watchlist V3.9.1 (156W-Commercial-Perzentil als Makro-Zustand, Release als
Signal, 26W-COT-Index-Trigger 90/10 als Mikro-Timing, Cross-Group-Stufen aus TFF/Disaggregated).
Preisbestätigung und Saisonalität sind nicht enthalten, weil Kursdaten im Browser nicht frei abrufbar sind.

Research-Werkzeug, keine Anlageberatung.
