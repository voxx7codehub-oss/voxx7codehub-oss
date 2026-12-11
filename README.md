
<!-- ====================================================== -->
<!--                  VOXXY PROFILE                         -->
<!--           LIQUID GLASS / DEEP OCEAN                     -->
<!-- ====================================================== -->

<div align="center">

<!-- =============== LIQUID GLASS HERO ================= -->

<svg width="100%" viewBox="0 0 1000 390"
     xmlns="http://www.w3.org/2000/svg">

<defs>

  <linearGradient id="bg" x1="0" y1="0" x2="1" y2="1">
    <stop offset="0%" stop-color="#020617"/>
    <stop offset="50%" stop-color="#082F49"/>
    <stop offset="100%" stop-color="#0C4A6E"/>
  </linearGradient>

  <linearGradient id="glass" x1="0" y1="0" x2="0" y2="1">
    <stop offset="0%" stop-color="#FFFFFF" stop-opacity=".18"/>
    <stop offset="50%" stop-color="#67E8F9" stop-opacity=".07"/>
    <stop offset="100%" stop-color="#FFFFFF" stop-opacity=".025"/>
  </linearGradient>

  <linearGradient id="cyan" x1="0" y1="0" x2="1" y2="0">
    <stop offset="0%" stop-color="#0891B2"/>
    <stop offset="50%" stop-color="#67E8F9"/>
    <stop offset="100%" stop-color="#0284C7"/>
  </linearGradient>

  <filter id="glow">
    <feGaussianBlur stdDeviation="7" result="blur"/>
    <feMerge>
      <feMergeNode in="blur"/>
      <feMergeNode in="SourceGraphic"/>
    </feMerge>
  </filter>

  <filter id="blur">
    <feGaussianBlur stdDeviation="22"/>
  </filter>

</defs>

<!-- BACKGROUND -->

<rect width="1000" height="390" rx="25" fill="url(#bg)"/>

<!-- AMBIENT LIGHT -->

<ellipse cx="500" cy="140" rx="310" ry="100"
         fill="#0891B2" opacity=".13" filter="url(#blur)">
  <animate attributeName="rx"
           values="270;350;270"
           dur="9s" repeatCount="indefinite"/>
</ellipse>

<!-- GLASS PANEL -->

<rect x="95" y="42" width="810" height="260"
      rx="35"
      fill="url(#glass)"
      stroke="#BAE6FD"
      stroke-opacity=".35"
      stroke-width="1.5">

  <animate attributeName="y"
           values="42;34;42"
           dur="6s"
           repeatCount="indefinite"/>

</rect>

<!-- GLASS REFLECTION -->

<path d="M135 80 Q500 35 865 80"
      stroke="#FFFFFF"
      stroke-width="2"
      stroke-opacity=".45"
      fill="none">

  <animate attributeName="opacity"
           values=".15;.65;.15"
           dur="5s"
           repeatCount="indefinite"/>

</path>

<!-- PARTICLES -->

<g fill="#A5F3FC">

  <circle cx="180" cy="125" r="2">
    <animate attributeName="opacity"
             values=".2;1;.2"
             dur="3s" repeatCount="indefinite"/>
  </circle>

  <circle cx="810" cy="155" r="2.5">
    <animate attributeName="opacity"
             values="1;.2;1"
             dur="4s" repeatCount="indefinite"/>
  </circle>

  <circle cx="250" cy="240" r="2">
    <animate attributeName="opacity"
             values=".1;.9;.1"
             dur="5s" repeatCount="indefinite"/>
  </circle>

  <circle cx="750" cy="220" r="2">
    <animate attributeName="opacity"
             values=".8;.1;.8"
             dur="3.5s" repeatCount="indefinite"/>
  </circle>

</g>

<!-- FLOATING BUBBLES -->

<g fill="none" stroke="#67E8F9" stroke-width="1.5">

  <circle cx="160" cy="260" r="7">
    <animate attributeName="cy"
             values="260;100;260"
             dur="9s" repeatCount="indefinite"/>
    <animate attributeName="opacity"
             values="0;.8;0"
             dur="9s" repeatCount="indefinite"/>
  </circle>

  <circle cx="840" cy="250" r="5">
    <animate attributeName="cy"
             values="250;110;250"
             dur="7s" repeatCount="indefinite"/>
    <animate attributeName="opacity"
             values="0;.8;0"
             dur="7s" repeatCount="indefinite"/>
  </circle>

  <circle cx="700" cy="270" r="9">
    <animate attributeName="cy"
             values="270;130;270"
             dur="11s" repeatCount="indefinite"/>
    <animate attributeName="opacity"
             values="0;.6;0"
             dur="11s" repeatCount="indefinite"/>
  </circle>

</g>

<!-- VOXXY TITLE -->

<text x="500" y="160"
      text-anchor="middle"
      fill="#FFFFFF"
      font-family="monospace"
      font-size="88"
      font-weight="bold"
      letter-spacing="12"
      filter="url(#glow)">
  VOXXY
</text>

<!-- LIGHT LINE -->

<rect x="410" y="185" width="180" height="2"
      rx="2" fill="url(#cyan)" filter="url(#glow)">

  <animate attributeName="opacity"
           values=".4;1;.4"
           dur="3s" repeatCount="indefinite"/>

</rect>

<!-- SUBTITLE -->

<text x="500" y="225"
      text-anchor="middle"
      fill="#BAE6FD"
      font-family="monospace"
      font-size="17"
      letter-spacing="4">
  ENGINEERING THE DIGITAL FUTURE
</text>

<text x="500" y="258"
      text-anchor="middle"
      fill="#CBD5E1"
      font-family="monospace"
      font-size="12"
      letter-spacing="3">
  WEB DEVELOPER / AI ENTHUSIAST / BUILDER
</text>

<!-- WATER WAVES -->

<g fill="none" stroke="url(#cyan)"
   stroke-width="2.5" opacity=".85">

  <path d="M0 320 Q125 280 250 320 T500 320 T750 320 T1000 320">

    <animate attributeName="d"
      values="
      M0 320 Q125 280 250 320 T500 320 T750 320 T1000 320;
      M0 320 Q125 350 250 320 T500 320 T750 320 T1000 320;
      M0 320 Q125 280 250 320 T500 320 T750 320 T1000 320"
      dur="7s" repeatCount="indefinite"/>

  </path>

  <path d="M0 345 Q125 310 250 345 T500 345 T750 345 T1000 345"
        opacity=".5">

    <animate attributeName="d"
      values="
      M0 345 Q125 310 250 345 T500 345 T750 345 T1000 345;
      M0 345 Q125 365 250 345 T500 345 T750 345 T1000 345;
      M0 345 Q125 310 250 345 T500 345 T750 345 T1000 345"
      dur="9s" repeatCount="indefinite"/>

  </path>

</g>

</svg>

<br/>

<!-- TYPING INTRO -->

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2600&pause=900&color=67E8F9&center=true&vCenter=true&width=750&height=50&lines=BUILDING+INTELLIGENT+DIGITAL+EXPERIENCES;TURNING+IDEAS+INTO+REALITY;LEARN.+BUILD.+INNOVATE." alt="Animated introduction"/>

<br/><br/>

<a href="https://github.com/voxx7codehub-oss">
<img src="https://img.shields.io/badge/GITHUB-VOXX7CODEHUB-071B32?style=for-the-badge&logo=github&logoColor=67E8F9"/>
</a>

<a href="https://github.com/voxx7codehub-oss?tab=repositories">
<img src="https://img.shields.io/badge/EXPLORE_PROJECTS-071B32?style=for-the-badge&logo=github&logoColor=67E8F9"/>
</a>

<br/><br/>

**WEB DEVELOPER** · **AI ENTHUSIAST** · **DIGITAL BUILDER**

*Think beyond limits. Build beyond expectations.*

</div>

---

<!-- ================= ABOUT ME ================= -->

<h2 align="center">◈ ABOUT ME</h2>

<div align="center">

*Creating meaningful digital experiences through technology, creativity, and continuous learning.*

</div>

```yaml
name: Voxxy
role: Web Developer & AI Enthusiast

interests:
  - Modern Web Development
  - TypeScript & JavaScript
  - AI-Powered Applications
  - Full-Stack Development
  - Creative Digital Experiences

mindset: Learn by building
mission: Turn ideas into useful digital products
```

- Building web applications, validation tools, and ticket management systems.
- Exploring AI-powered applications and modern web technologies.
- Focused on clean UI design and practical solutions.
- Always learning, experimenting, and improving.

---

<!-- ================= TECH STACK ================= -->

<h2 align="center">◈ TECHNOLOGY ARSENAL</h2>

<div align="center">

<img src="https://skillicons.dev/icons?i=html,css,js,ts,nodejs,react,tailwind,git,github,vercel&theme=dark&perline=5" width="90%" alt="Technology stack"/>

<br/><br/>

<img src="https://img.shields.io/badge/WEB_DEVELOPMENT-071B32?style=flat-square&logo=googlechrome&logoColor=67E8F9"/>
<img src="https://img.shields.io/badge/AI_EXPLORATION-071B32?style=flat-square&logo=openai&logoColor=67E8F9"/>
<img src="https://img.shields.io/badge/CONTINUOUS_LEARNING-071B32?style=flat-square&logo=github&logoColor=67E8F9"/>

</div>

---

<!-- ================= PROJECTS ================= -->

<h2 align="center">◈ FEATURED PROJECTS</h2>

<div align="center">

<table>
<tr>
<td width="50%" valign="top">

### ◈ Validate

AI-powered validation application.

`TypeScript` · `Web Development`

<a href="https://github.com/voxx7codehub-oss/validate">VIEW REPOSITORY ↗</a>

</td>

<td width="50%" valign="top">

### ◈ Validate 01

Validation experiments and development.

`TypeScript` · `Experimentation`

<a href="https://github.com/voxx7codehub-oss/validate-01">VIEW REPOSITORY ↗</a>

</td>
</tr>

<tr>
<td width="50%" valign="top">

### ◈ Voxxyverze TicketHub

Ticket management website project.

`HTML` · `Web Development`

<a href="https://github.com/voxx7codehub-oss/VOXXYVERZE-TICKETHUB">VIEW REPOSITORY ↗</a>

</td>

<td width="50%" valign="top">

### ◈ Complaint System

Digital complaint and awareness platform.

`TypeScript` · `Web Application`

<a href="https://github.com/voxx7codehub-oss/complaint">VIEW REPOSITORY ↗</a>

</td>
</tr>
</table>

</div>

---

<!-- ================= GITHUB STATS ================= -->

<h2 align="center">◈ GITHUB PERFORMANCE</h2>

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=voxx7codehub-oss&show_icons=true&hide_border=true&bg_color=020617&title_color=67E8F9&icon_color=67E8F9&text_color=E2E8F0" alt="GitHub statistics"/>

<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=voxx7codehub-oss&layout=compact&hide_border=true&bg_color=020617&title_color=67E8F9&text_color=E2E8F0" alt="Top languages"/>

<br/><br/>

<img width="85%" src="https://streak-stats.demolab.com?user=voxx7codehub-oss&theme=transparent&hide_border=true&ring=67E8F9&fire=22D3EE&currStreakLabel=67E8F9&sideLabels=FFFFFF&dates=94A3B8" alt="GitHub streak"/>

<br/><br/>

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=voxx7codehub-oss&bg_color=020617&color=67E8F9&line=22D3EE&point=FFFFFF&area=true&hide_border=true" alt="GitHub activity graph"/>

<br/><br/>

<img src="https://github-profile-trophy.vercel.app/?username=voxx7codehub-oss&theme=algolia&no-frame=true&no-bg=true&margin-w=8&row=1" width="100%" alt="GitHub trophies"/>

</div>

---

<!-- ================= CONTRIBUTION SNAKE ================= -->

<h2 align="center">◈ CONTRIBUTION MATRIX</h2>

<div align="center">

<img src="https://raw.githubusercontent.com/voxx7codehub-oss/voxx7codehub-oss/output/github-snake-dark.svg" width="100%" alt="Animated GitHub contribution snake"/>

</div>

---

<!-- ================= CONNECT ================= -->

<h2 align="center">◈ CONNECT WITH ME</h2>

<div align="center">

Interested in collaboration, feedback, or building something useful together?

<br/><br/>

<a href="https://github.com/voxx7codehub-oss">
<img src="https://img.shields.io/badge/GITHUB-071B32?style=for-the-badge&logo=github&logoColor=67E8F9"/>
</a>

<a href="https://github.com/voxx7codehub-oss?tab=repositories">
<img src="https://img.shields.io/badge/MY_PROJECTS-071B32?style=for-the-badge&logo=github&logoColor=67E8F9"/>
</a>

<br/><br/>

<blockquote>
<strong>The best way to predict the future is to build it.</strong>
</blockquote>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=2500&pause=1000&color=67E8F9&center=true&vCenter=true&width=600&lines=IDEATE.+DEVELOP.+TEST.+IMPROVE.;KEEP+BUILDING.;KEEP+INNOVATING.;THE+FUTURE+IS+BUILT."
alt="Animated closing message"/>

</div>

---

<!-- ================= FOOTER ================= -->

<div align="center">

<svg width="100%" viewBox="0 0 1000 150"
     xmlns="http://www.w3.org/2000/svg">

<defs>
  <linearGradient id="footer" x1="0" y1="0" x2="1" y2="0">
    <stop offset="0%" stop-color="#020617"/>
    <stop offset="50%" stop-color="#0891B2"/>
    <stop offset="100%" stop-color="#020617"/>
  </linearGradient>
</defs>

<rect width="1000" height="150" rx="20" fill="#020617"/>

<path d="M0 50 Q250 5 500 50 T1000 50"
      stroke="url(#footer)" stroke-width="3" fill="none">

  <animate attributeName="d"
    values="M0 50 Q250 5 500 50 T1000 50;M0 50 Q250 95 500 50 T1000 50;M0 50 Q250 5 500 50 T1000 50"
    dur="8s" repeatCount="indefinite"/>

</path>

<text x="500" y="100"
      text-anchor="middle"
      fill="#67E8F9"
      font-family="monospace"
      font-size="25"
      letter-spacing="7">
  VOXXY
</text>

</svg>

**VOXXY** · DESIGNED WITH CODE · POWERED BY CURIOSITY

<sub>BUILDING TODAY. INNOVATING TOMORROW.</sub>

</div>
