<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=190&section=header&text=Prayog%20Kumar%20Dash&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=Full-Stack%20Software%20Engineer%20%C2%B7%20RBH%20Solutions&descSize=16&descAlignY=58" alt="Prayog Kumar Dash" width="100%"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=3200&pause=900&color=7AA2F7&center=true&vCenter=true&width=760&lines=SCADA+%26+maintenance+platforms+for+state+power+utilities;.NET+%C2%B7+Angular+%C2%B7+CouchDB+%C2%B7+Oracle+%C2%B7+PostgreSQL;Feature+flags+%C2%B7+A%2FB+experiments+%C2%B7+AI+agents;Measure+it%2C+then+ship+it." alt="What I do"/>
</p>

<p align="center">
  <a href="https://github.com/PKD5896/PKD5896/blob/main/Prayog-Kumar-Dash-Resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-2EA043?style=for-the-badge&logo=readdotcv&logoColor=white" alt="Resume (PDF)"/></a>
  <a href="https://linkedin.com/in/Prayog-Kumar-Dash"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:prayog5896@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://youtu.be/Er4CW0pQ4jw"><img src="https://img.shields.io/badge/PayFirst%20demo-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="PayFirst demo video"/></a>
  <img src="https://komarev.com/ghpvc/?username=PKD5896&color=7aa2f7&style=for-the-badge&label=PROFILE+VIEWS" alt="Profile views"/>
</p>

---

**Full-Stack Software Engineer** with 1+ years of experience building **SCADA and maintenance platforms for state power utilities** using **.NET, Angular, CouchDB and Oracle**. Recently built feature-flag **A/B experiments** with **Next.js and Flagsmith**.

```ts
const prayog = {
  role:       "Software Engineer @ RBH Solutions (Jul 2025 - present)",
  domain:     "Power transmission: SCADA, O&M, asset maintenance",
  languages:  ["C#", "TypeScript", "JavaScript", "Python", "C++"],
  frameworks: [".NET Core", "Angular", "Next.js", "React", "Node.js", "SignalR", "RxJS"],
  databases:  ["PostgreSQL", "Oracle", "CouchDB", "MySQL"],
  concepts:   ["REST APIs", "JWT & RBAC", "Real-time systems", "Experiment design", "System design"],
  motto:      "Measure it, then ship it.",
};
```

---

### 💼 Experience

**Software Engineer** · RBH Solutions Private Limited &nbsp; `Jul 2025 - Present`

- 🛰️ **Engineered SCADA Configuration History**: versioned config snapshots, SHA-256 edit detection and restore
- 📦 **Automated deployment** with a chained WiX installer (CouchDB, .NET, app service), cutting setup time by **70%**
- 🛠️ **Shipped 23 REST endpoints** and **6 admin data-repair tools** for orphaned CouchDB and Oracle maintenance records
- ⚡ **Unblocked a stalled production-scale purge** with batched 3-month scans and parallel Oracle queries
- 📊 **Visualized 551 substations** in Apache Superset dashboards with cascading zone-to-substation filters
- 🔐 **Secured APIs** with JWT and RBAC, and pushed live UI updates over SignalR

<p>
  <img src="https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="ASP.NET Core"/>
  <img src="https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white" alt="Angular"/>
  <img src="https://img.shields.io/badge/SignalR-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="SignalR"/>
  <img src="https://img.shields.io/badge/CouchDB-E42528?style=flat-square&logo=apachecouchdb&logoColor=white" alt="CouchDB"/>
  <img src="https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white" alt="Oracle"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Apache%20Superset-20A6C9?style=flat-square" alt="Apache Superset"/>
  <img src="https://img.shields.io/badge/WiX%20Toolset-3C4C5C?style=flat-square" alt="WiX Toolset"/>
  <img src="https://img.shields.io/badge/Azure%20DevOps-0078D7?style=flat-square" alt="Azure DevOps"/>
</p>

### 🗺️ Journey

```mermaid
timeline
  2021 : B.E. Computer Science & Engineering at Chandigarh University
  2025 : Graduated (CGPA 7.78/10)
       : Joined RBH Solutions as Software Engineer
  2026 : Asset-maintenance platform - 23 REST endpoints and 6 data-repair tools
       : Superset dashboards over 551 substations
       : SCADA Configuration History and chained WiX installer
       : PayFirst - solo Flagsmith A/B experimentation build
```

---

### 🚀 Spotlight: [PayFirst](https://github.com/PKD5896/payfirst)

> Which checkout offer makes Indian shoppers pay by UPI instead of Cash on Delivery? A Flagsmith A/B test that ends in a decision in rupees.

```mermaid
flowchart LR
  S([Shopper]) --> C[Next.js checkout]
  C -- "which offer?" --> F{{Flagsmith flag}}
  C -- "paid by UPI?" --> E[(Experiment results)]
  E --> A[Decision agent<br/>Bayesian + rupee impact]
  A -- "explains in English + Hindi" --> G[Gemini]
  A -- "human types ship" --> R([Free delivery for 100%])
```

| Checkout offer (3,000 simulated shoppers) | Paid by UPI | vs. neutral |
|---|---|---|
| Neutral checkout | 30.1% | - |
| ₹25 off on UPI | 32.0% | +6.5%, not significant |
| **Free delivery on UPI** | **36.1%** | **+20%, >99% chance best, shipped to 100%** |

**116 unit + 37 end-to-end tests** · circuit breaker cut outage latency from **21.7 s to 109 ms** · built solo for the WeMakeDevs x Flagsmith hackathon · [3-min demo](https://youtu.be/Er4CW0pQ4jw)

---

### 🧪 More projects

| Project | What it does | Stack |
|---|---|---|
| [**Finance Tracker**](https://github.com/PKD5896/Finance_Tracker) | Forecasts spend **6 months ahead** (weighted moving average + linear regression), **20 REST endpoints**, refresh-token rotation, budget-risk dashboards | Angular · .NET (Clean Architecture) · PostgreSQL · EF Core · Chart.js |
| [**Real-Time Chat**](https://github.com/PKD5896/ChatApp) | Live notice board: admin-approved signup, **3** role-scoped groups, single-session login, idle logout | Angular · .NET · SignalR · PostgreSQL · CouchDB |
| [**Portfolio + mini projects**](https://github.com/PKD5896/Prayog_Kumar_Dash-Portfolio-Project) | Disease Predictor (**14** diseases, confidence scores), N-Queens visualizer (backtracking, 4-12 boards), minimax Tic-Tac-Toe | JavaScript · Node.js |

---

### 🧰 Skills

| | |
|---|---|
| **Languages** | <img src="https://skillicons.dev/icons?i=cs,ts,js,py,cpp&theme=dark" height="36" alt="C#, TypeScript, JavaScript, Python, C++"/> |
| **Frameworks** | <img src="https://skillicons.dev/icons?i=dotnet,angular,nextjs,react,nodejs,rxjs,tailwind&theme=dark" height="36" alt=".NET Core, Angular, Next.js, React, Node.js, RxJS, Tailwind CSS"/> &nbsp; <img src="https://img.shields.io/badge/SignalR-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="SignalR"/> |
| **Databases** | <img src="https://skillicons.dev/icons?i=postgres,mysql&theme=dark" height="36" alt="PostgreSQL, MySQL"/> &nbsp; <img src="https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white" alt="Oracle"/> <img src="https://img.shields.io/badge/CouchDB-E42528?style=flat-square&logo=apachecouchdb&logoColor=white" alt="CouchDB"/> |
| **Feature Flags & AI** | <img src="https://img.shields.io/badge/Flagsmith-6633FF?style=flat-square" alt="Flagsmith"/> <img src="https://img.shields.io/badge/A%2FB%20experimentation-6633FF?style=flat-square" alt="A/B experimentation"/> <img src="https://img.shields.io/badge/Gemini%20API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini API"/> |
| **Testing & Tools** | <img src="https://skillicons.dev/icons?i=vitest,git,docker,postman,azure&theme=dark" height="36" alt="Vitest, Git, Docker, Postman, Azure DevOps"/> &nbsp; <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square" alt="Playwright"/> <img src="https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black" alt="Swagger"/> <img src="https://img.shields.io/badge/Apache%20Superset-20A6C9?style=flat-square" alt="Apache Superset"/> <img src="https://img.shields.io/badge/WiX-3C4C5C?style=flat-square" alt="WiX"/> |
| **Core Concepts** | REST APIs · JWT & RBAC · Real-time Systems · Experiment Design · System Design · DSA · OOP |

---

### 🎓 Education, certifications and achievements

- **B.E. Computer Science & Engineering**, Chandigarh University, 2021-2025 (CGPA 7.78/10)
- **Coursera**: Java, Data Structures & Algorithms, ETL Pipelines · **NPTEL**: Probability & Statistics, Discrete Mathematics, IoT
- 🏅 **NCC 'A' Certificate** (National Cadet Corps)
- 🥇 1st position in multiple school-level technical and cultural events · 🥉 3rd position in the Inter-School Football Tournament

---

### 📈 GitHub activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=PKD5896&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats" height="165"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=PKD5896&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top languages" height="165"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=PKD5896&theme=tokyonight&hide_border=true" alt="GitHub streak" height="165"/>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PKD5896/PKD5896/output/github-snake-dark.svg"/>
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/PKD5896/PKD5896/output/github-snake.svg"/>
  </picture>
</p>

<p align="center"><em>Hiring, collaborating, or have a product idea? <a href="mailto:prayog5896@gmail.com">Let's talk.</a></em></p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=110&section=footer" alt="" width="100%"/>
</p>
