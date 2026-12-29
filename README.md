<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 360" width="1200" height="360">
  <style>
    text { font-family: 'Consolas', 'Courier New', monospace; }
    .title { font-size: 112px; font-weight: 900; }
    .small { font-size: 20px; letter-spacing: 4px; }
    .line { font-size: 28px; fill: #00f0ff; opacity: 0; animation: cycle 9s steps(1) infinite; }
    .l2 { animation-delay: 3s; }
    .l3 { animation-delay: 6s; }
    .g1 { fill: #00f0ff; opacity: 0; animation: glitch1 4s steps(1) infinite; }
    .g2 { fill: #ff2a6d; opacity: 0; animation: glitch2 4s steps(1) infinite; }
    .scan { animation: scan 5s linear infinite; }
    .blink { animation: blink 1s steps(1) infinite; }
    .load { animation: load 6s ease-in-out infinite; }
    @keyframes cycle { 0% { opacity: 1; } 33.333%, 100% { opacity: 0; } }
    @keyframes glitch1 {
      0% { opacity: 0; }
      86% { opacity: 1; transform: translate(-9px, 2px); }
      90% { opacity: 1; transform: translate(7px, -2px); }
      94%, 100% { opacity: 0; }
    }
    @keyframes glitch2 {
      0% { opacity: 0; }
      88% { opacity: 1; transform: translate(10px, -1px); }
      92% { opacity: 1; transform: translate(-6px, 3px); }
      96%, 100% { opacity: 0; }
    }
    @keyframes scan { from { transform: translateY(-20px); } to { transform: translateY(380px); } }
    @keyframes blink { 50% { opacity: 0; } }
    @keyframes load { 0% { width: 0; } 70%, 100% { width: 1056px; } }
    @media (prefers-reduced-motion: reduce) {
      * { animation: none !important; }
      .line:not(.l2):not(.l3) { opacity: 1; }
    }
  </style>

  <defs>
    <pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
      <path d="M40 0H0V40" fill="none" stroke="#1c2030" stroke-width="1"/>
    </pattern>
    <clipPath id="top"><rect x="0" y="80" width="1200" height="52"/></clipPath>
    <clipPath id="bottom"><rect x="0" y="142" width="1200" height="50"/></clipPath>
  </defs>

  <rect width="1200" height="360" fill="#0b0c10"/>
  <rect width="1200" height="360" fill="url(#grid)"/>

  <path d="M24 24H1140L1176 60V336H60L24 300Z" fill="none" stroke="#fcee0a" stroke-width="3"/>
  <path d="M24 24H330L312 54H24Z" fill="#fcee0a"/>
  <text x="40" y="45" class="small" fill="#0b0c10" font-weight="700">SYS://PROFILE</text>
  <text x="1130" y="66" class="small" fill="#ff2a6d" text-anchor="end">UNIBA MADURA</text>

  <text x="72" y="175" class="title" fill="#fcee0a" textLength="760" lengthAdjust="spacingAndGlyphs">HASANIRIDO</text>
  <g clip-path="url(#top)">
    <text x="72" y="175" class="title g1" textLength="760" lengthAdjust="spacingAndGlyphs">HASANIRIDO</text>
  </g>
  <g clip-path="url(#bottom)">
    <text x="72" y="175" class="title g2" textLength="760" lengthAdjust="spacingAndGlyphs">HASANIRIDO</text>
  </g>
  <rect class="blink" x="848" y="92" width="34" height="84" fill="#00f0ff"/>

  <text x="72" y="244" class="line">&gt; compile: C / C++ / Java</text>
  <text x="72" y="244" class="line l2">&gt; render: HTML / CSS / JavaScript</text>
  <text x="72" y="244" class="line l3">&gt; query: SELECT * FROM skills; -- MySQL</text>

  <rect x="72" y="284" width="1056" height="8" fill="#1c2030"/>
  <rect class="load" x="72" y="284" width="1056" height="8" fill="#ff2a6d"/>
  <text x="72" y="320" class="small" fill="#8b91a7">STATUS: ONLINE // MADURA, ID</text>

  <rect class="scan" x="0" y="0" width="1200" height="3" fill="#00f0ff" opacity="0.25"/>
</svg>
