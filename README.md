<div align="center">

<img src="./banner.svg" width="100%" alt="Vivek Channe: full-stack, agentic AI and cloud-native developer, open to software engineering roles"/>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/vivek-channe)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vivekchanne06@gmail.com)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/06_vivek_)

</div>

<img src="./h-about.svg" width="100%" alt="About me"/>

<img src="./about.svg" width="100%" alt="B.E. E&amp;TC 2026, CGPA 8.75. Full-stack and AI developer, open to software engineering roles"/>

<img src="./h-craftly.svg" width="100%" alt="Craftly, flagship project"/>

<a href="https://github.com/vivekchanne06-web/Craftly"><img src="./craftly.svg" width="100%" alt="Craftly: an AI web-app builder on AWS EKS"/></a>

<details>
<summary><b>🔍 Peek under the hood (architecture)</b></summary>
<br/>

```mermaid
flowchart LR
    U[User] --> CF[CloudFront + S3 frontend]
    U --> ING[NGINX Ingress]
    ING --> AUTH[Auth service]
    ING --> ORCH[Sandbox orchestrator]
    ING --> AI[AI agent]
    ORCH --> POD[Per-project sandbox pod]
    AI --> POD
    POD --> S3[(S3 project files)]
    AUTH --> MQ[RabbitMQ] --> N[Notification service]
```

</details>

<img src="./h-projects.svg" width="100%" alt="Projects"/>

<div align="center">

<a href="https://github.com/vivekchanne06-web/resume-builder"><img src="./card-resume.svg" width="49%" alt="ResumeAI: AI writing help, ATS score estimate and PDF export"/></a>
<a href="https://github.com/vivekchanne06-web/Snitch"><img src="./card-snitch.svg" width="49%" alt="Snitch: Fashion marketplace with seller flows and Razorpay"/></a>

<a href="https://github.com/vivekchanne06-web/AI-Battle-Arena"><img src="./card-arena.svg" width="49%" alt="AI Battle Arena: Mistral vs Cohere, with Gemini as the judge"/></a>
<a href="https://github.com/vivekchanne06-web/Perplexity"><img src="./card-search.svg" width="49%" alt="Perplexity Clone: AI search with real-time web results"/></a>

<a href="https://github.com/vivekchanne06-web/MyPet"><img src="./card-pet.svg" width="49%" alt="myPet: Preference-based pet matching with an MCP server"/></a>
<a href="https://github.com/vivekchanne06-web/ExpenseTracker"><img src="./card-expense.svg" width="49%" alt="Expense Tracker: Categories, filters and JWT auth"/></a>

<a href="https://github.com/vivekchanne06-web/GymTracker"><img src="./card-gym.svg" width="49%" alt="GymTracker: Installable workout journal with progress analytics"/></a>
<a href="https://github.com/vivekchanne06-web/Kubernetes"><img src="./card-k8s.svg" width="49%" alt="K8s Autoscaling: Learning project: Express API with pod autoscaling"/></a>

<b>Live demos:</b> <a href="https://www.craftly.work.gd/">Craftly</a> · <a href="https://resume-builder-swart-phi.vercel.app">ResumeAI</a> · <a href="https://snitch-theta.vercel.app">Snitch</a> · <a href="https://ai-battle-arena-teal.vercel.app">Battle Arena</a> · <a href="https://perplexity-rf72.onrender.com">Perplexity</a> · <a href="https://expense-tracker-two-phi-96.vercel.app/">Expense Tracker</a>

</div>

<img src="./h-stack.svg" width="100%" alt="Tech stack"/>

<img src="./stack.svg" width="100%" alt="languages: JavaScript · TypeScript · Python; frontend: React · Next.js · Redux Toolkit · Tailwind · Vite; backend: Node.js · Express · Socket.IO · RabbitMQ · Zod; ai: LangChain · LangGraph · MCP; data: MongoDB · MySQL · Redis · Prisma; devops: AWS · Docker · Kubernetes · NGINX · GitHub Actions"/>

<img src="./h-exp.svg" width="100%" alt="Experience"/>

<img src="./exp.svg" width="100%" alt="Cybersecurity Intern at Techverse Upskill, Jan to Feb 2025"/>


<div align="center">

<img src="./h-recent.svg" width="100%" alt="Recently shipped"/>

<img src="https://raw.githubusercontent.com/vivekchanne06-web/vivekchanne06-web/output/recent.svg" width="100%" alt="My most recently updated repositories"/>

<img src="./h-snake.svg" width="100%" alt="Contribution snake"/>

<img src="https://raw.githubusercontent.com/vivekchanne06-web/vivekchanne06-web/output/github-contribution-grid-snake-dark.svg" alt="Contribution snake" width="100%"/>

*"Don't just learn technologies. Build systems with them."*

</div>
