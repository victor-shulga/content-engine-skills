---
name: content-linkedin-strategy
description: Step 1 of the Content Engine flow. Build a machine-readable LinkedIn social selling strategy in Notion from a person LinkedIn profile + company site/LinkedIn — goals/KPI, ICP+persona, enemy+signature, content pillars (no quotas), offer audit for LinkedIn sellability, voice profile, viral levers, distribution playbook, backstory. Use when starting the content engine for a new client, or when the user asks to build a LinkedIn strategy, контент-стратегію, or voice profile for a person.
argument-hint: "<person-linkedin-url> <company-site-or-linkedin>"
---

# 01 · Strategy — LinkedIn-стратегія як конфіг

Перший крок Content Engine. Створює стратегічний документ у Notion за каноном
`${CLAUDE_PLUGIN_ROOT}/reference/strategy-template.md` (9 секцій). Це не PDF для клієнта,
а **конфіг для всіх наступних кроків**: секції 4, 6, 7 — машиночитні таблиці.

**Вхід:** `$ARGUMENTS` — LinkedIn-профіль людини + сайт або company-LinkedIn. Якщо чогось
бракує — запитай перед стартом.

## Збір даних

1. **Профіль людини (Apify):** `apimaestro/linkedin-profile-detail` (хедлайн, about, досвід) +
   `apimaestro/linkedin-profile-posts` (останні 50–100 постів). З постів витягни:
   - реальні мовні патерни автора (для Секції 6 — voice profile);
   - що вже працювало: топ-пости по engagement (пріори для Секцій 4 і 7);
   - біографічні факти-«патрони» з числами (для Секції 9).
   Якщо постів нема/мало — позначи «холодний акаунт», voice profile буде [ПРИПУЩЕННЯ]
   з калібруванням на перших 10 постах.
   Холодний акаунт → у стратегію додай план «Старт з нуля: перші 20 постів» з `reference/methodology.md` §2.7
   (порядок типів, адаптований під ICP і теми автора), а в Idea Pool по картці на кожен із 20 днів.
2. **Компанія:** сайт — скілом для скрапу сайту, якщо він встановлений (фолбек:
   WebFetch по ключових сторінках; SPA-фолбек: Apify `apify/website-content-crawler`).
   Company-LinkedIn — `scrapemint/linkedin-company-employees-scraper` (headcount, ролі).
3. **Документи клієнта:** запитай ICP-док і value prop. Є — то першоджерело для Секцій 2, 5.
   Нема — будуй припущення зі скрейпу і познач кожне **[ПРИПУЩЕННЯ]**.
4. **Реюз GTM-стратегії:** якщо клієнт є в Notion-базі «GTM Strategy» (плагін gtm-strategy) —
   Секції 2, 3, 5 адаптуй звідти, не дублюй роботу.
5. **Секція 5 — офер-аудит:** інвентаризація → скоринг LinkedIn-продажності (4 осі × 8 критеріїв
   з `strategy-template.md`) → гап-мапа драбини → рекомендації нових оферів [ПРИПУЩЕННЯ].
   Якщо драбини оферів нема — спершу виклич скіл `offer-ladder`, потім накладай скоринг.

## Побудова документа

Заповни всі 9 секцій за `strategy-template.md`, з правилами:

- **Секція 4 (пілари):** 3–5 піларів; кожен прив'язаний до viral lever
  (`${CLAUDE_PLUGIN_ROOT}/reference/methodology.md` §5) і до доказів компетенції, знайдених
  у п.1. БЕЗ жорстких квот — тільки funnel + день тижня; баланс тримає content-weekly-plan.
  Якщо у клієнта мало доказів — пілари на запасних стратегіях компетенції (methodology §2.3).
- **Ритм у Секції 4:** базуйся на methodology §2.5, але підлаштуй під commitment
  (3 пости/тиждень → Пн/Ср/Пт: TOFU-MOFU-BOFU-ротація; 4 → без другого TOFU).
  Формати не фіксуй — їх визначить тестування.
- **Секція 6 (voice):** список «що ніколи не пишемо» — мінімум 5 пунктів, з них
  частина універсальні (AI-кліше), частина — специфічні для людини (з аналізу постів).
- Хуки-приклади в піларах — за правилами `${CLAUDE_PLUGIN_ROOT}/reference/hook-bank.md`.

## Terms and plain-language output

<!-- glossary:start terms=content-pillar,tofu-mofu-bofu,viral-lever,signature-concept,enemy,voice-profile,competence-proof,offer-ladder,dream-outcome,fact-cartridges,idea-pool,linkedin-sellability,hook,matrix-expansion -->
Rules for every document a client or their team will read (review, roast, canvas, offer cards, instruction):

1. **Open with «Словник цього документа»**: only the terms that actually appear in it, at most 10, each as «термін: що це простими словами». Like the definitions section of a contract.
2. **No internal codes or letter scales in the text** (A/B/C, D L T E, BLEND numbers without words, Own/Shared/Generic, Z1.4, GATE 2.5, T1–T6). Write the meaning instead: «є цифра з клієнтом», not «A».
3. **Use the plain form from the table below.** English stays only for tool names and for copy that ships in English (promises, hooks, subject lines). If the document is in another language, translate the plain form, never the internal term.
4. **Do not score what cannot exist yet.** A block that depends on work not done (signal catalog, case studies, a previous step) gets «пропущено: спершу потрібно <що саме>», not a score.
5. **Every section of a review opens with one concrete action** («до наступного дзвінка: …»), then at most five lines of why. No paragraph that only restates the framework.


| Internal term (this skill) | Write for the reader | What it means |
|---|---|---|
| pillar, П1–П4 | тема-опора | Одна з 3–5 постійних тем автора; у документі пишемо назву теми словами, без кодів П1–П4. |
| TOFU / MOFU / BOFU, funnel | етап воронки: знайомство · інтерес · рішення | Показує, для кого пост: для тих, хто вас ще не знає, хто вже придивляється, або хто готовий купувати. |
| viral lever, lever | що змушує реагувати на пост | Причина, через яку люди читають і реагують: особиста історія, суперечлива думка, корисна інструкція тощо. |
| signature, signature concept | фірмова думка автора | Одна впізнавана ідея чи фраза, з якою автора асоціюють; вона повторюється в профілі й постах. |
| enemy | старий спосіб, який ви замінюєте | не конкурент, а звичка: власна команда, що тоне в переробках, «п'ять фрілансерів»; показує, чому новий спосіб кращий |
| voice profile, voice | манера письма автора | Як автор пише: слова, ритм, улюблені звороти і список того, чого він ніколи не пише. |
| competence proof | доказ, що автор у темі | Реальний досвід, цифра чи кейс автора; без нього пост на цю тему не пишемо. |
| offer ladder, tiers | драбина оферів | кілька оферів від безкоштовного до найдорожчого, які ведуть того самого клієнта до одного результату; на кожній сходинці він платить і довіряє більше |
| dream outcome | бажаний результат клієнта | як виглядає ситуація клієнта, коли проблему вирішено, його ж словами |
| факти-патрони | перевірені цифри автора | Біографічні й робочі цифри з джерелом, які можна ставити в пост і на креатив; інших цифр не вигадуємо. |
| Idea Pool | банк ідей | Таблиця в Notion з усіма ідеями для постів, з якої щотижня вибирають теми. |
| LinkedIn sellability scoring (4 axes × 8 criteria) | наскільки офер продається через LinkedIn | Оцінка кожного оферу: чи зрозуміло його пояснити в пості і чи захоче читач зробити перший крок. |
| hook, cold hook | гачок | перший рядок листа, через який людина читає далі |
| matrix-expansion | ідея з таблиці тем | Ідея, складена з комбінації теми й кута без живого сигналу; важить менше за ідею з дзвінка чи реального болю. |
<!-- glossary:end -->

## Вихід (Notion)

1. Якщо нема головної сторінки «Content Engine» — створи її + DB Idea Pool / Weekly Plans /
   Posts за `${CLAUDE_PLUGIN_ROOT}/reference/notion-schema.md`. Повідом користувачу ID
   для збереження в пам'ять.
2. Створи/онови сторінку **«🧭 {Client} · Strategy»** з 9 секціями.
3. В кінці документа — блок **«Відкриті питання»**: всі [ПРИПУЩЕННЯ] списком з питанням
   до клієнта на кожне.
4. Засій Idea Pool: 10–15 стартових ідей (по 2–3 на пілар) зі статусом `new`,
   Source = `matrix-expansion`, кожна з hook draft і competence proof.

## Definition of Done

- Всі 9 секцій заповнені; жодного «TBD» без позначки [ПРИПУЩЕННЯ].
- Секції 4, 6, 7 — таблицями (машиночитні).
- Voice profile містить ≥ 3 фірмові патерни з реальних постів (або позначений холодний акаунт).
- Пілари без квот: тільки funnel + день; ритм покриває commitment (N постів/тиждень).
- Idea Pool засіяний ≥ 10 ідеями, кожна проходить гейт competence proof.
- Блок «Відкриті питання» сформований; короткий summary повернуто користувачу.
