<!-- Banner -->
<div align="center">

# Athos Roque

### Engenheiro de Dados & Automação · ML · BI · Python

*Machine Learning, LLMs e Business Intelligence*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-athosroque-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/athosroque/)
[![GitHub](https://img.shields.io/badge/GitHub-athosroque-181717?style=flat&logo=github&logoColor=white)](https://github.com/athosroque)
[![Location](https://img.shields.io/badge/📍-Brasília,_DF-009C3B?style=flat)](#)

</div>

---

## 🧠 Sobre mim

Atualmente resido em Brasília-DF, tenho 28 anos, sou formado em redes de computadores, com pós graduações na áreas de: arquitetura, projetos em cloud e ciência de dados além de especializações modulares em python, Business Intelligence (BI) e Inteligência Artificial (IA), transformo dados brutos em insights estratégicos preditivos para automatizar a análise e agilizar decisões.

---

## 🛠️ Stack Tecnológica

**Linguagens & Frameworks**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat&logo=vuedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat&logo=astro&logoColor=white)

**Dados & ML**

![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-003366?style=flat&logoColor=white)
![Unity Catalog](https://img.shields.io/badge/Unity_Catalog-FF3621?style=flat&logo=databricks&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat&logo=postgresql&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=matplotlib&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-9DCFE0?style=flat-square&logo=seaborn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)

**IA & Orquestração de LLMs**

![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white)
![LangChain](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=chainlink&logoColor=white)
![LiteLLM](https://img.shields.io/badge/LiteLLM-0A0A0A?style=flat)
![Dify](https://img.shields.io/badge/Dify-1C64F2?style=flat)
![LangSmith](https://img.shields.io/badge/LangSmith-FFFFFF?style=flat&logo=langchain&logoColor=black)
![Langfuse](https://img.shields.io/badge/Langfuse-000000?style=flat)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white)

**Infraestrutura & DevOps**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat&logo=proxmox&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white)

**Plataformas & APIs**

![Genesys Cloud](https://img.shields.io/badge/Genesys_Cloud-FF4F1F?style=flat&logo=genesys&logoColor=white)
![Zulip](https://img.shields.io/badge/Zulip-52C27D?style=flat&logo=zulip&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-6DB33F?style=flat)
![OAuth2](https://img.shields.io/badge/OAuth2-EB5424?style=flat&logo=auth0&logoColor=white)

---

## 🚀 Projetos em Destaque

### 🛡️ [Central de Chamados ChatOps — Sustentação & Forense Telecom](https://github.com/athosroque/central-chamados-chatops)
> Plataforma orientada a eventos para triagem N2/N3, perícia multicanal Genesys Cloud, auditoria de SLA contratual e RAG/IA 100% local (Zero Egress), operando na sustentação da **Claro Empresas**.

Transforma o **Zulip 12.3 self-hosted** em um cockpit operacional completo sustentado por 3 micro-serviços Python 3.12 (`cc-ingestao`, `cc-agente`, `cc-detector`), **PostgreSQL 17 + `pgvector` (HNSW)** com segregação Cold/Hot Data (`TOAST LZ4`), barramento interno `LISTEN/NOTIFY`, **Drawer UI** embutido via micro-servidor HTTP nativo e **Ollama local** em CPU (`qwen2.5:3b-instruct` + `nomic-embed-text`). Automatiza a ingestão em tempo real via SSE/REST, detecta ramais WebRTC duplicados, aponta divergências periciais entre matrícula do chamado e operador real da interação, reconstrói a linha do tempo de desconexões (SIP/Q.850, Voz, WhatsApp, WebChat e Callback) e audita SLA duplo (Meta Média vs. Prazo Máximo com pausas contratuais).

A arquitetura adota o princípio **Python-First Fast-Path (`< 0,5s`, zero LLM)**: diagnósticos determinísticos, perícia de telecom, 5 portões de *Reset Safety* (protegendo supervisores de resets acidentais) e detecção de incidentes rodam em Python puro, substituindo *tool-calling* ReAct lento em CPU por inferência local em turno único somente onde síntese semântica e RAG multi-fonte agregam valor — incluindo o fluxo `@aprender`, que converte feedback humano em artigos de KB, embeddings e datasets **DPO/SFT**.

Segurança Zero Trust e engenharia de produção de ponta a ponta: **Zero Ingress** (Cloudflare Tunnel), **Zero Egress** (Squid Allowlist + `trust_env=False` no Ollama), redação LGPD/PII pré-LLM, contêineres non-root `read-only` (UID `10001`), **22 ADRs**, **15 tabelas / 3 views / 17 migrações SQL** (com scripts explícitos de rollback), **81.551 linhas Python** e **900 testes automatizados** executados 100% offline (`--network none --read-only`).

📖 [Arquitetura](https://github.com/athosroque/central-chamados-chatops/blob/main/docs/ARQUITETURA.md) · [Engenharia & Lógica](https://github.com/athosroque/central-chamados-chatops/blob/main/docs/ENGENHARIA_E_LOGICA.md) · [Segurança & LGPD](https://github.com/athosroque/central-chamados-chatops/blob/main/docs/SEGURANCA_E_PRIVACIDADE.md) · [22 ADRs](https://github.com/athosroque/central-chamados-chatops/blob/main/docs/adr/README.md)

![Python](https://img.shields.io/badge/Python_3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_17_+_pgvector-316192?style=flat-square&logo=postgresql&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama_Local_AI-000000?style=flat-square&logo=ollama&logoColor=white)
![Zulip](https://img.shields.io/badge/Zulip_ChatOps-52C27D?style=flat-square&logo=zulip&logoColor=white)
![Genesys Cloud](https://img.shields.io/badge/Genesys_Cloud_API-FF4F1F?style=flat-square&logo=genesys&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Hardened-2496ED?style=flat-square&logo=docker&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare_Tunnel-F38020?style=flat-square&logo=cloudflare&logoColor=white)

---

### 📋 [Scraper CEBRASPE](https://github.com/athosroque/scraper-cebraspe)
> Liga cada item de um edital de concurso às questões que a banca realmente cobrou, e mede quanto de uma prova cada assunto representa.

Pipeline batch de ponta a ponta que coleta editais, provas e gabaritos do CEBRASPE, extrai o conteúdo programático com LLM sob revisão humana e organiza tudo numa **árvore mestre de assuntos** — 44 matérias, 699 assuntos e 2.048 subassuntos, um conceito por nó. Item de edital e questão apontam para a árvore numa relação N:N, e é dessa ligação que saem as estatísticas de incidência, calculadas em dois níveis (prova → concurso) para que um caderno compartilhado entre cargos não conte duas vezes.

A separação de responsabilidades é a decisão central: o modelo de linguagem só entra onde o julgamento é inevitável — ler a lista de conteúdos de um edital, sugerir onde uma questão se encaixa — e **sempre sob portão humano**. Ler a prova, separar as questões, casar o gabarito e calcular a incidência é determinístico, por regra. Resultado: **3.410 questões classificadas com US$ 0,39 de inferência acumulada**.

Governança e documentação são parte do produto: **45 ADRs** com contexto, alternativas descartadas e consequências; **97 páginas** de documentação, com as páginas técnicas **geradas do próprio código** e um teste que recusa o commit se divergirem; **1.906 testes** agrupados por etapa do pipeline; orquestração em **Dagster** com *asset checks*; e um invariante de regressão que bloqueia qualquer carga que altere o piloto já aprovado.

📖 [Documentação completa](https://athosroque.github.io/scraper-cebraspe/) · [Visão executiva em PDF](https://athosroque.github.io/scraper-cebraspe/executivo/scraper-cebraspe-executivo.pdf)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Dagster](https://img.shields.io/badge/Dagster-4F43DD?style=flat-square&logo=dagster&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![Langfuse](https://img.shields.io/badge/Langfuse-000000?style=flat-square)
![MkDocs](https://img.shields.io/badge/MkDocs_Material-526CFE?style=flat-square&logo=materialformkdocs&logoColor=white)

---

### 🧠 [Study RAG Agent](https://github.com/athosroque/study-rag-agent)
> Plataforma autônoma de curadoria de conhecimento com Agentes, Bancos Vetoriais e Repetição Espaçada.

Ecossistema inteligente de RAG focado em combater o inchaço de dados. Utiliza orquestração complexa com **LangGraph** (pipeline cíclico de 8 estágios) para atuar como um curador autônomo, processando aulas via LLMs e construindo uma ontologia estritamente não-redundante. Possui armazenamento híbrido no PostgreSQL combinando busca semântica (`pgvector`), estrutura flexível (`JSONB`) e integridade relacional. Além disso, conta com um algoritmo de recomendação de estudos baseado na Curva de Ebbinghaus e rastreabilidade MLOps via Langfuse e LangSmith.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![LangChain](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=chainlink&logoColor=white)
![LiteLLM](https://img.shields.io/badge/LiteLLM-0A0A0A?style=flat-square)
![LangSmith](https://img.shields.io/badge/LangSmith-FFFFFF?style=flat-square&logo=langchain&logoColor=black)
![Langfuse](https://img.shields.io/badge/Langfuse-000000?style=flat-square)

---

### ⚡️ [Genesys Manager API](https://github.com/athosroque/genesys-manager-api)
> Dashboard moderno para gerenciamento em massa de usuários, filas e papéis no Genesys Cloud.

Uma aplicação full-stack construída com **FastAPI + Vue 3 + Docker**, projetada para substituir operações manuais propensas a erros por uma interface intuitiva e segura. Suporta migração em massa de usuários entre divisões, papéis e grupos com um único clique.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Vue3](https://img.shields.io/badge/Vue3-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Genesys Cloud API](https://img.shields.io/badge/Genesys_Cloud_API-FF4F1F?style=flat-square&logo=genesys&logoColor=white)
![OAuth2](https://img.shields.io/badge/OAuth2-EB5424?style=flat-square&logo=auth0&logoColor=white)

---

### 🤖 [Pipeline de agentes Dify](https://github.com/athosroque/hub-seo)
> DAG fixo de agentes LLM para gerar conteúdo SEO — da descoberta ao publish, com gate humano.

Workflow Dify (`mode: workflow`) orquestra **descoberta → especificação → loop redator↔revisor (3 rodadas) → dual-write → gate → Cloudflare Pages**. Modelos via **llm-gateway** (aliases `strong`/`mid`), filesystem sandbox (`sites-fs`) e publish só após APPROVE. Demo ao vivo: [hub.projetoathos.com.br](https://hub.projetoathos.com.br/).

![Dify](https://img.shields.io/badge/Dify-1C64F2?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LiteLLM](https://img.shields.io/badge/LiteLLM-0A0A0A?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white)

---

### 🛒 [Análise de Vendas E-commerce](https://github.com/athosroque/Analise-de-Vendas-E-commerce)
> Análise exploratória de dados (EDA) aprofundada para identificar padrões de comportamento do consumidor, sazonalidade e oportunidades de expansão logística.

Extração de insights estratégicos a partir de dados brutos para transformar o histórico de vendas em diretrizes acionáveis para gestão de estoque e campanhas de marketing direcionadas na região Sudeste.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=matplotlib&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-9DCFE0?style=flat-square&logo=seaborn&logoColor=white)

---

### 🔥 [Databricks ML Pipeline — Telco Churn](https://github.com/athosroque/Databricks_churn)
> Pipeline completo de ML para predição de churn em telecom — do dado bruto até a inferência em batch.

Arquitetura medalhão **Bronze → Prata → Ouro** com Delta Lake, feature engineering distribuído com Spark ML Pipeline e rastreio de experimentos com MLflow. Três modelos treinados e comparados; o campeão (LR) atinge **AUC 0.82** e é registrado no Unity Catalog Model Registry. Pipeline termina com batch inference gerando **score de risco por cliente** (ALTO / MÉDIO / BAIXO).

![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-003366?style=flat-square&logoColor=white)
![Unity Catalog](https://img.shields.io/badge/Unity_Catalog-FF3621?style=flat-square&logo=databricks&logoColor=white)

---

### 📈 [Curvas de Avaliação de Classificadores](https://github.com/athosroque/evaluation-classifiers)
> Biblioteca didática para **avaliar em vez de classificar** — quatro curvas que medem um modelo binário ao longo de todos os limiares, no espírito do Cap. 8 de *Data Science for Business*.

Implementa **ROC/AUC**, **curva de lucro**, **resposta cumulativa** e **lift**, todas sobre `(y_true, y_scores)` genéricos. Aplicada aos scores reais do modelo GBT de churn do projeto [`Databricks_churn`](https://github.com/athosroque/Databricks_churn): **AUC 0,826** e corte ótimo no top 31% da base (**R$11.270** de lucro esperado sob matriz de custo-benefício explícita). Mostra como traduzir qualidade de ranqueamento em decisão de negócio — "quantos clientes acionar".

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=matplotlib&logoColor=white)

---

## 📊 Estatísticas do GitHub

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=athosroque&layout=compact&theme=default&hide_border=true&langs_count=8&locale=pt-br" alt="Linguagens mais usadas" />
</p>

---

## 📫 Contato

- 💼 [LinkedIn](https://www.linkedin.com/in/athosroque/)
- 📍 Brasília, DF — Brasil

---
