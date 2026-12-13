# Kraftwerk – Bodyweight-Trainingsapp (PWA, nur iPhone)

Private Offline-PWA für Training mit eigenem Körpergewicht inkl. Klimmzüge und Dips. Kein Login, keine Cloud, Daten nur auf dem Gerät (IndexedDB). Design «Kraftwerk»: dunkel, Akzent Lime `#C6F432`.

- Hosting: GitHub Pages (öffentliches Repo `motdf2/Kraftwerk`, Branch `main`, Root), URL: https://motdf2.github.io/Kraftwerk/
- Arbeitsweise: Claude arbeitet in `D:\CLAUDE-CODE\kraftwerk` (Git-Arbeitskopie): vor Änderungen `git pull`, danach Commit (deutsch, mit Version) und `git push`. Commit-Identität: `motdf2 <motdf2@users.noreply.github.com>`.
- Sprache: Deutsch (Schweiz, `ss` statt `ß`), metrisch

## Dateien
| Datei | Zweck |
|---|---|
| `index.html` | gesamte App (HTML/CSS/JS inline, keine externen Abhängigkeiten) |
| `manifest.json` | PWA-Manifest |
| `sw.js` | Service Worker (network-first für HTML, cache-first für PNG) |
| `icon-192.png`, `icon-512.png` | Icons (Stange + «K», Lime auf Schwarz) |

## Pflichtschritte bei jeder Änderung
1. `CACHE_NAME` in `sw.js` hochzählen (`kraftwerk-vN`). Die App zeigt die Version unter Mehr → Info aus dem Cache-Namen.
2. Keine externen Ressourcen (CDN, Fonts) einbauen.
3. Diese Datei nachführen.

## Datenmodell (IndexedDB `kraftwerk-db`, Store `kv`) – Namen nie ändern
| Key | Inhalt |
|---|---|
| `customEx` | `[{id:'c_…', name, cat:'pull'|'push'|'legs'|'core', type:'reps'|'time', weighted, deleted?}]` |
| `plans` | `[{id, name, days:[{id, name, items:[{exId, sets, target, kg, rest|null, ladder?}]}]}]` (`ladder` = Leiter-id → Platzhalter, siehe Fachregeln) |
| `activePlanId` | id des aktiven Plans |
| `sessions` | `[{id, date ISO, type:'workout'|'test', planId, dayId, dayName, dur s, notes, entries:[{exId, sets:[{v, kg}]}], prog?}]` (`v` = Wdh. oder Sekunden; `prog` seit v8, siehe Fachregeln). Tests: einzelner Max-Test = 1 Entry (`dayName:'Max-Test'`), Standortbestimmung = mehrere Entries (`dayName:'Standortbestimmung'`). Seit v12: Satz `r` (Bewertung), Entry `sw` (Originalübung bei Tausch), Session `short` (Kurzversion) |
| `bw` | `[{date 'YYYY-MM-DD', kg}]` (max. ein Eintrag pro Tag) |
| `settings` | `{rest, sound, soundSilent, wake, autoProg, weightProg, repCap, warmup, backupDays, testDays, ladOff}` – Defaults in `DEF_SETTINGS`, neue Felder immer mit Default. `ladOff` = im Leiter-Training abgewählte Leiter-ids |
| `ladders` | `{ladderId: Index der aktuellen Stufe, _v: Leiter-Datenversion}` |
| `active` | laufendes Training (überlebt App-Schliessen) oder `null` |
| `lastBackup` | ISO-Datum der letzten Sicherung |

Eingebaute Übungen (`BUILTIN`) und Leitern (`LADDERS`) stehen im Code; ihre `id`s werden in Daten referenziert → nie umbenennen, nur ergänzen. Eigene Übungen werden beim Entfernen nur als `deleted` markiert (Verlauf behält Namen).

**Leiterstufen ändern:** Gespeichert wird der Stufen-**Index**. Wer Stufen einfügt/entfernt, muss `LADDER_V` erhöhen und in `LADDER_MAP` (bzw. einer neuen Map je Version) alter Index → neuer Index eintragen, inkl. «abgeschlossen» (= alte Länge). `migrateLadders()` (in `normalize`, also auch beim Backup-Import) rechnet `S.ladders` und alle Leiter-Einträge in `prog` um. Nur Ziele einer Stufe zu ändern (z. B. Plank 60 → 30 s) braucht keine Migration.

**Einseitige Übungen:** `SIDE` (lunge, bulgarian, box_pistol, pistol, glute_bridge, calf, archer_pull, archer_push, side_plank) → `ex.side`, `fmtTarget` hängt «je Seite» an.

## Backup-Format
`{app:'kraftwerk', version:1, exported, data:{…alle Keys ausser lastBackup}}`. Import prüft `app` und `version`, überspringt Einträge ohne `date`/`entries`, fragt vor dem Überschreiben. Export via `navigator.share({files})`, Rückfall Download.

## Planvorlagen
`TEMPLATES` (Fabrik-Funktionen) + `TEMPLATE_NAMES` + `TEMPLATE_DESC`, Schlüssel: ladder, start, nobar, short, fb, ppl, upper, pullfocus, dipsfocus, weighted, skills, legscore. Beim ersten Start werden ladder (aktiv), fb, ppl angelegt. Vorlagen werden als Kopie (neue ids) eingefügt; «(vorhanden)» erkennt man nur am gleichen Namen. Item-Format in `tpl()`: `[exId, sets, target, kg, rest]`; `['L:pull']` = Leiter-Platzhalter.

## Übungsanleitungen (seit v3)
- `DESC[id]`: `{m: Muskeln, s: [Schritte], e: [Fehler], tip?, ez?: [leichter], hd?: [schwerer]}` – für jede eingebaute Übung. Verweise nur auf existierende `BUILTIN`-ids.
- `FIG[id]`: Strichfigur-Animation `{f: [Posen], p: Requisiten, lb?: Phasen-Labels, sp?: [Sek. vorwärts, zurück], vb?: viewBox, nf?: kein Boden}`.
  Pose: `h` Hüfte, `t` Rumpfwinkel, `n` Kopfwinkel, `a/a2` Arm nah/fern, `l/l2` Bein nah/fern, als `[Winkel1, Winkel2]` (0 = vorne/rechts, 90 = unten) oder `K(x, y, b)` = Zielpunkt per 2-Gelenk-IK (`b` = Beugeseite ±1). `f:1` Füsse nach oben, `fa` Fusswinkel.
  Boden y = 150, Figur schaut nach rechts, Segmentlängen in `SEG`. Requisiten: `bar`, `lowbar`, `pbar`, `box`, `wall`.
  Seitenansicht: Griffbreite (Chin-up, breit, Archer, Diamond) ist nur im Text beschrieben; diese Übungen nutzen die Klimmzug- bzw. Liegestütz-Figur.
- Neue Posen prüfen: Galerie im Browser rendern (`drawProps(f) + drawFig(pose)` für erste/letzte Pose) und ansehen.
- Einstieg: `data-act="info" data-id=<exId>` überall (Heute, Training «?», Plan-Editor, Leitern, Rekorde, Mehr → Übungsbibliothek). Eigene Übungen haben keine Skizze.

## Trainingsablauf in Phasen (seit v4)
- `active.phase`: `'warm'` → `'main'` → `'cool'`, dann Abschluss-Sheet («Training abschliessen»). Mit `settings.warmup = false` startet das Training direkt in `'main'` ohne Phasen.
- Aufwärmen: «Weiter zu den Hauptübungen» oder «Aufwärmen überspringen». Haupttraining: «Weiter zum Dehnen». Dehnen: «Weiter» oder «Dehnen überspringen», «Zurück zu den Übungen». Ohne erfassten Satz fragt der Abschluss, ob verworfen werden soll.
- `WARMUP`/`COOLDOWN`: Listen `{ex, t}`; `active.warm`/`active.cool` speichern abgehakte **Indizes** → Reihenfolge nicht ändern, nur hinten ergänzen.
- `MOB`: Mobilitäts-/Dehnübungen (cat `warm`/`cool`, `mob:true`) mit eigener FIG/DESC. Nur in Aufwärmen/Dehnen und in der Übungsbibliothek (`openPicker(cb, title, true)`), nicht im Plan-Picker (`allEx()` ohne MOB). `exById` findet sie.

## Trainingsstart
- Heute: Plantag «Training starten» und «Freies Training». Leiter-Training startet nur im Reiter Leitern (`startLadder` → Sheet `sheet-lad` mit Leiter-Auswahl, gemerkt in `settings.ladOff`, dann `ladGo`).
- Pausen für Leiterstufen (`ladderRest`): Wdh.-Stufen mit kg oder Ziel ≤ 5 → 180 s, Ziel ≤ 8 → 120 s, sonst Standard; Zeitübungen Standard. Gilt im Leiter-Training und für Leiter-Platzhalter ohne eigene Pause.
- Freies Training: Sheet `sheet-free` zum Zusammenstellen (Übungen, Sätze, Ziel, +kg, Reihenfolge) **vor** dem Start; erst «Training starten» legt `active` an (Phase Aufwärmen). `freeItems` liegt nur im Speicher.

## Fachregeln
- **Automatische Steigerung** (nur Planübungen, Einstellung `autoProg`): alle geplanten Sätze mit ≥ Ziel (und ≥ geplantem kg) → Zeitübung +5 s; gewichtsfähige Übung mit `weightProg` ab Ziel ≥ `repCap` (ohne kg) bzw. ≥ 10 (mit kg) → +2,5 kg und Ziel 6; sonst +1 Wdh. Wird direkt im Plan gespeichert.
- **Steigerung hängt an gespeicherten Trainings** (seit v8): Jedes Training speichert in `prog` seine Änderungen: `{k:'item', planId, dayId, i, exId, from:{target,kg}, to:{target,kg}}` bzw. `{k:'ladder', id, from, to}`. Beim Löschen (`revertProg`): Wert steht noch auf `to` → zurück auf `from`; sonst bei gleichem Gewicht nur den eigenen Schritt abziehen (funktioniert in beliebiger Lösch-Reihenfolge); Gewichtssprünge und Leitern nur bei exakter Übereinstimmung, sonst Hinweis «bitte im Plan prüfen». Trainings vor v8 haben kein `prog` → nichts wird zurückgenommen.
- **Standortbestimmung** (v10, Reiter Leitern, Sheet `sheet-assess`): `ASSESS` = 6 Grundübungen mit je 2–3 Varianten (Ziehen, Stützen, Drücken, Schultern, Beine, Rumpf; Schlüssel = Leiter-ids). Auswertung:
  - Leiter (`assessPlace`): höchste Stufe derselben Übung ohne kg mit Max ≥ 1,5 × Ziel erfüllt → Stufe danach; sonst erste Stufe dieser Übung, falls Max ≥ 60 % ihres Ziels, sonst die Stufe davor. Hochstufen vorausgewählt; Zurückstufen nur, wenn die getestete Übung zur aktuellen oder einer höheren Stufe gehört, und nicht vorausgewählt.
  - Plan nach Klimmzug-Max (nur Variante Klimmzug, sonst 0): < 3 → Leiter-Plan, < 8 → Ganzkörper, ≥ 12 und Dips ≥ 15 → Zusatzgewicht, sonst Push/Pull/Beine. Nur wenn der aktive Plan nicht schon so heisst; vorhandener Plan gleichen Namens wird aktiv gesetzt statt neu angelegt.
  - Plan-Ziele (`targetFor`): ≈ 65 % des Maximums (Zeit auf 5 s gerundet) für Items derselben Übung bzw. `REL` (chinup/wide_pull ← pullup), nicht bei Leiter-Platzhaltern und Items mit kg.
  - Alles als `prog` am Test (`ladder`, `active` {from, to}, `item`) → Test löschen nimmt es zurück. Heute zeigt die Karte «Standortbestimmung», solange kein Test existiert oder der letzte älter als `testDays` ist.
- **Leiter-Platzhalter im Plan** (v10): Item mit `ladder` wird über `resolveItem()` zur aktuellen Stufe (Übung, Sätze, Ziel, kg; abgeschlossene Leiter → letzte Stufe). Auflösung bei Anzeige (Heute, Tag-Editor) und Trainingsstart. Keine automatische Steigerung/Deload für solche Items – Fortschritt nur über die Leiter. Im Tag-Editor nur Pause änderbar; «Leiter hinzufügen» öffnet `sheet-lad` im Modus `plan`.
- **Satzbewertung** (v12): Nach jedem Satz «leicht / passt / schwer» (optional, erneut tippen hebt auf) für den zuletzt gespeicherten Satz (`active.lastRef = {i, k}`, auch nach Wechsel zur nächsten Übung). Gespeichert als `r` am Satz (1 leicht, 2 passt, 3 schwer). Wirkung (nur geplante Sätze):
  - Plan-Übung geschafft: ≥ 2× schwer → Ziel bleibt; ≥ 2× leicht (und < 2× schwer) → doppelter Schritt (+2 Wdh. bzw. +10 s; Gewichtssprung unverändert).
  - Plan-Übung verfehlt: Deload-Vorschlag schon beim ersten Mal, wenn ≥ 2× schwer (`deload.why = 'hard'`, sonst `'twice'`).
  - Leiter: Stufe gilt auch als erreicht, wenn genau ein Satz knapp darunter liegt (−1 Wdh. bzw. −5 s), ≥ 2 Sätze leicht und keiner schwer.
- **Erholung** (v12, Heute über der Plankarte, nur wenn nicht alles erholt): `recovery()` summiert je Kategorie die Sätze der letzten 72 h (schwer 1,5 · passt/unbewertet 1 · leicht 0,6), linear abnehmend ab Trainingsende über `REC_H` (Ziehen/Drücken 48 h, Beine 72 h, Rumpf 24 h). ≥ 6 = müde, ≥ 3 = teilweise. Ist eine müde Kategorie Hauptgruppe des gewählten Tages (`dayCats`: ≥ ¼ der Sätze), wird ein anderer Tag ohne müde Hauptgruppe vorgeschlagen, sonst «leichter trainieren oder Ruhetag».
- **Übung tauschen** (v12): Im Training vor dem ersten Satz «Andere Übung»: leichtere/schwerere Varianten aus `DESC[ex].ez/hd` oder «Aus der Liste». `entry.swFrom` merkt die Originalübung (gespeichert als `sw`). Getauschte Plan-Übungen werden nicht automatisch gesteigert (exId passt nicht mehr zum Plan-Item); Leitern zählen die neue Übung normal.
- **Kurzversion** (v12): Heute «Kurzversion (ca. 20 Min.)»: `shortItems` = Sätze × 0,67 gerundet (mind. 1), Pausen 60 % (mind. 45 s). `active.short` → keine automatische Steigerung und kein Deload; Session trägt `short: true`.
- **Doppelte Übungen im Plan** (v11): Beim «Übung hinzufügen» und «Leiter hinzufügen» im Tag-Editor steht unter jeder Übung bzw. Leiter «Schon in: Tag B, dieser Tag» (`planUsage()` über alle Tage des bearbeiteten Plans; Leiter-Platzhalter zählen unter `'L:'+id` und unter der Übung ihrer aktuellen Stufe). Nur Hinweis, kein Verbot. `openPicker(cb, title, lib, use)` – ohne `use` (freies Training, Bibliothek) kein Hinweis.
- **Leiter ohne Fortschritt** (v10): Prognose `flat` und Stufe > 1 → Hinweis bei der aktuellen Stufe, eine Stufe zurückzugehen.
- **Max-Test stuft Leitern ein** (v9): Stufe gilt als «drauf», wenn Maximalsatz ≥ `TEST_FACTOR` (1,5) × Stufenziel und kg ≥ Stufengewicht; vorgeschlagen wird die Stufe nach der höchsten erfüllten, nur wenn höher als die aktuelle (Rückfrage). Sprung wird als `prog` am Test gespeichert → Test löschen/«Alle zurücksetzen» nimmt ihn zurück.
- **Deload-Hinweis** (v9): Plan-Übung im aktuellen und im letzten Training desselben Plantags mit gleichem Ziel (`tg`/`tk`) verfehlt (nur wenn Sätze gemacht) → im Abschluss-Sheet «Ziel senken» (Wdh. −1, Zeit −5 s, mit kg −2,5 kg). Nur auf Knopfdruck; wird als `prog` des Trainings gespeichert. Session-Entries tragen seit v9 `tg, ts, tk` (geplantes Ziel, Sätze, kg).
- **Sätze pro Muskelgruppe** (v9, Statistik): diese Woche vs. Ø der 4 Wochen davor (ohne Max-Tests). Hinweise ab Ø Drücken+Ziehen ≥ 8: Verhältnis > 1,5 oder Beine/Rumpf < 3 Sätze.
- **Leiter-Prognose** (v9): pro Training zählt der schwächste der besten `sets` Sätze (≥ Stufengewicht); lineare Steigung über max. 8 Trainings (mind. 3, über ≥ 7 Tage) → Wochen bis Ziel. Übersicht oben im Reiter Leitern.
- **Leitern**: Stufe gilt als erreicht, wenn in einem Training ≥ `sets` Sätze mit `v ≥ target` und `kg ≥ step.kg` gemacht wurden → nächste Stufe. Manuell «Als erreicht markieren» / «Stufe zurück» möglich.
- **Rekorde**: werden beim Speichern gegen alle bisherigen Einträge (inkl. Max-Tests) verglichen; erste Einträge zählen nicht als Rekord.
- **Tests löschen**: einzeln über den Eintrag (Leitern → Standortbestimmung oder Max-Test-Sheet antippen → «Eintrag löschen»), alle über «Alle Tests zurücksetzen» (löscht nur `type:'test'`, Trainings bleiben; Rekorde rechnen danach ohne die Tests). Seit v10 nicht mehr in der Statistik.
- **Nächster Tag**: Tag nach dem zuletzt trainierten Tag des aktiven Plans (rotierend).
- **Serie**: aufeinanderfolgende Kalenderwochen (Mo–So) mit mind. einem Eintrag; laufende Woche ohne Eintrag bricht die Serie noch nicht.
- **Countdown** bei Zeitübungen: startet beim eingestellten Wert (Ziel bzw. letzter Satz, mit +/− änderbar) und läuft auf 0 → Ton, Wert = volle Dauer. Früh anhalten übernimmt die gehaltene Zeit.
- Pausen-Timer rechnet mit Endzeit (`restEnd`), stimmt also auch nach Hintergrund.

## iOS-Erkenntnisse
- Layout nach Skill-Rezept: fixe Kopf-/Fusszeile, Höhen per JS gemessen, Sheets auf `visualViewport`.
- `navigator.vibrate` gibt es auf dem iPhone nicht → Signal nur per Ton (WebAudio). Seit v7: AudioContext wird bei `touchend`/`pointerup`/`click` entsperrt (stiller Puffer + `resume()`), `beep()` ruft vor dem Abspielen `resume()` auf. Nutzer meldete in v6 «kein Signalton auf dem iPhone».
- Stummschalter: WebAudio ist auf iOS bei Stummschaltung stumm. Einstellung `soundSilent` (Default an) setzt `navigator.audioSession.type = 'playback'` (iOS 17+), sonst `'ambient'`. `playback` pausiert Musik anderer Apps. Auf echtem Gerät noch nicht bestätigt.
- Wake Lock (`navigator.wakeLock`) wird nur genutzt, wenn vorhanden; ob es in der Homescreen-App greift, ist nicht geprüft.
- Bei gesperrtem Bildschirm pausiert iOS JavaScript: Ton kommt dann nicht, Timer stimmt nach Rückkehr trotzdem.

## Bewusst nicht enthalten
- Keine Push-Benachrichtigungen, keine Synchronisation, kein Login.

## Versionen
- v1: Erstauslieferung
- v2: 8 zusätzliche Planvorlagen, Vorlagen als Liste mit Beschreibung im Pläne-Tab
- v3: Übungsanleitungen mit animierten Strichfiguren für alle 40 Übungen, Übungsbibliothek
- v4: Training in Phasen (Aufwärmen → Hauptübungen → Dehnen → Abschliessen, Phasen überspringbar), Anleitungen für 7 Aufwärm-/Dehnübungen
- v5: Max-Tests zurücksetzen (alle) und einzeln löschen auch aus dem Max-Test-Sheet
- v6: Leiter-Button auf Heute entfernt; freies Training: Übungen vor dem Start wählen
- v7: Countdown statt Stoppuhr bei Zeitübungen; Signalton auf iOS robuster entsperrt, Einstellung «Ton auch bei Stummschaltung»
- v8: Gelöschtes Training nimmt seine automatischen Steigerungen und Leiterstufen zurück
- v12: aus Vergleich mit Gravl: Satzbewertung leicht/passt/schwer mit Wirkung auf Steigerung, Deload und Leitern; Erholungsanzeige je Muskelgruppe mit Tagesvorschlag; Übung im Training tauschen; Kurzversion eines Plantags. Nicht machbar als PWA: Watch-App, Videos, KI-Formprüfung.
- v11: Übungsauswahl im Plan zeigt, an welchen Trainingstagen eine Übung bzw. Leiter schon vorkommt
- v10: Gesamtprüfung umgesetzt: Leitern ergänzt (Klimmzug mit Band, Klimmzug 3×3, Dips +5 kg, Handstand an der Wand halten, Pike Füsse erhöht; Plank-Einstieg 30 s) inkl. Umrechnung gespeicherter Stufen, «je Seite» bei einseitigen Übungen, Standortbestimmung (6 Grundübungen → Leitern, Plan, Ziele) im Reiter Leitern statt Max-Tests in der Statistik, Leiter-Training mit Auswahl und längeren Pausen, Hinweis «Stufe zurück», Leiter-Platzhalter im Plan und Vorlage «Leiter-Plan» (neu Standard beim ersten Start).
- v9: aus App-Vergleich (Calisthenics Corner, Lever, Level Up, Hevy, Thenx): Max-Test stuft Leitern ein, Sätze pro Muskelgruppe, Deload-Hinweis, Leiter-Übersicht mit Prognose. Offen aus dem Vergleich: Anstrengung pro Satz (RPE); Watch/Widgets/Push als PWA nicht machbar.

## Offene Punkte
- Status-Leiste mit `status-bar-style=default` auf dunklem Design auf echtem Gerät prüfen (Screenshot).
