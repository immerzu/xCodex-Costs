Zeigt das **5-Stunden-Limit** und das **wöchentliche Limit** des ChatGPT-Kontos als schmales, schwebendes Badge unten rechts auf **chatgpt.com**.

- Läuft ausschließlich auf `chatgpt.com` und braucht nur Tampermonkey.
- Drei Zeilen, feste Breite (162 px), Werte direkt hinter dem Label:
  `⚡ 5h 77% · Mo 16:48` — Rest des 5-Stunden-Fensters und wann es zurückgesetzt wird.
  `● Wo. 17% · Mi 08:08` — Rest des Wochenfensters und wann es zurückgesetzt wird.
- Angezeigt wird immer der **Rest** in Prozent (`100 − verbraucht`), so wie es die ChatGPT-Nutzungsseite tut.
- **Dritte Zeile:** `▣ Gutschein verfügbar` bzw. `▣ Gutscheine verfügbar`, sobald kostenlose Limit-Resets bereitliegen. Anzahl, Vergabe- und Ablaufdatum stehen im Tooltip.
- **Credits:** Ist ein Credit-Guthaben vorhanden, steht es rechts in der dritten Zeile als `CR 212` (ohne Limit/Gutscheine: `Credits … CR 212`).
- **Farbe** der Symbole nach dem 5-Stunden-Limit: grün ab 20 % Rest, gelb 5–19 %, rot unter 5 %.
- **Limit erreicht:** Die Zahlen bleiben stehen, die dritte Zeile zeigt `⊘ Limit · N Gutschein(e)` — man sieht, welches Fenster leer ist und ob Reset-Gutscheine bereitliegen.
- **Bedienung:** Klick öffnet die Nutzungsseite in einem neuen Tab, Ziehen verschiebt das Badge (Position wird gemerkt), der Tooltip zeigt Plan, Verbrauch, Restzeit, Credits und für jeden Gutschein Vergabe- und Ablaufdatum.
- **Aktualisierung:** jede Minute und zusätzlich beim Tab-Fokus; ohne frischen Wert markiert ⏳ nach 30 Minuten den letzten Stand.
- **Nur Lesen, keine Kosten:** Es werden ausschließlich die Endpunkte aufgerufen, die die Nutzungsseite selbst nutzt (`/api/auth/session`, `/backend-api/wham/usage`, bei Bedarf die Reset-Gutscheine). Kein API-Key, keine Modellaufrufe, kein Server, kein Tracking; der Sitzungstoken bleibt im Speicher.
- **Updates** kommen automatisch: Greasy Fork synchronisiert den Quelltext aus dem GitHub-Repo, Tampermonkey zieht die neue Version von Greasy Fork.

Der Endpunkt ist intern und kann sich ändern — dann zeigt das Badge einen Fehlerzustand statt Zahlen; ohne Anmeldung steht dort „Login nötig". MIT-Lizenz.

Показывает **5-часовой лимит** и **недельный лимит** аккаунта ChatGPT в виде узкого плавающего бейджа в правом нижнем углу **chatgpt.com**.

- Работает только на `chatgpt.com` и требует лишь Tampermonkey.
- Три строки, фиксированная ширина (162 px), значение сразу после метки:
  `⚡ 5h 77% · Mo 16:48` — остаток 5-часового окна и время его сброса.
  `● Wo. 17% · Mi 08:08` — остаток недельного окна и время его сброса.
- Всегда показывается **остаток** в процентах (`100 − израсходовано`), как на странице использования ChatGPT.
- **Третья строка:** `▣ Gutschein verfügbar` или `▣ Gutscheine verfügbar`, если доступны бесплатные сбросы лимита. Количество, дата выдачи и дата истечения — в подсказке.
- **Кредиты:** при наличии баланса он стоит справа в третьей строке как `CR 212` (без лимита и сбросов: `Credits … CR 212`).
- **Цвет** символов зависит от 5-часового лимита: зелёный от 20 % остатка, жёлтый 5–19 %, красный менее 5 %.
- **Лимит исчерпан:** числа остаются на месте, третья строка показывает `⊘ Limit · N Gutschein(e)` — видно, какое окно пустое и есть ли подарочные сбросы.
- **Управление:** клик открывает страницу использования в новой вкладке, перетаскивание перемещает бейдж (позиция запоминается), подсказка показывает план, расход, оставшееся время, кредиты и для каждого сброса дату выдачи и истечения.
- **Обновление:** каждую минуту и дополнительно при фокусе вкладки; если свежих данных нет 30 минут, ⏳ помечает последнее значение.
- **Только чтение, без затрат:** запрашиваются лишь те эндпоинты, которые использует сама страница использования (`/api/auth/session`, `/backend-api/wham/usage`, при необходимости — подарочные сбросы). Без API-ключа, без вызовов моделей, без сервера и трекинга; токен сессии хранится только в памяти.
- **Обновления** приходят автоматически: Greasy Fork синхронизирует код из репозитория GitHub, Tampermonkey забирает новую версию с Greasy Fork.

Эндпоинт внутренний и может измениться — тогда бейдж показывает состояние ошибки вместо цифр; без входа отображается «Login nötig». Лицензия MIT.

Shows the **5-hour limit** and the **weekly limit** of the ChatGPT account as a narrow floating badge in the bottom right corner of **chatgpt.com**.

- Runs only on `chatgpt.com` and needs nothing but Tampermonkey.
- Three lines, fixed width (162 px), value directly behind the label:
  `⚡ 5h 77% · Mo 16:48` — remainder of the 5-hour window and when it resets.
  `● Wo. 17% · Mi 08:08` — remainder of the weekly window and when it resets.
- It always shows the **remaining** share in percent (`100 − used`), exactly like ChatGPT's own usage page.
- **Third line:** `▣ Gutschein verfügbar` or `▣ Gutscheine verfügbar` when free limit resets are available. Count, grant and expiry dates are in the tooltip.
- **Credits:** if a credit balance exists it appears right-aligned in the third line as `CR 212` (without limit/vouchers: `Credits … CR 212`).
- **Colour** of the symbols follows the 5-hour limit: green from 20 % remaining, yellow 5–19 %, red below 5 %.
- **Limit reached:** the numbers stay in place, the third line shows `⊘ Limit · N Gutschein(e)` — you see which window is empty and whether reset credits are waiting.
- **Usage:** click opens the usage page in a new tab, drag moves the badge (position is remembered), the tooltip shows plan, usage, time left, credits and grant/expiry date for every reset credit.
- **Refresh:** every minute, plus on tab focus; without fresh data ⏳ marks the last known state after 30 minutes.
- **Read-only, no cost:** it only calls the endpoints the usage page itself uses (`/api/auth/session`, `/backend-api/wham/usage`, and the reset credits when needed). No API key, no model calls, no server, no tracking; the session token stays in memory.
- **Updates** arrive automatically: Greasy Fork syncs the source from the GitHub repository, Tampermonkey pulls the new version from Greasy Fork.

The endpoint is internal and may change — in that case the badge shows an error state instead of numbers; when signed out it shows “Login nötig”. MIT license.
