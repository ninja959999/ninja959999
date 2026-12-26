<svg width="850" height="210" viewBox="0 0 850 210" fill="none" xmlns="http://www.w3.org/2000/svg">
  <style>
    .bg { fill: #0d1117; stroke: #30363d; stroke-width: 1.5; }
    .header { fill: #161b22; }
    .title { font-family: 'Segoe UI', Ubuntu, monospace; font-size: 12px; fill: #8b949e; }
    .code { font-family: 'Cascadia Code', 'Fira Code', Consolas, monospace; font-size: 14px; }
    .user { fill: #3fb950; font-weight: bold; }
    .path { fill: #58a6ff; font-weight: bold; }
    .cmd { fill: #e6edf3; }
    .out { fill: #c9d1d9; }
    .folder { fill: #79c0ff; font-weight: bold; }

    /* Animations d'apparition progressive */
    .line1 { opacity: 0; animation: fadeIn 0.3s ease forwards 0.2s; }
    .line2 { opacity: 0; animation: fadeIn 0.4s ease forwards 0.9s; }
    .line3 { opacity: 0; animation: fadeIn 0.3s ease forwards 1.7s; }
    .line4 { opacity: 0; animation: fadeIn 0.4s ease forwards 2.4s; }
    .line5 { opacity: 0; animation: fadeIn 0.3s ease forwards 3.1s; }

    /* Curseur qui clignote */
    .cursor { fill: #3fb950; animation: blink 1s step-end infinite; }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes blink {
      0%, 100% { opacity: 1; }
      50% { opacity: 0; }
    }
  </style>

  
  <rect x="1" y="1" width="848" height="208" rx="10" class="bg" />
  <path d="M1 11C1 5.47715 5.47715 1 11 1H839C844.523 1 849 5.47715 849 11V36H1V11Z" class="header" />
  <line x1="1" y1="36" x2="849" y2="36" stroke="#30363d" stroke-width="1" />

  
  <circle cx="22" cy="18.5" r="6" fill="#ff5f56" />
  <circle cx="42" cy="18.5" r="6" fill="#ffbd2e" />
  <circle cx="62" cy="18.5" r="6" fill="#27c93f" />
  <text x="425" y="23" text-anchor="middle" class="title">ninja@dev: ~ (bash)</text>

  
  <g class="line1 code">
    <text x="24" y="68">
      <tspan class="user">ninja@dev</tspan><tspan class="cmd">:</tspan><tspan class="path">~</tspan><tspan class="cmd">$ whoami</tspan>
    </text>
  </g>

  
  <g class="line2 code">
    <text x="24" y="94" class="out">Mathéo — Terminale (NSI / SI) • Développeur Web, Mobile &amp; Embarqué</text>
  </g>

  
  <g class="line3 code">
    <text x="24" y="128">
      <tspan class="user">ninja@dev</tspan><tspan class="cmd">:</tspan><tspan class="path">~</tspan><tspan class="cmd">$ ls projects/</tspan>
    </text>
  </g>

  
  <g class="line4 code">
    <text x="24" y="154" class="folder">ninja-fitness-apk/   24h-du-net/   portfolio/   arduino-rpi/   unity-game/</text>
  </g>

  
  <g class="line5 code">
    <text x="24" y="186">
      <tspan class="user">ninja@dev</tspan><tspan class="cmd">:</tspan><tspan class="path">~</tspan><tspan class="cmd">$</tspan>
    </text>
    <rect x="132" y="173" width="9" height="16" class="cursor" />
  </g>
</svg>
