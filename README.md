<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dafa — README.md Preview</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Montserrat, Inter & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Montserrat:wght@600;700;800;900&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            gh: {
              canvas: '#0d1117',
              card: '#161b22',
              border: '#30363d',
              text: '#e6edf3',
              muted: '#8b949e',
            },
            sp: {
              deep: '#0b0f17',
              dark: '#121212',
              card: '#191414',
              green: '#1db954',
              bright: '#1ed760',
            }
          },
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            display: ['Montserrat', 'Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          }
        }
      }
    };
  </script>
  <style>
    /* Animated typing cursor */
    .typing-cursor::after {
      content: '|';
      color: #1ed760;
      margin-left: 3px;
      animation: blink 0.85s infinite;
    }
    @keyframes blink {
      0%, 49% { opacity: 1; }
      50%, 100% { opacity: 0; }
    }

    /* Smooth wave float animation */
    @keyframes waveShift {
      0% { transform: translateX(0); }
      50% { transform: translateX(-25px); }
      100% { transform: translateX(0); }
    }
    .wave-anim {
      animation: waveShift 12s ease-in-out infinite;
    }

    /* Equalizer bars */
    @keyframes eqBar {
      0%, 100% { height: 22%; }
      50% { height: 100%; }
    }
    .eq-1 { animation: eqBar 1.1s ease-in-out infinite; }
    .eq-2 { animation: eqBar 0.8s ease-in-out infinite 0.15s; }
    .eq-3 { animation: eqBar 1.3s ease-in-out infinite 0.3s; }
    .eq-4 { animation: eqBar 0.95s ease-in-out infinite 0.45s; }

    /* Custom scrollbar */
    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: #0d1117; }
    ::-webkit-scrollbar-thumb { background: #30363d; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: #1db954; }
  </style>
</head>
<body class="bg-gh-canvas text-gh-text min-h-screen font-sans antialiased selection:bg-sp-green selection:text-black">

  <!-- Main GitHub README Container Framing -->
  <main class="max-w-4xl mx-auto px-3 sm:px-6 py-6 sm:py-10">
    <div class="rounded-xl border border-gh-border bg-gh-canvas overflow-hidden shadow-2xl shadow-black/60">

      <!-- README File Header Bar -->
      <div class="flex items-center justify-between px-4 py-3 bg-gh-card border-b border-gh-border text-xs sm:text-sm">
        <div class="flex items-center gap-2 font-mono text-gh-text">
          <svg class="w-4 h-4 text-gh-muted shrink-0" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
            <path d="M8 0c4.42 0 8 3.58 8 8a8.013 8.013 0 0 1-5.45 7.59c-.4.08-.55-.17-.55-.38 0-.27.01-1.13.01-2.2 0-.75-.25-1.23-.54-1.48 1.78-.2 3.65-.88 3.65-3.95 0-.88-.31-1.59-.82-2.15.08-.2.36-1.02-.08-2.12 0 0-.67-.22-2.2.82-.64-.18-1.32-.27-2-.27-.68 0-1.36.09-2 .27-1.53-1.03-2.2-.82-2.2-.82-.44 1.1-.16 1.92-.08 2.12-.51.56-.82 1.28-.82 2.15 0 3.06 1.86 3.75 3.64 3.95-.23.2-.44.55-.51 1.07-.46.21-1.61.55-2.33-.66-.15-.24-.6-.83-1.23-.82-.67.01-.27.38.01.53.34.19.73.9.82 1.13.16.45.68 1.31 2.69.94 0 .67.01 1.3.01 1.49 0 .21-.15.45-.55.38A7.995 7.995 0 0 1 0 8c0-4.42 3.58-8 8-8Z"/>
          </svg>
          <span class="font-semibold">dafajudin / README.md</span>
        </div>
        <div class="flex items-center gap-2 px-2.5 py-1 rounded-full bg-sp-dark border border-gh-border text-[11px] font-mono text-sp-bright">
          <div class="flex items-end gap-[2px] h-3">
            <span class="w-[2px] bg-sp-bright rounded-full eq-1"></span>
            <span class="w-[2px] bg-sp-bright rounded-full eq-2"></span>
            <span class="w-[2px] bg-sp-bright rounded-full eq-3"></span>
            <span class="w-[2px] bg-sp-bright rounded-full eq-4"></span>
          </div>
          <span class="hidden sm:inline">Preview</span>
        </div>
      </div>

      <!-- README Content Body -->
      <div class="p-4 sm:p-8 space-y-8">

        <!-- 1. HERO BANNER -->
        <section class="relative rounded-2xl overflow-hidden bg-gradient-to-br from-sp-deep via-sp-green/35 to-sp-dark border border-sp-green/30 shadow-lg">
          <!-- Animated Wave Background SVG -->
          <div class="absolute inset-0 overflow-hidden pointer-events-none opacity-45">
            <svg class="absolute -bottom-8 left-0 w-[120%] h-48 wave-anim" viewBox="0 0 1200 200" preserveAspectRatio="none">
              <path d="M0,100 C200,170 400,20 600,95 C800,170 1000,30 1200,100 L1200,200 L0,200 Z" fill="url(#waveGrad)" />
              <defs>
                <linearGradient id="waveGrad" x1="0%" y1="0%" x2="100%" y2="0%">
                  <stop offset="0%" stop-color="#0b0f17" />
                  <stop offset="50%" stop-color="#1db954" />
                  <stop offset="100%" stop-color="#121212" />
                </linearGradient>
              </defs>
            </svg>
          </div>

          <!-- Banner Inner Content -->
          <div class="relative z-10 px-6 py-12 sm:py-16 text-center flex flex-col items-center">
            <h1 class="font-display font-black text-3xl sm:text-5xl tracking-tight text-white drop-shadow-md">
              HI THERE, I'M <span class="text-sp-bright">DAFA</span>
            </h1>

            <p class="mt-3 text-sm sm:text-base font-medium text-white/90 tracking-wide">
              Data Analyst &bull; Raw Rows to Decisions
            </p>
          </div>
        </section>

        <!-- 2. TYPING TAGLINE & BADGES -->
        <section class="text-center space-y-5">
          <div class="h-8 flex items-center justify-center px-4">
            <p id="typing-tagline" class="font-display font-bold text-base sm:text-lg md:text-xl text-sp-bright typing-cursor"></p>
          </div>

          <div class="flex flex-wrap items-center justify-center gap-3">
            <a href="https://linkedin.com/in/mdafasirajudin" target="_blank" rel="noopener noreferrer"
               class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-sp-green hover:bg-sp-bright text-black font-display font-bold text-xs sm:text-sm tracking-wide uppercase transition-all duration-200 transform hover:-translate-y-0.5 shadow-lg shadow-sp-green/25">
              <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
                <path d="M19 3A2 2 0 0 1 21 5V19A2 2 0 0 1 19 21H5A2 2 0 0 1 3 19V5A2 2 0 0 1 5 3H19M18.5 18.5V13.2A3.26 3.26 0 0 0 15.24 9.94C14.39 9.94 13.4 10.46 12.92 11.24V10.13H10.13V18.5H12.92V13.57C12.92 12.8 13.54 12.17 14.31 12.17A1.4 1.4 0 0 1 15.71 13.57V18.5H18.5M6.88 8.56A1.68 1.68 0 0 0 8.56 6.88C8.56 5.95 7.81 5.19 6.88 5.19A1.69 1.69 0 0 0 5.19 6.88C5.19 7.81 5.95 8.56 6.88 8.56M8.27 18.5V10.13H5.5V18.5H8.27Z"/>
              </svg>
              LinkedIn &bull; mdafasirajudin
            </a>

            <a href="https://github.com/dafajudin" target="_blank" rel="noopener noreferrer"
               class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-sp-dark hover:bg-[#1f242c] text-sp-bright border border-sp-green/50 font-display font-bold text-xs sm:text-sm tracking-wide uppercase transition-all duration-200 transform hover:-translate-y-0.5">
              <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 16 16">
                <path d="M8 0c4.42 0 8 3.58 8 8a8.013 8.013 0 0 1-5.45 7.59c-.4.08-.55-.17-.55-.38 0-.27.01-1.13.01-2.2 0-.75-.25-1.23-.54-1.48 1.78-.2 3.65-.88 3.65-3.95 0-.88-.31-1.59-.82-2.15.08-.2.36-1.02-.08-2.12 0 0-.67-.22-2.2.82-.64-.18-1.32-.27-2-.27-.68 0-1.36.09-2 .27-1.53-1.03-2.2-.82-2.2-.82-.44 1.1-.16 1.92-.08 2.12-.51.56-.82 1.28-.82 2.15 0 3.06 1.86 3.75 3.64 3.95-.23.2-.44.55-.51 1.07-.46.21-1.61.55-2.33-.66-.15-.24-.6-.83-1.23-.82-.67.01-.27.38.01.53.34.19.73.9.82 1.13.16.45.68 1.31 2.69.94 0 .67.01 1.3.01 1.49 0 .21-.15.45-.55.38A7.995 7.995 0 0 1 0 8c0-4.42 3.58-8 8-8Z"/>
              </svg>
              GitHub &bull; dafajudin
            </a>
          </div>
        </section>

        <hr class="border-gh-border" />

        <!-- 3. ANALYST HIGHLIGHTS (3-Column Bento) -->
        <section>
          <h2 class="font-display font-extrabold text-xl sm:text-2xl text-white mb-4 flex items-center gap-2.5">
            <span>🎧</span> Analyst Highlights
          </h2>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <!-- Card 1 -->
            <div class="group rounded-xl bg-sp-dark border border-gh-border hover:border-sp-green/70 p-5 transition-all duration-300 hover:-translate-y-1 hover:shadow-lg hover:shadow-sp-green/10">
              <p class="font-mono text-[11px] text-sp-bright bg-sp-green/10 inline-block px-2 py-0.5 rounded mb-3">
                TRACK #01 &bull; CORE IDENTITY
              </p>
              <h3 class="font-display font-bold text-lg text-white mb-2 flex items-center gap-2">
                <span>🧭</span> Dafa
              </h3>
              <p class="text-sm text-gh-muted leading-relaxed">
                <span class="text-white font-semibold">Computer Science</span> grad who loves automating reports, building dashboards, and turning raw data into decisions.
              </p>
            </div>

            <!-- Card 2 -->
            <div class="group rounded-xl bg-sp-card border border-gh-border hover:border-sp-green/70 p-5 transition-all duration-300 hover:-translate-y-1 hover:shadow-lg hover:shadow-sp-green/10">
              <p class="font-mono text-[11px] text-sp-bright bg-sp-green/10 inline-block px-2 py-0.5 rounded mb-3">
                GENRE ON REPEAT
              </p>
              <h3 class="font-display font-bold text-lg text-white mb-2 flex items-center gap-2">
                <span>📊</span> BI &amp; Stories
              </h3>
              <p class="text-sm text-gh-muted leading-relaxed">
                Business Intelligence, Data Visualization, and Predictive Analytics crafted for clear stakeholder storytelling.
              </p>
            </div>

            <!-- Card 3 -->
            <div class="group rounded-xl bg-sp-dark border border-gh-border hover:border-sp-green/70 p-5 transition-all duration-300 hover:-translate-y-1 hover:shadow-lg hover:shadow-sp-green/10">
              <p class="font-mono text-[11px] text-sp-bright bg-sp-green/10 inline-block px-2 py-0.5 rounded mb-3">
                NEXT QUEUE
              </p>
              <h3 class="font-display font-bold text-lg text-white mb-2 flex items-center gap-2">
                <span>🌱</span> Leveling Up
              </h3>
              <p class="text-sm text-gh-muted leading-relaxed">
                Advanced SQL, Data Engineering Basics, and modern Analytics workflows.
              </p>
            </div>
          </div>
        </section>

        <hr class="border-gh-border" />

        <!-- 4. TOP ROTATION (Tools & Stack Table) -->
        <section>
          <h2 class="font-display font-extrabold text-xl sm:text-2xl text-white mb-4 flex items-center gap-2.5">
            <span>🛠️</span> Top Rotation <span class="text-gh-muted font-semibold text-base sm:text-lg">(Tools &amp; Stack)</span>
          </h2>

          <div class="overflow-x-auto rounded-xl border border-gh-border bg-sp-dark">
            <table class="w-full text-left border-collapse min-w-[520px]">
              <thead>
                <tr class="border-b border-gh-border bg-sp-card text-xs font-mono uppercase tracking-wider text-gh-muted">
                  <th class="py-3 px-4 text-center w-16">Slot</th>
                  <th class="py-3 px-4">Tool</th>
                  <th class="py-3 px-4">Role in Pipeline</th>
                  <th class="py-3 px-4">Vibe</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-gh-border/70 text-sm">
                <tr class="hover:bg-white/[0.04] transition-colors">
                  <td class="py-3.5 px-4 text-center font-mono font-bold text-sp-bright">#1</td>
                  <td class="py-3.5 px-4">
                    <span class="inline-flex items-center px-2.5 py-1 rounded-full bg-[#4479A1] text-white font-semibold text-xs">
                      SQL
                    </span>
                  </td>
                  <td class="py-3.5 px-4 text-gh-text">Joins, CTEs, window functions &amp; data prep</td>
                  <td class="py-3.5 px-4 italic text-gh-muted">Heavy rotation</td>
                </tr>
                <tr class="hover:bg-white/[0.04] transition-colors">
                  <td class="py-3.5 px-4 text-center font-mono font-bold text-sp-bright">#2</td>
                  <td class="py-3.5 px-4">
                    <span class="inline-flex items-center px-2.5 py-1 rounded-full bg-[#3776AB] text-white font-semibold text-xs">
                      Python
                    </span>
                  </td>
                  <td class="py-3.5 px-4 text-gh-text">Cleaning, EDA &amp; automation</td>
                  <td class="py-3.5 px-4 italic text-gh-muted">Daily driver</td>
                </tr>
                <tr class="hover:bg-white/[0.04] transition-colors">
                  <td class="py-3.5 px-4 text-center font-mono font-bold text-sp-bright">#3</td>
                  <td class="py-3.5 px-4">
                    <span class="inline-flex items-center px-2.5 py-1 rounded-full bg-[#F2C811] text-black font-semibold text-xs">
                      Power BI
                    </span>
                  </td>
                  <td class="py-3.5 px-4 text-gh-text">Interactive executive dashboards</td>
                  <td class="py-3.5 px-4 italic text-gh-muted">Main stage</td>
                </tr>
                <tr class="hover:bg-white/[0.04] transition-colors">
                  <td class="py-3.5 px-4 text-center font-mono font-bold text-gh-muted">#4</td>
                  <td class="py-3.5 px-4">
                    <span class="inline-flex items-center px-2.5 py-1 rounded-full bg-[#217346] text-white font-semibold text-xs">
                      Excel
                    </span>
                  </td>
                  <td class="py-3.5 px-4 text-gh-text">Fast audits, pivots &amp; ad-hoc checks</td>
                  <td class="py-3.5 px-4 italic text-gh-muted">Classic</td>
                </tr>
                <tr class="hover:bg-white/[0.04] transition-colors">
                  <td class="py-3.5 px-4 text-center font-mono font-bold text-gh-muted">#5</td>
                  <td class="py-3.5 px-4">
                    <span class="inline-flex items-center px-2.5 py-1 rounded-full bg-[#F37626] text-white font-semibold text-xs">
                      Jupyter
                    </span>
                  </td>
                  <td class="py-3.5 px-4 text-gh-text">Notebooks &amp; visual experiments</td>
                  <td class="py-3.5 px-4 italic text-gh-muted">Lab</td>
                </tr>
                <tr class="hover:bg-white/[0.04] transition-colors">
                  <td class="py-3.5 px-4 text-center font-mono font-bold text-gh-muted">#6</td>
                  <td class="py-3.5 px-4">
                    <span class="inline-flex items-center px-2.5 py-1 rounded-full bg-[#F05032] text-white font-semibold text-xs">
                      Git
                    </span>
                  </td>
                  <td class="py-3.5 px-4 text-gh-text">Version control &amp; collaboration</td>
                  <td class="py-3.5 px-4 italic text-gh-muted">Backstage</td>
                </tr>
              </tbody>
            </table>
          </div>
        </section>

        <hr class="border-gh-border" />

        <!-- 5. FEATURED DROP -->
        <section>
          <h2 class="font-display font-extrabold text-xl sm:text-2xl text-white mb-4 flex items-center gap-2.5">
            <span>💿</span> Featured Drop
          </h2>

          <div class="rounded-xl bg-gradient-to-r from-sp-dark to-sp-card border border-sp-green/40 p-5 sm:p-6 flex flex-col sm:flex-row sm:items-center justify-between gap-5 transition-all duration-300 hover:border-sp-bright hover:shadow-lg hover:shadow-sp-green/10">
            <div class="space-y-3">
              <div class="flex items-center gap-2.5">
                <span class="w-10 h-10 rounded-lg bg-sp-green/15 border border-sp-green/30 flex items-center justify-center text-xl shrink-0">
                  🛍️
                </span>
                <h3 class="font-display font-bold text-lg sm:text-xl text-white">
                  Customer Shopping Trends Dashboard
                </h3>
              </div>
              <p class="text-sm text-gh-muted max-w-xl leading-relaxed">
                Built a dynamic dashboard to visualize monthly sales and uncover customer shopping behavior trends.
              </p>
              <div class="flex flex-wrap gap-2 pt-1">
                <span class="px-2.5 py-1 rounded bg-sp-green text-black font-semibold text-[11px] font-mono">
                  Excel | Power BI
                </span>
                <span class="px-2.5 py-1 rounded bg-[#222222] text-gh-text border border-gh-border font-medium text-[11px] font-mono">
                  Sales &amp; Cohort Trends
                </span>
              </div>
            </div>

            <div class="shrink-0">
              <a href="https://github.com/dafajudin?tab=repositories" target="_blank" rel="noopener noreferrer"
                 class="inline-flex items-center justify-center gap-2 w-full sm:w-auto px-5 py-3 rounded-lg bg-sp-bright hover:bg-sp-green text-black font-display font-extrabold text-xs uppercase tracking-wider transition-all duration-200 transform hover:-translate-y-0.5 shadow-lg shadow-sp-green/20">
                Explore Repositories
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
                </svg>
              </a>
            </div>
          </div>
        </section>

        <hr class="border-gh-border" />

        <!-- 6. CONTRIBUTION PLAYBACK (3 Dark Green-Bordered Stat Cards) -->
        <section>
          <h2 class="font-display font-extrabold text-xl sm:text-2xl text-white mb-4 flex items-center gap-2.5">
            <span>📈</span> Contribution Playback
          </h2>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <!-- Card 1: dafajudin's GitHub Stats -->
            <div class="rounded-xl bg-sp-dark border border-sp-green/60 hover:border-sp-bright p-5 transition-all duration-300 hover:-translate-y-1">
              <div class="flex items-center justify-between mb-4">
                <h3 class="font-display font-bold text-sm text-sp-bright">
                  dafajudin's GitHub Stats
                </h3>
                <div class="w-8 h-8 rounded-full border-2 border-sp-bright flex items-center justify-center font-display font-bold text-[11px] text-white">
                  A+
                </div>
              </div>
              <div class="space-y-2.5 text-xs sm:text-sm">
                <div class="flex items-center justify-between">
                  <span class="text-white/80"><span class="text-sp-bright mr-1.5">★</span>Total Stars</span>
                  <span class="font-mono font-semibold text-white">48</span>
                </div>
                <div class="flex items-center justify-between">
                  <span class="text-white/80"><span class="text-sp-bright mr-1.5">◷</span>Commits (2026)</span>
                  <span class="font-mono font-semibold text-white">342</span>
                </div>
                <div class="flex items-center justify-between">
                  <span class="text-white/80"><span class="text-sp-bright mr-1.5">⎇</span>Total PRs</span>
                  <span class="font-mono font-semibold text-white">19</span>
                </div>
                <div class="flex items-center justify-between">
                  <span class="text-white/80"><span class="text-sp-bright mr-1.5">◉</span>Contributed to</span>
                  <span class="font-mono font-semibold text-white">8</span>
                </div>
              </div>
            </div>

            <!-- Card 2: GitHub Streak -->
            <div class="rounded-xl bg-sp-dark border border-sp-green/60 hover:border-sp-bright p-5 flex flex-col justify-between text-center transition-all duration-300 hover:-translate-y-1">
              <h3 class="font-display font-bold text-sm text-sp-bright mb-3">
                GitHub Streak
              </h3>
              <div class="flex flex-col items-center justify-center">
                <div class="w-16 h-16 rounded-full border-4 border-sp-bright flex items-center justify-center mb-2 shadow-[0_0_15px_rgba(30,215,96,0.28)]">
                  <span class="font-display font-extrabold text-xl text-white">24</span>
                </div>
                <span class="text-xs font-bold text-sp-bright">Current Streak</span>
              </div>
              <div class="grid grid-cols-2 gap-2 mt-4 pt-3 border-t border-gh-border text-xs">
                <div>
                  <div class="font-display font-bold text-white">512</div>
                  <div class="text-gh-muted text-[11px]">Total</div>
                </div>
                <div>
                  <div class="font-display font-bold text-white">37</div>
                  <div class="text-gh-muted text-[11px]">Longest</div>
                </div>
              </div>
            </div>

            <!-- Card 3: Top Languages -->
            <div class="rounded-xl bg-sp-dark border border-sp-green/60 hover:border-sp-bright p-5 transition-all duration-300 hover:-translate-y-1">
              <h3 class="font-display font-bold text-sm text-sp-bright mb-4">
                Top Languages
              </h3>
              <div class="w-full h-2.5 rounded-full overflow-hidden flex mb-4 bg-[#222]">
                <div class="bg-[#3572A5] h-full" style="width: 46%" title="Python 46%"></div>
                <div class="bg-[#e38c00] h-full" style="width: 31%" title="SQL 31%"></div>
                <div class="bg-[#DA5B0B] h-full" style="width: 15%" title="Jupyter 15%"></div>
                <div class="bg-[#1ed760] h-full" style="width: 8%" title="DAX / Other 8%"></div>
              </div>
              <div class="space-y-2 text-xs">
                <div class="flex items-center gap-2">
                  <span class="w-2.5 h-2.5 rounded-full bg-[#3572A5]"></span>
                  <span class="text-white">Python</span>
                  <span class="text-gh-muted font-mono ml-auto">46.0%</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-2.5 h-2.5 rounded-full bg-[#e38c00]"></span>
                  <span class="text-white">SQL</span>
                  <span class="text-gh-muted font-mono ml-auto">31.0%</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-2.5 h-2.5 rounded-full bg-[#DA5B0B]"></span>
                  <span class="text-white">Jupyter</span>
                  <span class="text-gh-muted font-mono ml-auto">15.0%</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-2.5 h-2.5 rounded-full bg-[#1ed760]"></span>
                  <span class="text-white">DAX / Other</span>
                  <span class="text-gh-muted font-mono ml-auto">8.0%</span>
                </div>
              </div>
            </div>
          </div>
          <p class="mt-2.5 text-center text-[11px] text-gh-muted font-mono">
            *Contribution stats shown above are illustrative mock values for layout preview.
          </p>
        </section>

        <hr class="border-gh-border" />

        <!-- 7. FOOTER -->
        <footer class="text-center text-xs text-gh-muted pb-1">
          Want to collaborate on a dataset or BI project? Connect on
          <a href="https://linkedin.com/in/mdafasirajudin" target="_blank" rel="noopener noreferrer" class="text-sp-bright hover:underline font-medium">
            LinkedIn
          </a>.
        </footer>

      </div>
    </div>
  </main>

  <script>
    // Animated typing-style tagline matching the README typing SVG
    const lines = [
      "SQL + Python + Power BI on Repeat",
      "Data Analyst | Insight Seeker",
      "Turning Messy Tables into Clear Stories"
    ];

    const el = document.getElementById("typing-tagline");
    let lineIndex = 0;
    let charIndex = 0;
    let isDeleting = false;

    function typeLoop() {
      const currentLine = lines[lineIndex];

      if (!isDeleting) {
        el.textContent = currentLine.substring(0, charIndex + 1);
        charIndex++;

        if (charIndex === currentLine.length) {
          isDeleting = true;
          setTimeout(typeLoop, 1800);
          return;
        }
        setTimeout(typeLoop, 55);
      } else {
        el.textContent = currentLine.substring(0, charIndex - 1);
        charIndex--;

        if (charIndex === 0) {
          isDeleting = false;
          lineIndex = (lineIndex + 1) % lines.length;
          setTimeout(typeLoop, 300);
          return;
        }
        setTimeout(typeLoop, 32);
      }
    }

    window.onload = function () {
      typeLoop();
    };
  </script>
</body>
</html>
