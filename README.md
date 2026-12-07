<!-- ═══════════════════════  PROFILE · POURNIMA KAMBLE · AI ENGINEER  ═══════════════════════ -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1020,40:1E1B4B,75:2563EB,100:14B8A6&height=240&section=header&text=Pournima%20Kamble&fontSize=56&fontColor=FFFFFF&fontAlignY=36&desc=AI%20Engineer%20%C2%B7%20LLMs%20%C2%B7%20RAG%20%C2%B7%20Agentic%20AI&descSize=20&descAlignY=56&animation=fadeIn" alt="Pournima Kamble · AI Engineer" />
</p>

<p align="center">
  <a href="https://pournima2413.github.io/Portfoilio/">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2200&pause=700&color=14B8A6&center=true&vCenter=true&width=880&lines=%3E+initializing+agent%3A+pournima.kamble+...;%3E+loading+tools%3A+%5BLangGraph%2C+RAG%2C+MCP%2C+Guardrails%5D;%3E+retrieving+context+from+3%2B+years+in+production+...;%3E+status%3A+OPEN+TO+AI+ENGINEER+ROLES+%E2%9C%93" alt="Typing animation" />
  </a>
</p>

<p align="center">
  <a href="https://pournima2413.github.io/Portfoilio/"><img src="https://img.shields.io/badge/%F0%9F%A4%96_Talk_to_my_3D_Digital_Twin-0B1020?style=for-the-badge&labelColor=0B1020" alt="Talk to my digital twin" /></a>
  <a href="https://www.linkedin.com/in/pournima-kamble/"><img src="https://img.shields.io/badge/LinkedIn-2563EB?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:pournima.k@jobsmymail.com"><img src="https://img.shields.io/badge/Email-14B8A6?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email" /></a>
  <a href="https://pournima2413.github.io/Portfoilio/Pournima_Kamble_Resume.pdf"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-7C3AED?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Résumé" /></a>
  <img src="https://komarev.com/ghpvc/?username=pournima2413&style=for-the-badge&color=0B1020&label=VISITORS" alt="Profile views" />
</p>

---

### `>>> agent.invoke("Who is Pournima?")`

```python
from langgraph.graph import StateGraph
from career import Citigroup, TechMahindra, HCLTech, ClevelandStateUniversity

class AIEngineer(StateGraph):
    name       = "Pournima Kamble"
    role       = "Generative AI Engineer"
    location   = "Cleveland, OH 🇺🇸"
    experience = "3+ years shipping ML & LLM systems to production"
    education  = ClevelandStateUniversity(degree="MS Computer Science")
    published  = "IEEE ISEC 2026 · Princeton University"

    def stack(self):
        return {
            "agents":    ["LangGraph", "LangChain", "LlamaIndex", "MCP", "Tool calling"],
            "retrieval": ["Azure AI Search", "Pinecone", "Qdrant", "FAISS", "pgvector"],
            "models":    ["GPT-4o", "Gemini", "Bedrock", "Llama 3.1", "Mistral"],
            "trust":     ["RAGAS", "DeepEval", "Guardrails", "PII masking", "LangSmith"],
            "ship":      ["FastAPI", "Docker", "Kubernetes", "vLLM", "MLflow"],
            "cloud":     ["Azure", "GCP", "AWS"],
        }

    def currently(self):
        return "🎯 Open to AI Engineer · GenAI Engineer · ML Engineer roles"

me = AIEngineer()
```

---

### ⚡ Impact, in tokens and minutes

<p align="center">
  <img src="https://img.shields.io/badge/Policy_research-30_min_%E2%86%92_%3C5_min-2563EB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/KYC%2FAML_case_prep-%E2%88%9240%25-14B8A6?style=for-the-badge" />
  <img src="https://img.shields.io/badge/RAG_faithfulness-92%25-7C3AED?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Token_cost-%E2%88%9235%25-0B1020?style=for-the-badge" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/p95_latency-%3C2s-2563EB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/LLM_serving_throughput-3%C3%97-14B8A6?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Classifier_F1-0.78_%E2%86%92_0.91-7C3AED?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Model_releases-2_wks_%E2%86%92_3_days-0B1020?style=for-the-badge" />
</p>

<sub><p align="center">Citigroup · Tech Mahindra · personal projects. Details in my <a href="https://pournima2413.github.io/Portfoilio/Pournima_Kamble_Resume.pdf">résumé</a>.</p></sub>

---

### 🧠 How I build AI systems

```mermaid
flowchart TD
    Q([❓ Question]) --> R{🧭 Router}
    R -->|needs knowledge| RET[🔎 Hybrid retrieval<br/>+ reranking]
    R -->|needs action| TOOLS[🛠️ MCP tools<br/>& agents]
    RET --> G{⚖️ Grade evidence}
    G -->|weak| RW[✍️ Rewrite & retry] --> RET
    G -->|good| LLM[🤖 LLM generation]
    TOOLS --> LLM
    LLM --> GR[🛡️ Guardrails<br/>PII · safety · hallucination]
    GR --> A([✅ Cited answer])
    GR -. traces .-> OBS[(📈 Eval & observability<br/>RAGAS · DeepEval · LangSmith)]
```

---

### 🚀 Featured builds

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/pournima2413/NoveRetail_AgenticAI_Copilot"><b>🛎️ NovaRetail IT Support Copilot</b></a><br>
      <sub><code>Agentic RAG</code> <code>LangGraph</code> <code>Pinecone</code> <code>Groq</code> <code>Tavily</code></sub>
      <p>Searches the company KB first, <b>grades its own evidence</b>, falls back to the web only when it must, rewrites weak queries, and shows a trace of every decision.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/pournima2413/MedRAG"><b>🩺 MedRAG: Clinical Guideline Q&amp;A</b></a><br>
      <sub><code>Guarded RAG</code> <code>Qdrant</code> <code>OpenAI</code> <code>DeepEval</code></sub>
      <p>Plugin-based RAG over guidelines and PubMed with <b>two guardrail layers</b> (prompt injection in, safety policy out) and golden-set evaluation.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/pournima2413/Custodian"><b>🏦 Custodian: Governed Multi-Agent Finance Ops</b></a><br>
      <sub><code>Multi-agent</code> <code>AI governance</code> <code>SPIRE</code> <code>Cedar</code> <code>LiteLLM</code></sub>
      <p>Four agents that read, score, approve and <b>pay invoices</b>, inside six governance layers with per-agent identity, budgets, audit ledger and a kill switch.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/pournima2413/Atlas-Enterprise-AI"><b>🗺️ Atlas Enterprise AI</b></a><br>
      <sub><code>Enterprise RAG</code> <code>AWS Bedrock</code> <code>LangGraph</code> <code>CI/CD</code></sub>
      <p>Knowledge assistant with S3 ingestion, memory, guardrails and <b>human-in-the-loop approvals</b>, shipped by GitHub Actions to ECR and EC2.</p>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://pournima2413.github.io/Portfoilio/"><img src="https://img.shields.io/badge/Explore_all_projects_in_3D_%E2%86%92-2563EB?style=for-the-badge" alt="Explore all projects" /></a>
</p>

---

### 🛠️ Toolbelt

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,fastapi,docker,kubernetes,azure,gcp,aws,terraform,githubactions,postgres,redis,linux&perline=14" alt="Skills" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/LlamaIndex-7C3AED?style=flat-square" />
  <img src="https://img.shields.io/badge/MCP-0B1020?style=flat-square" />
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/Azure_OpenAI-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" />
  <img src="https://img.shields.io/badge/Vertex_AI-4285F4?style=flat-square&logo=googlecloud&logoColor=white" />
  <img src="https://img.shields.io/badge/Amazon_Bedrock-FF9900?style=flat-square&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Pinecone-0B1020?style=flat-square" />
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square" />
  <img src="https://img.shields.io/badge/FAISS-2563EB?style=flat-square" />
  <img src="https://img.shields.io/badge/vLLM-14B8A6?style=flat-square" />
  <img src="https://img.shields.io/badge/QLoRA-7C3AED?style=flat-square" />
  <img src="https://img.shields.io/badge/RAGAS-0B1020?style=flat-square" />
  <img src="https://img.shields.io/badge/DeepEval-2563EB?style=flat-square" />
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" />
</p>

---

### 📄 Research

> **AI Curriculum Alignment Using Labor-Market Analytics and NLP**<br>
> *Pournima Kamble* · IEEE ISEC 2026, Princeton University<br>
> TF-IDF and ontology-based analysis that compares labor-market skill signals with curriculum coverage to surface alignment gaps.

---

### 📈 Telemetry

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=pournima2413&theme=tokyonight" width="100%" alt="GitHub profile details" />
</p>
<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=pournima2413&theme=tokyonight" height="165" alt="GitHub stats" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=pournima2413&theme=tokyonight" height="165" alt="Top languages" />
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=pournima2413&hide_border=true&background=0B1020&ring=2563EB&fire=14B8A6&currStreakLabel=14B8A6&sideLabels=CBD5E1&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=94A3B8&stroke=1E293B" height="165" alt="GitHub streak" />
</p>

---

<details>
<summary><b>🗂️ Earlier work: data analytics & engineering</b></summary>
<br>

| Project | What it is | Stack |
|---|---|---|
| [Airflow ETL Pipeline](https://github.com/pournima2413/airflow-etl-pipeline) | Scheduled API → PostgreSQL pipeline | Airflow, Python, Docker |
| [Samsung Supply Chain Dashboard](https://github.com/pournima2413/Samsung-Supply-Chain-Dashboard) | Supply chain KPIs and demand forecasting | Power BI |
| [Apple Retail Sales Analysis](https://github.com/pournima2413/Analyzing-Large-Scale-Apple-Retail-Sales-Data-Using-SQL) | Revenue and product performance at scale | SQL |
| [Flipkart Sales Analytics](https://github.com/pournima2413/sales-analytics-flipkart-case-study) | Customer behavior and sales trends | SQL |
| [Retail Transaction Analysis](https://github.com/pournima2413/Retail_Transaction_Analysis_Using_SQL) | Basket size and category KPIs | SQL |
| [Bank Loan Excel Dashboard](https://github.com/pournima2413/Bank_Loan_Excel_Dashboard) | Loan approvals and risk distribution | Excel |

**Certifications:** IBM Intro to Data Engineering · Databricks Fundamentals · DataCamp SQL for Data Science · Udemy Business Analytics

</details>

---

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&duration=3000&pause=1000&color=94A3B8&center=true&vCenter=true&width=600&lines=%3E+agent.status()+%E2%86%92+%22ready+to+build+with+your+team%22" alt="ready to build with your team" />
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:14B8A6,50:2563EB,100:0B1020&height=120&section=footer" alt="" />
</p>
