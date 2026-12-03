# Regeln für dieses Projekt (AganRobGame's – Browser-Spiele auf aganrob.github.io)

## Pflicht bei JEDER Änderung
Bevor eine Änderung an Startseite oder Spielen veröffentlicht (gepusht) wird – und immer bei einem neuen Spiel oder einer neuen Seite – laufen ALLE DREI Prüfungen, ohne dass der Nutzer extra danach fragt:

1. **Sicherheitscheck**: Skill `sicherheitscheck-spiele` ausführen (Datenbank-Rechte, Rundenticket/`submit_score`, Bot-Schutz `botGuard`, keine `window.*`-Spielzugänge, Spielcode in `(()=>{ … })();`, Namen nur per `textContent`, keine geheimen Schlüssel).
2. **Rechtscheck**: Skill `rechtscheck-spiele` ausführen (Impressum/Datenschutz verlinkt, keine Google Fonts oder andere Fremd-Dienste ohne Grund, Umami nur mit `data-domains="aganrob.github.io"`, Hinweis beim Spielernamen, Lizenzen von Musik/Schriften).

3. **Layout- und Funktionscheck**: Skill `layoutcheck` ausführen – für die ganze Webseite, alle Spiele und Apps (jede Funktion einmal echt bedienen, alle Spiele haben die gleichen Grundfunktionen, nichts überlappt, Schriftgrößen passen, Texte nicht abgeschnitten, Icons/Emojis richtig, Tippflächen groß genug – auf Handy, Tablet und PC).

Ergebnis kurz als Ampel melden. Rote Punkte vor dem Veröffentlichen beheben oder den Nutzer fragen.

## Weitere feste Wünsche des Nutzers
- In den lokalen Ordner `Desktop\Spiele` nur Spieldateien legen (index.html, music.mp3, Schriften) – nichts anderes.
- Nicht mehr nach jeder Änderung in den Ordner `Desktop\Spiele` kopieren – nur, wenn der Nutzer ausdrücklich darum bittet (Wunsch vom 03.12.2026).
- Videos nur im Hochformat (Shorts/TikTok), kein Querformat.
- Neue Spiele: Bestenliste nur über `start_round`/`submit_score` (Supabase-Projekt „merge-galaxy“), eigene Tabelle + Zweig in `submit_score`, Bot-Schutz, Umami-Tracking, Karte + Top-Spieler auf der Startseite.
- Nie etwas Kostenpflichtiges machen oder auslösen (keine Upgrades, kein Guthaben, keine bezahlten Renders/Dienste) – bei Bezahlschranke anhalten und den Nutzer informieren (Wunsch vom 03.12.2026).
- Keine Test-Kopien der Spiele (test.html o. Ä.) anlegen – für Tests und Videos immer das normale Spiel benutzen (Wunsch vom 03.12.2026).
- Antworten auf Deutsch, einfach erklärt.
