<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Md Fazlay Rabbi Nabid, AI Engineer" src="assets/banner-light.svg" width="100%">
</picture>

<p align="left">
  <img src="https://img.shields.io/badge/Open_to-AI_%2F_ML_Engineer_roles-1F6FEB?style=flat-square" alt="Open to AI / ML Engineer roles">
  <img src="https://img.shields.io/badge/Location-Ontario%2C_Canada-0A1628?style=flat-square" alt="Location: Ontario, Canada">
</p>

## About

I'm an AI engineer who builds practical, tested systems around language models: retrieval
pipelines, LLM applications and the evaluation needed to trust them. My background combines
a Master's in Computational Sciences from Laurentian University with hands-on software
engineering experience, so I care as much about clean APIs, tests and reproducibility as
about model quality.

Right now I'm building **Ontario Rights Assistant**, a retrieval-augmented assistant that
answers newcomers' questions about Ontario employment and tenancy law, cites the exact
sections it relies on, and ships with an evaluation suite that measures how good its
answers are.

**Focus areas:** retrieval-augmented generation · LLM evaluation · NLP · applied machine learning

## Education

| Degree | Institution |
|---|---|
| **Master's, Computational Sciences** | Laurentian University, Ontario, Canada |
| **Bachelor's, Computer Science** | North South University, Dhaka, Bangladesh |

## Experience

| Role | Organization |
|---|---|
| **Software Engineer** | S Cubed |
| **Trainee** | Supernova Tech |

## Featured projects

### Ontario Rights Assistant &nbsp;<sub>in active development</sub>
A question-answering assistant for newcomers to Ontario, grounded in the *Employment
Standards Act, 2000* and the *Residential Tenancies Act, 2006*.

- **Objective:** give plain-language answers that cite the exact law sections, and decline
  when the law text doesn't cover a question.
- **Built so far:** section-aware chunking, a BM25 retriever written from scratch, retrieval
  metrics (recall@k, hit@k, MRR) scored per law section, 17 unit tests and CI.
- **Next:** hybrid search (BM25 + embeddings), answer generation with source citations, a
  labelled test set with LLM-graded answer quality, and a FastAPI + web interface.

`Python` `RAG` `BM25` `Information Retrieval` `LLM Evaluation` `pytest` `GitHub Actions`

[Repository](https://github.com/Nabid-Rabbi/ontario-rights-assistant) · [Roadmap](https://github.com/Nabid-Rabbi/ontario-rights-assistant/blob/main/docs/ROADMAP.md)

### Expense Tracker
A personal finance tool with a REST API, a browser interface and a command-line client that
share one data store.

- **Objective:** record, filter, summarize and export expenses from either the browser or the terminal.
- **Highlights:** FastAPI endpoints with auto-generated OpenAPI docs, category and month
  filters, per-category summaries, CSV export, input validation, and a unit-test suite
  covering the core logic and a full CLI round trip.

`Python` `FastAPI` `REST API` `unittest`

[Repository](https://github.com/Nabid-Rabbi/Expense-tracker)

### Voice Assistant
A voice-controlled desktop assistant that listens for spoken commands and responds with speech.

- **Objective:** hands-free access to everyday tasks.
- **Highlights:** speech-to-text with the SpeechRecognition library, text-to-speech with
  pyttsx3, Wikipedia summaries, YouTube playback and web search by voice.

`Python` `Speech Recognition` `Text-to-Speech`

[Repository](https://github.com/Nabid-Rabbi/ALEXA)

## Technical skills

**Programming**<br>
<img src="https://img.shields.io/badge/Python-0A1628?style=flat-square&logo=python&logoColor=4DA3FF" alt="Python">
<img src="https://img.shields.io/badge/SQL-0A1628?style=flat-square" alt="SQL">
<img src="https://img.shields.io/badge/JavaScript-0A1628?style=flat-square&logo=javascript&logoColor=4DA3FF" alt="JavaScript">

**Artificial intelligence**<br>
<img src="https://img.shields.io/badge/Machine_Learning-0A1628?style=flat-square" alt="Machine Learning">
<img src="https://img.shields.io/badge/Deep_Learning-0A1628?style=flat-square" alt="Deep Learning">
<img src="https://img.shields.io/badge/NLP-0A1628?style=flat-square" alt="NLP">
<img src="https://img.shields.io/badge/Computer_Vision-0A1628?style=flat-square" alt="Computer Vision">
<img src="https://img.shields.io/badge/Generative_AI-0A1628?style=flat-square" alt="Generative AI">

**LLM development**<br>
<img src="https://img.shields.io/badge/RAG-1F6FEB?style=flat-square" alt="RAG">
<img src="https://img.shields.io/badge/Prompt_Engineering-1F6FEB?style=flat-square" alt="Prompt Engineering">
<img src="https://img.shields.io/badge/Vector_Databases-1F6FEB?style=flat-square" alt="Vector Databases">
<img src="https://img.shields.io/badge/AI_Agents-1F6FEB?style=flat-square" alt="AI Agents">
<img src="https://img.shields.io/badge/LangChain-1F6FEB?style=flat-square&logo=langchain&logoColor=white" alt="LangChain">
<img src="https://img.shields.io/badge/Hugging_Face-1F6FEB?style=flat-square&logo=huggingface&logoColor=white" alt="Hugging Face">

**ML frameworks**<br>
<img src="https://img.shields.io/badge/PyTorch-0A1628?style=flat-square&logo=pytorch&logoColor=4DA3FF" alt="PyTorch">
<img src="https://img.shields.io/badge/TensorFlow-0A1628?style=flat-square&logo=tensorflow&logoColor=4DA3FF" alt="TensorFlow">
<img src="https://img.shields.io/badge/scikit--learn-0A1628?style=flat-square&logo=scikitlearn&logoColor=4DA3FF" alt="scikit-learn">

**Data analytics**<br>
<img src="https://img.shields.io/badge/Pandas-0A1628?style=flat-square&logo=pandas&logoColor=4DA3FF" alt="Pandas">
<img src="https://img.shields.io/badge/NumPy-0A1628?style=flat-square&logo=numpy&logoColor=4DA3FF" alt="NumPy">
<img src="https://img.shields.io/badge/Matplotlib-0A1628?style=flat-square" alt="Matplotlib">
<img src="https://img.shields.io/badge/Seaborn-0A1628?style=flat-square" alt="Seaborn">
<img src="https://img.shields.io/badge/Power_BI-0A1628?style=flat-square" alt="Power BI">

**Backend and deployment**<br>
<img src="https://img.shields.io/badge/FastAPI-0A1628?style=flat-square&logo=fastapi&logoColor=4DA3FF" alt="FastAPI">
<img src="https://img.shields.io/badge/Flask-0A1628?style=flat-square&logo=flask&logoColor=4DA3FF" alt="Flask">
<img src="https://img.shields.io/badge/REST_APIs-0A1628?style=flat-square" alt="REST APIs">
<img src="https://img.shields.io/badge/Docker-0A1628?style=flat-square&logo=docker&logoColor=4DA3FF" alt="Docker">
<img src="https://img.shields.io/badge/Cloud_Computing-0A1628?style=flat-square" alt="Cloud Computing">

**Developer tools**<br>
<img src="https://img.shields.io/badge/Git-0A1628?style=flat-square&logo=git&logoColor=4DA3FF" alt="Git">
<img src="https://img.shields.io/badge/GitHub-0A1628?style=flat-square&logo=github&logoColor=4DA3FF" alt="GitHub">
<img src="https://img.shields.io/badge/Jupyter-0A1628?style=flat-square&logo=jupyter&logoColor=4DA3FF" alt="Jupyter">
<img src="https://img.shields.io/badge/VS_Code-0A1628?style=flat-square" alt="VS Code">

## GitHub activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Nabid-Rabbi&show_icons=true&include_all_commits=true&hide_border=true&bg_color=0D1117&title_color=4DA3FF&icon_color=4DA3FF&text_color=C9D1D9&ring_color=2F81F7">
  <img alt="GitHub stats" height="165" src="https://github-readme-stats.vercel.app/api?username=Nabid-Rabbi&show_icons=true&include_all_commits=true&hide_border=true&bg_color=FFFFFF&title_color=1F6FEB&icon_color=1F6FEB&text_color=24292F&ring_color=1F6FEB">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Nabid-Rabbi&layout=compact&hide=html,css&hide_border=true&bg_color=0D1117&title_color=4DA3FF&text_color=C9D1D9">
  <img alt="Most used languages" height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Nabid-Rabbi&layout=compact&hide=html,css&hide_border=true&bg_color=FFFFFF&title_color=1F6FEB&text_color=24292F">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=Nabid-Rabbi&hide_border=true&bg_color=0D1117&color=C9D1D9&title_color=4DA3FF&line=2F81F7&point=4DA3FF&area=true&area_color=2F81F7">
  <img alt="Contribution activity" width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=Nabid-Rabbi&hide_border=true&bg_color=FFFFFF&color=24292F&title_color=1F6FEB&line=1F6FEB&point=0A1628&area=true&area_color=1F6FEB">
</picture>

## Contact

<a href="https://github.com/Nabid-Rabbi"><img src="https://img.shields.io/badge/GitHub-Nabid--Rabbi-0A1628?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
<!-- Add once provided:
<a href="LINKEDIN_URL"><img src="https://img.shields.io/badge/LinkedIn-Connect-1F6FEB?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:EMAIL"><img src="https://img.shields.io/badge/Email-Contact-0A1628?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
<a href="PORTFOLIO_URL"><img src="https://img.shields.io/badge/Portfolio-Visit-1F6FEB?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
-->
