<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#07080c" />
  <meta name="description" content="Информационный сайт о криптовалюте, блокчейне, смарт-контрактах, межсетевых мостах, реальных инцидентах и безопасности цифровых денег." />
  <title>Криптовалюта и блокчейн: надёжность цифровых денег</title>
  <style>
    :root {
      --bg: #06070b;
      --bg-2: #0a0f19;
      --surface: rgba(16, 20, 33, 0.76);
      --border: rgba(255, 255, 255, 0.09);
      --border-strong: rgba(255, 255, 255, 0.14);
      --text: #eef2ff;
      --muted: #a8b0c6;
      --accent: #ffb000;
      --shadow: 0 24px 70px rgba(0, 0, 0, 0.45);
      --radius: 24px;
      --container: min(1180px, calc(100% - 32px));
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; scroll-padding-top: 92px; }

    body {
      margin: 0;
      font-family: Inter, system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
      color: var(--text);
      background:
        radial-gradient(circle at top left, rgba(139, 92, 246, 0.18), transparent 30%),
        radial-gradient(circle at 80% 18%, rgba(255, 176, 0, 0.14), transparent 24%),
        radial-gradient(circle at 50% 110%, rgba(52, 211, 153, 0.08), transparent 28%),
        linear-gradient(180deg, var(--bg) 0%, var(--bg-2) 100%);
      overflow-x: hidden;
      min-height: 100vh;
    }

    body::before {
      content: "";
      position: fixed;
      inset: 0;
      pointer-events: none;
      background-image:
        linear-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255,255,255,0.03) 1px, transparent 1px);
      background-size: 42px 42px;
      mask-image: linear-gradient(to bottom, rgba(0,0,0,0.85), transparent 95%);
      opacity: 0.24;
      z-index: 0;
    }

    a { color: inherit; }

    .skip-link {
      position: absolute;
      left: -9999px;
      top: 12px;
      z-index: 100;
      padding: 12px 16px;
      border-radius: 999px;
      background: #fff;
      color: #111;
      text-decoration: none;
    }
    .skip-link:focus { left: 12px; }

    .container {
      width: var(--container);
      margin: 0 auto;
      position: relative;
      z-index: 1;
    }

    .navbar {
      position: sticky;
      top: 0;
      z-index: 20;
      backdrop-filter: blur(18px);
      background: rgba(6, 8, 14, 0.66);
      border-bottom: 1px solid rgba(255,255,255,0.06);
    }

    .nav-inner {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
      padding: 16px 0;
      text-align: center;
    }

    .site-title {
      font-weight: 800;
      letter-spacing: 0.04em;
      color: #f5f7ff;
      font-size: 0.95rem;
      text-align: center;
      max-width: 100%;
    }

    .nav-links {
      display: flex;
      gap: 22px;
      flex-wrap: wrap;
      justify-content: center;
    }

    .nav-links a {
      color: var(--muted);
      text-decoration: none;
      font-size: 0.95rem;
      transition: color 0.22s ease, transform 0.22s ease;
    }

    .nav-links a:hover {
      color: var(--text);
      transform: translateY(-1px);
    }

    .nav-links a:focus-visible {
      color: var(--text);
      transform: translateY(-1px);
      outline: 2px solid #ffd56b;
      outline-offset: 4px;
      border-radius: 8px;
    }

    .hero {
      padding: 72px 0 36px;
    }

    .hero-grid,
    .split,
    .card-grid {
      display: grid;
      gap: 18px;
    }

    .hero-grid {
      grid-template-columns: minmax(0, 1fr);
      text-align: center;
      justify-items: center;
      align-items: center;
    }

    h1 {
      margin: 0;
      font-size: clamp(2.8rem, 5vw, 5.8rem);
      line-height: 0.94;
      letter-spacing: -0.055em;
    }

    .hero p,
    .section .lead,
    .cta p,
    .card p,
    .step p,
    .list-item span {
      color: var(--muted);
      line-height: 1.8;
      overflow-wrap: anywhere;
      word-break: normal;
      hyphens: auto;
    }

    .hero p {
      max-width: 820px;
      font-size: 1.08rem;
      margin: 22px auto 0;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 14px;
      margin-top: 28px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      padding: 14px 20px;
      border-radius: 16px;
      text-decoration: none;
      font-weight: 700;
      transition: transform 0.22s ease, box-shadow 0.22s ease, background 0.22s ease, border-color 0.22s ease;
      border: 1px solid transparent;
      cursor: pointer;
      user-select: none;
    }

    .btn:hover,
    .btn:focus-visible {
      transform: translateY(-2px);
      outline: none;
    }

    .btn-primary {
      color: #161616;
      background: linear-gradient(135deg, var(--accent), #ffd56b);
      box-shadow: 0 14px 34px rgba(255, 176, 0, 0.18);
    }

    .btn-secondary {
      color: var(--text);
      background: rgba(255,255,255,0.04);
      border-color: rgba(255,255,255,0.1);
    }

    .hero-panel,
    .panel,
    .card,
    .cta {
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      backdrop-filter: blur(10px);
    }

    .hero-panel {
      background: linear-gradient(180deg, rgba(21, 26, 39, 0.92), rgba(12, 15, 25, 0.88));
      padding: 24px;
      width: 100%;
      max-width: 100%;
      text-align: center;
    }

    .panel-title {
      margin: 0 0 18px;
      color: #f5f7ff;
      font-size: 1.05rem;
      font-weight: 700;
      text-align: center;
    }

    .stat-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 14px;
      text-align: center;
    }

    .stat {
      padding: 16px;
      border-radius: 18px;
      background: rgba(255,255,255,0.035);
      border: 1px solid rgba(255,255,255,0.06);
      min-height: 122px;
      min-width: 0;
      overflow-wrap: anywhere;
      word-break: normal;
    }

    .stat strong {
      display: block;
      font-size: 1.18rem;
      margin-bottom: 6px;
      line-height: 1.25;
      overflow-wrap: anywhere;
      word-break: normal;
      hyphens: auto;
    }

    .section { padding: 46px 0; }

    .section-head {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 20px;
      margin-bottom: 20px;
      text-align: center;
    }

    .section-head > div {
      max-width: 920px;
      width: 100%;
    }

    .section h2 {
      margin: 0;
      font-size: clamp(1.8rem, 3vw, 2.9rem);
      letter-spacing: -0.04em;
      text-align: center;
    }

    .section .lead {
      max-width: 820px;
      margin: 10px auto 0;
      text-align: center;
    }

    .card-grid {
      grid-template-columns: repeat(3, minmax(0, 1fr));
      margin-top: 24px;
    }

    .card {
      background: var(--surface);
      padding: 24px;
      position: relative;
      overflow: hidden;
      min-width: 0;
      transition: transform 0.24s ease, border-color 0.24s ease, background 0.24s ease;
      text-align: center;
    }

    .card:hover {
      transform: translateY(-4px);
      border-color: var(--border-strong);
      background: rgba(20, 25, 40, 0.86);
    }

    .card::after {
      content: "";
      position: absolute;
      inset: auto -30% -55% auto;
      width: 180px;
      height: 180px;
      background: radial-gradient(circle, rgba(255,176,0,0.16), transparent 65%);
      pointer-events: none;
    }

    .card h3 {
      margin: 14px 0 10px;
      font-size: 1.15rem;
      line-height: 1.25;
      overflow-wrap: anywhere;
      word-break: normal;
      hyphens: auto;
    }

    .icon {
      width: 48px;
      height: 48px;
      border-radius: 16px;
      display: grid;
      place-items: center;
      font-size: 1.25rem;
      background: linear-gradient(135deg, rgba(255,176,0,0.18), rgba(139,92,246,0.18));
      border: 1px solid rgba(255,255,255,0.08);
      margin: 0 auto;
    }

    .split {
      grid-template-columns: 1fr;
      gap: 24px;
      max-width: 1000px;
      margin: 0 auto;
      align-items: stretch;
    }

    .panel {
      background: linear-gradient(180deg, rgba(18,23,37,0.94), rgba(11,14,22,0.96));
      padding: 28px;
      min-width: 0;
      text-align: center;
    }

    .list {
      display: grid;
      gap: 14px;
      margin-top: 18px;
    }

    .list-item {
      display: flex;
      flex-direction: column;
      gap: 10px;
      align-items: center;
      justify-content: center;
      padding: 14px 0;
      border-bottom: 1px solid rgba(255,255,255,0.07);
      min-width: 0;
      text-align: center;
    }

    .list-item:last-child {
      border-bottom: none;
      padding-bottom: 0;
    }

    .bullet {
      width: 12px;
      height: 12px;
      border-radius: 50%;
      flex: 0 0 12px;
      background: var(--accent);
      box-shadow: 0 0 16px rgba(255,176,0,0.5);
    }

    .list-item b {
      display: block;
      margin-bottom: 6px;
      overflow-wrap: anywhere;
      word-break: normal;
      hyphens: auto;
    }

    .timeline {
      display: grid;
      gap: 14px;
      margin-top: 22px;
    }

    .step {
      display: grid;
      grid-template-columns: 74px 1fr;
      gap: 16px;
      align-items: start;
      padding: 18px;
      border-radius: 18px;
      background: rgba(255,255,255,0.035);
      border: 1px solid rgba(255,255,255,0.06);
      min-width: 0;
      text-align: center;
    }

    .step-num {
      font-weight: 800;
      color: var(--accent);
      letter-spacing: 0.08em;
      text-transform: uppercase;
      font-size: 0.84rem;
      padding-top: 2px;
    }

    .step h3 {
      margin: 0 0 8px;
      font-size: 1.05rem;
      line-height: 1.25;
      overflow-wrap: anywhere;
      word-break: normal;
      hyphens: auto;
    }

    .fullwidth-block {
      background: linear-gradient(180deg, rgba(18,23,37,0.94), rgba(11,14,22,0.96));
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 28px;
      margin-bottom: 24px;
      transition: transform 0.24s ease, border-color 0.24s ease;
    }
    .fullwidth-block:hover {
      transform: translateY(-4px);
      border-color: var(--border-strong);
      background: rgba(20, 25, 45, 0.96);
    }
    .fullwidth-block h3 {
      font-size: 1.6rem;
      margin-top: 0;
      margin-bottom: 16px;
      color: var(--accent);
      display: flex;
      align-items: center;
      gap: 12px;
    }
    .fullwidth-block p {
      line-height: 1.7;
      color: var(--muted);
    }

    .blockchain-svg {
      margin: 30px auto 20px;
      max-width: 100%;
      display: flex;
      justify-content: center;
    }
    .blockchain-svg svg {
      width: 100%;
      height: auto;
      max-width: 600px;
      background: rgba(10, 14, 24, 0.4);
      border-radius: 32px;
      padding: 24px 20px;
      backdrop-filter: blur(4px);
      border: 1px solid rgba(255, 176, 0, 0.2);
    }

    .compare-table-wrapper {
      overflow-x: auto;
      margin: 28px 0 10px;
      border-radius: 20px;
      border: 1px solid rgba(255,255,255,0.08);
    }
    .compare-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.9rem;
      background: rgba(10, 14, 22, 0.75);
      backdrop-filter: blur(4px);
    }
    .compare-table th,
    .compare-table td {
      padding: 18px 14px;
      text-align: left;
      border-bottom: 1px solid rgba(255,255,255,0.07);
      vertical-align: top;
    }
    .compare-table th {
      font-weight: 700;
      background: rgba(255, 176, 0, 0.08);
      color: #ffdd99;
      letter-spacing: 0.02em;
    }
    .compare-table tr:last-child td {
      border-bottom: none;
    }
    .compare-table td:first-child,
    .compare-table th:first-child {
      padding-left: 20px;
    }
    .compare-table td:last-child,
    .compare-table th:last-child {
      padding-right: 20px;
    }
    @media (max-width: 780px) {
      .compare-table th, .compare-table td {
        padding: 12px 10px;
        font-size: 0.8rem;
      }
    }

    #summary {
      padding-bottom: 32px;
    }
    #summary .cta {
      background: linear-gradient(145deg, rgba(20, 26, 42, 0.96), rgba(10, 14, 26, 0.98));
      border: 1px solid var(--border);
      border-left: 8px solid var(--accent);
      border-radius: 28px;
      padding: 36px 32px;
      box-shadow: 0 20px 35px -15px rgba(0, 0, 0, 0.5);
      transition: border-color 0.2s ease;
      text-align: center;
    }
    #summary .cta h2 {
      font-size: clamp(1.9rem, 3.5vw, 2.6rem);
      margin: 0 0 18px 0;
      color: var(--text);
      font-weight: 700;
      letter-spacing: -0.02em;
      background: none;
      -webkit-background-clip: unset;
      background-clip: unset;
      color: #fff2e0;
    }
    #summary .cta p {
      font-size: 1.12rem;
      line-height: 1.65;
      color: #dee4ff;
      max-width: 860px;
      margin: 0 auto 26px;
    }
    #summary .btn-primary {
      background: linear-gradient(115deg, #ffb347, #ff8c00);
      box-shadow: 0 8px 20px -6px rgba(255, 140, 0, 0.3);
      padding: 12px 26px;
      font-size: 0.95rem;
      border-radius: 60px;
      border: none;
    }
    #summary .btn-primary:hover {
      transform: translateY(-3px);
      box-shadow: 0 14px 28px -8px rgba(255, 140, 0, 0.5);
    }
    @media (max-width: 720px) {
      #summary .cta {
        padding: 28px 20px;
        border-left-width: 5px;
      }
      #summary .cta p {
        font-size: 1rem;
      }
    }

    footer {
      padding: 24px 0 40px;
      color: var(--muted);
      border-top: 1px solid rgba(255,255,255,0.08);
      text-align: center;
      font-size: 0.95rem;
    }

    .reveal { animation: fadeUp 0.7s ease both; }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(14px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @media (max-width: 1100px) {
      .hero-grid,
      .card-grid {
        grid-template-columns: 1fr;
      }
      .section-head {
        align-items: center;
        flex-direction: column;
      }
    }

    @media (max-width: 720px) {
      .nav-links {
        gap: 14px 18px;
      }
      .hero { padding-top: 46px; }
      h1 { line-height: 1; }
      .panel,
      .card,
      .cta,
      .hero-panel { padding: 20px; }
      .step { grid-template-columns: 1fr; }
      .stat-grid { grid-template-columns: 1fr; }
    }

    @media (prefers-reduced-motion: reduce) {
      html { scroll-behavior: auto; }
      *, *::before, *::after { animation: none !important; transition: none !important; }
    }
  </style>
</head>
<body id="top">
  <a class="skip-link" href="#main">Перейти к содержанию</a>

  <header class="navbar">
    <div class="container nav-inner">
      <div class="site-title">Криптовалюта и блокчейн: надёжность цифровых денег</div>
      <nav class="nav-links" aria-label="Основная навигация">
        <a href="#about">Криптовалюта</a>
        <a href="#blockchain">Блокчейн</a>
        <a href="#smart-contracts">Смарт‑контракты</a>
        <a href="#bridges">Мосты</a>
        <a href="#advantages">Плюсы</a>
        <a href="#disadvantages">Минусы</a>
        <a href="#comparison">Сравнение</a>
        <a href="#incidents">Инциденты</a>
        <a href="#summary">Итог</a>
      </nav>
    </div>
  </header>

  <main id="main" tabindex="-1">
    <section class="hero">
      <div class="container hero-grid reveal">
        <div>
          <h1>Криптовалюта и блокчейн</h1>
          <p>
            Криптовалюта стала одной из самых заметных технологий XXI века. Она меняет способы
            перевода средств, хранения капитала и построения финансовых сервисов. Но вместе с
            удобством приходят и новые риски, поэтому важно понимать не только принцип работы,
            но и то, насколько безопасна вся экосистема в целом.
          </p>
          <div class="hero-actions">
            <a class="btn btn-primary" href="#about">Изучить тему</a>
            <a class="btn btn-secondary" href="#summary">Выводы</a>
          </div>
        </div>

        <aside class="hero-panel">
          <div class="panel-title">Коротко о главном</div>
          <div class="stat-grid">
            <div class="stat">
              <strong>Децентрализация</strong>
              <span>Система не зависит от одного сервера или одного банка.</span>
            </div>
            <div class="stat">
              <strong>Криптография</strong>
              <span>Переводы защищаются алгоритмами и цифровыми подписями.</span>
            </div>
            <div class="stat">
              <strong>Прозрачность</strong>
              <span>Транзакции записываются в публичный реестр сети.</span>
            </div>
            <div class="stat">
              <strong>Риски</strong>
              <span>Ошибки пользователя и взломы сервисов остаются реальной угрозой.</span>
            </div>
          </div>
        </aside>
      </div>
    </section>

    <section class="section" id="about">
      <div class="container">
        <div class="section-head">
          <div>
            <h2>Что такое криптовалюта</h2>
            <p class="lead">
              Криптовалюта — это цифровой актив, который существует только в электронном виде и не выпускается в виде бумажных денег.
              В отличие от обычных денег, она не печатается государством и не хранится в виде купюр.
              Её работа основана на правилах сети и математической защите.
            </p>
          </div>
        </div>
        <div class="card-grid">
          <article class="card">
            <div class="icon" aria-hidden="true">₿</div>
            <h3>Цифровая форма денег</h3>
            <p>Используется для переводов, инвестиций и работы внутри цифровых платформ.</p>
          </article>
          <article class="card">
            <div class="icon" aria-hidden="true">🔐</div>
            <h3>Приватные ключи</h3>
            <p>Доступ к средствам подтверждается ключами и цифровой подписью.</p>
          </article>
          <article class="card">
            <div class="icon" aria-hidden="true">🌐</div>
            <h3>Работа через интернет</h3>
            <p>Переводы совершаются напрямую между участниками сети без классического посредника.</p>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="blockchain">
      <div class="container split">
        <div class="panel">
          <h2>Как работает блокчейн</h2>
          <div class="blockchain-svg">
            <svg viewBox="0 0 500 160" xmlns="http://www.w3.org/2000/svg">
              <defs>
                <linearGradient id="blockGradSimple" x1="0%" y1="0%" x2="100%" y2="100%">
                  <stop offset="0%" stop-color="#2e354f" />
                  <stop offset="100%" stop-color="#141a2c" />
                </linearGradient>
                <filter id="glowSimple" x="-10%" y="-10%" width="120%" height="120%">
                  <feGaussianBlur in="SourceAlpha" stdDeviation="2"/>
                  <feMerge>
                    <feMergeNode in="offsetblur" />
                    <feMergeNode in="SourceGraphic" />
                  </feMerge>
                </filter>
              </defs>
              <g transform="translate(20, 30)">
                <rect width="110" height="90" rx="14" fill="url(#blockGradSimple)" stroke="#ffb000" stroke-width="2.5" filter="url(#glowSimple)" />
              </g>
              <g>
                <line x1="130" y1="75" x2="175" y2="75" stroke="#ffb000" stroke-width="2.5" stroke-dasharray="6,3" />
                <polygon points="173,69 185,75 173,81" fill="#ffb000" />
              </g>
              <g transform="translate(190, 30)">
                <rect width="110" height="90" rx="14" fill="url(#blockGradSimple)" stroke="#ffb000" stroke-width="2.5" filter="url(#glowSimple)" />
              </g>
              <g>
                <line x1="300" y1="75" x2="345" y2="75" stroke="#ffb000" stroke-width="2.5" stroke-dasharray="6,3" />
                <polygon points="343,69 355,75 343,81" fill="#ffb000" />
              </g>
              <g transform="translate(360, 30)">
                <rect width="110" height="90" rx="14" fill="url(#blockGradSimple)" stroke="#ffb000" stroke-width="2.5" filter="url(#glowSimple)" />
              </g>
            </svg>
          </div>
          <p class="lead">
            Блокчейн — это распределённая база данных, где информация о транзакциях хранится
            в виде цепочки блоков. Каждый новый блок связан с предыдущим, поэтому подделать
            историю операций крайне трудно.
          </p>
          <div class="timeline">
            <div class="step">
              <div class="step-num">Шаг 1</div>
              <div><h3>Пользователь отправляет транзакцию</h3><p>Сеть получает запрос на перевод и проверяет подпись и наличие средств.</p></div>
            </div>
            <div class="step">
              <div class="step-num">Шаг 2</div>
              <div><h3>Участники сети подтверждают запись</h3><p>Независимые узлы сверяют данные, чтобы исключить подделку и двойную трату.</p></div>
            </div>
            <div class="step">
              <div class="step-num">Шаг 3</div>
              <div><h3>Информация добавляется в блок</h3><p>После подтверждения данные попадают в общий реестр и становятся практически неизменяемыми.</p></div>
            </div>
          </div>
        </div>
        <div class="panel">
          <h2>Почему блокчейн считается надёжным</h2>
          <p class="lead">Надёжность блокчейна основана на математике, распределённости и криптографической связности блоков.</p>
          <div class="list">
            <div class="list-item"><span class="bullet"></span><div><b>Децентрализация</b><span>Нет единого центра управления — данные хранятся на тысячах независимых узлов по всему миру. Выход из строя или атака на один компьютер не нарушает работу всей сети.</span></div></div>
            <div class="list-item"><span class="bullet"></span><div><b>Неизменяемость записей</b><span>Каждый блок содержит уникальную криптографическую ссылку на предыдущий. Подделать или переписать уже записанную цепочку блоков невозможно — для этого потребовалось бы взломать большинство узлов сети, что практически нереализуемо.</span></div></div>
            <div class="list-item"><span class="bullet"></span><div><b>Открытая проверка</b><span>Любой участник сети может самостоятельно проверить всю историю транзакций и убедиться в их корректности.</span></div></div>
          </div>
        </div>
      </div>
    </section>

    <section class="section" id="smart-contracts">
      <div class="container">
        <div class="section-head">
          <div>
            <h2>⚙️ Смарт‑контракты</h2>
            <p class="lead">Программируемые соглашения, которые исполняются автоматически при выполнении условий.</p>
          </div>
        </div>
        <div class="fullwidth-block">
          <h3>📄 Что такое смарт-контракт?</h3>
          <p>Смарт-контракт — это программа, работающая в блокчейне. Она автоматически выполняет заранее прописанные условия: например, переводит средства покупателю, как только продавец подтвердил отгрузку товара. Благодаря смарт-контрактам работают децентрализованные биржи, приложения DeFi и NFT-маркетплейсы — без посредников и лишних проверок.</p>
          <p style="margin-top: 1rem;"><strong>⚠️ Риски смарт-контрактов</strong><br>Код контракта после публикации в блокчейне становится неизменяемым. Если в нём есть ошибка или уязвимость, злоумышленники могут воспользоваться ею для хищения средств. Поэтому аудит кода и тщательное тестирование — обязательные меры безопасности.</p>
        </div>
      </div>
    </section>

    <section class="section" id="bridges">
      <div class="container">
        <div class="section-head">
          <div>
            <h2>🌉 Межсетевые мосты</h2>
            <p class="lead">Сервисы для перевода активов между разными блокчейн-сетями.</p>
          </div>
        </div>
        <div class="fullwidth-block">
          <h3>🔗 Как работают мосты</h3>
          <p>Мост позволяет пользователю перевести, например, токены из сети Ethereum в сеть BNB Chain. Исходный токен блокируется в смарт-контракте, а в другой сети создаётся его «обёрнутая» версия. Это делает разные блокчейны совместимыми и расширяет возможности DeFi. Однако мосты — одна из самых уязвимых частей инфраструктуры: их код сложен, а часто используются централизованные компоненты.</p>
          <p style="margin-top: 1rem;"><strong>⚠️ Риски мостов</strong><br>Взлом моста может привести к колоссальным потерям для пользователей. Злоумышленники находят уязвимости в логике контрактов или компрометируют ключи операторов.</p>
        </div>
      </div>
    </section>

    <section class="section" id="advantages">
      <div class="container">
        <div class="section-head">
          <div><h2>✅ Преимущества криптовалюты</h2><p class="lead">Прямые переводы, международность, прозрачность — сильные стороны цифровых денег.</p></div>
        </div>
        <div class="card-grid">
          <article class="card"><div class="icon" aria-hidden="true">✅</div><h3>Прямые переводы</h3><p>Средства можно отправлять напрямую между пользователями без участия банка.</p></article>
          <article class="card"><div class="icon" aria-hidden="true">🌍</div><h3>Международность</h3><p>Переводы возможны между странами без сложной конвертации и лишних ограничений.</p></article>
          <article class="card"><div class="icon" aria-hidden="true">🔍</div><h3>Прозрачность</h3><p>Каждая транзакция записывается в блокчейн и может быть проверена в любой момент.</p></article>
          <article class="card"><div class="icon" aria-hidden="true">🔒</div><h3>Криптографическая защита</h3><p>Алгоритмы шифрования обеспечивают безопасность подписей и переводов.</p></article>
        </div>
      </div>
    </section>

    <section class="section" id="disadvantages">
      <div class="container">
        <div class="section-head">
          <div><h2>⚠️ Недостатки и риски криптовалюты</h2><p class="lead">Волатильность, необратимость, человеческий фактор — то, с чем нужно считаться.</p></div>
        </div>
        <div class="card-grid">
          <article class="card"><div class="icon" aria-hidden="true">📈</div><h3>Высокая волатильность</h3><p>Курс криптовалюты может резко меняться за короткое время.</p></article>
          <article class="card"><div class="icon" aria-hidden="true">⛔</div><h3>Необратимость</h3><p>Ошибочный перевод обычно нельзя отменить или вернуть через сеть.</p></article>
          <article class="card"><div class="icon" aria-hidden="true">🧯</div><h3>Потеря доступа</h3><p>Если потерять ключи или seed-фразу, восстановить доступ почти невозможно.</p></article>
          <article class="card"><div class="icon" aria-hidden="true">🕳️</div><h3>Уязвимости сервисов</h3><p>Биржи, мосты и приложения могут быть взломаны или содержать ошибки в коде.</p></article>
          <article class="card"><div class="icon" aria-hidden="true">🏛️</div><h3>Нет госзащиты</h3><p>Средства не застрахованы, возврат при ошибке не гарантирован.</p></article>
          <article class="card"><div class="icon" aria-hidden="true">👤</div><h3>Человеческий фактор</h3><p>Фишинг, потеря seed-фразы, перевод на неверный адрес — ежегодно тысячи пользователей теряют доступ к кошелькам по собственной невнимательности.</p></article>
        </div>
      </div>
    </section>

    <section class="section" id="comparison">
      <div class="container">
        <div class="section-head">
          <div><h2>📊 Сравнение: криптовалюта vs банковские переводы</h2></div>
        </div>
        <div class="compare-table-wrapper">
          <table class="compare-table">
            <thead><tr><th>Критерий</th><th>Криптовалюта</th><th>Банковский перевод</th></tr></thead>
            <tbody>
              <tr><td>Возможность отмены транзакции</td><td>Отсутствует</td><td>Возможна в ряде случаев</td></tr>
              <tr><td>Ответственность за сохранность</td><td>Полностью на пользователе</td><td>Банк</td></tr>
              <tr><td>Прозрачность операций</td><td>Высокая</td><td>Ограниченная</td></tr>
              <tr><td>Волатильность</td><td>Высокая</td><td>Низкая</td></tr>
              <tr><td>Защита аккаунта</td><td>Зависит от пользователя</td><td>Банковские системы защиты</td></tr>
              <tr><td>Защита от мошенничества</td><td>Практически отсутствует</td><td>Высокая</td></tr>
              <tr><td>Контроль транзакций</td><td>Пользователь сам контролирует</td><td>Банк отслеживает операции</td></tr>
              <tr><td>Блокировка подозрительных операций</td><td>Обычно отсутствует</td><td>Возможна</td></tr>
              <tr><td>Риск ошибки пользователя</td><td>Высокий</td><td>Ниже, но иногда перевод можно вернуть</td></tr>
            </tbody>
          </table>
        </div>
        <p class="lead" style="font-size: 0.9rem; margin-top: 20px;">Вывод: Криптовалюта даёт свободу и прозрачность, но требует высокой ответственности и технической грамотности. Банки предлагают защиту и поддержку, но ограничивают контроль и скорость международных переводов.</p>
      </div>
    </section>

    <section class="section" id="incidents">
      <div class="container">
        <div class="section-head">
          <div>
            <h2>⚠️ Реальные случаи потери криптовалюты</h2>
            <p class="lead">Анализ громких инцидентов показывает, что риски часто связаны с инфраструктурой и уязвимостями сервисов.</p>
          </div>
        </div>
        <div class="card-grid">
          <article class="card">
            <div class="icon" aria-hidden="true">🏦</div>
            <h3>Mt.Gox (2014)</h3>
            <p>Крупнейший в то время обменник биткоинов потерял около 850 000 BTC из-за уязвимостей управления и централизованного хранения ключей. Сама сеть биткоина не была взломана — проблема оказалась в сервисе.</p>
          </article>
          <article class="card">
            <div class="icon" aria-hidden="true">🔗</div>
            <h3>Poly Network (2021)</h3>
            <p>Взлом межсетевого протокола на сумму более 600 млн долларов. Злоумышленник использовал уязвимость в логике смарт-контракта. Позже средства были возвращены, но инцидент показал слабые места мостов.</p>
          </article>
          <article class="card">
            <div class="icon" aria-hidden="true">🌉</div>
            <h3>Ronin Bridge (2022)</h3>
            <p>Атака на мост сети Axie Infinity привела к хищению около 625 млн долларов. Причина — компрометация приватных ключей валидаторов из-за недостаточной децентрализации.</p>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="summary">
      <div class="container cta">
        <h2>Итог</h2>
        <p>
          Криптовалюту можно считать технологически надёжным инструментом: блокчейн, криптография и децентрализация создают прочную основу. Однако реальная безопасность зависит от качества сервисов, уровня защиты кошельков и внимательности пользователя. Смарт-контракты и мосты расширяют возможности, но добавляют новые риски, о чём говорят громкие инциденты. Чем лучше понимаешь систему, тем безопаснее ей пользоваться.
        </p>
        <a class="btn btn-primary" href="#top">Вернуться наверх</a>
      </div>
    </section>
  </main>

  <footer>
    Информационный сайт по теме «Криптовалюта и блокчейн: надёжность цифровых денег». Проект ученика 10А класса Хурамшина Ильдара.<br>
  </footer>

  <script>
    const revealItems = document.querySelectorAll('.reveal, .card, .panel, .cta, .step, .fullwidth-block');
    const observer = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.style.opacity = '1';
          entry.target.style.transform = 'translateY(0)';
          observer.unobserve(entry.target);
        }
      });
    }, { threshold: 0.12 });

    revealItems.forEach((el) => {
      el.style.opacity = '0';
      el.style.transform = 'translateY(12px)';
      el.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
      observer.observe(el);
    });
  </script>
</body>
</html>
