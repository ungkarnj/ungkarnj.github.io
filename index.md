---
layout: null
---
{::nomarkdown}
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description"
    content="Academic portfolio of Dr. Ungkarn Jarujareet, researcher at NECTEC, Thailand.">
  <title>Dr. Ungkarn Jarujareet | Academic Portfolio</title>

  <style>
    :root {
      --navy: #102b46;
      --teal: #087e83;
      --ink: #24374a;
      --muted: #5e6e7e;
      --paper: #f8fafb;
      --white: #fff;
      --line: #dde5eb;
      --soft: #eaf4f3;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; scroll-padding-top: 100px; }

    body {
      margin: 0;
      background: var(--paper);
      color: var(--ink);
      font: 16px/1.7 system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }

    a { color: var(--teal); text-underline-offset: 4px; }
    input { font: inherit; }
    :focus-visible { outline: 3px solid var(--teal); outline-offset: 4px; }
    [hidden] { display: none !important; }
    .icon { width: 16px; height: 16px; flex-shrink: 0; }
    .container { width: min(1120px, 90%); margin-inline: auto; }

    .skip-link {
      position: fixed;
      top: -100px;
      left: 16px;
      z-index: 100;
      background: white;
      padding: 12px 20px;
    }
    .skip-link:focus { top: 12px; }

    header {
      position: sticky;
      top: 0;
      z-index: 20;
      background: rgba(248, 250, 251, .97);
      border-bottom: 1px solid var(--line);
    }

    .navigation {
      min-height: 78px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 24px;
    }

    .brand { color: var(--navy); font-size: 18px; font-weight: 750; text-decoration: none; }
    .brand span { color: var(--teal); }
    nav { display: flex; flex-wrap: wrap; gap: 24px; }
    nav a { color: var(--muted); text-decoration: none; font-size: 14px; font-weight: 600; }
    nav a:hover { color: var(--teal); }

    h1, h2, h3, h4 { color: var(--navy); line-height: 1.25; }
    h1, h2 { font-family: Georgia, "Times New Roman", serif; font-weight: 500; }
    h1 { font-size: clamp(44px, 6vw, 76px); letter-spacing: -2px; margin: 20px 0; }
    h2 { font-size: clamp(30px, 4vw, 43px); letter-spacing: -1px; margin: 8px 0 18px; }
    h3 { font-size: 22px; margin: 0; }
    p { margin: 0 0 18px; }
    section { padding: 80px 0; }

    .eyebrow {
      color: var(--teal);
      font-size: 12px;
      font-weight: 750;
      letter-spacing: 2px;
      text-transform: uppercase;
    }
    .muted { color: var(--muted); }
    .white-section { background: var(--white); }
    .section-heading { max-width: 680px; margin-bottom: 36px; }

    .button {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      min-height: 48px;
      padding: 11px 22px;
      border: 1px solid var(--navy);
      border-radius: 8px;
      background: var(--navy);
      color: white;
      text-decoration: none;
      font-size: 14px;
      font-weight: 650;
    }
    .button:hover { background: var(--teal); }
    .button.secondary { background: transparent; color: var(--navy); }
    .button.secondary:hover { background: var(--soft); }

    .actions { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 28px; }

    .profile-links {
      display: flex;
      flex-wrap: wrap;
      gap: 10px 18px;
      margin-top: 18px;
      font-size: 14px;
      font-weight: 600;
    }
    .profile-links a { display: inline-flex; align-items: center; gap: 6px; text-decoration: none; }
    .profile-links a:hover { text-decoration: underline; }

    /* Hero */
    .hero { padding: 90px 0 80px; }
    .hero-grid { display: grid; grid-template-columns: 1.4fr 1fr; align-items: center; gap: 70px; }
    .hero-copy { max-width: 580px; color: var(--muted); font-size: 19px; }
    .affiliation { max-width: 580px; color: var(--muted); font-size: 15px; line-height: 1.65; }
    .affiliation strong { color: var(--ink); font-weight: 600; }

    .profile-card {
      padding: 40px;
      border-radius: 24px;
      background: var(--navy);
      color: #d7e4ed;
    }
    .monogram {
      width: 74px;
      height: 74px;
      display: grid;
      place-items: center;
      margin-bottom: 34px;
      border: 1px solid #5c7c92;
      border-radius: 18px;
      color: white;
      font: 30px Georgia, serif;
    }
    .profile-card h2 { color: white; font-size: 30px; }
    .profile-card .eyebrow { color: #8edbd2; }
    .profile-detail { margin-top: 24px; padding-top: 18px; border-top: 1px solid #36516a; }
    .profile-detail strong { display: block; color: white; }
    .profile-detail span { font-size: 14px; }

    /* Research */
    .research-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 22px; }
    .research-card {
      display: flex;
      flex-direction: column;
      padding: 30px;
      border: 1px solid var(--line);
      border-radius: 16px;
      background: white;
    }
    .research-number {
      display: block;
      margin-bottom: 24px;
      color: var(--teal);
      font-size: 12px;
      font-weight: 750;
      letter-spacing: .5px;
    }
    .research-card h3 { margin-bottom: 14px; font-size: 20px; }
    .research-card p { margin: 0; color: var(--muted); font-size: 15px; }

    /* Publications */
    .publication-tools {
      display: flex;
      align-items: end;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 20px;
      margin-bottom: 32px;
    }
    .search-label { display: grid; gap: 7px; width: min(100%, 390px); color: var(--muted); font-size: 14px; }
    .search-input {
      width: 100%;
      padding: 10px 14px;
      border: 1px solid var(--line);
      border-radius: 8px;
      background: white;
      color: var(--ink);
    }

    .publication-group + .publication-group { margin-top: 40px; }
    .group-heading {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 18px;
      padding-bottom: 12px;
      border-bottom: 1px solid var(--line);
    }
    .group-count {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      min-width: 28px;
      height: 28px;
      padding: 0 8px;
      border-radius: 30px;
      background: var(--soft);
      color: var(--teal);
      font-size: 12.5px;
      font-weight: 700;
    }

    .publication-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 16px; }
    .publication-card {
      display: flex;
      flex-direction: column;
      min-width: 0;
      padding: 18px 20px;
      border: 1px solid var(--line);
      border-radius: 12px;
      background: white;
      transition: border-color .2s, box-shadow .2s;
    }
    .publication-card:hover { border-color: #a9ccc9; box-shadow: 0 6px 18px rgba(16, 43, 70, .05); }
    .publication-meta {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 10px;
    }
    .publication-year { color: var(--teal); font-size: 14px; font-weight: 750; }
    .publication-type {
      padding: 2px 8px;
      border-radius: 30px;
      background: var(--soft);
      color: var(--teal);
      font-size: 10.5px;
      font-weight: 700;
    }
    .publication-card h4 { margin: 0 0 8px; font-size: 15.5px; line-height: 1.4; }
    .publication-authors, .publication-venue {
      margin-bottom: 8px;
      color: var(--muted);
      font-size: 12.5px;
      line-height: 1.5;
      overflow-wrap: anywhere;
    }
    .publication-authors strong { color: var(--ink); }

    .publication-metrics { display: flex; flex-wrap: wrap; gap: 5px; margin-bottom: 10px; }
    .metric-badge {
      display: inline-flex;
      align-items: center;
      padding: 1px 7px;
      border: 1px solid var(--line);
      border-radius: 999px;
      background: var(--paper);
      color: var(--ink);
      font-size: 11px;
      font-weight: 600;
    }
    .metric-badge.quartile {
      border-color: #cce3df;
      background: var(--soft);
      color: var(--teal);
      font-weight: 700;
    }

    .publication-link { align-self: flex-start; margin-top: auto; padding-top: 4px; font-size: 12.5px; font-weight: 650; }
    .empty-state {
      padding: 24px;
      border: 1px dashed var(--line);
      border-radius: 12px;
      color: var(--muted);
      text-align: center;
    }

    /* Collaborations */
    .collab-list {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 14px;
      margin: 0;
      padding: 0;
      list-style: none;
    }
    .collab-item {
      padding: 16px 20px;
      border: 1px solid var(--line);
      border-radius: 12px;
      background: var(--paper);
      transition: border-color .2s, background-color .2s;
    }
    .collab-item:hover { border-color: #a9ccc9; background: var(--soft); }
    .collab-item strong { display: block; color: var(--navy); font-size: 15.5px; line-height: 1.35; }
    .collab-item span { display: block; margin-top: 4px; color: var(--muted); font-size: 13.5px; line-height: 1.45; }

    /* About */
    .about-content { max-width: 780px; }
    .about-content p { max-width: 720px; font-size: 17px; }

    /* Funding */
    .grant {
      display: grid;
      grid-template-columns: 150px 1fr;
      gap: 24px;
      padding: 32px;
      border: 1px solid #cce3df;
      border-radius: 16px;
      background: var(--soft);
    }
    .grant-year { color: var(--teal); font-size: 18px; font-weight: 750; }
    .grant h3 { margin-bottom: 12px; }
    .grant-tags { display: flex; flex-wrap: wrap; gap: 8px; }
    .tag {
      display: inline-block;
      padding: 4px 11px;
      border-radius: 30px;
      background: white;
      color: var(--teal);
      font-size: 12px;
      font-weight: 650;
    }

    footer { padding: 30px 0; border-top: 1px solid var(--line); }
    .footer-content {
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 16px;
      color: var(--muted);
      font-size: 13px;
    }
    .footer-links { display: flex; flex-wrap: wrap; align-items: center; gap: 16px; }
    .footer-links a { display: inline-flex; align-items: center; gap: 5px; }

    @media (max-width: 960px) {
      .publication-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    }

    @media (max-width: 850px) {
      .hero-grid { grid-template-columns: 1fr; gap: 40px; }
      .hero { padding-top: 55px; }
      section { padding: 60px 0; }
      .navigation { flex-direction: column; align-items: flex-start; gap: 10px; padding: 16px 0; }
      nav { gap: 12px 20px; }
      html { scroll-padding-top: 140px; }
    }

    @media (max-width: 650px) {
      .research-grid, .publication-grid, .grant { grid-template-columns: 1fr; }
      .publication-card { padding: 16px; }
      .profile-card { padding: 24px; }
      .grant { gap: 12px; padding: 24px; }
      h1 { letter-spacing: -1px; }
    }

    @media (prefers-reduced-motion: reduce) {
      html { scroll-behavior: auto; }
      * { transition: none !important; }
    }
  </style>
</head>

<body>
  <svg xmlns="http://www.w3.org/2000/svg" style="display: none;" aria-hidden="true">
    <symbol id="icon-email" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <rect x="2" y="4" width="20" height="16" rx="2"/>
      <path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/>
    </symbol>
    <symbol id="icon-orcid" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 0C5.372 0 0 5.372 0 12s5.372 12 12 12 12-5.372 12-12S18.628 0 12 0zM7.369 4.378c.525 0 .947.431.947.947s-.422.947-.947.947a.95.95 0 0 1-.947-.947c0-.525.422-.947.947-.947zm-.722 3.038h1.444v10.041H6.647V7.416zm3.562 0h3.9c3.712 0 5.344 2.653 5.344 5.025 0 2.578-2.016 5.025-5.325 5.025h-3.919V7.416zm1.444 1.303v7.444h2.297c3.272 0 4.022-2.484 4.022-3.722 0-2.016-1.284-3.722-4.097-3.722h-2.222z"/>
    </symbol>
    <symbol id="icon-scholar" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 24a7 7 0 1 1 0-14 7 7 0 0 1 0 14zm0-24L0 9.5l4.838 3.94A8 8 0 0 1 12 9a8 8 0 0 1 7.162 4.44L24 9.5z"/>
    </symbol>
  </svg>

  <a class="skip-link" href="#main">Skip to content</a>

  <header>
    <div class="container navigation">
      <a class="brand" href="#home">Ungkarn Jarujareet<span>.</span></a>
      <nav aria-label="Main navigation">
        <a href="#research">Research</a>
        <a href="#publications">Publications</a>
        <a href="#collaborations">Collaborations</a>
        <a href="#about">About</a>
        <a href="#funding">Funding</a>
      </nav>
    </div>
  </header>

  <main id="main">
    <section class="hero" id="home">
      <div class="container hero-grid">
        <div>
          <div class="eyebrow">Academic portfolio · NECTEC, Thailand</div>
          <h1>Dr. Ungkarn<br>Jarujareet</h1>
          <p class="hero-copy">
            Research at the intersection of biomedical engineering,
            smartphone-based measurement, and deep-learning-assisted analysis.
          </p>
          <p class="affiliation">
            <strong>Researcher at the National Electronics and Computer Technology Center (NECTEC), Thailand.</strong>
            He graduated with a Ph.D. in Biomedical Engineering from the University of Glasgow, UK, and focuses on developing compact differential dynamic microscopy (DDM) systems, portable smartphone-based optical instruments, and deep-learning-assisted methods for aerosol sizing, micro-rheology, and clinical diagnostics.
          </p>

          <div class="profile-links" aria-label="Academic profiles and contact">
            <a href="mailto:ungkarn.jarujareet@nectec.or.th">
              <svg class="icon" aria-hidden="true"><use href="#icon-email"/></svg>
              ungkarn.jarujareet@nectec.or.th
            </a>
            <a href="https://orcid.org/0000-0002-3593-5733" target="_blank" rel="noopener noreferrer">
              <svg class="icon" aria-hidden="true"><use href="#icon-orcid"/></svg>
              ORCID ↗
            </a>
            <a href="https://scholar.google.com/citations?hl=en&user=ZaeqYrwAAAAJ" target="_blank" rel="noopener noreferrer">
              <svg class="icon" aria-hidden="true"><use href="#icon-scholar"/></svg>
              Google Scholar ↗
            </a>
          </div>

          <div class="actions">
            <a class="button" href="#publications">Explore publications →</a>
            <a class="button secondary" href="#about">About the researcher</a>
          </div>
        </div>

        <aside class="profile-card" aria-label="Research profile highlights">
          <div class="monogram" aria-hidden="true">UJ</div>
          <div class="eyebrow">Research focus</div>
          <h2>Portable tools.<br>Scientific insight.</h2>
          <p>
            Selected work explores accessible optical instruments,
            particle sizing, and micro-rheological assessment.
          </p>
          <div class="profile-detail">
            <strong>Biomedical Engineering</strong>
            <span>Ph.D., University of Glasgow, UK</span>
          </div>
          <div class="profile-detail">
            <strong>NECTEC</strong>
            <span>National Electronics and Computer Technology Center</span>
          </div>
        </aside>
      </div>
    </section>

    <section class="white-section" id="research">
      <div class="container">
        <div class="section-heading">
          <div class="eyebrow">Research</div>
          <h2>Measurement meets computation.</h2>
          <p class="muted">
            Core research themes led as first author across peer-reviewed journal articles.
          </p>
        </div>

        <div class="research-grid">
          <article class="research-card">
            <span class="research-number">01 / AEROSOL CHARACTERIZATION</span>
            <h3>Compact DDM for aerosol sizing</h3>
            <p>
              Compact differential dynamic microscopy devices for
              aerosol particle size distribution measurement.
            </p>
          </article>

          <article class="research-card">
            <span class="research-number">02 / SMARTPHONE PLATFORMS</span>
            <h3>Portable micro- &amp; nanoparticle sizing</h3>
            <p>
              Smartphone-based optical platforms enabling portable and
              cost-effective characterization of micro- and nanoparticles.
            </p>
          </article>

          <article class="research-card">
            <span class="research-number">03 / DEEP LEARNING &amp; MICRO-RHEOLOGY</span>
            <h3>DeepDDM &amp; clinical blood diagnostics</h3>
            <p>
              Deep-learning-assisted differential dynamic microscopy for
              micro-volume fluid rheology and automated β-thalassemia
              classification from image structure functions.
            </p>
          </article>

          <article class="research-card">
            <span class="research-number">04 / OPTICAL INSTRUMENTATION</span>
            <h3>Accessible smartphone spectroscopy</h3>
            <p>
              Low-cost dual-beam smartphone visible spectrometers
              for scientific and educational applications.
            </p>
          </article>
        </div>
      </div>
    </section>

    <section id="publications">
      <div class="container">
        <div class="section-heading">
          <div class="eyebrow">Publications</div>
          <h2>Research in print.</h2>
          <p class="muted">
            Browse journal articles and conference papers, organized by publication type.
          </p>
        </div>

        <div class="publication-tools">
          <span id="publication-count" class="muted" role="status" aria-live="polite"></span>
          <label class="search-label" for="publication-search">
            Search publications
            <input id="publication-search" class="search-input" type="search"
              placeholder="Title, author, venue, quartile, or year…">
          </label>
        </div>

        <div class="publication-group" id="journal-group">
          <div class="group-heading">
            <h3 id="journal-heading">Journal Articles</h3>
            <span class="group-count" id="journal-count" aria-label="Matching journal article count"></span>
          </div>
          <div class="publication-grid" id="journal-list" aria-labelledby="journal-heading"></div>
        </div>

        <div class="publication-group" id="conference-group">
          <div class="group-heading">
            <h3 id="conference-heading">Conference Papers</h3>
            <span class="group-count" id="conference-count" aria-label="Matching conference paper count"></span>
          </div>
          <div class="publication-grid" id="conference-list" aria-labelledby="conference-heading"></div>
        </div>

        <p class="empty-state" id="empty-state" hidden>
          No publications match your search. Try another keyword.
        </p>

        <noscript>
          <p>Enable JavaScript to display the publication cards, or visit the academic profiles below.</p>
        </noscript>

        <div class="actions">
          <a class="button secondary" href="https://orcid.org/0000-0002-3593-5733" target="_blank" rel="noopener noreferrer">
            <svg class="icon" aria-hidden="true"><use href="#icon-orcid"/></svg>
            ORCID Profile ↗
          </a>
          <a class="button secondary" href="https://scholar.google.com/citations?hl=en&user=ZaeqYrwAAAAJ" target="_blank" rel="noopener noreferrer">
            <svg class="icon" aria-hidden="true"><use href="#icon-scholar"/></svg>
            Google Scholar ↗
          </a>
        </div>
      </div>
    </section>

    <section class="white-section" id="collaborations">
      <div class="container">
        <div class="section-heading">
          <div class="eyebrow">Collaborations</div>
          <h2>Research partners.</h2>
          <p class="muted">
            Collaborating universities and faculties across published journal articles.
          </p>
        </div>

        <ul class="collab-list">
          <li class="collab-item">
            <strong>Khon Kaen University</strong>
            <span>Faculty of Science</span>
          </li>
          <li class="collab-item">
            <strong>Chiang Mai University</strong>
            <span>Faculty of Medicine</span>
          </li>
          <li class="collab-item">
            <strong>Thammasat University</strong>
            <span>Faculty of Dentistry</span>
          </li>
          <li class="collab-item">
            <strong>Mahidol University</strong>
            <span>Faculty of Medicine Siriraj Hospital</span>
          </li>
          <li class="collab-item">
            <strong>Chulalongkorn University</strong>
            <span>Faculty of Pharmaceutical Sciences</span>
          </li>
        </ul>
      </div>
    </section>

    <section id="about">
      <div class="container">
        <div class="about-content">
          <div class="eyebrow">About</div>
          <h2>An interdisciplinary research perspective.</h2>
          <p>
            Dr. Ungkarn Jarujareet is a researcher at the National
            Electronics and Computer Technology Center (NECTEC) in Thailand.
            He graduated with a Ph.D. in Biomedical Engineering from the University of Glasgow, UK.
          </p>
          <p class="muted">
            His academic background spans computer engineering and biomedical
            engineering. His publications explore smartphone-based scientific
            instruments, optical measurement, and deep-learning-assisted analysis.
          </p>
        </div>
      </div>
    </section>

    <section class="white-section" id="funding">
      <div class="container">
        <div class="section-heading">
          <div class="eyebrow">Research funding</div>
          <h2>Supporting scientific exploration.</h2>
        </div>

        <article class="grant">
          <div class="grant-year">2024–2026</div>
          <div>
            <h3>TRF Grant for New Researchers</h3>
            <p class="muted">National Research Council of Thailand (NRCT)</p>
            <div class="grant-tags">
              <span class="tag">Principal Investigator (PI)</span>
              <span class="tag">Grant No. N42A670486</span>
            </div>
          </div>
        </article>
      </div>
    </section>
  </main>

  <footer>
    <div class="container footer-content">
      <span>Dr. Ungkarn Jarujareet · Academic Portfolio</span>
      <div class="footer-links">
        <a href="mailto:ungkarn.jarujareet@nectec.or.th">
          <svg class="icon" aria-hidden="true"><use href="#icon-email"/></svg>
          Email
        </a>
        <a href="https://orcid.org/0000-0002-3593-5733" target="_blank" rel="noopener noreferrer">
          <svg class="icon" aria-hidden="true"><use href="#icon-orcid"/></svg>
          ORCID
        </a>
        <a href="https://scholar.google.com/citations?hl=en&user=ZaeqYrwAAAAJ" target="_blank" rel="noopener noreferrer">
          <svg class="icon" aria-hidden="true"><use href="#icon-scholar"/></svg>
          Google Scholar
        </a>
        <a href="#home">Back to top ↑</a>
      </div>
    </div>
  </footer>

  <script>
    const publications = [
      {
        type: "journal",
        year: 2027,
        title: "A compact differential dynamic microscopy device for aerosol particle size distribution measurement",
        authors: "Jarujareet, U., Panumasvavat, J., Khoomrung, S., & Jariyasopit, N.",
        venue: "Powder Technology, 488, 123587.",
        doi: "10.1016/j.powtec.2026.123587",
        quartile: "Q1",
        impactFactor: "5.5",
        citeScore: "9.2"
      },
      {
        type: "journal",
        year: 2026,
        title: "Development of azithromycin-loaded nanostructured lipid carriers for nebulized delivery in cystic fibrosis-associated Pseudomonas aeruginosa infections",
        authors: "Lwin, N. T., Boonkanokwong, V., Phongsopitanun, W., Jarujareet, U., Muangsanit, P., Areecheewakul, S., Chatchawalsaisin, J., & Nimmano, N.",
        venue: "OpenNano, 100326.",
        doi: "10.1016/j.onano.2026.100326",
        quartile: "Q1",
        citeScore: "17.3"
      },
      {
        type: "journal",
        year: 2026,
        title: "A smartphone platform for portable and cost-effective micro- and nanoparticle sizing",
        authors: "Jarujareet, U., & Koonyosying, P.",
        venue: "Sensors and Actuators A: Physical, 117372.",
        doi: "10.1016/j.sna.2025.117372",
        quartile: "Q1",
        impactFactor: "4.9",
        citeScore: "8.2"
      },
      {
        type: "journal",
        year: 2025,
        title: "Classification of beta-thalassemia major and HbE/beta-thalassemia via deep learning of image structure function image",
        authors: "Jarujareet, U., Wiratchawa, K., Petiwathayakorn, T., Koonyosying, P., Hantrakool, S., Srichairatanakool, S., & Intharah, T.",
        venue: "Biomedical Signal Processing and Control, 107265.",
        doi: "10.1016/j.bspc.2024.107265",
        quartile: "Q1",
        impactFactor: "5.7",
        citeScore: "13.0"
      },
      {
        type: "journal",
        year: 2024,
        title: "A Compact Differential Dynamic Microscopy-based Device (cDDM): An Approach Tool for Early Detection of Hypercoagulable State in Transfusion-Dependent-β-Thalassemia Patients",
        authors: "Petiwathayakorn, T., Paradee, N., Hantrakool, S., Jarujareet, U., Intharah, T., Srichairatanakool, S., & Koonyosying, P.",
        venue: "ACS Applied Bio Materials.",
        doi: "10.1021/acsabm.4c00516",
        quartile: "Q1",
        impactFactor: "5.6",
        citeScore: "8.0"
      },
      {
        type: "journal",
        year: 2024,
        title: "The in vitro assessment of rheological properties and dentin remineralization of saliva substitutes containing propolis and aloe vera extracts",
        authors: "Srisomboon, S., Intharah, T., Jarujareet, U., Toneluck, A., & Panpisut, P.",
        venue: "PLOS ONE, 19(5), e0304156.",
        doi: "10.1371/journal.pone.0304156",
        quartile: "Q1",
        impactFactor: "2.8",
        citeScore: "4.8"
      },
      {
        type: "journal",
        year: 2023,
        title: "DeepDDM: A compact deep-learning assisted platform for micro-rheological assessment of micro-volume fluids",
        authors: "Jarujareet, U., Wiratchawa, K., Panpisut, P., & Intharah, T.",
        venue: "IEEE Access, 11, 68900–68910.",
        doi: "10.1109/access.2023.3290496",
        quartile: "Q1",
        impactFactor: "4.2",
        citeScore: "9.3"
      },
      {
        type: "journal",
        year: 2023,
        title: "A Low-Cost Dual-Beam Smartphone Visible Spectrometer",
        authors: "Jarujareet, U., Pichayawaytin, G., Sripetch, P., Doljirapisit, N., Sumriddetchkajorn, S., Prempree, P., Chaitavon, K., Punpetch, P., & Amarit, R.",
        venue: "Journal of Chemical Education.",
        doi: "10.1021/acs.jchemed.2c00642",
        quartile: "Q2",
        impactFactor: "3.0",
        citeScore: "5.0"
      },
      {
        type: "journal",
        year: 2016,
        title: "High-quality large-magnification polymer lens from needle moving technique and thermal assisted moldless fabrication process",
        authors: "Amarit, R., Kopwitthaya, A., Pongsoon, P., Jarujareet, U., Chaitavon, K., Porntheeraphat, S., Sumriddetchkajorn, S., & Koanantakool, T.",
        venue: "PLOS ONE, 11(1), e0146414.",
        doi: "10.1371/journal.pone.0146414",
        quartile: "Q1",
        impactFactor: "2.8",
        citeScore: "4.8"
      },
      {
        type: "conference",
        year: 2024,
        title: "ThalNet: Deep Learning for Thalassemia via Blood Image Structure Function Image",
        authors: "Wiratchawa, K., Petiwathayakorn, T., Srichairatanakool, S., Koonyosying, P., Jarujareet, U., & Intharah, T.",
        venue: "2024 International Technical Conference on Circuits/Systems, Computers and Communications (ITC-CSCC).",
        doi: "10.1109/ITC-CSCC62988.2024.10628173"
      },
      {
        type: "conference",
        year: 2016,
        title: "Rapid wasted-free microfluidic fabrication based on ink-jet approach for microfluidic sensing applications",
        authors: "Jarujareet, U., Amarit, R., & Sumriddetchkajorn, S.",
        venue: "Proceedings of SPIE - The International Society for Optical Engineering.",
        doi: "10.1117/12.2246142"
      },
      {
        type: "conference",
        year: 2010,
        title: "An improvement of iris-blob map approach for iris identification",
        authors: "Jarujareet, U., & Covavisaruch, N.",
        venue: "ECTI-CON 2010 - The 2010 ECTI International Conference on Electrical Engineering/Electronics, Computer, Telecommunications and Information Technology."
      }
    ];

    const search = document.getElementById("publication-search");
    const totalCount = document.getElementById("publication-count");
    const emptyState = document.getElementById("empty-state");

    function createElement(tag, className, text) {
      const element = document.createElement(tag);
      if (className) element.className = className;
      if (text !== undefined) element.textContent = text;
      return element;
    }

    function createPublicationCard(publication) {
      const card = createElement("article", "publication-card");
      const meta = createElement("div", "publication-meta");

      meta.append(
        createElement("span", "publication-year", publication.year),
        createElement(
          "span",
          "publication-type",
          publication.type === "journal" ? "Journal Article" : "Conference Paper"
        )
      );

      const title = createElement("h4", "", publication.title);
      const authors = createElement("p", "publication-authors");

      const name = "Jarujareet, U.";
      const parts = publication.authors.split(name);
      parts.forEach((part, index) => {
        authors.append(document.createTextNode(part));
        if (index < parts.length - 1) {
          authors.append(createElement("strong", "", name));
        }
      });

      card.append(meta, title, authors);

      if (publication.venue) {
        const venue = createElement("p", "publication-venue");
        venue.append(createElement("em", "", publication.venue));
        card.append(venue);
      }

      if (publication.quartile || publication.impactFactor || publication.citeScore) {
        const metrics = createElement("div", "publication-metrics");
        if (publication.quartile) {
          metrics.append(createElement("span", "metric-badge quartile", publication.quartile));
        }
        if (publication.impactFactor) {
          metrics.append(createElement("span", "metric-badge", "IF " + publication.impactFactor));
        }
        if (publication.citeScore) {
          metrics.append(createElement("span", "metric-badge", "CiteScore " + publication.citeScore));
        }
        card.append(metrics);
      }

      if (publication.doi) {
        const link = createElement("a", "publication-link", "Read publication ↗");
        link.href = "https://doi.org/" + publication.doi;
        link.target = "_blank";
        link.rel = "noopener noreferrer";
        link.setAttribute("aria-label", "Read " + publication.title + " (opens in a new tab)");
        card.append(link);
      }

      return card;
    }

    function renderPublications() {
      const query = search.value.trim().replace(/\s+/g, " ").toLocaleLowerCase();

      const filtered = publications
        .filter(publication => {
          const searchable = [
            publication.title,
            publication.authors,
            publication.venue || "",
            publication.year,
            publication.type === "journal" ? "journal article" : "conference paper",
            publication.doi || "",
            publication.quartile || "",
            publication.impactFactor ? "IF " + publication.impactFactor : "",
            publication.citeScore ? "CiteScore " + publication.citeScore : ""
          ].join(" ").replace(/\s+/g, " ").toLocaleLowerCase();

          return searchable.includes(query);
        })
        .sort((a, b) => b.year - a.year);

      ["journal", "conference"].forEach(type => {
        const list = document.getElementById(type + "-list");
        const group = document.getElementById(type + "-group");
        const count = document.getElementById(type + "-count");
        const entries = filtered.filter(item => item.type === type);

        list.replaceChildren(...entries.map(createPublicationCard));
        count.textContent = entries.length;
        group.hidden = entries.length === 0;
      });

      totalCount.textContent =
        `${filtered.length} publication${filtered.length === 1 ? "" : "s"}${query ? " found" : ""}`;
      emptyState.hidden = filtered.length !== 0;
    }

    search.addEventListener("input", renderPublications);
    renderPublications();
  </script>
</body>
</html>
{:/nomarkdown}
