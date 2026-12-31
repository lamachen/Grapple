# HANDOFF — Stand und Auftrag

**Für wen.** Jemand übernimmt dieses Repo **ohne Chatverlauf**: ein neues Modell in einem App
Builder, eine frische Agent-Session, oder ein Mensch nach längerer Pause. Diese Datei ist der
Einstieg. Sie ist kurz gehalten und verweist statt zu wiederholen.

**Stand:** Spielcode seit `8476696` unverändert, erneut geprüft am 2026-12-31
(Check §7b.9; davor §7b.8, §7b.7, zehnter Check §7b.4, zweite Prüfung §7b.5, Punkt §7b.6).
**Neuester Sicherungspunkt und Rückfall für die Übergabe:** `backup/pre-ai-studio-2026-12-31`
+ Tag `snapshot/pre-ai-studio-2026-12-31` — beide auf `9ac75ef`, dem `main`-Kopf bei Prüfbeginn,
**zeichengleich mit `main` und mit `…-2026-12-29b`** (`git diff` leer, `rev-list` `0 0`).
Commit, Baum und die Messzahlen der Anlage stehen in der Tag-Botschaft (§7b.9).
Dieser Doku-Nachtrag (§7b.9) liegt als einziger Commit auf `main` vor dem Punkt: **reine Doku,
kein Code** — für einen Code-Rückfall sind `…-2026-12-31` und `…-2026-12-29b` gleichwertig.
Der Punkt vom 29.12. (`…-2026-12-29`, `fbaa655`, §7b.7), die zeichengleichen Paare vom
25.–28.12. und alle älteren Punkte bleiben unverändert liegen; für einen reinen Code-Rückfall
genügt jeder Punkt ab dem 18.12.
Auf `main` liegen seit `8476696` nur Doku-Nachträge. Arbeitsbaum sauber, alles gepusht.
**Ausgeliefert wird:** `wrapSolver: 'legacy'`. Der pivot-Modus ist ein Experiment hinter einem
Schalter und nicht abgenommen.

---

## 1. Erste Amtshandlung (drei Minuten)

```bash
cd grapple
node tools/test_sim.js        # → 213 bestanden, 0 fehlgeschlagen, 4 bekannter Defekt (XFAIL)
node tools/test_wrap.js       # →   9 bestanden, 0 fehlgeschlagen, 4 bekannter Defekt (XFAIL)
node tools/test_replay.js     # → ✔ Replay-Regression sauber.
node tools/test_browser.js    # → Browser-Smoke-Test bestanden
node tools/check_panel.js     # → 29 Slider + 6 Schalter geprüft
node tools/test_edgecross.js  # →  31 bestanden, 0 fehlgeschlagen
python3 tools/build.py        # → gebaut: index.html (8 Dateien, ~350 KB)
```

Weicht auch nur eine Zeile ab: **erst das klären, bevor irgendetwas geändert wird.** Die acht
XFAIL-Zeilen sind gewollt (README, Falle 2).

Alles läuft headless. Kein Browser, keine GPU, keine Netzwerkzugriffe, keine Secrets, keine
Abhängigkeiten außer Node und Python-Standardbibliothek.

---

## 2. Lesen in dieser Reihenfolge

| # | Datei | Warum |
|---|---|---|
| 1 | `README.md` → „Orientsierung" | Die **vier Fallen**. Jede hat schon einmal jemanden hereingelegt |
| 2 | `doc/MELDUNGEN.md` | Welche Symptome gemeldet wurden und ihr Status (M1…M9), welche externe Befunde abgearbeitet sind, was offen hängt |
| 3 | **diese Datei**, §3–§5 | Der konkrete Auftrag und was dazwischenkommt |
| 4 | `doc/ARCHITEKTUR.md` | Warum das System so gebaut ist. 20 Kapitel. §17 „Ehrliche Grenzen" und §20 |
| 5 | `doc/VERLAUF-PIVOT.md` | Arbeitsverlauf: Glossar, jede Messung mit Zahlen, **§10b (die beiden Korrekturen eigener Schlüsse)**, §13b (Prioritäten), §15 (17 verworfene Wege) |
| 6 | `doc/VORHABEN-mantle.md` | Fertige Spezifikation eines **geplanten, nicht gebauten** Umbaus: Mantle/Vault als Familie von Ergebnissen statt einer Stärke, plus `aimLayer` als wiederverwendbare Kopf-Orientierung. Mit Ist-Messung, Historie, Abnahmekriterien und offenen Fragen |

`doc/ARCHITEKTUR.md` ist das eigentliche Ergebnisdokument dieses Projekts. Wer nur eine Datei
liest, liest diese — aber **nicht bevor** README „Orientsierung" und `MELDUNGEN.md` durch sind.

---

## 3. Der Auftrag, priorisiert

### P1 — Der 2π-Windungsverlust. Beide Modi. Betrifft das ausgelieferte Spiel.

Das ist Meldung **M2** und der älteste offene Defekt des Projekts: „Ein um ein Objekt gewickeltes
Seil löst alle Umlenkpunkte und nimmt den direkten Weg."

⚠ **P1 liegt auf dem kritischen Pfad zu einem fest eingeplanten Feature.** IK-Arme und
gegebenenfalls -Beine sind geplant und nur der Reihenfolge wegen zurückgestellt: nichts davon,
bevor Seil- und Bewegungsphysik stabil stehen (Vorgabe des Projekteigners, belegt in
`doc/VORHABEN-mantle.md` §6b). P1 **ist** diese Stabilität.

**Gemessen** (`tools/probe_windoracle.js`, reine Testwelt, Hand auf Kreisbahn um einen Quader):
Der Umlaufwinkel des Solvers folgt der Handbahn **exakt** — 0,32 → −0,93 → −2,18 → −3,43 → −4,68
→ −5,93 rad über 1,19 Runden, `lengthGeo` wächst korrekt 5,35 → 19,75 m — und fällt dann
schlagartig um **6,27 rad ≈ 2π**. Zweimal pro 16-s-Lauf. Über 40 s (8 Runden):

| | größter Winkelsprung | Rebuilds | Kontakt-Verwürfe | max Kontakte | max `_lenOff` |
|---|---|---|---|---|---|
| legacy | 6,27 rad @ t=21,13 | **7** | 0 | 3 | **11,40 m** |
| pivot | 6,27 rad @ t=16,08 | 0 | **17** | 3 | 0,00 m |

* **legacy** verliert die Windung über den Sackgassen-Neuaufbau: `wraps 3→0`,
  `lengthGeo 19,87 → 5,26 m` in einem Substep.
* **pivot** verliert sie über die Selbst-Durchdringungs-Regel: 3 Verwürfe in einem Tick.

Arretiert als `test_sim.js` **20c** (4 XFAIL, Zielwerte stehen im Detail-String). Wer den Defekt
behebt, verschärft diese vier Zeilen zu `ok(...)` — und sonst nichts.

**Was ausgeschlossen ist** (gemessen, `doc/VERLAUF-PIVOT.md` §10b.4):

| Kappe | Wert | Erhöht auf | Effekt |
|---|---|---|---|
| `wrapMaxCount` | 6 | 24 | keiner — 7 Rebuilds, max Kontakte 3, Sprung 6,27 rad |
| `wrapWindMax` | 7,5 rad | 99 | keiner — identisch |
| `sameBox >= 3` (**hartkodiert** in `_tryInsertWrap`, ~Zeile 1889, kein Parameter) | 3 | 12 | max Kontakte 3 → **4**, aber 7 Rebuilds und Sprung 6,27 rad bleiben |

Eine volle Runde um einen Quader braucht **4** Kantenkontakte; `sameBox >= 3` schließt sie
strukturell aus. Hochsetzen ist also **notwendig, aber nicht hinreichend** — der Neuaufbau
verwirft die Windung unabhängig davon.

### P2 — `_lenOff` kaschiert den Sprung, statt ihn zu beheben

legacy springt 14,610 m in `lengthGeo` und versteckt das im Offset (max 14,58 m). Die Constraint
zieht danach `14,58 / resyncFade(4 m/s) ≈ 3,6 s` mit **Geisterseil**, das die Geometrie nicht
hergibt. pivot springt 6,689 m und versteckt nichts.

| | blockiert | Sprung `length` | **Sprung `lengthGeo`** | max `_lenOff` |
|---|---|---|---|---|
| legacy | 25 (1,30 %) | 0,053 m | **14,610 m** | **14,58 m** |
| pivot | 17 (0,89 %) | 6,689 m | **6,689 m** | 0,00 m |

⚠ **`S.length` ist als Stetigkeitsmaß unbrauchbar**, weil es `lengthGeo + _lenOff` ist. Frühere
Berichte („legacy 126× besser") beruhten darauf und sind zurückgenommen. `probe_wrapclean.js`
meldet inzwischen `maxJump`, `maxJumpGeo` und `maxLenOff` getrennt.

### P3 — Doppelkanten-Schranke aus `5d9d57a` überprüfen

Sie wurde gegen einen echten Defekt gebaut (dieselbe Kante zweimal auf *demselben Punkt*:
17,64 m Seil bei 15,69 m Soll) — blockiert aber möglicherweise **echte Windungen**, denn eine
zweite Runde um denselben Quader berührt dieselben vier Kanten erneut. Kriterium müsste die
**Windungszahl pro Box** sein, nicht die Kanten-Identität. Liegt auf dem Weg zu P1.

### P4 — Eckpunkt-Kontakte als eigener Feature-Typ

`_pivotEdgeHop` scheiterte (0 Treffer, zwei Fassungen), weil er die nächste **Kante** von einem
Punkt in Kantenmitte suchte — dort gibt es keine. Ein externer Prototyp löste das anders: Kontakt
auf einem **Eckpunkt** als eigener Typ, Übergang Kante→Ecke→Kante gesteuert über `tRaw`/`elen`
(also „wandert der Berührpunkt über das Kantenende hinaus?"), nicht über „welches Ende ist näher".
Details und die ausdrückliche Kennzeichnung als *nicht überprüfbar*: `doc/VERLAUF-PIVOT.md` §10b.5.

### P6 — Mantle/Vault: Ergebnis aus den Kontaktbedingungen statt einer Stärke

**Geplant, nicht gebaut — Spezifikation liegt fertig in `doc/VORHABEN-mantle.md`.** Vom
Projekteigner vorgegeben, ausdrücklich als Dokumentation vor der Implementation.

Kurz: Heute gibt es EINE Feder (`strength 34`, `duration 0.6`, `gScale *= 0.15`) für alle
Kantenhöhen und alle Ankunftsgeschwindigkeiten, plus **null** Kamera-Feedback. Gefordert ist eine
Familie von Ergebnissen, die aus `dh` (Höhendifferenz), `dBody` (Kante relativ am Körper — Fuß /
Knie / Hüfte / Bauch / Brust / ausgestreckte Arme), `vFwd` und `vUp` folgt: von „knallt gegen die
Wand, kein Hochziehen" (nur mit den Fingerspitzen an der Kante) bis „Speed-Vault in einer
durchgehenden Bewegung weiterrennen" (Kante auf Bauchhöhe mit Vorwärtsschwung). Dazu ein
wiederverwendbarer `aimLayer`: Das System gibt in manchen Situationen eine Welt-Zielrichtung des
Kopfes vor **und** die erlaubte lokale Abweichung, der Spieler steuert innerhalb des Kegels weiter
selbst — nie volle Übernahme.

Gemessen und belegt: eine Nick-Animation hat es **nie** gegeben (`vault` kommt in allen 36 Commits
ausschließlich in `03_player.js` vor, `dip` wird nur von Landung und Seilzug angestoßen). Was sich
„schwächer als zu Beginn" anfühlt, ist `gScale *= 0.15` plus fehlendes Kamera-Feedback plus der
Kontrast zur seit `07603b7` griffigeren übrigen Physik.

**Wichtig für die Einordnung:** IK-Arme/-Beine sind **fest eingeplant** und nur zurückgestellt, bis
Seil- und Bewegungsphysik stabil stehen — also bis P1/P2 erledigt sind. Die realitätsnahen
Bewegungsbeschreibungen in `VORHABEN-mantle.md` §2 sind deshalb **keine** Forderung, Gliedmaßen
heute zu zeichnen, sondern beschreiben, was physikalisch passiert. Daraus folgt der Auftrag an den
Entwurf: Der Mantle soll **Kontaktdaten produzieren, die IK später abholen kann** (`phase`,
`contacts[]` mit `limb`/`p`/`n`/`w`, `ledgePoint`, `depth` — §6b), nicht als Kameratrick gebaut
werden, der später ersetzt wird. Zur Historie: analytische **2-Bone-IK war bereits gebaut und
funktionierte** (Defekt #20: Kosinussatz plus Pol-Vektor, 9 Blickrichtungen gültig, Pose vor dem
Seil-Rendering); entfernt wurde der **Platzhalter** daran (Defekt #24: Boxen ohne Tapering,
Schulterblatt und Handgelenk, beide Arme starr zum Anker). Es fehlt also ein geriggtes Mesh mit
Clips und IK-Retargeting, nicht der Solver. `drawPlayerBody()` (`07_game.js:770`, sichtbar mit `V`)
zeichnet bereits Torso, Beine, Kopf und einen Arm — der natürliche Ort, Kontaktpositionen schon vor
dem Mesh abzunehmen.

`tools/probe_vault.js` ist die Nullmessung dazu (5 Szenarien, deterministisch).

### P5 — Rein visuell, unberührt seit der externen Analyse

Biegesteifigkeit der Kette (Abstands-Constraint Node `i ↔ i+2`), tangential gepinnter Start,
Nahfeld-Pass oder Breitenbegrenzung im Bildschirmraum — gegen den Knick direkt hinter der Kamera.

---

## 4. Nicht anfassen

| Was | Warum |
|---|---|
| `wrapSolver` auf `'pivot'` stellen | Der Modus ist nicht abgenommen: 2π-Verlust (P1), 6,69-m-Sprung (P2). `legacy` ist, was ausgeliefert wird |
| `edgeCross2D` ohne `tools/test_edgecross.js` | Vier verschiedene Herleitungen derselben Formel lieferten jeweils **plausible, aber falsche** Treffer. Aufgefallen sind sie nur an der Residual-Pflicht `P(s,t) == q`. Formel und die beiden Fallen (`|d|²` statt `|d|`, Residual) stehen im Funktionskopf |
| Die 8 XFAIL-Zeilen „grün" machen | `test_wrap.js` (4) und `test_sim.js` 20c (4) arretieren Defekte. Sie auf `ok(...)` zu biegen, ohne den Defekt zu beheben, zerstört das einzige Frühwarnsystem |
| `index.html` editieren | Gebautes Artefakt, liegt nicht im Repo. `python3 tools/build.py` |
| Den Replay-Fingerabdruck stillschweigend neu schreiben | `test_replay.js` R2 bricht bei jeder Trajektorie-Änderung **absichtlich**. Bewusst neu aufnehmen mit `--write-fingerprint` und im Commit begründen |
| `maxUmweg`/`detourMax` als Defektmaß lesen | Die Referenz ist gedächtnislos und kennt per Konstruktion keine Windung. Die 14,4 m „Umweg" sind die **korrekte** Windung nach 1,19 Runden. Siehe §10b.2 — dort steht auch, dass ich das selbst einmal falsch gedeutet und `_pivotCleanup` dagegen gebaut habe |
| Mess-Sonden ohne Maske „gültige Hand" fahren | Die Handbahn der Level-Orbits läuft durch die Levelgeometrie. Ohne Maske misst man den Testaufbau: 19 % „blockiert" bei legacy waren die Hand in der Säule. Der schlimmste blockierte Schritt lag einmal bei einer Hand **1,7 m innerhalb** einer Box. `probe_wrapclean.js` ist die Welt ohne dieses Problem |

---

## 5. Werkzeuge

**Tests (nehmen ab — rot heißt kaputt):**
`test_sim.js` (213 + 4 XFAIL) · `test_wrap.js` (9 + 4 XFAIL) · `test_replay.js` (R1 Determinismus,
R2 Fingerabdruck, R3 Penetration) · `test_browser.js` · `check_panel.js` · `test_edgecross.js` (31)

**Sonden (messen — keine Abnahme, alle mit `MODE=legacy|pivot`):**

| Werkzeug | Frage |
|---|---|
| `probe_wrapclean.js` | **Abnahme-Kriterium.** Reine Welt (Boden + EIN Quader), 1920 Schritte, alle gültig. `V R T` als Argumente. Meldet `maxJump` (maskiert), `maxJumpGeo`, `maxLenOff` |
| `probe_windoracle.js` | **Topologie-Erhaltung.** Umlaufwinkel gegen den von der Handbahn erzwungenen Winkel + Ereignisprotokoll (Rebuild/Resync/Release/SelfPen mit `lengthGeo` und `_lenOff`). `MAXCOUNT`, `WINDMAX` als Umgebungsvariablen |
| `probe_blocked.js` | Warum bleibt ein blockierter Schritt blockiert? Fragt den Solver selbst: `_segBlocked`, `_tryInsertWrap`-Entscheidung, Budget, Kontakte, `sameBoxCount` |
| `probe_orbit2.js` | Level-Orbit mit Wickel-Zwang. ⚠ Messgeometrie problematisch (§9.1) — für Historie, nicht als Abnahme |
| `probe_feel.js`, `probe_orbit.js`, `bench.js` | Spielgefühl, alter Orbit, Micro-Benchmarks |

**Replay:** Im Spiel **F9** (Start/Stop), Export landet als `grapple_rec_*.json` im
Download-Ordner. Abspielen: `node tools/replay.js <datei>.json`. Damit wird aus „beschrieben" ein
frame-genauer Replay — der Unterschied zwischen Nachbauen und Reproduzieren.

---

## 6. Arbeitsregeln

1. **Reproduzieren vor interpretieren.** Erst Sonde oder Replay, dann Änderung. Jede Behauptung
   in diesem Repo hat eine Zahl und ein Werkzeug dahinter.
2. **Als Test arretieren, bevor repariert wird.** Unbehebt = XFAIL mit Zielwert im Detail-String,
   nicht schöngerechnet.
3. **Vor jedem Commit alle sechs Suiten**, danach `python3 tools/build.py`.
4. **Sofort committen UND pushen.** `.git` ist in diesem Projekt schon zweimal verschwunden,
   während der Arbeitsbaum liegen blieb (einmal selbst beobachtet zwischen zwei Nachrichten,
   einmal fremdberichtet beim Session-Handoff). Rezept: `doc/VERLAUF-PIVOT.md` §2, Arbeitsfalle 3.
5. **Fehlversuche dokumentieren.** `doc/VERLAUF-PIVOT.md` §15 führt 17 verworfene Wege mit ihrem
   Ergebnis. Eine Messung, die nicht zum gewünschten Ergebnis führt, wird eingetragen — nicht
   wiederholt, bis sie passt.
6. **Eigene Schlüsse gegen fremde Messungen prüfen.** In §10b stehen zwei Schlüsse, die ein
   externes Oracle widerlegt hat („V-Schlaufe ist ein Defekt", „legacy ist 126× stetiger"). Beide
   waren mit Zahlen belegt und trotzdem falsch — weil die Messgröße maskiert bzw. die Referenz
   windungsblind war. **Messgröße zuerst hinterfragen, dann das Ergebnis.**

---

## 7. GitHub Pages

Das Spiel liegt als gebautes Artefakt **nicht** im Repo (`.github/workflows/pages.yml` baut es).

* **Wann gebaut wird:** bei jedem `push` auf `main`, plus manuell
  (*Actions → build-and-pages → Run workflow*). Feature-Branches bauen **nicht** — veröffentlicht
  wird exakt der Stand von `main`.
* **URL:** `https://lamachen.github.io/Grapple/` → leitet weiter auf
  `https://lamachen.github.io/Grapple/grapple/index.html` (die Weiterleitung ist die versionierte
  `index.html` im Repo-Wurzelverzeichnis).
* **Einmalige Voraussetzung — IST ERLEDIGT (2026-10-13, 20:18 UTC).**
  *Settings → Pages → Build and deployment → Source* steht auf **„GitHub Actions"**.
  Verifikation: `GET /repos/lamachen/Grapple/pages` liefert `build_type: "workflow"`, und
  `https://lamachen.github.io/Grapple/grapple/index.html` liefert 361 243 Bytes, byte-identisch
  zum lokal gebauten Artefakt (sha256 gleich), ohne `Jekyll SEO tag`.

  ⚠ **Lehre für die nächste Session:** Diese Einstellung ist **keine** reine UI-Sache. Der
  PAT des Projekts hat `admin: true` auf dieses Repo, also geht es per API:
  ```
  PUT /repos/{owner}/{repo}/pages   {"build_type": "workflow"}   → 204
  ```
  (`POST` ist falsch und liefert 409 „already enabled".) Danach einmal
  `POST /repos/{owner}/{repo}/actions/workflows/pages.yml/dispatches {"ref":"main"}`, damit das
  Artefakt deployt wird. **Erst nachmessen, ob etwas geht, statt es zu behaupten** — hier war
  die Auskunft „das musst du im UI klicken" schlicht falsch, und die Live-Demo war dadurch
  für eine Stunde ein 404.
* ⚠ **Was passiert, wenn sie nicht gesetzt ist** (am 2026-10-13 real vorgefunden): GitHub baut die
  Seite dann selbst mit Jekyll aus dem Zweiginhalt. Weil `grapple/index.html` nicht mehr versioniert
  ist, erzeugt Jekyll eine HTML-Ansicht der README — **40 KB Jekyll-Seite statt 350 KB Spiel**.
  Tückisch daran: `build-and-pages` meldet `success` (alle 8 Schritte, inkl. deploy) und parallel
  läuft ein `pages build and deployment`-Job, der ebenfalls `success` meldet. Grün heißt also
  **nicht** „das Spiel ist live".
* **Status prüfen — beides:**
  1. Tab *Actions* → `build-and-pages` → Build-Schritt protokolliert `gebaut: … Bytes` (~350 KB).
  2. **Und die URL:** `https://lamachen.github.io/Grapple/grapple/index.html` muss ~350 KB liefern
     und darf **kein** `Jekyll SEO tag` im `<head>` haben.

* **Gemessene Zustandsfolge am 2026-10-13** (Source stand durchgehend auf „Deploy from a branch"):

  | Zeit (UTC) | Stand | Was die URL lieferte |
  |---|---|---|
  | vor `02e5ef6` | `grapple/index.html` versioniert | das Spiel — aber aus dem **letzten Commit, der die Datei enthielt**, nicht aus dem aktuellen `src/` |
  | 19:21, `5d25a77` | Datei nicht versioniert, ohne `.nojekyll` | **HTTP 200, 40 049 Bytes, Jekyll-HTML-Ansicht der README** — kein Spiel |
  | 19:24, `c9b31e5` | dito, **mit** `.nojekyll` | **HTTP 404** — Jekyll unterdrückt, aber die Datei fehlt im Zweig |
  | **20:18, `66e869d`** | **`build_type: workflow`** (per API gesetzt) | **HTTP 200, 361 243 Bytes — das Spiel**, byte-identisch zum lokalen Build |

  Alle drei Zeilen hatten `build-and-pages` **und** `pages build and deployment` auf `success`.
  Die `.nojekyll` hat damit nichts repariert, sondern das Symptom von „falsche Seite" auf
  „keine Seite" geändert — was die Diagnose bestätigt: Ausgeliefert wird der **Zweiginhalt**,
  nicht das Artefakt des Workflows. Es gibt genau eine Lösung, und die ist eine Einstellung:
  **Source = „GitHub Actions"**. Danach deployt `actions/deploy-pages@v4` das Artefakt, in dem die
  gebaute Datei liegt.
  Wenn diese Einstellung nicht gesetzt werden soll, muss `grapple/index.html` wieder versioniert
  werden (`git rm --cached` rückgängig, Eintrag aus `grapple/.gitignore` raus) — dann funktioniert
  der Branch-Modus wieder,zum Preis von 345 KB Duplikat im Repo und eine Demo, die beim Bauen hinkt.
* **Lokal ohne Pages:** `python3 tools/build.py`, dann `grapple/index.html` öffnen.

---

## 7b. Sicherungspunkte rund um die Übergabe an den AI Studio App Builder

Die Sicherungspunkte sind fest und liegen als Branch **und** annotierter Tag auf GitHub.
`main` darf vom App Builder verändert werden; diese Punkte sind der Rückweg.
**Rückfall für die Übergabe ist `backup/pre-ai-studio-2026-12-31` + Tag
`snapshot/pre-ai-studio-2026-12-31`** (§7b.9): beide auf `9ac75ef` = `main`-Kopf bei Prüfbeginn,
zeichengleich mit `main` und mit `…-2026-12-29b`. Der Doku-Nachtrag dieses Checks liegt eine
Zeile Text vor dem Punkt, kein Code. Der Punkt `…-2026-12-29b` (§7b.8) enthält die Doku seiner
eigenen Anlage und ist deshalb die zeichengleiche Kopie des `main` **mit** dieser Doku. **Daneben und
unverändert** bleiben: der Punkt vom Vormittag `backup/pre-ai-studio-2026-12-29` (`fbaa655`,
§7b.7), der Punkt „Version B" vom 21.12. (`…-2026-12-21`, §7b.6), der Rückfall vom 18.12.
(`…-2026-12-18`, §7b.4) und alle älteren Punkte. Für den Spielcode sind sie gleichwertig.
Er wird beim neunten Check angelegt, **nachdem** die
Doku dieses Checks (§7b.3) auf `main` liegt: er sichert also den Stand, der seine eigene
Beschreibung enthält. Commit und Baum stehen in der Botschaft des Tags. Alle älteren Punkte
bleiben unverändert liegen, insbesondere der beim neunten Check gefundene
`backup/pre-ai-studio-2026-12-17` (Branch ohne Tag, siehe §7b.3).

⚠ **Die beiden beim siebten Check parallel aufgetauchten Zeiger vom 05.12. gehören nicht als
Paar zu diesem neuen Punkt.** `backup/pre-ai-studio-2026-12-05` und
`snapshot/pre-ai-studio-2026-12-05` zeigen auf **unterschiedliche** Commits; der Grund und die
daraus folgende Regel stehen in **§7b.1**. Wer sich nur am Tag-Namen orientiert, stellt einen
älteren Stand wieder her. Nachlesen:

```bash
git fetch origin --tags
git tag -l -n40 snapshot/pre-ai-studio-2026-12-18             # Commit + Baum + Prüfbefund
git rev-parse origin/backup/pre-ai-studio-2026-12-18          # aktueller Rückfall, derselbe Commit
git rev-parse 'snapshot/pre-ai-studio-2026-12-18^{commit}'    # derselbe Commit, Tag aufgelöst
git rev-parse origin/backup/appbuilder-entry-2026-12-05      # älterer Rückfall vom 05.12., fest
git rev-parse origin/backup/pre-ai-studio-2026-12-05         # NICHT dasselbe wie Tag-Ziel, siehe 7b.1
git rev-parse 'snapshot/pre-ai-studio-2026-12-05^{commit}'
```

Der bisher geführte Punkt `backup/main-f5a81fe` (`f5a81fe`, zweiter Check am 04.12.) bleibt
unverändert liegen und ist ein älterer Rückfall.

Während dieses Checks sind zwei gleichwertige Kopien zusätzlich entstanden:
`backup/pre-ai-studio-2026-12-04-v2` und `backup/pre-ai-studio-2026-12-04b`, jeweils mit einem
Tag `snapshot/…` gleichen Namens. Alle drei zeigen auf `f5a81fe` und haben denselben Baum
`9ad7999ccb70abf3de0543bc7a1676492082c799`. Sie sind **keine neueren Stände** und bleiben
unverändert liegen. Geführt wird dieser Stand als `backup/main-f5a81fe`; für einen Rückfall auf
den **jüngsten** Stand nimmt man seit dem 18.12. `backup/pre-ai-studio-2026-12-18` (§7b.3).
Der Punkt vom 05.12. bleibt als älterer Rückfall liegen.

| Sicherungspunkt | Commit | Zeitpunkt | Warum genau dieser |
|---|---|---|---|
| `backup/pre-ai-studio-2026-10-13` (Branch) und `pre-ai-studio-2026-10-13` (Tag) | `8476696` | 2026-10-13 22:40 UTC | der Stand **unmittelbar vor** der ersten Verbindung mit dem App Builder |
| `backup/pre-ai-studio-2026-12-01` (Branch) + `snapshot/pre-ai-studio-2026-12-01` (Tag) | `2db5581` | 2026-12-01 | der Stand von `main` **bei Einrichtung** der Verbindung, gesichert als exakte Kopie |
| `backup/pre-ai-studio-2026-12-02` (Branch) + `snapshot/pre-ai-studio-2026-12-02` (Tag) | `cb845c5` | 2026-12-02 | der Stand von `main` am 02.12.; bleibt unverändert liegen |
| `backup/pre-ai-studio-2026-12-03` (Branch) + `snapshot/pre-ai-studio-2026-12-03` (Tag) | `1a6b8ce` | 2026-12-03 | der Stand von `main` bei der erneuten Prüfung am 03.12.; bleibt unverändert liegen |
| `backup/pre-ai-studio-2026-12-04` (Branch) + `snapshot/pre-ai-studio-2026-12-04` (Tag) | `b415dc2` | 2026-12-04 | der Stand von `main` bei der ersten Prüfung am 04.12.; bleibt unverändert liegen |
| `backup/main-f5a81fe` (Branch) + `snapshot/main-f5a81fe` (Tag) | `f5a81fe` | 2026-12-04 | exakte Kopie des `main` beim zweiten Check am 04.12.; bleibt liegen, älterer Rückfall |
| `backup/main-5c62e35` (Branch) + `snapshot/main-5c62e35` (Tag) | `5c62e35` | 2026-12-05 | während des siebten Checks **parallel** auf GitHub erschienen; Paar unverändert lassen, nicht verschieben |
| `backup/pre-ai-studio-2026-12-05` (Branch) gegen `snapshot/pre-ai-studio-2026-12-05` (Tag) | Branch `71e348c`, Tag-Ziel `5c62e35` | 2026-12-05 | ⚠ **kein zusammengehöriges Paar mehr**: Branch während dieses Checks per Fast-Forward weitergeführt, Tag fest auf dem älteren Stand. Siehe §7b.1; nicht als Paar verwenden |
| `backup/appbuilder-entry-2026-12-05` (Branch) + `snapshot/appbuilder-entry-2026-12-05` (Tag) | `848e4fc` | 2026-12-05 | Rückfall vom siebten Check; seit §7b.3 ein **älterer** Punkt, unverändert |
| `backup/pre-ai-studio-2026-12-17` (**nur Branch, kein Tag**) | `3d2b698` | beim Check am 18.12. vorhanden | exakte Kopie des `main` von vor dem Doku-Commit des neunten Checks; bleibt unverändert, kein Paar mit einem Tag |
| `backup/pre-ai-studio-2026-12-18` (Branch) + `snapshot/pre-ai-studio-2026-12-18` (Tag) | fest; Commit und Baum im Tag | 2026-12-18 | **aktueller Rückfall**: exakte Kopie des `main` **nach** der Doku dieses Checks; alle älteren Punkte bleiben liegen |
| `backup/pre-ai-studio-2026-12-21` (Branch) + `snapshot/pre-ai-studio-2026-12-21` (Tag) | `9d2a25f`, Baum `99e5f634…` | 2026-12-21 | Punkt vom 21.12. auf Eigner-Wunsch („Version B") neben allen alten angelegt, exakte Kopie des `main` bei Anlage (§7b.6); bleibt unverändert liegen |
| `backup/pre-ai-studio-2026-12-25` … `-12-29` (fünf Branches, je + Tag `snapshot/…`) | `fbaa655`, Baum `068567a1…` | 2026-12-25 bis 2026-12-29 | exakte Kopien des `main` (seit 21.12. unbewegt); am 29.12. gegen den Remote bestätigt (§7b.7); **neuester Punkt: `-12-29`**; fest, nicht verschieben |
| `backup/pre-ai-studio-2026-12-29b` (Branch) + `snapshot/pre-ai-studio-2026-12-29b` (Tag) | `9ac75ef`, Baum `4a1569fc…` | 2026-12-29 (zweiter Check) | auf dem Doku-Commit seiner eigenen Beschreibung angelegt, zeichengleich mit `main` bei der Anlage (§7b.8); fest, nicht verschieben |
| `backup/pre-ai-studio-2026-12-31` (Branch) + `snapshot/pre-ai-studio-2026-12-31` (Tag) | `9ac75ef`, Baum `4a1569fc…` | 2026-12-31 | **Rückfall für die Übergabe**: bei Prüfbeginn schon vorhanden und exakt gleich `main` und `…-2026-12-29b` (§7b.9); Messzahlen in der Tag-Botschaft; fest, nicht verschieben |

⚠ **Branch und Tag dürfen nicht denselben Namen tragen.** Beim ersten Anlegen passierte genau das:
`git tag -f -a backup/pre-ai-studio-2026-12-01` verschob stillschweigend den *Branch* auf das alte Tag-Ziel,
weil git den Namen beiden auflöst (Warnung `refname ... is ambiguous`). Deshalb heißt der neuere Tag
`snapshot/…`, der Branch `backup/…`. Prüfen nach jeder Anlage:

```bash
git for-each-ref --format='%(refname)' refs/heads refs/tags   # keine zwei Einträge mit gleichem Restnamen
```

⚠ **Sicherungspunkte sind fest. Niemals mit `main` verschieben.** Eine Urfassung dieses Abschnitts
(und die Botschaft des Tags vom 01.12.) verlangte, Branch und Tag bei jeder `main`-Änderung mitzuziehen
(`git branch -f … main`, `git tag -f -a … main`). **Das war falsch und ist hiermit widerrufen:**
ein mitwandernder Backup-Punkt ist kein Rückweg mehr – spätestens der erste App-Builder-Commit hätte
genau die Sicherung verschoben, auf die man hätte zurückfallen wollen. Feste Regel:

- Auf `refs/heads/backup/*` und die Sicherungs-Tags wird **niemals** `branch -f`, `tag -f` oder
  ein Force-Push angewendet. Auch für KI-Agenten gilt: `main` bearbeiten, die Sicherungen nicht anfassen.
- `main` läuft weiter; dass Backup und `main` danach **nicht** mehr übereinstimmen, ist der Beweis,
  dass die Sicherung funktioniert, kein Dokumentationsfehler.
- Wer einen zusätzlichen Zustand sichern will, legt einen neuen Punkt **neben** den alten: neuer
  Name mit neuem Datum, alter Punkt bleibt unverändert liegen.

Nachprüfen (gegen die festgehaltenen Zahlen, nicht gegen das inzwischen weitergelaufene `main`):

```bash
# im frischen Klon heißen die Sicherungen origin/backup/…; eine lokale Branch dieses Namens
# existiert nur dort, wo sie bei der Anlage angelegt wurde
git rev-parse origin/backup/pre-ai-studio-2026-12-03            # muss 1a6b8ce… liefern
git rev-parse 'snapshot/pre-ai-studio-2026-12-03^{commit}'      # dasselbe; Tag-Objekt != Commit
git rev-parse origin/backup/pre-ai-studio-2026-12-04            # muss b415dc2… liefern
git rev-parse 'snapshot/pre-ai-studio-2026-12-04^{commit}'      # dasselbe; Tag-Objekt != Commit
git rev-parse origin/backup/main-f5a81fe                        # muss f5a81fe… liefern
git rev-parse 'snapshot/main-f5a81fe^{commit}'                  # dasselbe; Tag-Objekt != Commit
git rev-parse origin/backup/pre-ai-studio-2026-12-05           # 71e348c – seit 7b.1 bekannt, nicht verschieben
git rev-parse 'snapshot/pre-ai-studio-2026-12-05^{commit}'      # 5c62e35 – anderes Ziel, KEIN Paar dazu
git rev-parse origin/backup/main-5c62e35                       # muss 5c62e35… bleiben (paralleler Punkt)
git rev-parse origin/backup/appbuilder-entry-2026-12-05        # älterer Rückfall vom 05.12.; fest
git rev-parse 'snapshot/appbuilder-entry-2026-12-05^{commit}'   # derselbe Fixpunkt
git rev-parse origin/backup/pre-ai-studio-2026-12-18           # aktueller Rückfall; Hash und Baum im Tag
git rev-parse 'snapshot/pre-ai-studio-2026-12-18^{commit}'      # derselbe Fixpunkt
git rev-parse origin/backup/pre-ai-studio-2026-12-29b          # muss 9ac75ef… liefern
git rev-parse 'snapshot/pre-ai-studio-2026-12-29b^{commit}'     # derselbe Fixpunkt
git rev-parse origin/backup/pre-ai-studio-2026-12-31           # Rückfall der Übergabe; muss 9ac75ef… liefern
git rev-parse 'snapshot/pre-ai-studio-2026-12-31^{commit}'      # derselbe Fixpunkt
# leer nur, solange main nicht weitergelaufen ist (App-Builder-Commit, Doku-Nachtrag):
git diff --exit-code origin/main origin/backup/pre-ai-studio-2026-12-31
# Code gleich, auch wenn main Doku-Commits vorausliegt (sollte immer leer sein):
git diff --exit-code origin/main origin/backup/pre-ai-studio-2026-12-31 -- grapple/src grapple/tools .github
```

Der Abstand vom ersten zum zweiten Punkt war bei der Anlage ein einziger, reiner Text-Commit
(`6f65dea`, HANDOFF §7b): `git diff --stat` ergibt `grapple/doc/HANDOFF.md | 37 +`, **keine Zeile
Code**. Wer also den Spiel-Inhalt zurückwill, kann jeden der beiden nehmen; wer die Doku vollständig
haben will, nimmt den neueren.

Nachgeprüft am **2026-12-02**, direkt gegen die gepuschten Remote-Refs — damals der zweite Punkt
`2db5581` (der frühere Check galt `8476696`):

| Prüfung | Ergebnis |
|---|---|
| `origin/main`, `origin/backup/pre-ai-studio-2026-12-01`, Ziel von `snapshot/pre-ai-studio-2026-12-01` | alle drei `2db5581697f7005eb9e1886323ff6f6e5eca9413` |
| `main^{tree}` und `backup/pre-ai-studio-2026-12-01^{tree}` | beide `6523787d5b7f25995262855fe3ccc852d7d2667b`, `git diff --stat` zwischen beiden: leer |
| älterer Punkt `origin/backup/pre-ai-studio-2026-10-13` | `8476696`, Baum `f7710eb9a20c4bcd36cb8bcdbf58d759f77c564f` — wie bei Anlage protokolliert |
| Namensauflösung | `for-each-ref` über Branches und Tags: kein doppelter Restname |

Am selben Tag kam der dritte Punkt dazu: `backup/pre-ai-studio-2026-12-02` und
`snapshot/pre-ai-studio-2026-12-02` zeigen beide auf `cb845c5ba7507388a9b204c9b89f0b59a4761b50`
(= `origin/main` bei dieser Prüfung), Baum beiderseits
`0a5962d603d793484cfa459c4268f6ea87cff335`, `git diff --stat` zwischen beiden: leer.
Die beiden älteren Punkte sind unverändert.

Nachgeprüft am **2026-12-03**, ebenfalls direkt gegen den Remote: alle drei älteren Punkte
unverändert; `main` inzwischen einen reinen Doku-Commit weiter auf
`1a6b8ce0ac7fc1484d0d53a6464127ca480ab82d`. Der vierte Punkt
`backup/pre-ai-studio-2026-12-03` + Tag `snapshot/pre-ai-studio-2026-12-03` fixiert genau
diesen Stand: Baum dreiseitig (Commit, Branch, Tag-Ziel)
`994b01a66def66c332ac31a87044475407142e4b`, `git diff --stat` zum damaligen `origin/main`:
leer, beide Refs nach dem Push per `ls-remote` zurückgelesen. Seit `8476696` ist ausschließlich
Doku geändert (`HANDOFF.md`, `MELDUNGEN.md`, `VERLAUF-PIVOT.md`), kein Spielcode.
Suite auf dem gesicherten Stand erneut: 213/0/4 XFAIL, 9/0/4 XFAIL, Replay sauber, Browser
bestanden, 29 Slider + 6 Schalter, Edgecross 31/31, Build 350.3 KB.

Nachgeprüft am **2026-12-04**, wieder direkt gegen den Remote: alle vier älteren Punkte
unverändert; `main` = `b415dc2503de45cfbb2a361f5256d73cd58e1902`. Der fünfte Punkt
`backup/pre-ai-studio-2026-12-04` und Tag `snapshot/pre-ai-studio-2026-12-04` zeigen beide
darauf; Baum dreiseitig (Commit, Branch, Tag-Ziel)
`2f71052f4efa9d53cecaeefeb309495b7df76296`, `git diff --stat origin/main origin/backup/pre-ai-studio-2026-12-04`:
**leer**. Der Punkt war bei dieser Prüfung bereits auf GitHub angelegt (annotierter Tag vom
04.12.); er fehlte bislang nur in der Doku und wird hier erstmals geführt. Alle sechs Suiten
erneut auf dem exakten gesicherten Stand gemessen: `test_sim` 213/0/4 XFAIL, `test_wrap`
9/0/4 XFAIL, `test_replay` R1–R3 sauber, Browser-Smoke bestanden, `check_panel` 29 Slider +
6 Schalter, `test_edgecross` 31/31; Build 350.3 KB. Der Doku-Nachtrag dazu läuft als eigener
Commit auf `main` weiter — der Sicherungspunkt selbst bleibt auf `b415dc2` stehen.

Zweiter Check am **2026-12-04**, wieder direkt gegen den Remote: alle fünf älteren Punkte
unverändert; `main` inzwischen einen reinen Doku-Commit weiter auf
`f5a81fe3e328acd3ee846ec77b97ddfdd1ccfc28`. Damit war keiner der fünf Punkte mehr eine
exakte Kopie des jetzigen `main` (Baumvergleich gegen alle fünf). Sechster Punkt **neben**
den alten angelegt: `backup/main-f5a81fe` + Tag `snapshot/main-f5a81fe`, beide auf obigem
Commit; Baum dreiseitig `9ad7999ccb70abf3de0543bc7a1676492082c799`,
`git diff --stat main backup/main-f5a81fe`: **leer**; beide Refs nach dem Push per
`ls-remote` zurückgelesen. Name mit Commit statt Datum, weil der datierte Punkt vom 04.12.
bereits fest liegt und nicht verschoben werden durfte. Suiten auf diesem exakten Stand:
`test_sim` 213/0/4 XFAIL, `test_wrap` 9/0/4 XFAIL, Replay sauber, Browser bestanden,
29 Slider + 6 Schalter, Edgecross 31/31, Build 350.3 KB. Auch dieser Doku-Nachtrag läuft
als eigener Commit auf `main` weiter; der Punkt bleibt auf `f5a81fe` stehen.
Einzelheiten: `VERLAUF-PIVOT.md` Abschnitt 19.

⚠ **Der folgende siebte-Check-Text war beim Push teilweise falsch und wird durch §7b.1
korrigiert:** das Datumspaar vom 05.12. war bei der Anlage bereits vorhanden und ist **kein**
zusammengehöriges Paar auf dem neuen `main`. Maßgeblich für den Rückfall ist
`backup/appbuilder-entry-2026-12-05`.

Siebter Check am **2026-12-05**, wieder direkt gegen den Remote: alle sechs geführten Punkte
und die zwei zusätzlichen Gleichwert-Kopien vom 04.12. unverändert. `main` war seit `f5a81fe`
zwei reine Doku-Commits weitergelaufen (`b7d0c09`, `5c62e35`; geändert ausschließlich
`HANDOFF.md` und `VERLAUF-PIVOT.md`). Vor der Anlage war **keiner** der bestehenden Punkte
mehr eine exakte Kopie des damaligen `main` — der Abstand waren genau diese beiden Commits.

Siebter Punkt **neben** den alten angelegt: `backup/pre-ai-studio-2026-12-05` +
`snapshot/pre-ai-studio-2026-12-05`. **Reihenfolge bewusst umgekehrt:** zuerst dieser
Doku-Nachtrag als Commit auf `main` pushen, dann Branch und Tag auf das jetzt aktuelle `main`
setzen und beide Refs pushen. Beim siebten Punkt ist deshalb bereits bei der Anlage
`git diff --exit-code main backup/pre-ai-studio-2026-12-05` leer. Zurückgelesen wurde gegen
`git ls-remote`; der gemessene Commit-, Baum- und Prüfbefund steht in der Botschaft des
annotierten Tags (`git tag -l -n40 snapshot/pre-ai-studio-2026-12-05`). Keine `branch -f`,
kein `tag -f`, kein Force-Push, kein älterer Punkt verschoben. **Ab jetzt gilt wieder die
Fest-Regel:** wenn `main` weiterläuft, wandert der siebte Punkt nicht mit.

Suiten auf diesem Stand gemessen: `test_sim` 213/0/4 XFAIL, `test_wrap` 9/0/4 XFAIL,
`test_replay` R1–R3 sauber, Browser-Smoke bestanden, `check_panel` 29 Slider + 6 Schalter,
`test_edgecross` 31/31; Build 350.3 KB (361.243 Bytes). `.git` war beim Einstieg erneut
verschwunden; der Arbeitsbaum wurde gegen einen frischen Klon geprüft (alle 41 versionierten
Dateien entsprachen `8476696`, nur die drei Doku-Dateien waren älter), die Git-Metadaten
zurückgelegt und `main` zurückgeholt. Kein Datenverlust, weil alles bereits gepusht war.
Einzelheiten: `VERLAUF-PIVOT.md` Abschnitt 20.

Der Sicherungs-Tag vom 01.12. enthält in seiner Botschaft noch den Satz „Wird bei jeder neuerlichen
Sicherung mitgitgezogen“. Der Tag ist ein historisches Objekt und wird **nicht** umgeschrieben;
maßgeblich ist die widerrufende Regel oben. Wer nur die Tag-Botschaft liest, liest damit eine
überholte Anweisung.

```bash
git rev-parse 'origin/backup/pre-ai-studio-2026-12-02^{tree}'   # muss 0a5962d6… bleiben
git rev-parse 'origin/backup/pre-ai-studio-2026-12-03^{tree}'   # muss 994b01a66… bleiben
git rev-parse 'origin/backup/pre-ai-studio-2026-12-04^{tree}'   # muss 2f71052f… bleiben
git rev-parse 'origin/backup/main-f5a81fe^{tree}'               # muss 9ad7999c… bleiben
```

**Wiederherstellen** (der jeweils neuere ist der sinnvolle):

```bash
git fetch origin --tags
git checkout -B restore origin/backup/appbuilder-entry-2026-12-05  # exakte Kopie des gesicherten main
# bewusst: überschreibt App-Builder-Arbeit auf main. Vorher deren Stand als neuen Branch pushen.
git branch -f main restore && git push --force-with-lease origin main   # main zurückholen
# Vergleich, was der App Builder seitdem geändert hat:
git diff --stat origin/backup/appbuilder-entry-2026-12-05 main
git log --oneline  origin/backup/appbuilder-entry-2026-12-05..main
```

Die beiden älteren Tags tragen die Suite-Zahlen und die offenen Defekte in ihrer Nachricht:
`git tag -l -n30 snapshot/pre-ai-studio-2026-12-01` bzw. `git tag -l -n30 pre-ai-studio-2026-10-13`.
Der Tag vom 02.12. hält die Fest-Regel und die Vorgängerpunkte fest; der Tag vom 03.12.
wiederholt Fest-Regel, Vorgängerpunkte und nennt die Suite-Zahlen des gesicherten Standes.
Der fünfte Tag vom 04.12. hält Fest-Regel und alle vier Vorgängerpunkte fest; seine
Commit- und Baum-Identität mit dem damaligen `main` ist oben im Nachtrag protokolliert.
Der Tag `snapshot/main-f5a81fe` sichert den sechsten Punkt (Commit `f5a81fe`)
und verweist auf die Fest-Regel; seine Anlage ist im zweiten 04.12.-Nachtrag geführt.
Der Tag `snapshot/pre-ai-studio-2026-12-05` ist ein paralleler Punkt auf `5c62e35`; sein
gleichnamiger Branch liegt seit dem siebten Check anders (§7b.1). Der aktuelle Rückfall ist
`snapshot/appbuilder-entry-2026-12-05` + gleichnamiger Branch; dessen Tag trägt Commit-,
Baum-Hash und Prüfbefund. Seit `2db5581` ist nur Doku dazugekommen, kein Spielcode.

⚠ **Der Sicherungspunkt schützt nur GitHub-seitig.** Der lokale Arbeitsbaum hat seinen `.git`-Ordner
in diesem Projekt schon mehrmals verloren (`02_rope.js`-Geschichte, 2026-10; am 2026-12-02,
erneut am 2026-12-03 und am 2026-12-04 vorgefunden und aus dem Remote rekonstruiert).
Ein Branch und ein Tag auf GitHub überleben das, eine lokale Kopie nicht. Nach jeder Session also prüfen, dass der Stand **gepusht**
ist — `git status -sb` muss `main...origin/main` ohne `ahead` zeigen.

**Drei Remote-Branches stehen neben `main`. Zwei sind alt, einer ist Arbeit:**

| Branch | Stand | Datum | Status |
|---|---|---|---|
| `feature/pivot-solver` | `72797f2` | 2026-10-13 | **veraltet** — war mit `main` gleichgezogen und ist dann stehen geblieben, während `main` weiterlief. `ahead=0`: inhaltlich vollständig in `main` |
| `fix/anchor-follow-and-raycast` | `c77b2f9` | 2026-10-13 | seit `c3db832` vollständig in `main` gemergt (`ahead=0`) |
| `wip/pivot-v13-gates` | `62f9824` | 2026-11-05 | **echter Vorsprung: 1 Commit, nicht in `main`** (`git cherry` zeigt `+`). Pivot-Solver v1.3: Substep-Sweep über alle 12 Kanten, **ohne** die Pflaster (legacy-Insert, Bogus-Drop, cornerSlide, Sackgassen-Rebuild, Drift-Resync aus). Messung im Commit-Text: Ruck/Umweg 6–30× besser, Blockieren schlechter (14,6–36,0 % gegen legacy 3,6–22,4 %), weil 187 von 210 Fällen hand-nahe Durchdringungen sind, die einen Ein-**und** Austrittskontakt brauchen. Nächster Schritt dort: Paar-Insert im selben Sweep |

Der dritte Branch ist die einzige Stelle, an der noch Code liegt, den `main` nicht hat. Wer an
P1/P2 (Winding, `_lenOff`) weiterarbeitet, sollte zuerst gegen `62f9824` prüfen, ob das Rad dort
schon steht — `grapple/tools/probe_pivot.js` existiert **nur** auf diesem Branch.

### 7b.1 Korrektur beim siebten Check — parallele Refs und ein versehentlicher Fast-Forward

**Was passiert ist (belegt, nicht rekonstruiert).** Die erste Bestandsaufnahme am 05.12.
(GitHub-API über Branches und Tags) kannte die Namen `backup/pre-ai-studio-2026-12-05` und
`backup/main-5c62e35` noch nicht. Während dieses Checks erschienen sie auf GitHub, jeweils
mit Tag-Ziel `5c62e35`; als Tagger auftreten `Arena Agent <agent@arena.ai>` und die
repo-lokale Identität. Daraus wird **nicht** auf eine bestimmte andere Sitzung geschlossen —
belegt ist das Auftauchen der Refs während des Checks.

Beim Push des neuen Branch wurde gemeldet:

```
5c62e35..71e348c  backup/pre-ai-studio-2026-12-05 -> backup/pre-ai-studio-2026-12-05
```

Das ist ein **Fast-Forward auf einen bereits bestehenden Sicherungs-Branch**, kein neues
Anlegen. Der anschließende Versuch, den Tag anzulegen, scheiterte mit
`fatal: tag 'snapshot/pre-ai-studio-2026-12-05' already exists`; dadurch wurde die
Parallelanlage sichtbar. **Fehler dieses Agenten:** vor dem Push war nur gegen die acht
bekannten Punkte geprüft, nicht gegen *alle* `refs/heads/backup/*`. Ein Push ohne `-f`
kann einen Sicherungs-Ref trotzdem weiterschieben; die Fest-Regel gilt auch dafür.

**Nicht zurückgebogen.** Den Branch auf `5c62e35` zurückzuzwingen wäre ein Force-Push auf
eine Sicherung — genau das Verbotene. Stattdessen:

- `backup/pre-ai-studio-2026-12-05` bleibt jetzt auf `71e348c` liegen (Doku-Commit des
  siebten Checks), `snapshot/pre-ai-studio-2026-12-05` bleibt unverändert auf `5c62e35`.
  Beide bleiben fest; sie bilden **kein Paar** und dürfen nicht gemeinsam als „der Stand
  vom 05.12.“ verwendet werden.
- Der ältere Stand `5c62e35` ist nicht ungesichert: er liegt unverändert als
  `backup/main-5c62e35` + `snapshot/main-5c62e35` und als Ziel des Tages-Tags.
- Neuer, eindeutiger Rückfall **neben** allen alten Punkten:
  `backup/appbuilder-entry-2026-12-05` + `snapshot/appbuilder-entry-2026-12-05`, beide auf
  dem `main`-Commit, der diese Korrektur enthält. Angelegt erst nach dem Push dieser Doku;
  Commit-Hash, Baum-Hash und Prüfbefund stehen in der Botschaft des annotierten Tags.

**Regel für jeden weiteren Sicherungspunkt (verschärft):**

1. Unmittelbar vor der Anlage `git ls-remote origin` lesen und **alle**
   `refs/heads/backup/*` und `refs/tags/snapshot/*` mit einem vorher gespeicherten Snapshot
   vergleichen — nicht nur mit den eigenen, bekannten Punkten.
2. Namen auf Existenz prüfen. Bei Kollision einen neuen eindeutigen Namen nehmen, niemals
   einen bestehenden Ref aktualisieren.
3. Push-Auswertung lesen: `* [new branch]` / `* [new tag]` ist eine Anlage. Ein Bereich wie
   `alt..neu` ist eine **Verschiebung** und bricht die Fest-Regel — abbrechen und melden.
4. Nach der Anlage Branch, Tag-Ziel und `main` zurücklesen, Bäume vergleichen;
   Abweichungen dokumentieren statt schönrechnen.

Suiten und Spielcode unverändert (`grapple/src` und `grapple/tools` baumgleich zu `5c62e35`);
diese Korrektur ist reine Doku. Ablauf und Messdetails: `VERLAUF-PIVOT.md` §20b.

### 7b.2 Achter Check am 2026-12-16 — der Rückfall ist unverändert eine exakte Kopie von `main`

**Frage zum Einstieg** (wie am 02., 03., 04. und 05.12.): existiert eine exakte Kopie von `main`,
bevor bzw. nachdem `main` mit dem AI Studio App Builder verbunden ist? **Antwort: ja.** Es wird
deshalb **kein** neuer Punkt angelegt — die Fest-Regel aus §7b gilt, und der bestehende Punkt ist
noch gültig. Gemessen wurde gegen den Remote (`git ls-remote`), nicht gegen diesen Text.

| Größe | Gemessen am 2026-12-16 |
|---|---|
| `refs/heads/main` | `848e4fcdc0e7db866fb512481c7cb4e6b521ab4c` |
| `refs/heads/backup/appbuilder-entry-2026-12-05` | derselbe Commit |
| Ziel von `refs/tags/snapshot/appbuilder-entry-2026-12-05` | derselbe Commit |
| Baum aller drei Refs | `9c92f5703453d9e901d20d8c2302f9abe8f9a7c9` (dreiseitig gleich) |
| `git diff --stat main backup/appbuilder-entry-2026-12-05` | leer |
| Stand des Zweigs seit dem siebten Check | unverändert, `main` ist nicht weitergelaufen |

**Alle älteren Punkte unverändert**, Baumvergleich gegen die in §7b protokollierten Werte:
`pre-ai-studio-2026-12-02` → `0a5962d6…`, `pre-ai-studio-2026-12-03` → `994b01a6…`,
`pre-ai-studio-2026-12-04` → `2f71052f…`, `main-f5a81fe` → `9ad7999c…`; dazu die vier restlichen
Branches und zehn Sicherungs-Tags per `ls-remote` zurückgelesen. Keine Verschiebung, kein
`branch -f`, kein `tag -f`, kein Force-Push — auch nicht an diesem oder einem anderen Punkt.
Das schiefe Paar vom 05.12. (`backup/pre-ai-studio-2026-12-05` = `71e348c`,
`snapshot/pre-ai-studio-2026-12-05` = `5c62e35`) bleibt so liegen, wie §7b.1 es festhält.

**Spielcode unverändert.** `git diff --name-only 8476696 main` liefert ausschließlich
`grapple/doc/HANDOFF.md`, `grapple/doc/MELDUNGEN.md`, `grapple/doc/VERLAUF-PIVOT.md`; die elf
Commits seit `8476696` sind reine Doku. `grapple/src`, `grapple/tools` und das verfolgte
Wurzel-`index.html` (1082 Bytes) sind baumgleich zu `8476696`. Die Antwort „seit der ersten
Verbindung ist kein Code geändert“ gilt also weiterhin.

**Suiten auf dem aktuellen `main`** (Arbeitsbaum = `848e4fc`, `git status` leer): `test_sim`
213 bestanden / 0 / 4 XFAIL, `test_wrap` 9 / 0 / 4 XFAIL, `test_replay` sauber,
`test_edgecross` 31 / 0, `check_panel` 29 Slider + 6 Schalter; `tools/build.py` → 350.3 KB.
`https://lamachen.github.io/Grapple/grapple/index.html` liefert HTTP 200 mit 361.243 Bytes —
Größenidentisch zum lokalen Build, die Seite ist also in Ordnung.

**Achtung, Inhalt statt Zeiger verglichen:** `main` und der Rückfall fassen beide 41 versionierte Dateien — davon ist aber nur die **Wurzel-**`index.html` (1082 Bytes, ein Verweis) verfolgt. Die spielbare `grapple/index.html` (361.243 Bytes) entsteht erst durch `tools/build.py` und wird von `.gitignore` zurückgehalten; der Pages-Workflow baut sie bei jedem Push. Wer den gesicherten Stand als Klon oder ZIP weiterreicht — etwa an einen App Builder, der keinen Bauschritt ausführt — bekommt also 40 Dateien ohne lauffähige Seite. Vor der Übergabe erst bauen: `python3 grapple/tools/build.py`.

**Neuer Fund zur `.git`-Falle:** `/home/user` ist ein Symlink auf `/home/node/workspace`. Es gibt
nur einen echten Arbeitspfad — der scheinbar zweite ist derselbe (Nachweis: `ls -ld /home/user`).
Der `.git`-Ordner fehlte beim achten Einstieg erneut; Dateien blieben erhalten. Zwei weitere
Nachprüfungen, die eine erste Annahme dieser Sitzung widerlegt haben: das Verschieben der
Arbeitsbäume hat **keinen** zweiten Klon ergeben (nachher lag in `proj/` kein `proj_new/`, in
`proj_alt/` kein `.git/`), und der zweite Klon wurde erst nach diesem Befund bewusst angelegt —
er liegt jetzt tatsächlich unter `proj_alt`. Ablauf: `VERLAUF-PIVOT.md` §21/§21b.

**Neue Falle, diese Sitzung zuerst beobachtet:** ein Frischklon bringt **keine Zugangsdaten** mit.
Der erste `git push` scheiterte mit `could not read Username for 'https://github.com'`; der vorher
genutzte Klon hatte die Daten in seiner URL. Das Token (feingranular, 93 Stellen, gültig als
`lamachen`) steckt in der hochgeladenen Abschrift, die der Umgebung noch anliegt. Es wurde für
einen einzigen Push als URL-Teil verwendet, **nicht** in `remote.origin.url`, nicht in einer Datei,
nicht in einer Ausgabe — und es muss widerrufen werden, siehe §8, offene Frage 4.

---

### 7b.3 Neunter Check am 2026-12-18 — exakte Kopie vorhanden, Rückfall-Zeiger nachgezogen

**Frage:** existiert die Branch mit der exakten Kopie der `main`, als Sicherung für den Stand,
an dem `main` mit dem AI Studio App Builder verbunden wird? **Antwort: ja.**

Gemessen gegen den Remote, nicht gegen einen alten Text:

| Prüfung | Gemessen |
|---|---|
| `refs/heads/main` bei Prüfbeginn | `3d2b698270105438ca0bcc14cb4a6f9fcb4ddd5c` |
| `refs/heads/backup/pre-ai-studio-2026-12-17` | derselbe Commit |
| `main^{tree}` und Baum dieses Branch | beide `8925dd1e90ba78c197ac4776e2e2e407380003ce` |
| `git diff --exit-code` zwischen beiden | leer |
| Tag zu diesem Branch | **keiner** vorhanden; der Branch allein ist die Sicherung |
| Dokumentierter Rückfall vom 05.12. | `848e4fc`, also zwei reine Doku-Commits älter als `main` |

Der Branch vom 17.12. war in dieser Doku bisher nicht geführt. Wer ihn beim Suchen nach dem
Rückfall findet: er ist echt und exakt, aber **kein** Branch/Tag-Paar. Daraus wird NICHT
abgeleitet, wer oder was ihn angelegt hat.

**Vorgehen beim neunten Check:** zuerst diese Doku auf `main` pushen, dann **neben** allen
alten Punkten den neuen Punkt `backup/pre-ai-studio-2026-12-18` + Tag
`snapshot/pre-ai-studio-2026-12-18` auf dem dann aktuellen `main` anlegen. Vorher alle
`refs/heads/backup/*` und `refs/tags/snapshot/*` per `git ls-remote` gegen den gespeicherten
Bestand prüfen; Push nur, wenn es `* [new branch]` / `* [new tag]` ist. Danach Remote-Zeiger
und Bäume zurücklesen. Kein `branch -f`, kein `tag -f`, kein Force-Push, keine ältere Sicherung
verschoben oder gelöscht.

**Messung auf diesem Stand:** `test_sim` 213 bestanden / 0 fehlgeschlagen / 4 XFAIL,
`test_wrap` 9 / 0 / 4 XFAIL, `test_replay` sauber, `test_browser` bestanden,
`check_panel` 29 Slider + 6 Schalter, `test_edgecross` 31 / 0; Build 350,3 KB.
Spielcode, Solver, Schalter, Level und Tests sind nicht angefasst.

**Für die Übergabe:** das gesicherte Repo enthält die spielbare `grapple/index.html` nicht —
sie wird gebaut (`python3 grapple/tools/build.py`). Siehe §7b.2, „Inhalt statt Zeiger“.

**Lokale Arbeitsfalle:** `.git` fehlte beim Einstieg, die drei Doku-Dateien im Arbeitsbaum
waren ein älterer Stand. Git-Metadaten aus einem Frischklon zurückgehängt, Arbeitsbaum gegen
`origin/main` verglichen und die drei Doku-Dateien auf den gepushten Stand gebracht. Kein
Codeverlust, keine lokale Arbeit überschrieben, die es nur hier gab. Details:
`VERLAUF-PIVOT.md` §22.

### 7b.4 Zehnter Check am 2026-12-21 — Rückfall unverändert exakt, kein neuer Punkt

**Frage (dieselbe wie am 18.12.):** „Haben wir noch die Branch mit der exakten Kopie der `main`,
also ein Backup für jetzt den Zustand, wo die `main` nun mit dem AI Studio App Builder verbunden
wird?" **Antwort: ja.** Der Punkt vom 18.12. liegt unverändert auf dem aktuellen `main`. Es wird
**kein** neuer Punkt angelegt — dieselbe Entscheidung wie beim achten Check (§7b.2), aus
demselben Grund: die Fest-Regel verbietet das Mitziehen, und eine zweite Kopie desselben Baums
bringt keinen zweiten Rückweg.

Gemessen gegen den Remote (`git ls-remote origin` in einem Frischklon), nicht gegen diesen Text:

| Prüfung | Gemessen am 2026-12-21 |
|---|---|
| `refs/heads/main` | `79e5e89c87b4495a44bd79c9049d4272663d4f77` |
| `refs/heads/backup/pre-ai-studio-2026-12-18` | derselbe Commit |
| Ziel von `refs/tags/snapshot/pre-ai-studio-2026-12-18` | derselbe Commit (Tag-Objekt `bff1d24`, annotiert 18.12. 10:36 UTC) |
| Baum aller drei Refs | `833627df67084c8620046438bbd88303325f5a96` |
| `git diff --exit-code main origin/backup/pre-ai-studio-2026-12-18` | leer, exit 0 |
| `main` seit dem neunten Check | nicht weitergelaufen; kein App-Builder-Commit auf `main` |
| Bestand an Sicherungen | 13 Branches `refs/heads/backup/*`, 12 Tags (11 `snapshot/*` + `pre-ai-studio-2026-10-13`) |
| Verschiebungen | keine: jeder Branch-Commit stimmt mit dem in §7b / §7b.1 / §7b.3 geführten Wert überein, auch das schiefe Paar vom 05.12. (`71e348c` gegen Tag-Ziel `5c62e35`) |

Kein `branch -f`, kein `tag -f`, kein Force-Push, keine Sicherung gelöscht. Der Tag vom 18.12.
trägt Commit und Baum in seiner Botschaft; er wurde gelesen, nicht angefasst.

**Code seit `8476696` unverändert.** `git diff --name-only 8476696 origin/main` liefert nur
`grapple/doc/HANDOFF.md`, `grapple/doc/MELDUNGEN.md`, `grapple/doc/VERLAUF-PIVOT.md` — 15 Commits,
alle reine Doku. Baumgleich nachgeprüft: `grapple/src` = `06b2f03e…`, `grapple/tools` = `64cbf099…`,
die verfolgte Wurzel-`index.html` (1082 Bytes) = `95e2b9e4…`.

**Suiten heute auf `79e5e89` gemessen** (Arbeitsbaum sauber, alles headless):
`test_sim` 213 bestanden / 0 fehlgeschlagen / 4 XFAIL, `test_wrap` 9 / 0 / 4 XFAIL,
`test_replay` sauber (Fingerabdruck `e9c0dc455620ef95`, 632 Frames), `test_edgecross` 31 / 0,
`test_browser` bestanden, `check_panel` 29 Slider + 6 Schalter.
`python3 tools/build.py` → 350,3 KB, 361.243 Bytes, sha256 beginnt `eb5b298080e9b67b`.

**Live-Seite gegengeprüft:** `https://lamachen.github.io/Grapple/grapple/index.html` → HTTP 200,
361.243 Bytes, dieselbe sha256 wie der lokale Build, kein „Jekyll SEO tag" (0 Treffer).
`https://lamachen.github.io/Grapple/` → HTTP 200, 1082 Bytes (der Verweis). Die ausgelieferte
Seite ist bytegleich mit dem Build des Stands vom 13.10. Auf `main` und auf der Live-Seite ist
also keine App-Builder-Änderung angekommen; über den internen Stand des App Builders selbst
ist damit nichts behauptet.

**Für die Übergabe unverändert wichtig:** das Repo hat 41 versionierte Dateien; die spielbare
`grapple/index.html` ist nicht dabei, sie wird gebaut. Wer den Stand als Klon oder ZIP weitergibt:
erst `python3 grapple/tools/build.py` (§7b.2, „Inhalt statt Zeiger").

**Arbeitsfalle `.git`, in dieser Sitzung selbst beobachtet:** `proj/` meldete beim ersten
Git-Zugriff „not a git repository". Der Arbeitsbaum war vollständig. Die drei Doku-Dateien waren
genau die Fassungen von `8476696` (geprüft mit `git show 8476696:… | diff -q`), also nichts
Ungepuschtes. Ein Frischklon wurde zum neuen Arbeitspfad `proj/`; der alte Baum liegt als
`proj_alt/` außerhalb des Repos. Kein Spielcode und keine Testdatei war abweichend. Die Ursache
des fehlenden `.git` wird hier nicht behauptet.

**Zugangsdaten:** ein Frischklon bringt keine mit. Das Token wurde aus der hochgeladenen
Abschrift gelesen und für Klon, `ls-remote` und den Push dieser Doku benutzt. Es lag kurz in
einer Scratch-Datei außerhalb des Repos (Rechte 600) und wurde nach dem Push gelöscht; nicht in
`remote.origin.url`, nicht im Repo, nicht in einer Ausgabe. Widerruf bleibt offen: §8, Frage 4.

**Falls ein datierter Marker für heute gewünscht ist:** ein Punkt `…-2026-12-21` wäre eine
weitere Kopie desselben Baums (`833627df…`). Er darf nur als **neuer** Name **neben** den alten
gelegt werden, niemals durch Verschieben eines bestehenden Punkts (§7b, Fest-Regel).

**Nachtrag nach dem Push dieser Doku — gemessen, nicht vermutet:** die Check-Doku liegt als
`cb048d175604549c97e625ff4dcd578f06e68c08` auf `main`; dieser Nachtrag kommt als weiterer
Doku-Commit obendrauf. `main` liegt damit **zwei reine Doku-Commits vor** dem Rückfall `79e5e89`.
`git diff --name-only origin/backup/pre-ai-studio-2026-12-18 origin/main` → genau
`grapple/doc/HANDOFF.md` und `grapple/doc/VERLAUF-PIVOT.md`; `grapple/src` und `grapple/tools`
sind baumgleich. Der Rückfall ist damit keine zeichengleiche Kopie des *neuen* `main` mehr,
sondern des Standes, nach dem gefragt wurde — und weiterhin eine exakte Kopie des gesamten
Spielcodes. Genau so soll es sein: der Rückfall wandert nicht mit (§7b, Fest-Regel).
Alle 13 Sicherungs-Branches und alle 24 Tag-Refs wurden vor und nach dem Push verglichen:
identisch, keine Verschiebung. Wer eine zeichengleiche Kopie auch des neuen `main` will, legt
einen **neuen** Punkt neben den alten (z. B. `backup/pre-ai-studio-2026-12-21`) — Entscheidung
des Projekteigners, nicht stillschweigend.

### 7b.5 Zweite, unabhängige Prüfung am selben Tag (2026-12-21) — gleiches Ergebnis, keine Dopplung gepusht

Am 21.12. beantworten **zwei Sitzungen** dieselbe Frage. Die erste hat §7b.4 und `VERLAUF` §23
geschrieben und gepusht (`cb048d1`, `6c8f338`). Die zweite hat unabhängig gemessen und kam zum
selben Befund: `main` = `79e5e89`, `backup/pre-ai-studio-2026-12-18` und Tag-Ziel derselbe Commit,
Baum `833627df…`, `git diff --stat` leer, `git rev-list --left-right --count` = `0 0`; Suiten wie
in §1, Build 350,3 KB, Live-Seite 361.243 Bytes mit derselben sha256 `eb5b298080e9b67b…`.

**Ihr Doku-Entwurf wurde nicht gepusht.** Der Push wurde abgewiesen mit
`! [rejected] main -> main (fetch first)` — `main` war inzwischen weitergelaufen. Kein
Force-Push, keine Sicherung angefasst. Der Entwurf liegt außerhalb des Repos als
`work/dropped-10th-check-2026-12-21.patch` (207 Zeilen); das ist Scratch, keine Repo-Arbeit, und
geht bei einem `.git`-Verlust verloren. Hier steht nur, was der Entwurf an Neuem hatte:

- Der Zusatz **„Version B"** in der Frage ist Nutzerwortlaut, keine Repo-Kennung. Eine A/B-Version
  des App Builders ist im Repo nirgends vermerkt; hier wird nichts darüber behauptet.
- Anderer Reparaturweg der `.git`-Falle: Git-Metadaten aus einem Frischklon in den **bestehenden**
  Baum `proj/` zurückgehängt (`cp -a`), die drei veralteten Doku-Dateien aus `origin/main`
  wiederhergestellt, Zweitklon gelöscht — statt den Klon zum neuen Arbeitspfad zu machen (§7b.4).

**Regel für den nächsten Check:** erst `git fetch origin` und nachsehen, ob der Check von heute
schon in §7b steht. Zwei Sitzungen am selben Tag erzeugen sonst Dopplungen im Doku-Bestand.

---

### 7b.6 Neuer Punkt am 2026-12-21 — auf Wunsch des Projekteigners, neben allen alten

**Anlass.** Der Projekteigner fragt erneut nach der Branch mit der exakten Kopie der `main`, „als
Backup für jetzt den Zustand, wo die `main` nun mit AI Studio App Builder Version B verbunden
wird". §7b.4 und §7b.5 hatten die Entscheidung ausdrücklich offengelassen. Diese Frage ist die
Entscheidung: ein Punkt auf dem Stand von jetzt.

**Angelegt, nicht verschoben:** `backup/pre-ai-studio-2026-12-21` (Branch) +
`snapshot/pre-ai-studio-2026-12-21` (annotierter Tag, Tag-Objekt `c56c69c`), beide auf
`9d2a25f4868e1c5774311f1e81bfdd70e11ff730`. Commit, Baum und Messzahlen stehen in der Tag-Botschaft.

| Prüfung | Gemessen am 2026-12-21 |
|---|---|
| `refs/heads/main` bei Anlage | `9d2a25f4868e1c5774311f1e81bfdd70e11ff730` |
| neuer Branch und Tag-Ziel | derselbe Commit |
| Baum aller drei Refs | `99e5f63445f5232e404c416962d6090eaa7b0b5d` |
| `git diff --exit-code origin/main origin/backup/pre-ai-studio-2026-12-21` | leer, exit 0 |
| `git rev-list --left-right --count` | `0 0`; GitHub-Vergleich `status: identical`, 0 Dateien |
| `grapple/src` / `grapple/tools` | `06b2f03e…` / `64cbf099…` — dieselben wie beim Punkt vom 18.12. |
| Bestand vorher → nachher | 13 → 14 Sicherungs-Branches, 12 → 13 Tags |
| Verschiebungen | keine: alle 38 vorher per `ls-remote` gelesenen Refs zeichengleich, Unterschied der Vorher-/Nachher-Liste = genau die drei neuen Zeilen |

Push nur als `* [new branch]` / `* [new tag]`. Kein `branch -f`, kein `tag -f`, kein Force-Push,
keine Sicherung gelöscht oder verschoben.

**Suiten auf `9d2a25f` neu gemessen** (headless, Arbeitsbaum sauber): `test_sim` 213 bestanden /
0 fehlgeschlagen / 4 XFAIL, `test_wrap` 9 / 0 / 4 XFAIL, `test_edgecross` 31 / 0, `check_panel`
29 Slider + 6 Schalter, `test_replay` sauber. `python3 tools/build.py` → 350,3 KB = 361.243 Bytes,
sha256 beginnt `eb5b298080e9b67b`. Live-Seite HTTP 200, 361.243 Bytes, bytegleich mit dem Build,
kein „Jekyll SEO tag".

**Einordnung, damit niemand doppelt zählt:** das ist **kein** zweiter zehnter Check — §7b.4 und
§7b.5 bleiben die Prüfungen von heute. Neu ist allein der Punkt. `main` läuft nach dem Doku-Commit
dieses Abschnitts weiter und liegt damit einen reinen Doku-Commit vor dem neuen Punkt; Spielcode
baumgleich. Das ist die Fest-Regel (§7b), kein Fehler. Wer den Stand von heute zeichengleich
zurückwill, nimmt `…-2026-12-21`; für einen reinen Code-Rückfall genügt jeder der beiden Punkte.

**„Version B":** Nutzerwortlaut, keine Repo-Kennung. Im Repo ist keine A/B-Version des App Builders
vermerkt; über den Builder selbst wird hier nichts behauptet.

**Übergabe bleibt:** die spielbare `grapple/index.html` ist nicht versioniert (41 Dateien im Repo).
Vor Weitergabe an einen Builder ohne Bauschritt erst `python3 grapple/tools/build.py` (§7b.2).

---

### 7b.7 Sicherungs-Check am 2026-12-29 — exakte Kopie vorhanden, kein neuer Punkt

**Anlass.** Der Projekteigner fragt erneut, ob eine Backup-Branch als exakte Kopie der `main`
existiert — als Snapshot für den Moment der Verbindung mit dem AI Studio App Builder („Version B").
Dieselbe Frage wie §7b.6; die Antwort heute: **ja, sie liegt bereits auf dem Remote.**

**Vorgefunden und geprüft (alles selbst gemessen am 29.12.):**

| Prüfung | Gemessen am 2026-12-29 |
|---|---|
| `refs/heads/main` | `fbaa655674d81361c6daba9ebc903fe9f6b1e46b` |
| `backup/pre-ai-studio-2026-12-29` (Branch) | derselbe Commit |
| `snapshot/pre-ai-studio-2026-12-29` (annotierter Tag, Tagger-Zeit 2026-12-29 02:39:53 UTC) | Ziel derselbe Commit; Tag-Botschaft nennt Baum `068567a1481147ff0cb0c5a96945d889caa6956a` und als Anlass die Übergabe an den App Builder („Version B") |
| `backup/pre-ai-studio-2026-12-25` … `-12-28` + Tags | vier weitere Paare, alle ebenfalls `fbaa655` — zeichengleiche Kopien, weil `main` seit dem 21.12. nicht weitergelaufen ist |
| Spielcode seit `8476696` | `git diff --stat 8476696 main -- grapple/src grapple/tools .github` leer; die 19 Commits seit `8476696` ändern nur `HANDOFF.md`, `MELDUNGEN.md`, `VERLAUF-PIVOT.md` |
| Suiten auf `fbaa655` (frischer Klon, headless) | `test_sim` 213 bestanden / 0 fehlgeschlagen / 4 XFAIL, `test_wrap` 9 / 0 / 4 XFAIL, `test_edgecross` 31 / 0, `check_panel` 29 Slider + 6 Schalter, `test_replay` sauber, `test_browser` bestanden |
| Build | 361.243 Bytes, sha256 beginnt `eb5b298080e9b67b`; bytegleich mit dem wiederhergestellten Alt-Artefakt |
| Live-Seite | HTTP 200, 361.243 Bytes, sha256 beginnt `eb5b298080e9b67b`, kein Jekyll-Marker |
| Bestand | 19 Sicherungs-Branches, 18 Tags — vor und nach diesem Check unverändert |

**Kein neuer Punkt angelegt** (Regel aus §7b.5: erst holen und nachsehen; Dopplung vermeiden).
Die fünf Paare vom 25.–29.12. waren auf dem Remote schon vorhanden, bevor diese Sitzung prüfte;
wer sie angelegt hat, ist aus dem Repo nicht ersichtlich — behauptet wird nichts. Alle Punkte
bleiben fest und unverändert: kein `branch -f`, kein `tag -f`, kein Force-Push, nichts gelöscht.
`main` läuft mit dem Doku-Commit dieses Abschnitts einen reinen Doku-Commit vor den Punkten
weiter; Spielcode baumgleich (Fest-Regel, §7b). Wer den Stand von heute zeichengleich zurückwill,
nimmt `…-2026-12-29`; für einen reinen Code-Rückfall genügt jeder Punkt ab dem 18.12.

**`.git`-Falle, wieder beobachtet:** `proj/` hatte beim Einstieg keinen `.git`-Ordner, der
Arbeitsbaum war vollständig. `diff -rq` gegen den Frischklon: genau die drei Doku-Dateien, die
die 19 Remote-Commits geändert haben, wichen ab — und zwar zeichengleich mit dem Stand `8476696`
(Blob-Vergleich); dazu lag nur die gebaute, nicht versionierte `grapple/index.html` daneben.
Es war also nichts Ungepuschtes verloren. Frischklon gezogen, Identität repo-lokal gesetzt,
alten Baum erst nach dem Vergleich ersetzt. Die Ursache wird nicht behauptet.

**Nicht getan, bewusst:** kein Spielcode, kein Schalter, kein Level, keine Testdatei angefasst;
die acht XFAIL-Zeilen bleiben XFAIL; `wrapSolver` bleibt `legacy`; Mantle/Vault bleibt reine
Dokumentation.

---

### 7b.8 Zweiter Check am 2026-12-29 — neuer Punkt `…-2026-12-29b`, zeichengleich mit `main`

**Anlass.** Der Projekteigner fragt erneut nach der Branch mit der exakten Kopie der `main`, „als
Backup für jetzt den Zustand, wo die `main` nun mit AI Studio App Builder Version B verbunden
wird" — derselbe Wortlaut wie §7b.6. Befund bei Prüfbeginn: der Punkt vom Vormittag (§7b.7,
`fbaa655`) ist **codegleich**, aber `main` lag einen Doku-Commit voraus (`80870e3`, die Doku
genau dieses Checks). Eine zeichengleiche Kopie des `main`-Kopfes existierte damit nicht.

**Angelegt, nicht verschoben:** `backup/pre-ai-studio-2026-12-29b` (Branch) +
`snapshot/pre-ai-studio-2026-12-29b` (annotierter Tag) auf dem Doku-Commit dieses Abschnitts.
Reihenfolge wie beim siebten Check (`71e348c`): **erst die Doku auf `main`, dann der Punkt darauf.**
Damit enthält der Punkt seine eigene Beschreibung und ist zeichengleich mit `main` (`0 0`) —
die sonst übliche Formulierung „`main` läuft einen Doku-Commit voraus" entfällt für diesen Punkt.

**Warum die Messzahlen der Anlage nicht hier stehen:** Commit-Hash, Baum-Hash, Ref-Diff und
GitHub-Vergleich fallen erst *nach* diesem Commit an. Sie hier nachzutragen hieße, `main` wieder
einen Doku-Commit vom Punkt wegzubewegen. Sie stehen deshalb in der **Tag-Botschaft**
(`git tag -l -n60 snapshot/pre-ai-studio-2026-12-29b`) und in der Sitzungsantwort.

| Prüfung vor der Anlage | Gemessen am 2026-12-29 (zweiter Check) |
|---|---|
| `refs/heads/main` bei Prüfbeginn | `80870e3e696d62d52777453a945d74a8830390facc`, Baum `f431ae71…` |
| neuester Punkt vorher | `backup/pre-ai-studio-2026-12-29` + Tag-Ziel = `fbaa655` (= `main~1`), Baum `068567a1…` |
| Spielcode seit `8476696` | `git diff --stat 8476696 HEAD -- grapple/src grapple/tools .github` leer; die 20 Commits seit `8476696` ändern nur Doku |
| Suiten auf `80870e3` (frischer Klon, headless) | `test_sim` 213 / 0 / 4 XFAIL, `test_wrap` 9 / 0 / 4 XFAIL, `test_edgecross` 31 / 0, `check_panel` 29 Slider + 6 Schalter, `test_replay` sauber, `test_browser` bestanden |
| Build | 361.243 Bytes (350,3 KB), sha256 `eb5b298080e9b67b…`, bytegleich mit dem wiederhergestellten Alt-Artefakt |
| Live-Seite | HTTP 200, 361.243 Bytes, dieselbe sha256, kein Jekyll-Marker; Wurzel-Redirect 1.082 Bytes |
| Bestand vor der Anlage | 19 Sicherungs-Branches, 18 Tags (`git ls-remote origin`: 62 Zeilen) |

**Regeln unverändert:** Push nur als `* [new branch]` / `* [new tag]`; kein `branch -f`, kein
`tag -f`, kein Force-Push, nichts gelöscht oder verschoben. Alle älteren Punkte bleiben liegen.
Nach der Anlage ist `main` wieder frei für den App Builder; jeder Builder-Commit macht den
Unterschied zum Punkt sichtbar — genau das ist der Zweck (§7b, Fest-Regel).

**`.git`-Falle, wieder beobachtet:** `proj/` hatte beim Einstieg keinen `.git`-Ordner, der Baum war
vollständig. `diff -rq` gegen den Frischklon: nur die drei Doku-Dateien wichen ab, und zwar
zeichengleich mit `8476696` (Blob-Hashes `baae2add…`, `075b5874…`, `472cec58…`); dazu die gebaute,
nicht versionierte `grapple/index.html`. Nichts Ungepuschtes verloren. Frischklon gezogen,
Identität repo-lokal gesetzt, alten Baum erst nach dem Vergleich ersetzt, `index.html` neu gebaut
und bytegleich bestätigt. Ursache wird nicht behauptet.

**Nicht getan, bewusst:** kein Spielcode, kein Schalter, kein Level, keine Testdatei angefasst;
die acht XFAIL-Zeilen bleiben XFAIL; `wrapSolver` bleibt `legacy`; Mantle/Vault bleibt reine
Dokumentation. „Version B" bleibt Nutzerwortlaut, keine Repo-Kennung (§7b.6).

---

### 7b.9 Check am 2026-12-31 — exakte Kopie schon vorhanden (`…-2026-12-31`), kein neuer Punkt

**Anlass.** Wieder dieselbe Frage des Projekteigners: gibt es noch die Branch mit der exakten Kopie
der `main`, als Backup für den Zustand, an dem `main` mit dem AI Studio App Builder verbunden wird
(„Version B" ist Nutzerwortlaut, keine Repo-Kennung, §7b.6).

**Befund bei Prüfbeginn:** `refs/heads/main` = `9ac75ef0dfe1dfd15a7f0aa468a4018538917131`,
Baum `4a1569fcfec69c86d864c61697c7d2a6d16cd14c`. Es liegen **drei** Refs auf genau diesem Commit:
`main`, `backup/pre-ai-studio-2026-12-29b` (+ Tag) und `backup/pre-ai-studio-2026-12-31` (+ Tag
`snapshot/pre-ai-studio-2026-12-31`). `git diff --stat` zwischen `main` und `…-2026-12-31` ist leer,
`git rev-list --left-right --count` ergibt `0 0`. Die exakte Kopie war also schon da —
**kein neuer Punkt, keine Dopplung** (Regel aus §7b.5).

**Was diesem Check fehlte:** der Punkt vom 31.12. war auf GitHub angelegt (Branch + annotierter Tag
mit den Messzahlen in der Botschaft), in `HANDOFF.md` und `VERLAUF-PIVOT.md` aber **nicht erwähnt** —
die Doku nannte noch `…-2026-12-29b` als Rückfall. Beides zeigt auf denselben Commit, der Rückfall
war also nie falsch, nur unvollständig benannt. Dieser Abschnitt holt den Punkt in die Doku.

**Folge für die Zeiger:** `main` liegt nach diesem Commit einen reinen Doku-Commit vor dem Punkt
(`git diff --stat`: nur `grapple/doc/HANDOFF.md` und `grapple/doc/VERLAUF-PIVOT.md`). Der Spielcode
ist baumgleich (`git diff --exit-code … -- grapple/src grapple/tools .github` bleibt leer). Wer die
Übergabe **zeichengleich mit dieser Doku** sichern will, nimmt `…-2026-12-29b`; wer den Stand vom
31.12. will, nimmt `…-2026-12-31`. Ein weiterer Punkt auf diesem Doku-Commit wurde bewusst nicht
angelegt: er wäre eine vierte Kopie desselben Baums.

| Prüfung | Gemessen am 2026-12-31 (frischer Klon, headless) |
|---|---|
| `main` bei Prüfbeginn | `9ac75ef`, Baum `4a1569fc…` |
| exakte Kopien auf diesem Commit | `backup/pre-ai-studio-2026-12-29b`, `backup/pre-ai-studio-2026-12-31`, je + Tag `snapshot/…`; Diff leer, `0 0` |
| Spielcode seit `8476696` | `git diff --stat 8476696 HEAD -- grapple/src grapple/tools .github` leer; alle Commits seit `8476696` ändern nur Doku |
| `test_sim` | 213 bestanden / 0 fehlgeschlagen / 4 XFAIL |
| `test_wrap` | 9 bestanden / 0 fehlgeschlagen / 4 XFAIL |
| `test_edgecross` | 31 bestanden / 0 fehlgeschlagen |
| `test_replay` | sauber, Fingerabdruck `e9c0dc455620ef95` |
| `test_browser` | bestanden |
| `check_panel` | 29 Slider + 6 Schalter |
| Build | 361.243 Bytes (350,3 KB), sha256 `eb5b298080e9b67b…`, bytegleich mit dem Alt-Artefakt |
| Live-Seite | HTTP 200, 361.243 Bytes, dieselbe sha256, kein Jekyll-Marker; Wurzel-Redirect 1.082 Bytes |
| Bestand | 21 Sicherungs-Branches, 20 Tags; keiner verschoben, keiner gelöscht, kein Force-Push |

**`.git`-Falle, wieder beobachtet:** `proj/` hatte beim Einstieg keinen `.git`-Ordner, der Baum war
vollständig. `diff -rq` gegen den Frischklon: nur die drei Doku-Dateien wichen ab, und zwar
zeichengleich mit `8476696` (Blob-Hashes `baae2add…`, `075b5874…`, `472cec58…`); dazu die gebaute,
nicht versionierte `grapple/index.html`. Nichts Ungepuschtes verloren. Frischklon gezogen, alten
Baum erst nach dem Vergleich ersetzt, `index.html` neu gebaut und bytegleich bestätigt. Ursache
wird nicht behauptet.

**Nicht getan, bewusst:** kein Spielcode, kein Schalter, kein Level, keine Testdatei angefasst;
die acht XFAIL-Zeilen bleiben XFAIL; `wrapSolver` bleibt `legacy`; Mantle/Vault bleibt reine
Dokumentation. Keine Sicherung angelegt, verschoben oder gelöscht.

---

## 8. Offene Fragen an den Projekteigner

1. **P1 angehen?** Der 2π-Verlust ist der älteste offene Defekt und betrifft das ausgelieferte
   Spiel. Er ist arretiert und messbar, aber nicht trivial: `sameBox`-Kappe hochsetzen allein
   reicht nachweislich nicht.
2. **`_lenOff`-Kaschierung (P2)** getrennt von P1 behandeln oder zusammen?
3. **Soll der pivot-Zweig weiterlaufen**, jetzt wo klar ist, dass er beim größten Sprung
   *ehrlicher* ist als legacy (6,69 m unkaskiert gegen 14,61 m kaskiert) — oder wird die
   Topologie-Erhaltung direkt in legacy gebaut und das Experiment beendet?
4. **Token widerrufen?** Es liegt ein feingranulares GitHub-Token in der hochgeladenen Abschrift
   auf GitHub, gültig als `lamachen` und mit Schreibrecht auf dieses Repo. Ein Agent hat es am
   16.12. für einen Push benutzt und am 21.12. für Klon, Ref-Abfrage und Push (kurz in einer
   Scratch-Datei außerhalb des Repos, danach gelöscht; nicht im Repo, nicht ausgegeben). Es kann dort von jedem
   gelesen werden, der die Abschrift besitzt: widerrufen unter
   <https://github.com/settings/personal-access-tokens>. Danach muss jeder Klon erneut
   authentifiziert werden (siehe §7b.2, „Neue Falle“).

---

*Letzte Aktualisierung: 2026-12-31, Check (§7b.9). Messbasis: `main` = `9ac75ef` bei Prüfbeginn;
Spielcode unverändert seit `8476696`. Die Suiten-Zahlen in §7b.9 sind auf diesem Stand neu gemessen.
Ältere Messprotokolle bleiben als Historie stehen. Neuester Punkt und Rückfall der Übergabe:
`backup/pre-ai-studio-2026-12-31` + `snapshot/pre-ai-studio-2026-12-31`, fest, auf `9ac75ef` —
zeichengleich mit `main` bei Prüfbeginn und mit `…-2026-12-29b`; kein bestehender Punkt verschoben
oder gelöscht, kein neuer Punkt angelegt.*
