<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=190&section=header&text=Prayog%20Kumar%20Dash&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=Full-Stack%20Software%20Engineer%20%C2%B7%20.NET%20%C2%B7%20Angular%20%C2%B7%20Next.js&descSize=16&descAlignY=58" alt="Prayog Kumar Dash" width="100%"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=3200&pause=900&color=7AA2F7&center=true&vCenter=true&width=720&lines=Building+SCADA+%26+maintenance+platforms+for+power+utilities;Feature+flags+%C2%B7+A%2FB+experiments+%C2%B7+AI+agents;.NET+9+%C2%B7+Angular+%C2%B7+Next.js+%C2%B7+CouchDB+%C2%B7+Oracle;Measure+it%2C+then+ship+it." alt="What I do"/>
</p>

<p align="center">
  <a href="https://linkedin.com/in/Prayog-Kumar-Dash"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:prayog5896@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://youtu.be/Er4CW0pQ4jw"><img src="https://img.shields.io/badge/PayFirst%20demo-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="PayFirst demo video"/></a>
  <img src="https://komarev.com/ghpvc/?username=PKD5896&color=7aa2f7&style=for-the-badge&label=PROFILE+VIEWS" alt="Profile views"/>
</p>

---

### `> whoami`

```ts
const prayog = {
  role:      "Full-Stack Software Engineer @ RBH Solutions",
  based:     "Patiala, India",
  building:  ["SCADA platforms", "asset-maintenance systems", "Windows installers"],
  stack: {
    backend:  ["C#", ".NET 9", "ASP.NET Core", "SignalR", "Node.js"],
    frontend: ["Angular", "Next.js", "React", "TypeScript", "Tailwind CSS"],
    data:     ["PostgreSQL", "Oracle", "CouchDB", "MySQL"],
  },
  exploring: ["feature flags", "A/B experimentation", "LLM agents"],
  motto:     "Measure it, then ship it.",
};
```

### ⚡ At work: software for state power utilities

- 🛰️ **SCADA Configuration History**: versioned configuration snapshots, SHA-256 detection of manual edits, and restore to the core
- 📦 **Chained Windows installer** (WiX + .NET 9 wizard) that sets up CouchDB, .NET and the app service: manual setup time **-70%**
- 🛠️ **23 REST endpoints** and **6 admin data-repair tools** for orphaned CouchDB and Oracle records
- 📊 **Apache Superset dashboards** over **551 substations** with cascading zone → substation filters

---

### 🚀 Spotlight: [PayFirst](https://github.com/PKD5896/payfirst)

> Which checkout offer makes Indian shoppers pay by UPI instead of Cash on Delivery? A real Flagsmith A/B test that ends in a decision in rupees.

<p>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Flagsmith-6633FF?style=flat-square" alt="Flagsmith"/>
  <img src="https://img.shields.io/badge/Gemini%20API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini API"/>
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest"/>
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square" alt="Playwright"/>
</p>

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

**116 unit + 37 end-to-end tests** · a circuit breaker cut outage latency from **21.7 s to 109 ms** · built solo for the WeMakeDevs x Flagsmith hackathon

---

### 🧪 More projects

| Project | What it does | Stack |
|---|---|---|
| [**Finance Tracker**](https://github.com/PKD5896/Finance_Tracker) | Forecasts spend **6 months ahead** (weighted moving average + linear regression), **20 REST endpoints**, refresh-token rotation | Angular · .NET · PostgreSQL · Chart.js |
| [**Real-Time Chat**](https://github.com/PKD5896/ChatApp) | Live notice board: admin-approved signup, **3** role-scoped groups, single-session login, idle logout | Angular · .NET · SignalR · CouchDB |
| [**Portfolio + mini projects**](https://github.com/PKD5896/Prayog_Kumar_Dash-Portfolio-Project) | Disease Predictor (**14** diseases, confidence scores), N-Queens visualizer (backtracking, 4-12 boards), minimax Tic-Tac-Toe | JavaScript · Node.js |

---

### 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,ts,js,py,cpp,angular,nextjs,react,nodejs,tailwind,postgres,mysql,git,docker,postman,azure,vscode&perline=9&theme=dark" alt="Tech stack icons"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SignalR-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="SignalR"/>
  <img src="https://img.shields.io/badge/CouchDB-E42528?style=flat-square&logo=apachecouchdb&logoColor=white" alt="CouchDB"/>
  <img src="https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white" alt="Oracle"/>
  <img src="https://img.shields.io/badge/Flagsmith-6633FF?style=flat-square" alt="Flagsmith"/>
  <img src="https://img.shields.io/badge/Apache%20Superset-20A6C9?style=flat-square" alt="Apache Superset"/>
  <img src="https://img.shields.io/badge/WiX%20Toolset-3C4C5C?style=flat-square" alt="WiX Toolset"/>
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square" alt="Playwright"/>
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest"/>
</p>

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

<details>
<summary><b>🎓 Education, certifications and achievements</b></summary>

- **B.E. Computer Science & Engineering**, Chandigarh University, 2021-2025 (CGPA 7.78/10)
- **Coursera**: Java Programming, Data Structures & Algorithms, ETL Pipelines
- **NPTEL**: Probability & Statistics, Discrete Mathematics, Internet of Things
- **NCC 'A' Certificate** (National Cadet Corps)
- 1st position in multiple school-level technical and cultural events
- 3rd position in the Inter-School Football Tournament

</details>

<p align="center"><em>Hiring, collaborating, or have a product idea? <a href="mailto:prayog5896@gmail.com">Let's talk.</a></em></p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=110&section=footer" alt="" width="100%"/>
</p>
