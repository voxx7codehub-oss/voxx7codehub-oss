
<div align="center">

<svg width="100%" viewBox="0 0 900 330"
     xmlns="http://www.w3.org/2000/svg">

  <defs>
    <linearGradient id="ocean" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0%" stop-color="#020617"/>
      <stop offset="50%" stop-color="#082F49"/>
      <stop offset="100%" stop-color="#0369A1"/>
    </linearGradient>

    <linearGradient id="glass" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#FFFFFF" stop-opacity=".22"/>
      <stop offset="100%" stop-color="#38BDF8" stop-opacity=".04"/>
    </linearGradient>

    <linearGradient id="water" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%" stop-color="#0891B2"/>
      <stop offset="50%" stop-color="#67E8F9"/>
      <stop offset="100%" stop-color="#0284C7"/>
    </linearGradient>

    <filter id="glow">
      <feGaussianBlur stdDeviation="5" result="blur"/>
      <feMerge>
        <feMergeNode in="blur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
  </defs>

  <rect width="900" height="330" rx="25" fill="url(#ocean)"/>

  <!-- Floating glass panel -->
  <rect x="110" y="42" width="680" height="215"
        rx="30" fill="url(#glass)"
        stroke="#BAF5FF" stroke-opacity=".45">

    <animate attributeName="y"
             values="42;34;42"
             dur="5s" repeatCount="indefinite"/>
  </rect>

  <!-- Glass reflection -->
  <path d="M145 65 Q450 35 755 65"
        fill="none" stroke="#FFFFFF"
        stroke-opacity=".5" stroke-width="2">
    <animate attributeName="opacity"
             values=".2;.8;.2"
             dur="4s" repeatCount="indefinite"/>
  </path>

  <!-- Floating bubbles -->
  <g fill="none" stroke="#A5F3FC" stroke-width="2">

    <circle cx="180" cy="220" r="5">
      <animate attributeName="cy" values="220;80;220"
               dur="7s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="0;1;0"
               dur="7s" repeatCount="indefinite"/>
    </circle>

    <circle cx="720" cy="220" r="8">
      <animate attributeName="cy" values="220;100;220"
               dur="9s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="0;.8;0"
               dur="9s" repeatCount="indefinite"/>
    </circle>

    <circle cx="650" cy="190" r="4">
      <animate attributeName="cy" values="190;70;190"
               dur="6s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="0;1;0"
               dur="6s" repeatCount="indefinite"/>
    </circle>
  </g>

  <!-- Water waves -->
  <g fill="none" stroke="url(#water)"
     stroke-width="3" filter="url(#glow)">

    <path d="M0 270 Q110 235 220 270 T440 270 T660 270 T900 270">
      <animate attributeName="d"
        values="M0 270 Q110 235 220 270 T440 270 T660 270 T900 270;
                M0 270 Q110 300 220 270 T440 270 T660 270 T900 270;
                M0 270 Q110 235 220 270 T440 270 T660 270 T900 270"
        dur="5s" repeatCount="indefinite"/>
    </path>

    <path d="M0 290 Q110 260 220 290 T440 290 T660 290 T900 290">
      <animate attributeName="d"
        values="M0 290 Q110 260 220 290 T440 290 T660 290 T900 290;
                M0 290 Q110 315 220 290 T440 290 T660 290 T900 290;
                M0 290 Q110 260 220 290 T440 290 T660 290 T900 290"
        dur="7s" repeatCount="indefinite"/>
    </path>
  </g>

  <!-- Main title -->
  <text x="450" y="155"
        text-anchor="middle"
        fill="#FFFFFF"
        font-family="monospace"
        font-size="76"
        font-weight="bold"
        filter="url(#glow)">
    VOXXY
  </text>

  <!-- Subtitle -->
  <text x="450" y="190"
        text-anchor="middle"
        fill="#A5F3FC"
        font-family="monospace"
        font-size="15"
        letter-spacing="4">
    LIQUID GLASS EXPERIENCE
  </text>

  <text x="450" y="225"
        text-anchor="middle"
        fill="#FFFFFF"
        font-family="monospace"
        font-size="12"
        letter-spacing="3">
    BUILD · CREATE · INNOVATE
  </text>

</svg>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2500&pause=800&color=67E8F9&center=true&vCenter=true&width=650&lines=WEB+DEVELOPER;AI+ENTHUSIAST;BUILDING+THE+FUTURE+WITH+CODE" alt="Animated introduction"/>

</div>
