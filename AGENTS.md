# AGENTS.md — xCodex Costs

Projekt: Userscript, das auf **chatgpt.com** das 5-Stunden- und das Wochenlimit anzeigt.
Vorbild/Referenz für Aufbau und Ton: `F:\001_Coding_Projekte\xDSH_Costs`.

## Harte Regeln

- **Nur lesen, nie schreiben.** Es werden ausschließlich `GET /api/auth/session` und
  `GET /backend-api/wham/usage` aufgerufen. Keine Modellaufrufe, keine Prompts, kein
  Verbrauch von Kontingent.
- **Keine Secrets im Skript.** Der `accessToken` wird zur Laufzeit aus der Sitzung geholt
  und nie gespeichert, geloggt oder an Dritte geschickt.
- **Eine Quelle der Wahrheit.** Parser-Logik steht zwischen `// #region PURE` und
  `// #endregion PURE`; `test/parse.test.mjs` extrahiert genau diesen Block. Keine
  Kopien der Logik in Tests oder Tools.
- **Semantik der Zahl:** angezeigt wird **„übrig"** (`100 − used_percent`), so wie es die
  ChatGPT-Seite tut. Nicht auf „verbraucht" umstellen, ohne die Beschriftung zu ändern.

## Fallstricke (schon einmal teuer erkauft)

1. **Tampermonkey-Negativliste blockiert die ganze Seite.** Steht `chatgpt.com` in
   Einstellungen → Sicherheit → Negativliste, startet dort **kein** Userscript — ohne
   Fehlermeldung. Symptom im Popup: „Teilweise durch Einstellungen eingeschränkt" und
   „Kein Userscript gestartet". Gegenprobe: ein Mini-Skript mit `console.log` importieren.
2. **Änderungen an der Negativliste per JS werden zurückgeschrieben.** Textfeld-Wert per
   `value =` setzen und `change` feuern reicht nicht — Tampermonkey hält die Konfiguration
   im Speicher und schreibt beim Neustart die alte Liste zurück. Nur eine echte Eingabe
   (Playwright `fill` auf dem Feld) überlebt.
3. **`/backend-api/wham/usage` verlangt den Bearer-Header.** Nur Cookies → HTTP 401
   (`{"detail": ...}`). Der Token kommt aus `/api/auth/session` (`accessToken`).
4. **Der Test-Browser ist nicht der Nutzer-Browser.** Der MCP-Browser nutzt
   `Chrome for Testing\User Data`, der Nutzer seinen normalen Chrome. Installationen und
   Einstellungen sind getrennt — nie vom einen auf das andere schließen.
5. **MCP-Upload nur aus dem Arbeitsverzeichnis.** `browser_file_upload` akzeptiert nur
   Pfade unter `...\DSH_Update_Start_Dateien\`; Datei vorher dorthin kopieren.
6. **`setInputFiles` mit derselben Datei zweimal** löst keinen zweiten Import aus — vorher
   `setInputFiles([])` (leeren), sonst bleibt der Bestätigungs-Tab aus.

## Veröffentlichung

| Feld | Wert |
|---|---|
| Greasy Fork | <https://greasyfork.org/de/scripts/603426-xcodex-costs> |
| Skript-ID | **603426** |
| Locale | `de` (für immer festgelegt) |
| Stand | v1.0.40, 2026-12-01 |

**Auto-Update (geprüft 2026-11-28 / 2026-12-01).** Greasy Fork synchronisiert den Quelltext
**automatisch** aus dem GitHub-Repo:

```
https://raw.githubusercontent.com/immerzu/xCodex-Costs/refs/heads/main/xcodex-costs.user.js
```

- Sync-Art: **Automatisch** (GF prüft regelmäßig auf eine höhere `@version`).
- **Beschreibung wird ebenfalls synchronisiert**, aus
  `https://raw.githubusercontent.com/immerzu/xCodex-Costs/refs/heads/main/description.md`
  (GF-Admin → „Standardmäßige zusätzliche Informationen", Markdown). Sie wird **je Version**
  übernommen — eine geänderte Beschreibung braucht deshalb eine neue `@version`.
- Die `refs/heads/main`-Form nutzen: GF hat bei der Kurzform `.../main/...` minutenlang die
  alte Fassung aus dem HTTP-Cache gesehen („keine Änderungen gefunden", 01.12.2026); mit
  `refs/heads` kam die neue Version sofort.
- **Kein manueller Upload nötig.** Version in `xcodex-costs.user.js` anheben und pushen;
  GF übernimmt den Stand selbst. Sofort anstoßen:
  <https://greasyfork.org/de/scripts/603426-xcodex-costs/admin>
  → „Jetzt aktualisieren und synchronisieren".
- **GitHub-Webhook ist hier nicht eingerichtet:** GF verlangt eine HMAC-Signatur mit dem
  Nutzer-Secret (`users/webhook-info`); ohne Secret antwortet der Endpunkt mit HTTP 403
  (geprüft 2026-11-28, GitHub-Hook wieder entfernt). Der 403-Hook aus 2026-08 bei xLoader
  und Co. ist aus demselben Grund wirkungslos — dort greift ebenfalls die GF-Automatik.
- **Nicht jsDelivr als Sync-Quelle verwenden** (früher so eingestellt): `cdn.jsdelivr.net/gh/...@main`
  liefert nach einem Push bis zu 12 h den alten Stand — GF sah dann tagelang die alte Version
  (so blieb GF am 28.11.2026 auf 1.0.37, obwohl 1.0.39 längst gepusht war). Raw-URL nutzen.

## Builds: Ablage in `1_Ausgabe/` (Dauerregel, Nutzeranweisung 2026-11-28)

Jeder fertige Build wird mit korrekter Version **zusätzlich** hier abgelegt:

```
1_Ausgabe/xcodex-costs-v<version>.user.js
```

- Quelle bleibt `xcodex-costs.user.js` im Wurzelordner; die Datei in `1_Ausgabe/`
  ist eine **unveränderte Kopie** genau dieses Stands (Byte-Gleichheit).
- Dateiname immer `xcodex-costs-v<version>.user.js`, Version = `@version` im Kopf.
- `1_Ausgabe/` ist in `.gitignore` (Versionskopie, nicht committen).
- Reihenfolge bei einer neuen Version: Version in der Datei anheben → Tests →
  Kopie nach `1_Ausgabe/` → Commit/Push/Release → GF-Upload.

## Prüfen vor „fertig"

```bash
node test/parse.test.mjs
```

Danach live: Badge auf chatgpt.com vorhanden, zweizeilig `⚡ 5h NN%` / `Wo. NN% · Wt HH:MM`,
keine Überlappung mit dem Composer, Tooltip vollständig, Screenshot in `out/`.
