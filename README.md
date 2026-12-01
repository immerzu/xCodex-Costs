# xCodex Costs

[Deutsch](#deutsch) · [Русский](#русский) · [English](#english)

Userscript für **Tampermonkey**: 5-Stunden-Limit und wöchentliches Limit des ChatGPT-Kontos
als schwebendes Badge auf **chatgpt.com** — plus die vorhandenen Reset-Gutscheine mit Ablauf.

![Badge](docs/badge.png)

---

## Deutsch

Drei Zeilen, ein Raster: Symbol | Label | Wert | Reset-Zeitpunkt. Das Badge ist
**162 px breit und in der Breite fest** — der Prozentwert steht direkt hinter dem Label.

| Zeile | Symbol | Bedeutung |
|---|---|---|
| 1 | ⚡ | 5-Stunden-Limit: Rest in % · Zeitpunkt der Rücksetzung |
| 2 | ● | Wöchentliches Limit: Rest in % · Zeitpunkt der Rücksetzung |
| 3 | ▣ / — | Reset-Gutscheine (nur Hinweis); Credits rechtsbündig als `CR 212` |

Ist das Limit erreicht, bleiben die Zahlen stehen und Zeile 3 zeigt den Status:

![Limit erreicht](docs/badge-limit.png)

- **`▣ Gutscheine verfügbar`** = es liegen kostenlose Limit-Resets bereit. Anzahl sowie Vergabe- und Ablaufdatum stehen im Tooltip.
- Angezeigt wird immer der **Rest** in Prozent (`100 − verbraucht`), wie auf der ChatGPT-Nutzungsseite.
- Farbe der Symbole nach dem **5-Stunden-Limit**: **grün ab 20 %**, **gelb 5–19 %**, **rot unter 5 %**.
- **Limit erreicht:** `⊘ Limit · N Gutscheine` — man sieht, welches Fenster leer ist und ob
  Reset-Gutscheine bereitliegen.
- Bedienung: **Klick** öffnet die Nutzungsseite in einem neuen Tab, **Ziehen** verschiebt das
  Badge, **Tooltip** zeigt Verbrauch, Restzeit, Plan, Credits und Gutschein-Ablauf.
- Aktualisierung: jede Minute, zusätzlich beim Tab-Fokus; ohne frischen Wert ⏳ nach 30 Minuten.

**Installation**

1. Tampermonkey im Browser.
2. [Greasy Fork](https://greasyfork.org/de/scripts/603426-xcodex-costs) → „Installieren"
   — oder `xcodex-costs.user.js` importieren (Hilfsmittel → „Aus Datei importieren").
3. `chatgpt.com` öffnen.

**Updates kommen automatisch:** Greasy Fork synchronisiert den Quelltext aus diesem Repo
(`raw.githubusercontent.com/…/main/xcodex-costs.user.js`); Tampermonkey holt die neue Version
von Greasy Fork. Kein manueller Upload nötig.

**Wichtig:** Steht `chatgpt.com` in Tampermonkeys Negativliste (Einstellungen → Sicherheit),
startet dort **kein** Userscript und das Badge bleibt unsichtbar.

---

## Русский

Три строки, один растр: символ | метка | значение | время сброса. Бейдж **шириной 162 px,
ширина фиксированная** — процент стоит сразу после метки.

| Строка | Символ | Значение |
|---|---|---|
| 1 | ⚡ | 5-часовой лимит: остаток в % · время сброса |
| 2 | ● | Недельный лимит: остаток в % · время сброса |
| 3 | ▣ | подарочные сбросы (только признак); кредиты справа как `CR 212` |

Если лимит исчерпан, числа остаются, а третья строка показывает статус:

![Лимит исчерпан](docs/badge-limit.png)

- **`▣ Gutscheine verfügbar`** — доступны бесплатные сбросы лимита. Количество, дата выдачи и дата истечения указаны в подсказке.
- Всегда показывается **остаток** в процентах (`100 − израсходовано`), как на странице использования ChatGPT.
- Цвет символов по **5-часовому лимиту**: **зелёный от 20 %**, **жёлтый 5–19 %**, **красный менее 5 %**.
- **Лимит исчерпан:** `⊘ Limit · N Gutscheine` — видно, какое окно пустое и есть ли подарочные сбросы.
- Управление: **клик** открывает страницу использования в новой вкладке, **перетаскивание**
  перемещает бейдж, **подсказка** показывает расход, план, кредиты и срок действия сбросов.
- Обновление: каждую минуту, дополнительно при фокусе вкладки; без свежих данных ⏳ через 30 минут.

**Установка**

1. Tampermonkey в браузере.
2. [Greasy Fork](https://greasyfork.org/de/scripts/603426-xcodex-costs) → «Установить»
   — или импортировать `xcodex-costs.user.js` (Hilfsmittel → «Aus Datei importieren»).
3. Открыть `chatgpt.com`.

**Обновления приходят автоматически:** Greasy Fork синхронизирует код из этого репозитория
(`raw.githubusercontent.com/…/main/xcodex-costs.user.js`), Tampermonkey забирает новую версию
с Greasy Fork. Ручная загрузка не нужна.

**Важно:** Если `chatgpt.com` есть в «негативном списке» Tampermonkey (Einstellungen →
Sicherheit), там **не запускается** ни один юзерскрипт и бейдж не появится.

---

## English

Three lines, one grid: symbol | label | value | reset time. The badge is **162 px wide with a
fixed width** — the percentage sits directly behind the label.

| Line | Symbol | Meaning |
|---|---|---|
| 1 | ⚡ | 5-hour limit: remaining % · when it resets |
| 2 | ● | Weekly limit: remaining % · when it resets |
| 3 | ▣ | reset credits (indicator only); credits right-aligned as `CR 212` |

When the limit is reached, the numbers stay and line 3 shows the status:

![Limit reached](docs/badge-limit.png)

- **`▣ Gutscheine verfügbar`** = free limit resets are available. Count, grant and expiry dates are in the tooltip.
- It always shows the **remaining** share in percent (`100 − used`), like ChatGPT's own usage page.
- Symbol colour follows the **5-hour limit**: **green from 20 %**, **yellow 5–19 %**, **red below 5 %**.
- **Limit reached:** `⊘ Limit · N Gutscheine` — shows which window is empty and whether reset credits are available.
- Usage: **click** opens the usage page in a new tab, **drag** moves the badge, **tooltip**
  shows usage, plan, credits and the expiry of reset credits.
- Refresh: every minute, plus on tab focus; without fresh data ⏳ marks the last value after 30 minutes.

**Install**

1. Tampermonkey in your browser.
2. [Greasy Fork](https://greasyfork.org/de/scripts/603426-xcodex-costs) → "Install"
   — or import `xcodex-costs.user.js` (Utilities → "Import from file").
3. Open `chatgpt.com`.

**Updates arrive automatically:** Greasy Fork syncs the source from this repository
(`raw.githubusercontent.com/…/main/xcodex-costs.user.js`); Tampermonkey pulls the new version
from Greasy Fork. No manual upload needed.

**Important:** If `chatgpt.com` is on Tampermonkey's block list (Settings → Security), **no**
userscript runs there and the badge stays invisible.

---

## Technik (DE)

Zwei Lese-Endpunkte, dieselben, die die Nutzungsseite selbst aufruft:

```
GET /api/auth/session        → accessToken (NextAuth-Sitzung)
GET /backend-api/wham/usage  → rate_limit.primary_window   (5 h,   18000 s)
                               rate_limit.secondary_window (7 Tage, 604800 s)
GET /backend-api/wham/rate-limit-reset-credits → expires_at der Gutscheine (nur bei Bedarf)
```

`Authorization: Bearer <accessToken>` ist Pflicht — ohne Header HTTP 401 (live geprüft
02.11.2026). Same-origin, Cookies gehen mit. **Kein API-Key, keine Modellaufrufe, kein Server,
kein Tracking** — der Token lebt nur im Speicher.

| Wann | Wie oft |
|---|---|
| im Hintergrund/Vordergrund | jede **Minute** |
| Tab bekommt Fokus | sofort, frühestens **15 s** nach dem letzten Versuch |
| ohne frischen Wert | nach **30 Minuten** ⏳ |

Die ChatGPT-Nutzungsseite selbst lädt die Werte **nur beim Öffnen** und aktualisiert danach
nicht mehr (gemessen 02.11.2026: 139 s, kein weiterer Abruf, auch nicht nach Tab-Wechsel).

**Test:** `node test/parse.test.mjs` — prüft die reinen Funktionen zwischen `// #region PURE`
und `// #endregion PURE`.

**Grenzen:** `/backend-api/wham/usage` ist intern und nicht dokumentiert; ändert er sich,
zeigt das Badge einen Fehlerzustand. Nach dem Abmelden: „Login nötig". Bei anderen Plänen
richten sich die Labels nach `limit_window_seconds` (18000 → 5 h, 604800 → Woche).

**Aufbau des Badges:** feste Breite `calc(21ch + 35px)` (≈ 162 px bei Consolas), Raster
`1,7 ch · 3,4 ch · 4,3 ch · 1fr` (Symbol · Label · Wert · Reset), dritte Zeile als eigene
Flex-Zeile. Die Breite hängt damit **nicht** am Text — weder fehlende Reset-Zeiten noch
`100 %` oder die Gutschein-Zeile verändern den Rahmen. Zu lange Texte werden abgeschnitten.

**Veröffentlichung:** Greasy Fork synchronisiert **automatisch** aus diesem Repo
(`raw.githubusercontent.com/immerzu/xCodex-Costs/main/xcodex-costs.user.js`). Ablauf pro Version:
Version in `@version` anheben → `node test/parse.test.mjs` → Kopie nach `1_Ausgabe/` →
Commit/Push → GitHub-Release `v<version>`. GF und Tampermonkey ziehen den Rest selbst.

**Dateien:** `xcodex-costs.user.js` (Skript) · `test/parse.test.mjs` (Tests) ·
`1_Ausgabe/` (Versionskopien, nicht im Repo) · `docs/` (Screenshots) ·
`CHANGELOG.md` (Verlauf) · `description.md` (GF-Beschreibung DE/RU/EN) · `AGENTS.md` (Arbeitsregeln).
