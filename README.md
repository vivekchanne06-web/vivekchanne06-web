<div align="center">

<img src="./assets/banner.svg" width="100%" alt="Vivek Channe: full-stack, agentic AI and cloud-native developer, open to software engineering roles"/>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/vivek-channe)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vivekchanne06@gmail.com)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/06_vivek_)

</div>

## 👨‍💻 About Me

- 🎓 B.E. in Electronics & Telecommunication (2026), Smt. Kashibai Navale College of Engineering, Pune · **CGPA 8.75/10**
- 💻 Full-stack developer working with React, Node.js and TypeScript
- 🤖 Building AI agents and LLM features with LangChain, LangGraph and MCP
- ☁️ Exploring system design, Kubernetes and cloud architecture
- 🎯 **Open to full-stack / software engineering opportunities**

## ⭐ Flagship: Craftly

**Describe an app in plain English, and an AI agent builds it live in an isolated cloud sandbox.**

[**Live**](https://www.craftly.work.gd/) · [**Code**](https://github.com/vivekchanne06-web/Craftly)

- LangGraph + Mistral agent that reads and writes project files, with streaming responses
- One Kubernetes pod per project with live preview, Monaco editor and terminal
- Microservices on AWS EKS, RabbitMQ notifications, S3 persistence
- Idle sandboxes are cleaned up automatically using Redis TTL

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

## 🚀 More Projects

<table>
<tr>
<td width="50%" valign="top">
<h3>📄 ResumeAI</h3>
<p>AI writing help, ATS score estimate and PDF export.</p>
<p><code>Next.js · MongoDB · Groq</code></p>
<p><a href="https://github.com/vivekchanne06-web/resume-builder">Code</a> · <a href="https://resume-builder-swart-phi.vercel.app">Live ↗</a></p>
</td>
<td width="50%" valign="top">
<h3>🛍️ Snitch</h3>
<p>Fashion marketplace with seller flows and Razorpay payments.</p>
<p><code>React · Express · Redis</code></p>
<p><a href="https://github.com/vivekchanne06-web/Snitch">Code</a> · <a href="https://snitch-theta.vercel.app">Live ↗</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>⚔️ AI Battle Arena</h3>
<p>Mistral vs Cohere, with Gemini as the judge.</p>
<p><code>LangGraph · TypeScript</code></p>
<p><a href="https://github.com/vivekchanne06-web/AI-Battle-Arena">Code</a> · <a href="https://ai-battle-arena-teal.vercel.app">Live ↗</a></p>
</td>
<td width="50%" valign="top">
<h3>🔎 Perplexity Clone</h3>
<p>AI search with real-time web results.</p>
<p><code>LangChain · Tavily · Socket.IO</code></p>
<p><a href="https://github.com/vivekchanne06-web/Perplexity">Code</a> · <a href="https://perplexity-rf72.onrender.com">Live ↗</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🐾 myPet</h3>
<p>Preference-based pet matching with an MCP server.</p>
<p><code>React · MCP · Groq</code></p>
<p><a href="https://github.com/vivekchanne06-web/MyPet">Code</a></p>
</td>
<td width="50%" valign="top">
<h3>💸 Expense Tracker</h3>
<p>Categories, filters and JWT auth.</p>
<p><code>Express · Prisma · MySQL</code></p>
<p><a href="https://github.com/vivekchanne06-web/ExpenseTracker">Code</a> · <a href="https://expense-tracker-two-phi-96.vercel.app/">Live ↗</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🏋️ GymTracker</h3>
<p>Installable workout journal with progress analytics.</p>
<p><code>React · Express · MongoDB</code></p>
<p><a href="https://github.com/vivekchanne06-web/GymTracker">Code</a></p>
</td>
<td width="50%" valign="top">
<h3>☸️ K8s Autoscaling</h3>
<p>Learning project: Express API with horizontal pod autoscaling.</p>
<p><code>Docker · Kubernetes</code></p>
<p><a href="https://github.com/vivekchanne06-web/Kubernetes">Code</a></p>
</td>
</tr>
</table>

## 🛠️ Tech Stack

**Languages**<br/>
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**Frontend**<br/>
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-593D88?style=flat-square&logo=redux&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

**Backend**<br/>
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white) ![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)

**AI**<br/>
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)

**Databases**<br/>
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

**Cloud & DevOps**<br/>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) ![Render](https://img.shields.io/badge/Render-000000?style=flat-square&logo=render&logoColor=white)

## 💼 Experience

**Cybersecurity Intern** · Techverse Upskill E-Learning · Jan 2025 – Feb 2025

- Ran vulnerability assessments on 10+ systems using Wireshark and Nmap
- Performed penetration testing on Kali Linux
- Wrote remediation reports mapped to OWASP severity guidelines

## 📊 GitHub Activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=vivekchanne06-web&theme=tokyonight&hide_border=true" alt="GitHub streak"/>

<img src="https://raw.githubusercontent.com/vivekchanne06-web/vivekchanne06-web/output/github-contribution-grid-snake-dark.svg" alt="Contribution snake" width="100%"/>

*"Don't just learn technologies. Build systems with them."*

</div>
