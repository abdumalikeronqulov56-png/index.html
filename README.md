# index.html
<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Texa GR — Instagram Guruh</title>
  <style>
    :root {
      --bg: #0b0d12;
      --panel: #131722;
      --card: #181d2b;
      --line: #283148;
      --text: #f3f5f9;
      --muted: #9aa6bd;
      --accent: #38bdf8;
      --accent-2: #f97316;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      background: var(--bg);
      color: var(--text);
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      line-height: 1.5;
    }

    .container {
      max-width: 780px;
      margin: 0 auto;
      padding: 20px 14px 56px;
    }

    header {
      background: var(--panel);
      border: 1px solid var(--line);
      border-radius: 18px;
      padding: 20px;
      margin-bottom: 16px;
    }

    .tag {
      display: inline-block;
      font-size: 12px;
      font-weight: 700;
      color: var(--accent);
      background: rgba(56, 189, 248, 0.12);
      border: 1px solid rgba(56, 189, 248, 0.3);
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 10px;
    }

    h1 { font-size: 26px; margin-bottom: 6px; }
    .lead { color: var(--muted); font-size: 14px; }

    .lock-banner {
      margin-top: 12px;
      padding: 10px 12px;
      border-radius: 12px;
      background: rgba(249, 115, 22, 0.12);
      border: 1px solid rgba(249, 115, 22, 0.35);
      color: #fed7aa;
      font-size: 13px;
      font-weight: 600;
    }

    .topics {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      margin-top: 14px;
    }

    .chip {
      padding: 7px 12px;
      border-radius: 999px;
      border: 1px solid var(--line);
      background: var(--card);
      color: var(--text);
      font-size: 13px;
      cursor: pointer;
    }

    .chip.active {
      background: var(--accent);
      color: #071018;
      border-color: var(--accent);
      font-weight: 700;
    }

    .section-title {
      font-size: 15px;
      font-weight: 700;
      margin: 18px 0 10px;
      color: var(--text);
    }

    .feed {
      display: grid;
      gap: 10px;
    }

    .post {
      background: var(--card);
      border: 1px solid var(--line);
      border-radius: 16px;
      padding: 15px;
    }

    .post-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 8px;
      font-size: 12px;
      color: var(--muted);
    }

    .author { font-weight: 700; color: var(--text); font-size: 14px; }

    .topic-badge {
      padding: 3px 9px;
      border-radius: 999px;
      background: rgba(249, 115, 22, 0.14);
      color: #fdba74;
      font-weight: 600;
    }

    .post p { font-size: 14px; color: #e2e8f0; }

    .rules {
      margin-top: 18px;
      background: var(--panel);
      border: 1px solid var(--line);
      border-radius: 18px;
      padding: 16px;
    }

    .rules ul { padding-left: 18px; color: var(--muted); font-size: 13px; }
    .rules li { margin-bottom: 6px; }

    footer {
      text-align: center;
      color: var(--muted);
      font-size: 12px;
      margin-top: 26px;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="tag">INSTAGRAM GURUH • TEXA GR</div>
      <h1>Texa GR</h1>
      <p class="lead">
        Guruh ichidagi qiziq suhbatlar, rollar va kayfiyat sahifasi.
      </p>
      <div class="lock-banner">Boshqalar yozishmaydi 😂 — faqat Admin nazoratida.</div>
      <div class="topics" id="filterBar">
        <button class="chip active" data-topic="Hammasi">Hammasi</button>
        <button class="chip" data-topic="Guruh">Guruh</button>
        <button class="chip" data-topic="Xarakter">Xarakter</button>
        <button class="chip" data-topic="Yangi a’zo">Yangi a’zo</button>
        <button class="chip" data-topic="Admin">Admin</button>
      </div>
    </header>

    <div class="section-title">Suhbatlar lentasi</div>
    <section class="feed" id="feed"></section>

    <section class="rules">
      <div class="section-title" style="margin-top:0;">Texa GR qoidasi</div>
      <ul>
        <li>Boshqalar yozishmaydi 😂 — yozuvlarni faqat Admin yangilaydi.</li>
        <li>Guruhdagi har bir a’zoning o‘z uslubi va roli saqlanadi.</li>
      </ul>
    </section>

    <footer>Texa GR • Admin sahifasi</footer>
  </div>

  <script>
    const posts = [
      {
        author: 'Admin',
        topic: 'Admin',
        text: 'Men admin. Guruh yopiq rejimda — boshqalar yozishmaydi 😂'
      },
      {
        author: 'Sumayya',
        topic: 'Xarakter',
        text: 'Sumayya — so‘kish bo‘yicha chempion.'
      },
      {
        author: 'Asila',
        topic: 'Xarakter',
        text: 'Asila — shunchaki jiddiy.'
      },
      {
        author: 'Akbarjon',
        topic: 'Guruh',
        text: 'Akbarjon — juda aktiv.'
      },
      {
        author: 'Ochilova',
        topic: 'Guruh',
        text: 'Ochilova — hammaning singlisi.'
      },
      {
        author: 'Osiya',
        topic: 'Yangi a’zo',
        text: 'Osiya — yaqinda qo‘shildi.'
      }
    ];

    let activeTopic = 'Hammasi';

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function render() {
      const feed = document.getElementById('feed');
      const filtered = activeTopic === 'Hammasi'
        ? posts
        : posts.filter((p) => p.topic === activeTopic);

      feed.innerHTML = filtered.map((p) => `
        <article class="post">
          <div class="post-head">
            <span class="author">${escapeHtml(p.author)}</span>
            <span class="topic-badge">${escapeHtml(p.topic)}</span>
          </div>
          <p>${escapeHtml(p.text)}</p>
        </article>
      `).join('');
    }

    document.getElementById('filterBar').addEventListener('click', (e) => {
      const btn = e.target.closest('.chip');
      if (!btn) return;
      activeTopic = btn.dataset.topic;
      document.querySelectorAll('.chip').forEach((c) => c.classList.toggle('active', c === btn));
      render();
    });

    render();
  </script>
</body>
</html>
