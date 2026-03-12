<!doctype html>
<html lang="de">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Abteilung für ungeklärte Küchenphänomene</title>
    <meta
      name="description"
      content="Die offizielle inoffizielle Behörde für Marmeladenbrot-Paradoxien, verschwundene Tupperdeckel und mysterös aktive Herdplatten."
    />
    <style>
      :root {
        --bg: #f8fafc;
        --card: #ffffff;
        --text: #0f172a;
        --muted: #475569;
        --line: #e2e8f0;
        --accent: #f59e0b;
        --accent-soft: #fef3c7;
        --dark: #111827;
      }

      * {
        box-sizing: border-box;
      }

      body {
        margin: 0;
        font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
        background: var(--bg);
        color: var(--text);
        line-height: 1.6;
      }

      a {
        color: inherit;
        text-decoration: none;
      }

      .container {
        width: min(1100px, calc(100% - 32px));
        margin: 0 auto;
      }

      .hero {
        background: linear-gradient(135deg, #fff7ed 0%, #ffffff 45%, #fef3c7 100%);
        border-bottom: 1px solid var(--line);
      }

      .hero-inner {
        padding: 88px 0 72px;
      }

      .badge {
        display: inline-block;
        background: var(--accent-soft);
        color: #92400e;
        border: 1px solid #fcd34d;
        padding: 10px 16px;
        border-radius: 999px;
        font-size: 14px;
        font-weight: 700;
        margin-bottom: 24px;
      }

      h1 {
        font-size: clamp(2.2rem, 6vw, 4.2rem);
        line-height: 1.05;
        margin: 0;
        max-width: 900px;
      }

      .lead {
        font-size: 1.15rem;
        max-width: 760px;
        color: var(--muted);
        margin: 24px 0 0;
      }

      .buttons {
        display: flex;
        flex-wrap: wrap;
        gap: 14px;
        margin-top: 32px;
      }

      .btn {
        display: inline-block;
        padding: 14px 20px;
        border-radius: 18px;
        font-weight: 700;
        transition: transform 0.15s ease, box-shadow 0.15s ease;
      }

      .btn:hover {
        transform: translateY(-1px);
      }

      .btn-primary {
        background: var(--dark);
        color: white;
        box-shadow: 0 10px 25px rgba(15, 23, 42, 0.12);
      }

      .btn-secondary {
        background: white;
        border: 1px solid var(--line);
        color: var(--text);
      }

      section {
        padding: 64px 0;
      }

      .grid-3,
      .grid-cards,
      .grid-2 {
        display: grid;
        gap: 24px;
      }

      .grid-3 {
        grid-template-columns: repeat(3, minmax(0, 1fr));
      }

      .grid-cards {
        grid-template-columns: repeat(3, minmax(0, 1fr));
      }

      .grid-2 {
        grid-template-columns: 1.05fr 0.95fr;
        align-items: start;
      }

      .card {
        background: var(--card);
        border: 1px solid var(--line);
        border-radius: 28px;
        padding: 24px;
        box-shadow: 0 8px 24px rgba(15, 23, 42, 0.04);
      }

      .kicker {
        font-size: 0.82rem;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        font-weight: 800;
        color: #64748b;
        margin: 0 0 8px;
      }

      h2 {
        font-size: clamp(1.8rem, 3vw, 2.4rem);
        margin: 0 0 12px;
      }

      h3 {
        font-size: 1.25rem;
        margin: 0 0 10px;
      }

      p {
        margin: 0;
      }

      .section-intro {
        max-width: 720px;
        margin-bottom: 28px;
      }

      .section-intro p,
      .card p,
      .dark-card p,
      .note p,
      .step p {
        color: var(--muted);
      }

      .dark-card {
        background: linear-gradient(180deg, #111827 0%, #0f172a 100%);
        color: white;
        border-radius: 30px;
        padding: 32px;
        box-shadow: 0 18px 40px rgba(15, 23, 42, 0.16);
      }

      .dark-card .kicker {
        color: #fcd34d;
      }

      .dark-card p {
        color: #e2e8f0;
      }

      .quote-box {
        margin-top: 24px;
        background: rgba(255, 255, 255, 0.08);
        border: 1px solid rgba(255, 255, 255, 0.1);
        border-radius: 22px;
        padding: 20px;
      }

      .quote-box strong {
        color: #fde68a;
      }

      .steps {
        display: grid;
        gap: 14px;
        margin-top: 24px;
      }

      .step {
        display: flex;
        gap: 14px;
        align-items: flex-start;
        background: #f8fafc;
        border-radius: 22px;
        padding: 16px;
      }

      .step-number {
        width: 40px;
        height: 40px;
        border-radius: 16px;
        background: var(--accent-soft);
        color: #92400e;
        font-weight: 800;
        display: flex;
        align-items: center;
        justify-content: center;
        flex: 0 0 40px;
      }

      .note {
        background: linear-gradient(90deg, #fef3c7 0%, #fff7ed 55%, #ffffff 100%);
        border: 1px solid #fde68a;
        border-radius: 32px;
        padding: 32px;
      }

      footer {
        padding: 0 0 56px;
      }

      @media (max-width: 900px) {
        .grid-3,
        .grid-cards,
        .grid-2 {
          grid-template-columns: 1fr;
        }

        .hero-inner {
          padding: 72px 0 56px;
        }
      }
    </style>
  </head>
  <body>
    <header class="hero">
      <div class="container hero-inner">
        <div class="badge">Inoffiziell anerkannt in nahezu jedem Haushalt</div>
        <h1>Abteilung für ungeklärte Küchenphänomene</h1>
        <p class="lead">
          Wir untersuchen jene Vorfälle, bei denen die Faktenlage unklar, der Geruch verdächtig und die Verantwortlichen plötzlich erstaunlich schweigsam sind.
        </p>
        <div class="buttons">
          <a class="btn btn-primary" href="#faelle">Aktuelle Fälle ansehen</a>
          <a class="btn btn-secondary" href="#einsatz">Einsatzprotokoll prüfen</a>
        </div>
      </div>
    </header>

    <main>
      <section>
        <div class="container grid-3">
          <article class="card">
            <p class="kicker">Zuständigkeit</p>
            <p><strong>Kleine Katastrophen des Küchenalltags</strong></p>
          </article>
          <article class="card">
            <p class="kicker">Schwerpunkt</p>
            <p><strong>Wärmequellen, Geräusche und verschwundene Gegenstände</strong></p>
          </article>
          <article class="card">
            <p class="kicker">Einstufung</p>
            <p><strong>Streng vertraulich zwischen Kaffeemaschine und Gewürzregal</strong></p>
          </article>
        </div>
      </section>

      <section id="faelle">
        <div class="container">
          <div class="section-intro">
            <h2>Laufende Ermittlungen</h2>
            <p>Eine Auswahl besonders sensibler Fälle aus dem Bereich der ungeklärten Küchenvorgänge.</p>
          </div>
          <div class="grid-cards">
            <article class="card">
              <h3>Das Marmeladenbrot-Paradoxon</h3>
              <p>Untersuchung der Frage, warum belegte Brote bevorzugt dort landen, wo der Schaden maximal ist.</p>
            </article>
            <article class="card">
              <h3>Der verschwundene Tupperdeckel</h3>
              <p>Sonderermittlung zu Deckeln, die trotz vollständiger Bestandsaufnahme nie wieder auftauchen.</p>
            </article>
            <article class="card">
              <h3>Die mysteriöse Küchenschere</h3>
              <p>Analyse von Scheren, deren Herkunft niemand erklären kann, die aber immer schon da gewesen sein sollen.</p>
            </article>
            <article class="card">
              <h3>Spontane Kühlschrankgeräusche</h3>
              <p>Akustische Bewertung nächtlicher Geräuschereignisse zwischen harmloser Kühlung und latentem Weltuntergang.</p>
            </article>
            <article class="card">
              <h3>Milchstatus: noch gut oder schon mutig?</h3>
              <p>Zeitkritische Prüfverfahren zur Einordnung sensorisch fragwürdiger Lebensmittelzustände.</p>
            </article>
            <article class="card">
              <h3>Die Herdplatte ist aus unerfindlichen Gründen an</h3>
              <p>Einer der brisantesten Fälle der Behörde: Niemand war es, niemand weiß etwas, aber irgendetwas ist definitiv heiß.</p>
            </article>
          </div>
        </div>
      </section>

      <section id="einsatz">
        <div class="container grid-2">
          <article class="dark-card">
            <p class="kicker">Sonderfall Stufe Rot</p>
            <h2>Die Herdplatte ist aus unerfindlichen Gründen an</h2>
            <p>
              Dieser Vorfall zählt zu den kritischsten Einsätzen der Abteilung. Typischerweise beteuern alle Anwesenden, nichts damit zu tun zu haben, während gleichzeitig ein latent verbrannter Geruch die Lage eskalieren lässt.
            </p>
            <div class="quote-box">
              <p><strong>Typischer Einsatzdialog</strong></p>
              <p>„Riecht ihr das auch?“</p>
              <p>„Nein?“</p>
              <p>„Doch, irgendwas ist heiß.“</p>
              <p><strong>Zwei Sekunden später: kollektive Panik.</strong></p>
            </div>
          </article>

          <article class="card">
            <h2>Standardisiertes Einsatzprotokoll</h2>
            <p>Zur schnellen Lagebewertung