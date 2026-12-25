<!-- ===================================================== -->
<!--                 DIVYANSH MISHRA                        -->
<!-- ===================================================== -->

<h1 align="center">Hi 👋, I'm Divyansh Mishra</h1>

<h3 align="center">Full-Stack Developer | MERN Stack | AI Engineering Learner</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=21&duration=3000&pause=1000&color=36BCF7&center=true&vCenter=true&width=680&lines=Full-Stack+MERN+Developer;Building+Production-Ready+Web+Apps;Real-Time+WebRTC+%26+Socket.IO+Engineer;Exploring+RAG+%26+AI+Engineering;350%2B+DSA+Problems+Solved" alt="Typing SVG" />
</p>

<p align="center">
  <a href="mailto:dmishra02350@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://linkedin.com/in/divyansh-mishra-536aa3367">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://leetcode.com/u/divyansh369/">
    <img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/>
  </a>
  <a href="https://github.com/divyansh-collab">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

---

## 🚀 About Me

- 🎓 Pursuing **B.Tech in Computer Science & Engineering** at **United Institute of Technology, Prayagraj** (2023–2027 · **8.2 CGPA**).
- 💻 Full-Stack Developer shipping deployed applications with **React, Node.js, Express, MongoDB**, and modern cloud hosting (**Vercel, Railway, Render, AWS S3**).
- ⚡ Experienced in **JWT auth/authorization, WebRTC, Socket.IO, REST APIs, automated testing**, and **GitHub Actions CI**.
- 🤖 Actively documenting my progression in **Python, LLMs, and RAG pipelines** in [`AI-Engineer-Journey`](https://github.com/divyansh-collab/AI-Engineer-Journey).
- 🧠 Solved **350+ DSA problems on LeetCode** & earned **4-Star ratings in Java and C on HackerRank**.
- 🏆 Presented a working team prototype at **Smart India Hackathon (SIH)**.
- 🎯 Open to **SDE / Software Developer / Full-Stack** roles & internships.

---

## 🚀 Featured Projects

### 🌳 [GitForge — Code Hosting & Issue Tracking Platform](https://github.com/divyansh-collab/GITHUB)
> [![Live Demo](https://img.shields.io/badge/Live-gitforge--chi.vercel.app-2ea043?style=flat-square&logo=vercel&logoColor=white)](https://gitforge-chi.vercel.app) [![API Health](https://img.shields.io/badge/API-Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)](https://gitforge-api-production-4bbab30d.up.railway.app/health) [![CI](https://img.shields.io/github/actions/workflow/status/divyansh-collab/GITHUB/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/divyansh-collab/GITHUB/actions)

A full-stack GitHub-inspired repository platform paired with a custom Git-like CLI tool.

- Built and deployed across **Vercel** (frontend) and **Railway** (backend API) backed by **MongoDB Atlas**.
- Implemented JWT authentication, ownership authorization, safe field projections, strict CORS, security headers, public/private repos, atomic starring, follow/unfollow, and full **Issue CRUD** with status filtering.
- Built a real **365-day contribution heatmap** driven by MongoDB activity records with private-repo visibility protection.
- Engineered a custom CLI (`init`, `add`, `commit`, `revert`, `push`, `pull`) using `yargs` with nested snapshots, parent commit links, staging reset, path-traversal guards, and optional incremental **AWS S3 v3** sync.
- Verified with `node:test`, **Vitest + React Testing Library**, ESLint, and **GitHub Actions CI**.

**Tech:** `React 18` · `Vite 6` · `Node.js` · `Express` · `MongoDB` · `Mongoose` · `AWS S3 v3` · `Socket.IO` · `Yargs` · `Vercel` · `Railway`

---

### 🏡 [FairStay — Universal Vacation Rentals & Stays](https://github.com/divyansh-collab/Fair-Stay-)
> [![Live Demo](https://img.shields.io/badge/Live-fair--stay.onrender.com-46E3B7?style=flat-square&logo=render&logoColor=black)](https://fair-stay.onrender.com) [![Tests](https://img.shields.io/badge/Tests-126%2F126%20passed-2ea043?style=flat-square)](https://github.com/divyansh-collab/Fair-Stay-)

A full-stack MERN rental marketplace with transparent area pricing (**FairSafe™**) and an AI Trip Assistant.

- Built a searchable marketplace featuring **166 verified stays** across Indian vacation and spiritual corridors with multi-word instant search and category/price filtering.
- Integrated **Google Gemini 1.5 Flash** as an AI travel concierge alongside **Google Places** imagery.
- Added automated test coverage (**126/126 tests passing**) and deployed live on **Render**.

**Tech:** `React 19` · `Vite 6` · `Node.js` · `Express` · `MongoDB Atlas` · `Google Gemini AI` · `Render`

---

### 🎥 [CONFERA — Real-Time Video Conferencing Platform](https://github.com/divyansh-collab/CONFERA)
> [![Live Demo](https://img.shields.io/badge/Live-confera--gnpp.onrender.com-46E3B7?style=flat-square&logo=render&logoColor=black)](https://confera-gnpp.onrender.com) [![API Health](https://img.shields.io/badge/Health-OK-2ea043?style=flat-square)](https://confera-gnpp.onrender.com/api/v1/health) [![Source](https://img.shields.io/badge/Code-GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/divyansh-collab/CONFERA)

A full-stack multi-peer WebRTC video conferencing platform with host controls, on-device background blur, and a Gemini AI Copilot.

- Engineered mesh audio/video conferencing using **WebRTC (`RTCPeerConnection`, `replaceTrack`)**, pre-call lobby preview, screen sharing, room chat, live auto-captions, **on-device MediaPipe background blur** (WASM/Canvas), and **Web Audio speaking-while-muted detection**.
- Implemented **JWT auth with server-revocable `jti` sessions** (MongoDB TTL collection invalidating REST and Socket.IO on `/logout` and `/logout_all`), `helmet`, rate limiting, room locks, passcodes, waiting rooms, and host controls (`Mute`, `Kick`, `End Meeting for All`).
- Integrated **Google Gemini AI** (`gemini-3.5-flash-lite`) meeting briefs and transcript-grounded Q&A Copilot with room-scoped authorization; deployed live on **Render** and verified with **13 automated tests** (`10` `node:test` integration + `3` RTL).

**Tech:** `React 18` · `Material UI` · `Node.js` · `Express` · `MongoDB Atlas` · `WebRTC` · `Socket.IO` · `JWT` · `Google Gemini AI` · `MediaPipe` · `Render`

---

### 🤖 [AI Engineer Journey — Weekly Roadmap & RAG Labs](https://github.com/divyansh-collab/AI-Engineer-Journey)
> [![Status](https://img.shields.io/badge/Status-In%20Progress-2ea44f?style=flat-square)](https://github.com/divyansh-collab/AI-Engineer-Journey) [![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/divyansh-collab/AI-Engineer-Journey)

A structured repository documenting weekly hands-on builds toward production AI engineering.

- Includes AI engineering foundations, applied mini-projects, and a **YouTube Scraper & RAG Pipeline (`ytscraper/ytrag`)** in Week 3.
- Continuously updated with upcoming modules on advanced AI workflows, agents, evaluation, and deployment.

**Tech:** `Python` · `RAG` · `LLMs` · `HTML`

---

## 🛠️ Technical Skills

**Languages**
<p>
  <img src="https://skillicons.dev/icons?i=java,js,python,c,mysql" alt="Languages"/>
</p>

**Frontend**
<p>
  <img src="https://skillicons.dev/icons?i=html,css,react,vite,mui" alt="Frontend"/>
</p>

**Backend, Real-Time & Auth**
<p>
  <img src="https://skillicons.dev/icons?i=nodejs,express,firebase" alt="Backend"/>
  <img src="https://img.shields.io/badge/WebRTC-333333?style=for-the-badge&logo=webrtc&logoColor=white" alt="WebRTC"/>
  <img src="https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white" alt="Socket.IO"/>
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT"/>
</p>

**Databases, Cloud & AI**
<p>
  <img src="https://skillicons.dev/icons?i=mongodb,aws" alt="Databases and Cloud"/>
  <img src="https://img.shields.io/badge/AWS_S3_v3-569A31?style=for-the-badge&logo=amazons3&logoColor=white" alt="AWS S3"/>
  <img src="https://img.shields.io/badge/Google_Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini"/>
</p>

**DevOps, Testing & Tools**
<p>
  <img src="https://skillicons.dev/icons?i=git,github,githubactions,docker,vscode,postman,vercel" alt="Tools"/>
  <img src="https://img.shields.io/badge/Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white" alt="Railway"/>
  <img src="https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black" alt="Render"/>
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest"/>
</p>

---

## 🧠 Competitive Programming & Achievements

<p align="left">
  <a href="https://leetcode.com/u/divyansh369/">
    <img src="https://img.shields.io/badge/LeetCode-350%2B%20Solved-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/>
  </a>
  <img src="https://img.shields.io/badge/HackerRank-4%E2%98%85%20Java%20%26%20C-2EC866?style=for-the-badge&logo=hackerrank&logoColor=white" alt="HackerRank"/>
  <img src="https://img.shields.io/badge/SIH-Team%20Prototype-0A66C2?style=for-the-badge" alt="Smart India Hackathon"/>
</p>

- Solved **350+ DSA problems** across arrays, strings, hash maps, trees, graphs, and dynamic programming.
- **4-Star** ratings in **Java** and **C** on HackerRank.
- Built and presented a working team prototype at **Smart India Hackathon (SIH)**.

---

## 💼 Internships

- **IBM Generative AI Virtual Internship** — *IBM SkillsBuild (June 2025 – August 2025)*
  - 45-day internship focused on Generative AI, LLMs, prompt engineering, and AI-assisted debugging/documentation workflows.
- **Core Java Offline Campus Internship** — *United Institute of Technology, Prayagraj (May 2024 – June 2024)*
  - 45-day hands-on training covering OOP, exception handling, Collections, data structures, and file I/O in Java.

---

## 🎓 Education

| Qualification | Institution | Year | Result |
| --- | --- | --- | --- |
| **B.Tech CSE** | United Institute of Technology, Prayagraj | 2023–2027 | **8.2 CGPA** |
| **Senior Secondary (XII, PCM)** | Dwarika Prasad Public School (CBSE) | 2022 | 80% |
| **Secondary (X)** | Bishop George School, Prayagraj (CISCE) | 2020 | 80% |

**Core Coursework:** Data Structures & Algorithms · DBMS · Operating Systems · Computer Networks

---

## 📊 GitHub Statistics

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=divyansh-collab&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub Stats"/>
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=divyansh-collab&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages"/>
</p>

<p align="center">
  <img height="170" src="https://streak-stats.demolab.com?user=divyansh-collab&theme=tokyonight&hide_border=true" alt="GitHub Streak"/>
</p>

---

## 🤝 Connect With Me

<p align="center">
  <a href="mailto:dmishra02350@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"/>
  </a>
  <a href="https://linkedin.com/in/divyansh-mishra-536aa3367">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/divyansh-collab">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="https://leetcode.com/u/divyansh369/">
    <img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/>
  </a>
</p>

<h3 align="center">💡 Code. Build. Solve. Repeat.</h3>
