<!DOCTYPE html>
<html lang="kk">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#101310">
  <meta name="description" content="QALA COFFEE — заманауи кофе кеңістігі. Современное пространство кофе.">
  <title>QALA COFFEE — Coffee & Community</title>

  <style>
    :root {
      --bg: #101310;
      --panel: #191e19;
      --text: #f4f3eb;
      --muted: #a8afa4;
      --accent: #c5f36b;
      --line: rgba(255,255,255,.12);
      --radius: 22px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background: var(--bg);
      color: var(--text);
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.6;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    button {
      font: inherit;
      cursor: pointer;
    }

    .container {
      width: min(1120px, 90%);
      margin: auto;
    }

    /* Header */

    header {
      position: sticky;
      top: 0;
      z-index: 10;
      background: rgba(16,19,16,.92);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--line);
    }

    .nav {
      min-height: 76px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
    }

    .logo {
      font-size: 22px;
      font-weight: 900;
      letter-spacing: 2px;
    }

    .logo span {
      color: var(--accent);
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 28px;
      color: var(--muted);
      font-size: 14px;
    }

    .nav-links a:hover {
      color: var(--accent);
    }

    .nav-actions {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .lang-btn, .menu-btn {
      border: 1px solid var(--line);
      background: transparent;
      color: var(--text);
      padding: 9px 13px;
      border-radius: 12px;
    }

    .menu-btn {
      display: none;
      font-size: 20px;
    }

    /* Buttons */

    .btn {
      display: inline-flex;
      justify-content: center;
      align-items: center;
      gap: 8px;
      padding: 13px 20px;
      border-radius: 14px;
      border: 1px solid var(--accent);
      background: var(--accent);
      color: #101310;
      font-weight: 800;
      transition: .2s;
    }

    .btn:hover {
      transform: translateY(-3px);
      box-shadow: 0 8px 28px rgba(197,243,107,.18);
    }

    .btn-outline {
      background: transparent;
      color: var(--text);
      border-color: var(--line);
    }

    /* Hero */

    .hero {
      padding: 90px 0 80px;
      overflow: hidden;
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.1fr .9fr;
      align-items: center;
      gap: 50px;
    }

    .eyebrow {
      color: var(--accent);
      text-transform: uppercase;
      letter-spacing: 3px;
      font-size: 12px;
      font-weight: 800;
      margin-bottom: 22px;
    }

    h1 {
      font-size: clamp(45px, 7vw, 82px);
      line-height: 1.02;
      letter-spacing: -4px;
      margin-bottom: 25px;
    }

    h1 span {
      color: var(--accent);
    }

    .hero-text {
      max-width: 490px;
      color: var(--muted);
      font-size: 17px;
      margin-bottom: 30px;
    }

    .hero-buttons {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
    }

    .hero-art {
      min-height: 410px;
      border-radius: 35px;
      background:
        radial-gradient(circle at 70% 25%, #d6fa8b 0, transparent 25%),
        radial-gradient(circle at 25% 80%, #8eaa4b 0, transparent 30%),
        linear-gradient(145deg, #343f2e, #171d16 65%);
      display: grid;
      place-items: center;
      position: relative;
      overflow: hidden;
    }

    .coffee-cup {
      width: 220px;
      height: 190px;
      border-radius: 20px 20px 65px 65px;
      background: linear-gradient(120deg, #f5f0df, #c9c4b3);
      box-shadow: 25px 30px 60px rgba(0,0,0,.35);
      position: relative;
      display: grid;
      place-items: center;
      transform: rotate(-8deg);
    }

    .coffee-cup::before {
      content: "";
      position: absolute;
      width: 70px;
      height: 85px;
      border: 18px solid #d5d0c1;
      border-left: 0;
      border-radius: 0 50% 50% 0;
      right: -63px;
      top: 35px;
    }

    .coffee-cup::after {
      content: "";
      position: absolute;
      width: 190px;
      height: 22px;
      border-radius: 50%;
      background: #4a2d1c;
      top: -5px;
      left: 15px;
      box-shadow: inset 0 5px 8px rgba(0,0,0,.3);
    }

    .cup-label {
      color: #182016;
      font-weight: 900;
      font-size: 24px;
      letter-spacing: 3px;
      margin-top: 30px;
    }

    .art-note {
      position: absolute;
      bottom: 22px;
      left: 24px;
      color: #e7f4d2;
      font-size: 12px;
      letter-spacing: 2px;
    }

    /* General sections */

    section {
      padding: 75px 0;
    }

    .section-top {
      display: flex;
      align-items: end;
      justify-content: space-between;
      gap: 20px;
      margin-bottom: 35px;
    }

    .section-tag {
      color: var(--accent);
      font-size: 12px;
      font-weight: 800;
      letter-spacing: 2px;
      margin-bottom: 10px;
    }

    h2 {
      font-size: clamp(32px, 5vw, 48px);
      line-height: 1.1;
      letter-spacing: -1.5px;
    }

    .section-description {
      color: var(--muted);
      max-width: 380px;
    }

    /* Menu */

    .menu-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
    }

    .menu-card {
      padding: 25px;
      background: var(--panel);
      border: 1px solid var(--line);
      border-radius: var(--radius);
      transition: .25s;
    }

    .menu-card:hover {
      transform: translateY(-6px);
      border-color: var(--accent);
    }

    .menu-icon {
      height: 130px;
      border-radius: 16px;
      display: grid;
      place-items: center;
      font-size: 65px;
      background: linear-gradient(135deg, #2b3827, #1c241a);
      margin-bottom: 22px;
    }

    .menu-card h3 {
      font-size: 21px;
      margin-bottom: 7px;
    }

    .menu-card p {
      color: var(--muted);
      font-size: 14px;
      min-height: 46px;
    }

    .price {
      color: var(--accent);
      font-size: 20px;
      font-weight: 900;
      margin-top: 18px;
    }

    /* About */

    .about-box {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 35px;
      padding: 38px;
      background: var(--panel);
      border: 1px solid var(--line);
      border-radius: 28px;
      align-items: center;
    }

    .about-visual {
      min-height: 280px;
      border-radius: 20px;
      display: grid;
      place-items: center;
      font-size: 100px;
      background:
        radial-gradient(circle at 50% 45%, #6b873e, transparent 50%),
        linear-gradient(145deg, #293426, #151a14);
    }

    .about-copy p {
      color: var(--muted);
      margin: 18px 0 25px;
    }

    .features {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 15px;
      margin-top: 25px;
    }

    .feature {
      padding: 18px;
      border: 1px solid var(--line);
      border-radius: 16px;
    }

    .feature strong {
      display: block;
      color: var(--accent);
      font-size: 22px;
      margin-bottom: 5px;
    }

    .feature span {
      color: var(--muted);
      font-size: 12px;
    }

    /* Contact */

    .contact-box {
      background: var(--accent);
      color: #11160d;
      padding: 45px;
      border-radius: 28px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 25px;
    }

    .contact-box h2 {
      max-width: 600px;
    }

    .contact-box p {
      margin-top: 12px;
      opacity: .75;
    }

    .contact-box .btn {
      background: #11160d;
      color: white;
      border-color: #11160d;
      white-space: nowrap;
    }

    .contact-details {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 15px;
      margin-top: 22px;
    }

    .contact-item {
      padding: 20px;
      border: 1px solid var(--line);
      border-radius: 16px;
    }

    .contact-item small {
      color: var(--muted);
      display: block;
      margin-bottom: 6px;
    }

    /* Footer */

    footer {
      padding: 35px 0;
      border-top: 1px solid var(--line);
      color: var(--muted);
      font-size: 13px;
    }

    .footer-row {
      display: flex;
      justify-content: space-between;
      gap: 20px;
      flex-wrap: wrap;
    }

    /* Mobile */

    @media (max-width: 760px) {
      .nav {
        min-height: 66px;
      }

      .menu-btn {
        display: block;
      }

      .nav-links {
        display: none;
        position: absolute;
        top: 66px;
        left: 0;
        width: 100%;
        padding: 22px 5%;
        background: #171b16;
        border-bottom: 1px solid var(--line);
        flex-direction: column;
        align-items: flex-start;
      }

      .nav-links.open {
        display: flex;
      }

      .hero {
        padding: 60px 0;
      }

      .hero-grid {
        grid-template-columns: 1fr;
        gap: 35px;
      }

      .hero-art {
        min-height: 300px;
      }

      .coffee-cup {
        transform: scale(.8) rotate(-8deg);
      }

      .section-top {
        display: block;
      }

      .section-description {
        margin-top: 15px;
      }

      .menu-grid {
        grid-template-columns: 1fr;
      }

      .about-box {
        grid-template-columns: 1fr;
        padding: 22px;
      }

      .features {
        grid-template-columns: 1fr;
      }

      .contact-box {
        padding: 28px;
        display: block;
      }

      .contact-box .btn {
        margin-top: 22px;
      }

      .contact-details {
        grid-template-columns: 1fr;
      }

      section {
        padding: 55px 0;
      }

      h1 {
        letter-spacing: -2px;
      }
    }
  </style>
</head>

<body>

  <header>
    <div class="container nav">
      <a href="#" class="logo">QALA<span>.</span>COFFEE</a>

      <nav class="nav-links" id="navLinks">
        <a href="#menu" data-i18n="navMenu">Мәзір</a>
        <a href="#about" data-i18n="navAbout">Біз туралы</a>
        <a href="#contacts" data-i18n="navContacts">Байланыс</a>
      </nav>

      <div class="nav-actions">
        <button class="lang-btn" id="langBtn" aria-label="Change language">ҚАЗ</button>
        <button class="menu-btn" id="menuBtn" aria-label="Open menu">☰</button>
      </div>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container hero-grid">
        <div>
          <div class="eyebrow" data-i18n="eyebrow">КОФЕ • ҚАЛА • АТМОСФЕРА</div>

          <h1 data-i18n="heroTitle">
            Кофе іш.<br>
            <span>Сәтті сез.</span>
          </h1>

          <p class="hero-text" data-i18n="heroText">
            Қала ортасындағы өзіңе арналған жайлы кеңістік.
            Жаңа дәмдер, сапалы кофе және жақсы атмосфера.
          </p>

          <div class="hero-buttons">
            <a href="#menu" class="btn" data-i18n="heroButton">Мәзірді көру ↗</a>
            <a href="#about" class="btn btn-outline" data-i18n="heroMore">Біз туралы</a>
          </div>
        </div>

        <div class="hero-art" aria-label="Illustration of a coffee cup">
          <div class="coffee-cup">
            <div class="cup-label">QALA</div>
          </div>
          <div class="art-note">COFFEE & COMMUNITY</div>
        </div>
      </div>
    </section>

    <section id="menu">
      <div class="container">
        <div class="section-top">
          <div>
            <div class="section-tag" data-i18n="menuTag">БІЗДІҢ МӘЗІР</div>
            <h2 data-i18n="menuTitle">Таңдаулы дәмдер</h2>
          </div>
          <p class="section-description" data-i18n="menuDescription">
            Күн сайын жаңа дайындалған кофе.
            Өзіңе ұнайтын дәмді таңда.
          </p>
        </div>

        <div class="menu-grid">
          <article class="menu-card">
            <div class="menu-icon">☕</div>
            <h3>Americano</h3>
            <p data-i18n="americanoDesc">Классикалық қара кофе, таза дәм.</p>
            <div class="price">900 ₸</div>
          </article>

          <article class="menu-card">
            <div class="menu-icon">🥛</div>
            <h3>Latte</h3>
            <p data-i18n="latteDesc">Эспрессо мен жұмсақ сүт көбігі.</p>
            <div class="price">1 200 ₸</div>
          </article>

          <article class="menu-card">
            <div class="menu-icon">🧊</div>
            <h3>Iced Coffee</h3>
            <p data-i18n="icedDesc">Салқын кофе, сергітетін дәм.</p>
            <div class="price">1 300 ₸</div>
          </article>
        </div>
      </div>
    </section>

    <section id="about">
      <div class="container">
        <div class="about-box">
          <div class="about-visual" aria-hidden="true">🌿</div>

          <div class="about-copy">
            <div class="section-tag" data-i18n="aboutTag">QALA ТУРАЛЫ</div>
            <h2 data-i18n="aboutTitle">Кофеден де артық.</h2>

            <p data-i18n="aboutText">
              QALA — кездесуге, жұмыс істеуге немесе жай ғана
              демалуға арналған кеңістік. Біз әр шыныаяқ кофеге
              көңіл бөлеміз.
            </p>

            <a href="#contacts" class="btn" data-i18n="aboutButton">Бізді табу ↗</a>

            <div class="features">
              <div class="feature">
                <strong>100%</strong>
                <span data-i18n="featureOne">Көңілмен дайындалған</span>
              </div>
              <div class="feature">
                <strong>Fresh</strong>
                <span data-i18n="featureTwo">Жаңа дәм</span>
              </div>
              <div class="feature">
                <strong>Cozy</strong>
                <span data-i18n="featureThree">Жайлы орта</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="contacts">
      <div class="container">
        <div class="contact-box">
          <div>
            <div class="section-tag" style="color:#25331a" data-i18n="contactTag">
              КҮТЕМІЗ!
            </div>
            <h2 data-i18n="contactTitle">Келесі кофе — бізде?</h2>
            <p data-i18n="contactText">
              Келіп, өзіңе ұнайтын дәмді тап.
            </p>
          </div>

          <a href="mailto:hello@example.com" class="btn" data-i18n="contactButton">
            Хабарласу ↗
          </a>
        </div>

        <div class="contact-details">
          <div class="contact-item">
            <small data-i18n="addressLabel">Мекенжай</small>
            <strong data-i18n="addressValue">[Қала, көше, үй нөмірі]</strong>
          </div>

          <div class="contact-item">
            <small data-i18n="hoursLabel">Жұмыс уақыты</small>
            <strong data-i18n="hoursValue">[Күн сайын: 09:00–22:00]</strong>
          </div>

          <div class="contact-item">
            <small data-i18n="socialLabel">Әлеуметтік желі</small>
            <strong data-i18n="socialValue">[@your_instagram]</strong>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container footer-row">
      <div class="logo">QALA<span>.</span>COFFEE</div>
      <p data-i18n="footerText">© 2026 QALA COFFEE. Демо-жоба.</p>
    </div>
  </footer>

  <script>
    const translations = {
      kk: {
        navMenu: "Мәзір",
        navAbout: "Біз туралы",
        navContacts: "Байланыс",
        eyebrow: "КОФЕ • ҚАЛА • АТМОСФЕРА",
        heroTitle: 'Кофе іш.<br><span>Сәтті сез.</span>',
        heroText: "Қала ортасындағы өзіңе арналған жайлы кеңістік. Жаңа дәмдер, сапалы кофе және жақсы атмосфера.",
        heroButton: "Мәзірді көру ↗",
        heroMore: "Біз туралы",
        menuTag: "БІЗДІҢ МӘЗІР",
        menuTitle: "Таңдаулы дәмдер",
        menuDescription: "Күн сайын жаңа дайындалған кофе. Өзіңе ұнайтын дәмді таңда.",
        americanoDesc: "Классикалық қара кофе, таза дәм.",
        latteDesc: "Эспрессо мен жұмсақ сүт көбігі.",
        icedDesc: "Салқын кофе, сергітетін дәм.",
        aboutTag: "QALA ТУРАЛЫ",
        aboutTitle: "Кофеден де артық.",
        aboutText: "QALA — кездесуге, жұмыс істеуге немесе жай ғана демалуға арналған кеңістік. Біз әр шыныаяқ кофеге көңіл бөлеміз.",
        aboutButton: "Бізді табу ↗",
        featureOne: "Көңілмен дайындалған",
        featureTwo: "Жаңа дәм",
        featureThree: "Жайлы орта",
        contactTag: "КҮТЕМІЗ!",
        contactTitle: "Келесі кофе — бізде?",
        contactText: "Келіп, өзіңе ұнайтын дәмді тап.",
        contactButton: "Хабарласу ↗",
        addressLabel: "Мекенжай",
        addressValue: "[Қала, көше, үй нөмірі]",
        hoursLabel: "Жұмыс уақыты",
        hoursValue: "[Күн сайын: 09:00–22:00]",
        socialLabel: "Әлеуметтік желі",
        socialValue: "[@your_instagram]",
        footerText: "© 2026 QALA COFFEE. Демо-жоба."
      },

      ru: {
        navMenu: "Меню",
        navAbout: "О нас",
        navContacts: "Контакты",
        eyebrow: "КОФЕ • ГОРОД • АТМОСФЕРА",
        heroTitle: 'Пей кофе.<br><span>Чувствуй момент.</span>',
        heroText: "Уютное пространство в центре города. Новые вкусы, качественный кофе и приятная атмосфера.",
        heroButton: "Смотреть меню ↗",
        heroMore: "О нас",
        menuTag: "НАШЕ МЕНЮ",
        menuTitle: "Любимые вкусы",
        menuDescription: "Свежеприготовленный кофе каждый день. Выбери свой любимый вкус.",
        americanoDesc: "Классический чёрный кофе с чистым вкусом.",
        latteDesc: "Эспрессо с нежной молочной пеной.",
        icedDesc: "Холодный кофе с освежающим вкусом.",
        aboutTag: "О QALA",
        aboutTitle: "Больше, чем кофе.",
        aboutText: "QALA — место для встреч, работы или отдыха. Мы уделяем внимание каждой чашке кофе.",
        aboutButton: "Найти нас ↗",
        featureOne: "Приготовлено с заботой",
        featureTwo: "Свежий вкус",
        featureThree: "Уютная атмосфера",
        contactTag: "МЫ ЖДЁМ ТЕБЯ!",
        contactTitle: "Следующий кофе — у нас?",
        contactText: "Заходи и найди свой любимый вкус.",
        contactButton: "Связаться ↗",
        addressLabel: "Адрес",
        addressValue: "[Город, улица, номер дома]",
        hoursLabel: "Время работы",
        hoursValue: "[Ежедневно: 09:00–22:00]",
        socialLabel: "Социальная сеть",
        socialValue: "[@your_instagram]",
        footerText: "© 2026 QALA COFFEE. Демо-проект."
      }
    };

    let currentLang = "kk";

    const langBtn = document.getElementById("langBtn");
    const menuBtn = document.getElementById("menuBtn");
    const navLinks = document.getElementById("navLinks");

    function setLanguage(lang) {
      currentLang = lang;

      document.documentElement.lang = lang;
      langBtn.textContent = lang === "kk" ? "ҚАЗ" : "РУС";

      document.querySelectorAll("[data-i18n]").forEach(element => {
        const key = element.dataset.i18n;
        if (translations[lang][key]) {
          element.innerHTML = translations[lang][key];
        }
      });
    }

    langBtn.addEventListener("click", () => {
      setLanguage(currentLang === "kk" ? "ru" : "kk");
    });

    menuBtn.addEventListener("click", () => {
      navLinks.classList.toggle("open");
      menuBtn.textContent =
        navLinks.classList.contains("open") ? "✕" : "☰";
    });

    navLinks.querySelectorAll("a").forEach(link => {
      link.addEventListener("click", () => {
        navLinks.classList.remove("open");
        menuBtn.textContent = "☰";
      });
    });

    setLanguage("kk");
  </script>

</body>
</html>
