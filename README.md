<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dafa - README.md Preview</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      background: #0d1117;
      color: #e6edf3;
      font-family: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      padding: 28px 16px;
    }
    .frame {
      max-width: 900px;
      margin: 0 auto;
      background: #0d1117;
      border: 1px solid #30363d;
      border-radius: 12px;
      overflow: hidden;
    }
    .topbar {
      background: #161b22;
      padding: 12px 18px;
      border-bottom: 1px solid #30363d;
      font-size: 13px;
      color: #8b949e;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    }
    .content { padding: 28px; }
    .hero {
      background: linear-gradient(120deg, #0b0f17 0%, #1db954 55%, #121212 100%);
      border-radius: 14px;
      padding: 44px 24px;
      text-align: center;
    }
    .hero h1 { font-size: 38px; font-weight: 800; letter-spacing: 0.5px; }
    .hero p { margin-top: 8px; color: #e8fff0; font-size: 15px; }
    .typing {
      text-align: center;
      color: #1ed760;
      font-weight: 700;
      margin: 18px 0 14px;
      font-size: 18px;
    }
    .actions { display: flex; justify-content: center; gap: 10px; flex-wrap: wrap; margin-bottom: 24px; }
    .btn {
      text-decoration: none;
      font-size: 12px;
      font-weight: 700;
      padding: 9px 14px;
      border-radius: 6px;
    }
    .btn-green { background: #1db954; color: #fff; }
    .btn-dark { background: #161b22; color: #1ed760; border: 1px solid #30363d; }
    h2 {
      font-size: 19px;
      margin: 26px 0 14px;
      padding-bottom: 8px;
      border-bottom: 1px solid #21262d;
    }
    .grid-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; }
    .card {
      background: #121212;
      border: 1px solid #262c36;
      border-radius: 10px;
      padding: 16px;
    }
    .card.alt { background: #191414; }
    .tag {
      display: inline-block;
      font-size: 10px;
      font-family: ui-monospace, monospace;
      color: #1ed760;
      background: #13261a;
      padding: 3px 7px;
      border-radius: 4px;
      margin-bottom: 10px;
    }
    .card h3 { font-size: 17px; margin-bottom: 6px; }
    .card p { font-size: 13px; color: #b1bac4; line-height: 1.5; }
    table { width: 100%; border-collapse: collapse; font-size: 13px; }
    th, td { border: 1px solid #30363d; padding: 10px 12px; text-align: left; }
    th { background: #161b22; }
    .drop {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
      background: #121212;
      border: 1px solid #262c36;
      border-radius: 10px;
      padding: 20px;
    }
    .drop p { color: #b1bac4; font-size: 13.5px; margin-top: 6px; }
    .stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; }
    .stat {
      background: #121212;
      border: 1px solid #1db954;
      border-radius: 10px;
      padding: 16px;
    }
    .stat strong { color: #1ed760; display: block; margin-bottom: 6px; }
    .stat span { color: #b1bac4; font-size: 12.5px; }
    @media (max-width: 720px) {
      .grid-3, .stats { grid-template-columns: 1fr; }
      .drop { flex-direction: column; align-items: flex-start; }
    }
  </style>
</head>
<body>
  <div class="frame">
    <div class="topbar">dafajudin / README.md</div>
    <div class="content">
      <div class="hero">
        <h1>HI THERE, I'M DAFA</h1>
        <p>Data Analyst &bull; Raw Rows to Decisions</p>
      </div>

      <div class="typing">SQL + Python + Power BI on Repeat</div>
      <div class="actions">
        <a class="btn btn-green" href="https://linkedin.com/in/mdafasirajudin" target="_blank">LinkedIn</a>
        <a class="btn btn-dark" href="https://github.com/dafajudin" target="_blank">GitHub</a>
      </div>

      <h2>Analyst Highlights</h2>
      <div class="grid-3">
        <div class="card">
          <span class="tag">TRACK #01</span>
          <h3>Dafa</h3>
          <p>Computer Science graduate focused on automating reports, dashboards, and decision support.</p>
        </div>
        <div class="card alt">
          <span class="tag">ON REPEAT</span>
          <h3>BI &amp; Stories</h3>
          <p>Business Intelligence, data visualization, and predictive analytics.</p>
        </div>
        <div class="card">
          <span class="tag">NEXT QUEUE</span>
          <h3>Leveling Up</h3>
          <p>Advanced SQL, data engineering basics, and analytics workflows.</p>
        </div>
      </div>

      <h2>Top Rotation</h2>
      <table>
        <thead>
          <tr><th>#</th><th>Tool</th><th>Role</th></tr>
        </thead>
        <tbody>
          <tr><td>1</td><td>SQL</td><td>Joins, CTEs, window functions, prep</td></tr>
          <tr><td>2</td><td>Python</td><td>Cleaning, EDA, automation</td></tr>
          <tr><td>3</td><td>Power BI</td><td>Interactive dashboards</td></tr>
          <tr><td>4</td><td>Excel</td><td>Audits, pivots, ad-hoc checks</td></tr>
          <tr><td>5</td><td>Jupyter</td><td>Notebooks &amp; experiments</td></tr>
          <tr><td>6</td><td>Git</td><td>Version control</td></tr>
        </tbody>
      </table>

      <h2>Featured Drop</h2>
      <div class="drop">
        <div>
          <h3>Customer Shopping Trends Dashboard</h3>
          <p>Dynamic dashboard to visualize monthly sales and uncover shopping behavior trends (Excel, Power BI).</p>
        </div>
        <a class="btn btn-green" href="https://github.com/dafajudin?tab=repositories" target="_blank">Repositories</a>
      </div>

      <h2>Contribution Playback</h2>
      <div class="stats">
        <div class="stat"><strong>GitHub Stats</strong><span>Loaded via github-readme-stats</span></div>
        <div class="stat"><strong>Streak</strong><span>Loaded via streak-stats</span></div>
        <div class="stat"><strong>Top Languages</strong><span>Loaded via top-langs</span></div>
      </div>
    </div>
  </div>
</body>
</html>
