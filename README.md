[qa_portfolio_v16.html](https://github.com/user-attachments/files/36900585/qa_portfolio_v16.html)
# qa-portfolio
Начинающий QA-инженер: функциональное, исследовательское и UX-тестирование веба, Android и Android TV. Нахожу баги на критических путях, снимаю и разбираю логи (ADB, logcat), приоритизирую по влиянию на бизнес, пишу воспроизводимые репорты с видео.
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>QA-портфолио — сравнительный аудит веб-приложений</title>
<style>
  :root{
    --paper:#FAF9F6; --ink:#1C232E; --teal:#0E7C7B; --teal-dk:#0A5F5E;
    --amber:#B45309; --muted:#5B6472; --line:#E3E1DA; --card:#FFFFFF;
    --mono:ui-monospace,'Cascadia Mono','JetBrains Mono',Consolas,monospace;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html{scroll-behavior:smooth}
  body{background:var(--paper);color:var(--ink);font-family:'PT Sans',Arial,sans-serif;font-size:17px;line-height:1.55}
  .wrap{max-width:980px;margin:0 auto;padding:0 22px}
  a{color:var(--teal)}
  h2{font-size:26px;margin:0 0 14px}
  h3{font-size:19px;margin:0 0 10px}
  section{padding:52px 0}
  .eyebrow{font-family:var(--mono);font-size:13px;letter-spacing:.12em;text-transform:uppercase;color:var(--teal);margin-bottom:10px}
  p{max-width:72ch}
  /* hero */
  header.hero{padding:64px 0 46px;border-bottom:1px solid var(--line);background:
    linear-gradient(transparent 0,transparent 100%);}
  .hero-grid{display:flex;gap:34px;align-items:flex-start;flex-wrap:wrap}
  .hero-grid>div:first-child{flex:1 1 420px}
  .hero h1{font-size:34px;line-height:1.2;margin:0 0 14px}
  .hero .sub{color:var(--muted);font-size:18px;max-width:56ch}
  .badges{display:flex;gap:8px;flex-wrap:wrap;margin-top:18px}
  .badge{font-family:var(--mono);font-size:12.5px;border:1px solid var(--line);border-radius:999px;padding:4px 12px;background:var(--card)}
  .stats{display:grid;grid-template-columns:repeat(2,minmax(120px,1fr));gap:12px;flex:0 1 320px}
  .stat{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:14px 16px}
  .stat b{display:block;font-size:28px;color:var(--teal-dk);font-variant-numeric:tabular-nums}
  .stat span{font-size:13px;color:var(--muted)}
  /* misc */
  .pill{display:inline-block;font-family:var(--mono);font-size:12.5px;border-radius:6px;padding:2px 9px;vertical-align:1px}
  .pill.major{background:#FDECE3;color:var(--amber);border:1px solid #F2C9A8}
  .pill.minor{background:#E8F2F1;color:var(--teal-dk);border:1px solid #BFDAD8}
  .pill.triv{background:#EFEFEA;color:#5B6472;border:1px solid var(--line)}
  .pill.info{background:#EDEBFA;color:#4C4A9E;border:1px solid #C9C5EE}
  .pill.na{background:#F3F4F6;color:#5B6472;border:1px solid var(--line)}
  .note{border-left:3px solid var(--teal);background:var(--card);padding:12px 16px;border-radius:0 10px 10px 0;margin:14px 0;color:var(--muted);font-size:15.5px}
  ul.clean{list-style:none;margin:12px 0;padding:0}
  ul.clean li{padding:7px 0 7px 26px;position:relative;border-bottom:1px dashed var(--line)}
  ul.clean li:last-child{border-bottom:0}
  ul.clean li::before{content:"";position:absolute;left:4px;top:15px;width:9px;height:9px;border:2px solid var(--teal);border-radius:2px}
  /* table */
  .tbl-wrap{overflow-x:auto;border:1px solid var(--line);border-radius:12px;background:var(--card)}
  table{border-collapse:collapse;width:100%;min-width:760px;font-size:15px}
  th{font-size:12.5px;font-family:var(--mono);text-transform:uppercase;letter-spacing:.07em;color:var(--muted);text-align:left;padding:12px 14px;border-bottom:2px solid var(--ink);white-space:nowrap}
  td{padding:12px 14px;border-bottom:1px solid var(--line);vertical-align:top}
  tr:last-child td{border-bottom:0}
  td.num{font-variant-numeric:tabular-nums;font-family:var(--mono);white-space:nowrap}
  tr:hover td{background:#F5F9F8}
  /* case blocks */
  .case{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:26px 28px;margin-top:18px}
  .case-head{display:flex;gap:14px;align-items:baseline;flex-wrap:wrap;margin-bottom:8px}
  .case-head h3{margin:0;font-size:22px}
  .case-meta{font-family:var(--mono);font-size:13px;color:var(--muted)}
  .cols{display:grid;grid-template-columns:1.1fr .9fr;gap:26px;margin-top:14px}
  @media(max-width:760px){.cols{grid-template-columns:1fr}.stats{flex:1 1 100%}.hero h1{font-size:27px}}
  .meter{height:8px;background:#EDEBE4;border-radius:6px;overflow:hidden;margin-top:6px}
  .meter i{display:block;height:100%;background:var(--teal)}
  .meter.amber i{background:var(--amber)}
  .kpi{font-family:var(--mono);font-size:13.5px;color:var(--muted);margin-top:4px}
  .anchor-card{border:1px solid var(--ink);border-radius:14px;padding:24px 26px;margin-top:16px;background:var(--card);position:relative}
  .anchor-card .tag{position:absolute;top:-12px;left:22px;background:var(--ink);color:#fff;font-family:var(--mono);font-size:12px;padding:3px 12px;border-radius:6px}
  code.uri{font-family:var(--mono);font-size:13.5px;background:#F1EFE8;border-radius:5px;padding:1px 7px;word-break:break-all}
  footer{border-top:1px solid var(--line);padding:34px 0 46px;color:var(--muted);font-size:14px}
  /* reveal */
  .rv{opacity:0;transform:translateY(14px);transition:opacity .5s ease,transform .5s ease}
  .rv.on{opacity:1;transform:none}
  @media (prefers-reduced-motion:reduce){.rv{opacity:1;transform:none;transition:none}html{scroll-behavior:auto}}
  .skip{position:absolute;left:-9999px}
  .skip:focus{left:12px;top:12px;background:#fff;padding:8px 14px;border-radius:8px}

  /* contacts */
  .contact-grid{display:grid;grid-template-columns:repeat(3,minmax(180px,1fr));gap:14px;margin-top:16px}
  .contact-card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:18px 20px}
  .contact-card .c-label{display:block;font-family:var(--mono);font-size:12.5px;text-transform:uppercase;letter-spacing:.08em;color:var(--muted);margin-bottom:6px}
  .contact-card b{font-size:19px}
  .contact-card a{font-size:17px;text-decoration:none;border-bottom:1px solid var(--line)}
  .contact-card a:hover{border-bottom-color:var(--teal)}
  @media(max-width:760px){.contact-grid{grid-template-columns:1fr}}
  @media print{
    *{-webkit-print-color-adjust:exact;print-color-adjust:exact}
    .rv{opacity:1 !important;transform:none !important}
    section{padding:22px 0}
    header.hero{padding:36px 0 26px}
    h2,h3,.eyebrow{break-after:avoid;page-break-after:avoid}
    .case,.anchor-card,.stat,.contact-card,.note,.contact-grid,.meter,.badge{break-inside:avoid;page-break-inside:avoid}
    footer{break-inside:avoid}
    .tbl-wrap{overflow:visible;border-radius:0}
    table{min-width:0;font-size:13px}
    th,td{padding:8px 9px}
    .pill{font-size:11.5px;padding:1px 7px}
    p{max-width:none}
  }
</style>
</head>
<body>
<a class="skip" href="#main">К содержанию</a>

<header class="hero">
  <div class="wrap hero-grid">
    <div>
      <div class="eyebrow">QA · Comparative web audit · 2026</div>
      <h1>Сравнительный аудит веб-, мобильных, Smart TV и API-систем: восемь кейсов, одна методология</h1>
      <p class="sub">Исследовательское тестирование продуктовых веб-приложений: триаж каждого кандидата контрольным прогоном, локализация дефектов до слоя (DOM / рендер / API) и аккуратные снятия с обоснованием.</p>
      <div class="badges">
        <span class="badge">75 тест-кейсов (108 прогонов)</span>
        <span class="badge">27 подтверждённых дефектов</span>
        <span class="badge">7 снятий + 1 Design limitation</span>
        <span class="badge">8 кейсов (5 веб/мобайл + 2 Smart TV + 1 API)</span>
      </div>
    </div>
    <div class="stats" aria-label="Ключевые цифры">
      <div class="stat"><b>75</b><span>уникальных кейсов, 0 Not Run</span></div>
      <div class="stat"><b>27</b><span>подтверждённых дефектов</span></div>
      <div class="stat"><b>8</b><span>снятий и Design limitation</span></div>
      <div class="stat"><b>2</b><span>якорных репорта</span></div>
    </div>
  </div>
</header>

<main id="main">
<section class="wrap" id="method">
  <div class="eyebrow">Методология</div>
  <h2>Триаж проверками, а не мнением</h2>
  <p>Каждый кандидат в баги закрывался контрольным прогоном, а не аргументацией «на глаз». Ниже — практики, которые прошли через все кейсы портфолио.</p>
  <div class="cols">
    <ul class="clean">
      <li><b>Чистая среда.</b> Подтверждение дефекта — в инкогнито без расширений; первичный прогон с расширениями помечается отдельно.</li>
      <li><b>Проверка в том же состоянии, где живёт дефект.</b> Поиск по DOM выполняется при открытом меню, а не на «свёрнутой» странице — иначе «0 совпадений» ничего не доказывает.</li>
      <li><b>Изоляция шагов.</b> Сценарий с несколькими действиями разбирается на отдельные репродукции, прежде чем формулировать root cause.</li>
    </ul>
    <ul class="clean">
      <li><b>Слияние по общему корню.</b> Симптомы одного компонента объединяются в один дефект с перечнем проявлений и перекрёстными ссылками.</li>
      <li><b>Отделение продуктовых ошибок от шума и ограничений.</b> Сторонние скрипты (аналитика, чаты) фильтруются; архитектурные ограничения (<code class="uri">Design limitation</code>) отделяются от багов; в сборках <code class="uri">Chrome dev</code> фиксируется рекомендация контрольной сверки на <code class="uri">Chrome Stable</code> / <code class="uri">Safari</code> / <code class="uri">Firefox</code>.</li>
      <li><b>Гигиена артефактов.</b> Полные URL, таймкоды видео, легенды перенумерации — чтобы реестр и доказательства сходились между собой.</li>
    </ul>
  </div>
</section>

<section class="wrap" id="cases" style="padding-top:8px">
  <div class="eyebrow">Сводка</div>
  <h2>Пять кейсов</h2>
  <div class="tbl-wrap">
    <table>
      <thead><tr><th>Кейс</th><th>Объект</th><th>Кейсы</th><th>Pass / Fail</th><th>Pass Rate</th><th>Дефекты</th><th>Якорный результат</th></tr></thead>
      <tbody>
        <tr><td><b>Telegram</b><br><span class="case-meta">Web A · Web K · MS Store Desktop · mobile</span></td>
            <td>Мессенджер, кросс-платформенное сравнение Web A vs Web K</td>
            <td class="num">33 <span class="case-meta">(×2)</span></td><td class="num">34 / 2</td><td class="num">51,5%</td>
            <td class="num"><span class="pill major">3 Major</span> <span class="pill minor">11 Minor</span> <span class="pill triv">4 Trivial</span></td>
            <td>18 подтверждённых; леджер из 4 пунктов (BUG-012 → BUG-018, BUG-015/016 Rejected, BUG-020)</td></tr>
        <tr><td><b>Onliner.by</b><br><span class="case-meta">чекаут</span></td>
            <td>Оформление и формы объявления</td>
            <td class="num">12</td><td class="num">7 / 5</td><td class="num">58,3%</td>
            <td class="num"><span class="pill major">1 Major</span> <span class="pill minor">4 Minor</span></td>
            <td>BUG-002 / BUG-ONLINER-002 — дублирование кода страны; BUG-007 — обрезка блока оплаты на 379×642 px</td></tr>
        <tr><td><b>Kufar</b><br><span class="case-meta">kufar.by/l · uslugi.kufar.by · Android 16</span></td>
            <td>Адаптивный кабинет, навигация, авторизация, поддомен услуг</td>
            <td class="num">7</td><td class="num">4 / 1</td><td class="num">57,1%</td>
            <td class="num"><span class="pill major">1 Major</span> <span class="pill info">1 Info</span></td>
            <td>BUG-KUFAR-001 — отсутствие пункта «Мои объявления» в компактном окне веб-браузера (эмуляция мобильного телефона 379 × 642)</td></tr>
        <tr><td><b>21vek.by</b><br><span class="case-meta">каталог · чекаут</span></td>
            <td>Воронка «каталог → корзина → чекаут»</td>
            <td class="num">15</td><td class="num">13 / 2</td><td class="num">86,7%</td>
            <td class="num"><span class="pill major">1 Major</span> <span class="pill info">1 Info</span></td>
            <td>BUG-01 — слияние двух проявлений фильтра цены в один корень</td></tr>
        <tr><td><b>Ozon</b><br><span class="case-meta">ozon.by · Android 16 · black-box</span></td>
            <td>Кросс-платформенный аудит: адаптив веба и мобильное приложение (v.13.36.1)</td>
            <td class="num">8</td><td class="num">5 / 2</td><td class="num">62,5%</td>
            <td class="num"><span class="pill major">2 Defect</span> <span class="pill na">1 Design lim.</span></td>
            <td>OZ-A16-01 (залипающий чекбокс фильтра) и OZ-WEB-01 (обрезка шапки и кнопок в узком окне)</td></tr>
      </tbody>
    </table>
  </div>
  <p class="note">Легенда Pass Rate: доля Pass от всех прогонов кейса. В Telegram чек-лист из 33 тест-кейсов пройден на двух клиентах (66 прогонов: Web A — 16 Pass, 14 Diff A vs K, — Fail, 2 Deferred, 1 N/A; Web K — 18 Pass, 11 Diff A vs K, 2 Fail, 1 Deferred, 1 N/A). Односторонние дефекты (в т.ч. BUG-018 и BUG-020) учтены в Diff, а статус Inferred отражает косвенные выводы; по исполненным Pass/Fail показатель Telegram — 94,4% (34/36). В Onliner учтены все 5 подтверждённых дефектов (7 Pass / 5 Fail, общий Pass Rate 58,3% по 12 проверкам; без 2 снятых кандидатов в знаменателе — 70,0%, 7/10). В Ozon 1 проверка закрыта как Design limitation (62,5% от всех 8 проверок; 71,4% без учёта Design limitation). Кейсы по Smart TV (инструментальный Deep Dive VOKA и продуктово-навигационный аудит Android TV 11) и автоматизация API-тестирования Azure Application Insights вынесены ниже отдельными треками без искусственного Pass Rate.</p>
</section>

<section class="wrap" id="telegram">
  <div class="eyebrow">Кейс 1 · закрыт</div>
  <h2>Telegram: кросс-платформенное сравнение Web A vs Web K</h2>
  <div class="cols">
    <div class="case rv">
      <div class="case-head"><h3>Метрики прогона</h3></div>
      <p class="kpi">33 тест-кейса (66 прогонов) · 0 Not Run</p>
      <ul class="clean">
        <li><b>Среда:</b> Windows 11 (64-bit), Chrome v.162.0.8222.0 (Dev), Telegram Web A v.2.3 (693, обычное окно) vs Web K v.13.0.7 (инкогнито); контрольные сверки с MS Store Desktop и Mobile.</li>
        <li><b>Web A — 33 кейса:</b> 16 Pass, 14 Diff A vs K, — Fail (дефекты A учтены в Diff), 2 Deferred, 1 N/A.</li>
        <li><b>Web K — 33 кейса:</b> 18 Pass, 11 Diff A vs K, 2 Fail, 1 Deferred, 1 N/A.</li>
        <li><b>Суммарно и реестр:</b> 34 Pass, 2 Fail; 18 подтверждённых дефектов — 3 Major в Web K (BUG-013, BUG-015 / NAV-02, BUG-019), 11 Minor, 4 Trivial; легенда статусов включает <code>Inferred</code>.</li>
      </ul>
      <div class="meter"><i style="width:51.5%"></i></div>
      <p class="kpi">Pass Rate 51,5% от всех прогонов · 94,4% по исполненным Pass/Fail (34/36)</p>
    </div>
    <div class="case rv">
      <div class="case-head"><h3>Триаж-леджер</h3></div>
      <ul class="clean">
        <li><b>BUG-012 → BUG-018 (EDT-05)</b> — дублирующие симптомы сброса локали слиты в один дефект, строка реестра удалена без потери доказательств.</li>
        <li><b>BUG-016 и BUG-015 (LAY-06)</b> — отклонены: BUG-016 оказался артефактом Device Toolbar (подтверждено шпаргалкой на developer.mozilla.org в обычном окне и инкогнито), кандидат по панели эмодзи (кнопка Backspace) отклонён до реестра.</li>
        <li><b>BUG-020 (NAV-04)</b> — подтверждён (Minor) сверкой Web A (<code class="uri">50</code> / <code class="uri">11 991</code>) с MS Store Desktop (<code class="uri">11 993</code>) и Mobile (<code class="uri">11 993</code>).</li>
        <li><b>BUG-002 (Trivial, MED-01)</b> — превью PNG-документа с UUID-именем (<code class="uri">13088d64-5908-433c-a324-f53cd9824a44.png</code>, <code class="uri">118.0 КБ</code>) отсутствует в отправке <code class="uri">18:08</code> и появляется в следующей отправке <code class="uri">18:09</code>; файл доступен и скачивается (учтено в Deferred прогона).</li>
      </ul>
      <p class="kpi">Сопоставление видео, снятого параллельно логам, — доказательная база фризов по таймкодам.</p>
    </div>
  </div>
</section>

<section class="wrap" id="onliner" style="padding-top:8px">
  <div class="eyebrow">Кейс 2 · закрыт</div>
  <h2>Onliner.by: чекаут и формы</h2>
  <div class="cols">
    <div class="case rv">
      <div class="case-head"><h3>Метрики прогона</h3></div>
      <p class="kpi">12 проверок · 7 Pass / 5 Fail</p>
      <ul class="clean">
        <li><b>5 подтверждённых дефектов:</b> BUG-002, BUG-003, BUG-004, BUG-006, BUG-007.</li>
        <li><b>Major:</b> BUG-002 / BUG-ONLINER-002 — вставка из буфера работает во всех формах с дублированием кода страны; кандидат по вставке на шаге входа закрыт как <code class="uri">by design</code> в пользу BUG-002.</li>
        <li><b>Адаптив (BUG-007):</b> горизонтальный скролл и обрезка блока оплаты на вьюпорте <code class="uri">379×642 px</code>.</li>
        <li><b>Сняты триажем:</b> BUG-001 и BUG-005 (2 из 5 кандидатов выведены из знаменателя в оценке 70,0%, 7/10).</li>
      </ul>
      <div class="meter"><i style="width:58.3%"></i></div>
      <p class="kpi">Pass Rate 58,3% (12 проверок) · 70,0% (7/10 без снятых)</p>
    </div>
    <div class="case rv">
      <div class="case-head"><h3>Инфраструктура и наблюдения</h3></div>
      <ul class="clean">
        <li><b>API и негативные проверки:</b> время ответов 27–347 мс, без 5xx; негативные сценарии корректно отдают <code class="uri">HTTP 422</code> — дефекты локализованы во фронте, а не в бэкенде.</li>
        <li><b>Состояние и слёт данных:</b> сохранение прогресса через <code class="uri">checkoutState</code> при перезагрузке; слёт данных фиксировался в двух независимых сессиях — наблюдение задокументировано с обеих репродукциями.</li>
      </ul>
    </div>
  </div>
</section>

<section class="wrap" id="kufar" style="padding-top:8px">
  <div class="eyebrow">Кейс 3 · закрыт</div>
  <h2>Kufar: адаптивный кабинет и навигация</h2>
  <div class="cols">
    <div class="case rv">
      <div class="case-head"><h3>Области и метрики</h3></div>
      <p class="kpi">7 кейсов · 4 Pass / 1 Fail · Pass Rate 57,1%</p>
      <ul class="clean">
        <li>Окружение: Mobile — POCO X6 Pro (Android 16, приложение Kufar); Web — Windows 11 (Google Chrome, режим инкогнито без расширений, DevTools: Network / Elements / Console, десктопное и компактное окно веб-браузера, эмуляция мобильного телефона <code class="uri">379 × 642</code>). Области: адаптивный кабинет / профиль <code class="uri">kufar.by/l</code>, навигация к «Моим объявлениям», авторизация / модалка входа, поддомен услуг <code class="uri">uslugi.kufar.by</code>.</li>
        <li><b>Fail (BUG-KUFAR-001):</b> в компактном окне веб-браузера (эмуляция мобильного телефона <code class="uri">379 × 642</code>) в меню профиля полностью отсутствует пункт «Мои объявления» (в десктопном окне браузера и приложении Android он есть).</li>
        <li><b>Pass:</b> доступ по прямому URL и нижнему таббару «Объявления», десктоп и Android, редирект/попап входа гостя; TC-04 услуг переведён в Pass.</li>
      </ul>
      <div class="meter"><i style="width:57.1%"></i></div>
    </div>
    <div class="case rv">
      <div class="case-head"><h3>Триаж и наблюдения</h3></div>
      <ul class="clean">
        <li><b>KUFAR-002 — Not a Bug / Info:</b> ручной ввод <code class="uri">uslugi.kufar.by</code> возвращает <code class="uri">DNS_PROBE_FINISHED_NXDOMAIN</code>, живого пути из продукта нет (рекомендован 301-редирект).</li>
        <li><b>Наблюдения:</b> «Услуги продвижения» выбивается стилистически; поле пароля без <code class="uri">autocomplete</code>; продуктовый эндпоинт <code class="uri">api.kufar.by/booking/v3/host</code> стабильно падает (<code class="uri">404</code>, видимого влияния на UI нет); шум сторонних скриптов (mindbox, metric.js, unload).</li>
      </ul>
    </div>
  </div>
</section>

<section class="wrap" id="21vek" style="padding-top:8px">
  <div class="eyebrow">Кейс 4 · закрыт</div>
  <h2>21vek.by: воронка «каталог → корзина → чекаут»</h2>
  <div class="cols">
    <div class="case rv">
      <div class="case-head"><h3>Метрики прогона</h3></div>
      <p class="kpi">15 кейсов · 13 Pass / 2 Fail · Pass Rate 86,7%</p>
      <ul class="clean">
        <li><b>Среда:</b> ПК Windows, Google Chrome (режим инкогнито без расширений, DevTools: Elements, Console).</li>
        <li><b>Сводка по цене (3-1-2, BUG-01 merged):</b> из 3 проверок фильтра цены 1 Pass и 2 Fail — оба проявления сведены в одно системное семейство.</li>
        <li><b>INFO-01 (Not a Bug):</b> High-кандидат «блокировка чекаута нового клиента» снят на свежей почте (<code class="uri">Catch Temp Mail</code>) в инкогнито: шаг <code class="uri">order/?steps=auth</code> проходит, модалка подтверждения телефона по SMS/Viber открывается; в леджере зафиксирована закрытая гипотеза первичного фейла.</li>
      </ul>
      <div class="meter"><i style="width:86.7%"></i></div>
    </div>
    <div class="case rv">
      <div class="case-head"><h3>Дефект фильтра цены</h3></div>
      <ul class="clean">
        <li>Перезапись ввода «До, Б» применённым значением; снап к минимуму категории (<code class="uri">72,50</code> при максимуме <code class="uri">6 154.00</code> в «Комодах и тумбах»), а также ввод <code class="uri">50</code> в «Корме для собак» (<code class="uri">filter[price][to]=50</code>) и откат «От, Б» (<code class="uri">12.80 → 12</code>) при редактировании.</li>
        <li>Ведущие нули (<code class="uri">0072.5</code> / <code class="uri">0072.50</code>); при изменении применённого фильтра в URL уходит нечисловое значение с ведущим пробелом: <code class="uri">filter[price][to]=%20172.5</code>.</li>
        <li>Следствие — <b>опустошение выдачи</b>: пользователь ограничивает цену сверху и получает пустой каталог.</li>
        <li>Root cause: немедленная перезапись ввода в клиентском обработчике фильтра без санитизации; в консоли <code class="uri">Violation</code> по <code class="uri">setTimeout</code>-обработчику из основного бандла <code class="uri">main-9da8ad80e8d2fff0.js</code>.</li>
        <li><b>Наблюдение (OBS-01):</b> поля фильтра («От, Б», «До, Б») без <code class="uri">label</code> («No label associated with a form field»); <code class="uri">unload</code>-депрекация и CORB от стороннего чата (<code class="uri">CraftTalk WebChat</code>) — шум.</li>
      </ul>
    </div>
  </div>
</section>

<section class="wrap" id="ozon" style="padding-top:8px">
  <div class="eyebrow">Кейс 5 · закрыт · 25.12.2026</div>
  <h2>Ozon: кросс-платформенный аудит (Android 16 vs Web)</h2>
  <div class="cols">
    <div class="case rv">
      <div class="case-head"><h3>Окружение и матрица проверок</h3></div>
      <p class="kpi">8 проверок · 5 Pass (вкл. 1 Pass + note) / 2 Fail / 1 Design limitation · Pass Rate 62,5%</p>
      <ul class="clean">
        <li><b>Android 16:</b> 3-кнопочная навигация, тёмная тема, автоповорот включён, приложение <code class="uri">Ozon 13.36.1 (2715)</code>.</li>
        <li><b>Web:</b> <code class="uri">ozon.by</code> в <code class="uri">Google Chrome 152.0.8222.0 dev (64-bit)</code>, включая узкое окно / <code class="uri">split-screen</code>.</li>
        <li><b>Границы аудита (black-box):</b> без доступа к исходному коду, <code class="uri">targetSdk</code>, внутренним стендам и серверным логам; из-за сборки <code class="uri">Chrome dev</code> рекомендована контрольная проверка на <code class="uri">Chrome Stable</code> / <code class="uri">Safari</code> / <code class="uri">Firefox</code>.</li>
        <li><b>Матрица статусов:</b> навигация «Назад», тёмная тема и иконки, сеть/офлайн, фон/восстановление сессии — <b>Pass</b>; <code class="uri">Deep links</code> и возврат (Telegram → Mozilla → Ozon, «Назад» ведёт на главный экран через синтетический стек) — <b>Pass + note</b>; поворот экрана и <code class="uri">split-screen</code> (главный экран и фильтры зафиксированы в портрете, альбомный режим только для плеера) — <b>Design limitation</b>.</li>
      </ul>
      <div class="meter"><i style="width:62.5%"></i></div>
    </div>
    <div class="case rv">
      <div class="case-head"><h3>Подтверждённые дефекты и особенности</h3></div>
      <ul class="clean">
        <li><b>OZ-A16-01 (Android 16):</b> залипающая галочка фильтра — пункт «Зубные пасты и порошки» не снимается повторным тапом; сброс возможен только через «Все категории» или «Отмена».</li>
        <li><b>OZ-WEB-01 (Web, ozon.by):</b> в узком окне обрезается шапка, строка поиска уходит за край экрана, кнопки входа, заказов, избранного и корзины недоступны без разворачивания окна (Fail в проверке синхронизации и адаптива веба).</li>
        <li><b>Разграничение с не-багами:</b> блокировка автоповорота вне видеоплеера и возврат на главный экран по кнопке «Назад» после deep link зафиксированы как особенности архитектуры приложения, а не дефекты рендера.</li>
      </ul>
    </div>
  </div>
</section>

<section class="wrap" id="voka" style="padding-top:8px">
  <div class="eyebrow">Кейс 6 · Diagnostics / Deep Dive</div>
  <h2>VOKA (Android TV / TCL Realtek): диагностика VOD-плеера и логов <code class="uri">logcat</code></h2>
  <div class="cols">
    <div class="case rv">
      <div class="case-head"><h3>Стек, захват и доказательная база</h3></div>
      <p class="kpi">Инструментальный разбор · <code class="uri">adb logcat</code> + PowerShell 5.1 · без метрики Pass Rate</p>
      <ul class="clean">
        <li><b>Сбор логов и пайплайн:</b> адаптация захвата под ограничения PowerShell 5.1 (<code class="uri">.\adb.exe</code>, <code class="uri">Select-String</code>, <code class="uri">Tee-Object</code>); разделение кросс-платформенной гипотезы и аппаратной диагностики (<code class="uri">OMX_VDEC</code>, <code class="uri">MediaCodec</code>, <code class="uri">TGuardMemoryManager</code>, <code class="uri">PlayerViewModel</code>).</li>
        <li><b>Синхронизация артефактов:</b> покадровая сверка записи экрана и <code class="uri">logcat</code> со сдвигом <code class="uri">+2,0 с</code> (видео начато на 2 с раньше лога), таблица корреляции и график деградации: <code class="uri">16:51:48.171</code> (flush <code class="uri">OMX_VDEC</code>), <code class="uri">16:51:48.469</code> (<code class="uri">detachVideoSurface timed out after 300ms</code>), <code class="uri">16:52:23.473</code> (<code class="uri">switch[33] launch_started</code>), всплеск <code class="uri">6 → 66 → 6</code> drop-ov за 2 с и финальный flush (<code class="uri">+6 drop-ov</code>).</li>
        <li><b>Опровержение краша и границы:</b> сверка с <code class="uri">voka_crash_clean.txt</code> исключила <code class="uri">FATAL EXCEPTION</code> / <code class="uri">SIGSEGV</code> и убийство процесса менеджером памяти; учтена ручная пауза в контрольном прогоне и план добора логов для воспроизведения авто-вылета.</li>
      </ul>
    </div>
    <div class="case rv">
      <div class="case-head"><h3>Локализация и выводы</h3></div>
      <ul class="clean">
        <li><b>Аппаратный декодер:</b> сбросы кадров (<code class="uri">frame dropped</code>) локализованы до <code class="uri">OMX.realtek.video.decoder</code> (<code class="uri">OMX_VDEC</code>).</li>
        <li><b>Адаптивный битрейт (ABR):</b> зафиксирован циклический даунгрейд кропа <code class="uri">1280×720 → 854×480</code> (с переходами между разрешениями) при удержании <code class="uri">720p</code> в ручном режиме выбора качества.</li>
        <li><b>Роль в портфеле:</b> дополняет функциональные веб- и мобильные аудиты диагностикой ниже UI-слоя — на уровне системных логов, медиа-пайплайна и аппаратного декодирования.</li>
      </ul>
    </div>
  </div>
</section>

<section class="wrap" id="smart-tv-nav" style="padding-top:8px">
  <div class="eyebrow">Кейс 7 · Smart TV / Android TV 11</div>
  <h2>Android TV 11: продуктово-навигационный аудит (VOKA / Кинопоиск vs YouTube)</h2>
  <div class="cols">
    <div class="case rv">
      <div class="case-head"><h3>Стенд, границы и триаж</h3></div>
      <p class="kpi">Smart TV · Android TV 11 · Ethernet · <code class="uri">black-box</code> без <code class="uri">logcat</code></p>
      <ul class="clean">
        <li><b>Паспорт стенда и контрольный ориентир:</b> TCL Smart TV Pro (Android TV 11, без внешней приставки), проводное подключение (Ethernet), <code class="uri">black-box</code> аудит без доступа к <code class="uri">logcat</code>, профилировщику CPU/RAM и внутренним метрикам CDN; эталон — YouTube.</li>
        <li><b>Платформенный триаж (OS-level behavior):</b> перехват аппаратной кнопки микрофона на пульте системным голосовым ассистентом Android TV зафиксирован как поведение уровня ОС (<code class="uri">OS-level behavior</code>), а не дефект приложения или плеера.</li>
        <li><b>Сценарии эксплуатации:</b> проверены навигация D-pad, сворачивание через <code class="uri">Home</code>, восстановление сессии и межустройственная синхронизация (<code class="uri">TV ↔ Mobile</code>).</li>
      </ul>
    </div>
    <div class="case rv">
      <div class="case-head"><h3>Подтверждённые дефекты</h3></div>
      <ul class="clean">
        <li><b>KP-ATV-01 (Medium):</b> нарушение стека навигации — выход на рабочий стол Android TV при «Назад» из поиска («Фива») вместо возврата в поиск или боковое меню; ломает базовое ожидание пользователя и требует повторного запуска клиента (оформлен с шагами и артефактами).</li>
        <li><b>VK-ATV-01 (Medium, в отчёте: Minor):</b> долгий холодный запуск (~5 с) и задержка отклика UI на D-Pad (~6 с против ~1 с в Кинопоиске) при стабильном <code class="uri">1080p</code> без фризов на TCL Smart TV Pro (Android TV 11, Ethernet).</li>
        <li><b>VK-ATV-02 (Medium, в отчёте: Minor):</b> нарушение safe zone / визуальная подрезка заголовка «Настройки» в правой панели оверлея плеера по верхней границе экрана.</li>
        <li><b>Роль в портфеле:</b> закрывает продуктово-навигационный слой тестирования Smart TV и дополняет аппаратно-логовóй Deep Dive по VOKA.</li>
      </ul>
    </div>
  </div>
</section>

<section class="wrap" id="api-telemetry" style="padding-top:8px">
  <div class="eyebrow">Кейс 8 · API / Automation</div>
  <h2>Azure Application Insights: автоматизация API-тестирования конфигурации телеметрии</h2>
  <div class="cols">
    <div class="case rv">
      <div class="case-head"><h3>Стек, объём и прогон</h3></div>
      <p class="kpi">Postman v2.1 · Collection Runner / Newman · 10/10 PASSED · 4s 971ms (avg 137 ms)</p>
      <ul class="clean">
        <li><b>Контекст:</b> развитие технического аудита Telegram Web — воспроизводимая коллекция <code class="uri">Azure Telemetry API</code> (<code class="uri">postman_collection v2.1</code>) для контрактного, негативного и инфраструктурного тестирования эндпоинтов <code class="uri">ai.config.1.cfg.json</code>, <code class="uri">data.stats.monitor.azure.com/cfg/v1.json</code> и негативного пути <code class="uri">404-test-999.cfg.json</code>.</li>
        <li><b>Матрица TC-01..TC-10:</b> контракт и структура статического/динамического конфигов (<code class="uri">ver</code>, <code class="uri">enabled</code>, <code class="uri">FeatureOpt.iKeyUsage</code>), регрессия версии, троттлинг, проверка цепочки, условная проверка UUID и CORS-заголовков, <code class="uri">404</code>, кэширование/сжатие CDN и запрет <code class="uri">DELETE</code> (<code class="uri">403</code>/запрет метода).</li>
        <li><b>Результат:</b> финальный прогон в Collection Runner полностью зелёный — <code class="uri">10/10 PASSED</code>, 0 Failed, 0 Skipped, 0 Errors, <code class="uri">TC-01..TC-07</code> 200 OK (15–88 ms), <code class="uri">TC-08</code> 404 Not Found (465 ms), <code class="uri">TC-09</code> 200 OK (22 ms), <code class="uri">TC-10</code> 403 Forbidden (646 ms).</li>
      </ul>
    </div>
    <div class="case rv">
      <div class="case-head"><h3>Архитектурные решения и нюансы</h3></div>
      <ul class="clean">
        <li><b>Устойчивость к flakiness:</b> учтён точный формат <code class="uri">iKeyUsage</code>, проверки типов (<code class="uri">number</code>, <code class="uri">boolean</code>, <code class="uri">string</code>) и ветвления для опционального <code class="uri">config.stats.iKey</code>.</li>
        <li><b>Классификация CDN/CORS (TC-07):</b> публичный <code class="uri">Access-Control-Allow-Origin: *</code> трактуется как штатное поведение среды, а не дефект безопасности (в актуальном скрипте оставлена проверка на опасную комбинацию wildcard с <code class="uri">Access-Control-Allow-Credentials: true</code> и утечки <code class="uri">iKey</code>).</li>
        <li><b>Гигиена выгрузки:</b> убраны черновые дубли, выровнена нумерация <code class="uri">TC-01..TC-10</code>, в <code class="uri">request.description</code> прописан <code class="uri">&lt;cfgUrl&gt;</code> с фиксацией пустого <code class="uri">collection.variable</code> перед активным окружением.</li>
      </ul>
    </div>
  </div>
</section>

<section class="wrap" id="anchors" style="padding-top:8px">
  <div class="eyebrow">Якорные репорты</div>
  <h2>Два дефекта, которые стоит смотреть первыми</h2>

  <div class="anchor-card rv">
    <span class="tag">DOM-локализация</span>
    <h3>BUG-KUFAR-001 · Major — пункт «Мои объявления» отсутствует в компактном окне веб-браузера</h3>
    <p>В компактном окне веб-браузера (эмуляция мобильного телефона <code class="uri">379 × 642</code>) в открытом меню профиля отсутствует пункт «Мои объявления»: поиск по Elements даёт 0 совпадений по «my-ads» при отрендеренных соседних пунктах («Мои бронирования», «Онлайн-запись»). Раздел при этом работоспособен по прямому URL и через нижний таббар «Объявления», API-запросы карточки (<code class="uri">118136345</code>) и счётчиков возвращают 200 OK, а в широком окне десктоп-браузера и Android-приложении пункт присутствует. Формулировка «отсутствует в DOM» вместо «не отображается» локализует дефект до слоя условного рендера — разработчик ищет не в CSS, а в сборке компонента меню.</p>
  </div>

  <div class="anchor-card rv">
    <span class="tag">Слияние по корню</span>
    <h3>BUG-01 · Major (merged) — фильтр цены 21vek.by опустошает выдачу</h3>
    <p>Ручной ввод перезаписывается асинхронным состоянием фильтра: значение схлопывается к минимуму категории (<code class="uri">72,50</code> в «Комодах и тумбах», а также проверка с вводом <code class="uri">50</code> в «Корме для собак»), поле «От, Б» откатывается (<code class="uri">12.80 → 12</code>), в URL уходит нечисловое значение с ведущим пробелом, а применённый фильтр отдаёт пустой каталог. Два первоначальных кандидата (сводка 3-1-2) слиты в один дефект после контрольных прогонов; «случайность цифры» опровергнута стабильностью порога <code class="uri">72,50</code> и подтверждением границ выдачи по плейсхолдерам после сортировки «Сначала дорогие».</p>
  </div>
</section>

<section class="wrap" id="totals">
  <div class="eyebrow">Итоги</div>
  <h2>Что показывает портфель</h2>
  <div class="cols">
    <ul class="clean">
      <li><b>Сквозные цифры:</b> 8 кейсов (5 сравнительных веб/мобайл-аудитов + 2 трека по Smart TV / Android TV + автоматизация API Azure Telemetry), 75 уникальных тест-кейсов (108 прогонов с учётом двух клиентов Telegram), 27 подтверждённых дефектов в сводной таблице + 3 дефекта Smart TV (<code class="uri">KP-ATV-01</code>, <code class="uri">VK-ATV-01</code>, <code class="uri">VK-ATV-02</code>), 7 снятий с обоснованием, 1 <code class="uri">Design limitation</code> и 1 <code class="uri">OS-level behavior</code>.</li>
      <li><b>Триаж как навык:</b> в каждом кейсе есть как минимум одно корректное снятие — от «блокирующего» бага до артефактов Device Toolbar и by design снапа фильтра.</li>
      <li><b>Локализация до слоя:</b> DOM (Kufar), состояние компонента (21vek), фронт vs API (Onliner), клиентский плеер / воркеры (Telegram), адаптив шапки и состояние чекбоксов фильтра в <code class="uri">black-box</code> аудите (Ozon), аппаратный видеодекодер <code class="uri">OMX.realtek.video.decoder</code> / <code class="uri">OMX_VDEC</code> и <code class="uri">logcat</code> (VOKA, Android TV), D-pad навигация, задержка UI и safe zone оверлея Smart TV (<code class="uri">KP-ATV-01</code>, <code class="uri">VK-ATV-01</code>, <code class="uri">VK-ATV-02</code>), контрактные и негативные проверки API в Postman/Newman (<code class="uri">TC-01..TC-10</code>).</li>
    </ul>
    <ul class="clean">
      <li><b>Исследовательский подход окупается:</b> сценарий «новый покупатель с нуля» выявил самый серьёзный кандидат кейса 21vek — и был снят чистым прогоном.</li>
      <li><b>Открытые пункты финализации:</b> унификация двойной нумерации Onliner (BUG-002 / BUG-ONLINER-002) и дубля BUG-KUFAR-001 (компактное окно веб-браузера (эмуляция мобильного телефона 379 × 642) vs рассинхронизация ЛК), повторяемость 404 <code class="uri">api.kufar.by/booking/v3/host</code>, сетевой фрагмент для 21vek.</li>
    </ul>
  </div>
</section>
</main>

<section class="wrap rv" id="contacts">
  <div class="eyebrow">Контакты</div>
  <h2>Связаться</h2>
  <div class="contact-grid">
    <div class="contact-card">
      <span class="c-label">Автор</span>
      <b>Наталья</b>
    </div>
    <div class="contact-card">
      <span class="c-label">E-mail</span>
      <a href="mailto:radenata74@gmail.com">radenata74@gmail.com</a>
    </div>
    <div class="contact-card">
      <span class="c-label">Telegram</span>
      <a href="https://t.me/radenata74">@radenata74</a>
    </div>
  </div>
</section>

<footer class="wrap">
  Наталья · radenata74@gmail.com · @radenata74<br>
  Подготовлено в рамках сравнительного аудита веб-приложений, декабрь 2026. Все дефекты подтверждены в чистой среде (инкогнито без расширений); снятия оформлены в триаж-леджерах кейсов.
</footer>

<script>
(function(){
  var els=document.querySelectorAll('.rv');
  if(!('IntersectionObserver' in window)){els.forEach(function(e){e.classList.add('on')});return}
  var io=new IntersectionObserver(function(en){en.forEach(function(x){if(x.isIntersecting){x.target.classList.add('on');io.unobserve(x.target)}})},{threshold:.12});
  els.forEach(function(e){io.observe(e)});
})();
</script>
</body>
</html>
