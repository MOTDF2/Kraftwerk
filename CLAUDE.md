# Kraftwerk – Bodyweight-Trainingsapp (PWA, nur iPhone)

Private Offline-PWA für Training mit eigenem Körpergewicht inkl. Klimmzüge und Dips. Kein Login, keine Cloud, Daten nur auf dem Gerät (IndexedDB). Design «Kraftwerk»: dunkel, Akzent Lime `#C6F432`.

- Hosting: GitHub Pages (öffentliches Repo), URL: _noch eintragen_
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
| `plans` | `[{id, name, days:[{id, name, items:[{exId, sets, target, kg, rest|null}]}]}]` |
| `activePlanId` | id des aktiven Plans |
| `sessions` | `[{id, date ISO, type:'workout'|'test', planId, dayId, dayName, dur s, notes, entries:[{exId, sets:[{v, kg}]}]}]` (`v` = Wdh. oder Sekunden) |
| `bw` | `[{date 'YYYY-MM-DD', kg}]` (max. ein Eintrag pro Tag) |
| `settings` | `{rest, sound, wake, autoProg, weightProg, repCap, warmup, backupDays, testDays}` – Defaults in `DEF_SETTINGS`, neue Felder immer mit Default |
| `ladders` | `{ladderId: Index der aktuellen Stufe}` |
| `active` | laufendes Training (überlebt App-Schliessen) oder `null` |
| `lastBackup` | ISO-Datum der letzten Sicherung |

Eingebaute Übungen (`BUILTIN`) und Leitern (`LADDERS`) stehen im Code; ihre `id`s werden in Daten referenziert → nie umbenennen, nur ergänzen. Eigene Übungen werden beim Entfernen nur als `deleted` markiert (Verlauf behält Namen).

## Backup-Format
`{app:'kraftwerk', version:1, exported, data:{…alle Keys ausser lastBackup}}`. Import prüft `app` und `version`, überspringt Einträge ohne `date`/`entries`, fragt vor dem Überschreiben. Export via `navigator.share({files})`, Rückfall Download.

## Fachregeln
- **Automatische Steigerung** (nur Planübungen, Einstellung `autoProg`): alle geplanten Sätze mit ≥ Ziel (und ≥ geplantem kg) → Zeitübung +5 s; gewichtsfähige Übung mit `weightProg` ab Ziel ≥ `repCap` (ohne kg) bzw. ≥ 10 (mit kg) → +2,5 kg und Ziel 6; sonst +1 Wdh. Wird direkt im Plan gespeichert.
- **Leitern**: Stufe gilt als erreicht, wenn in einem Training ≥ `sets` Sätze mit `v ≥ target` und `kg ≥ step.kg` gemacht wurden → nächste Stufe. Manuell «Als erreicht markieren» / «Stufe zurück» möglich.
- **Rekorde**: werden beim Speichern gegen alle bisherigen Einträge (inkl. Max-Tests) verglichen; erste Einträge zählen nicht als Rekord.
- **Nächster Tag**: Tag nach dem zuletzt trainierten Tag des aktiven Plans (rotierend).
- **Serie**: aufeinanderfolgende Kalenderwochen (Mo–So) mit mind. einem Eintrag; laufende Woche ohne Eintrag bricht die Serie noch nicht.
- Pausen-Timer rechnet mit Endzeit (`restEnd`), stimmt also auch nach Hintergrund.

## iOS-Erkenntnisse
- Layout nach Skill-Rezept: fixe Kopf-/Fusszeile, Höhen per JS gemessen, Sheets auf `visualViewport`.
- `navigator.vibrate` gibt es auf dem iPhone nicht → Pausenende nur per Ton (WebAudio, nach erstem Tipp entsperrt; bei Stummschalter evtl. stumm – nicht geprüft).
- Wake Lock (`navigator.wakeLock`) wird nur genutzt, wenn vorhanden; ob es in der Homescreen-App greift, ist nicht geprüft.
- Bei gesperrtem Bildschirm pausiert iOS JavaScript: Ton kommt dann nicht, Timer stimmt nach Rückkehr trotzdem.

## Bewusst nicht enthalten
- Keine Push-Benachrichtigungen, keine Synchronisation, kein Login.

## Offene Punkte
- Status-Leiste mit `status-bar-style=default` auf dunklem Design auf echtem Gerät prüfen (Screenshot).
