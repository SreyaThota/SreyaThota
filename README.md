<div align="center">

# Sreya Thota

**AI/ML Engineer · RAG, LLM agents, computer vision · Python**

AI/ML Engineering Intern at **Mindverse** · M.Sc. Artificial Intelligence, BTU Cottbus-Senftenberg

[![LinkedIn](https://img.shields.io/badge/LinkedIn-sreyathota5-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sreyathota5/)
[![Email](https://img.shields.io/badge/Email-sreyathota.5@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:sreyathota.5@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-website-7C3AED?style=flat-square&logo=googlechrome&logoColor=white)](https://sreya-thota.sreyathota.workers.dev)

</div>

| | |
|---|---|
| **Looking for** | Working student (Werkstudent) or internship in AI/ML, LLM engineering, Python or automation |
| **Available** | From January 2027 · 20 h/week during the semester, full-time in semester breaks |
| **Location** | Based in Berlin · open to remote, hybrid, or relocating anywhere in Germany |
| **Graduation** | M.Sc. Artificial Intelligence, expected April 2028 |
| **Work eligibility** | Student visa: up to 140 full or 280 half working days per year (Werkstudent / internship) |
| **Languages** | English (fluent) · German: actively learning, beginner level (A1), working towards B1 |
| **Experience** | ~2 years industry ML at Nav Tech Electronics + current RAG work at Mindverse |

---

## Featured projects

| Project | What it does | Stack | Result |
|---|---|---|---|
| **[Pipeline Medic](https://github.com/SreyaThota/pipeline-medic)**<br>LLM agent | Diagnoses failed CI/CD runs from real GitHub Actions logs and proposes a fix action that a human approves | LangGraph · MCP · RAG · FastAPI · Ollama | Recall@1 **0.413 vs 0.217** baseline on real open-source CI logs |
| **[Campus Knowledge Assistant](https://github.com/SreyaThota/campus-knowledge-assistant)**<br>RAG | Answers questions on university regulations with page citations; a PyTorch gate refuses off-topic questions before the LLM is called | FastAPI · ChromaDB · PyTorch · Streamlit | Gate benchmarked against 4 baselines on 5,500 held-out queries · 37 tests |
| **[TactileSense AI](https://github.com/SreyaThota/tactile-sense-ai)**<br>Computer vision | Classifies real GelSight Mini tactile-sensor images (153,600 frames) | OpenCV · PyTorch CNN · HOG + SVM | **17%** from one touch (chance 10%), **32–36%** from 32 touches; split by physical object |
| **[Website Accessibility Auditor](https://github.com/SreyaThota/ai-website-accessibility-auditor)**<br>Automation | Rule-based audit of web pages against WCAG 2.1 AA: DOM rules, colour contrast, touch-target size (optional vision model for alt text) | Playwright · FastAPI · Streamlit | 42 tests · CI · Docker |
| **[ExecContract](https://github.com/SreyaThota/execcontract)**<br>C++ / Linux | Checks that a service launcher starts a process with the right file descriptors, umask and limits | C++17 · GoogleTest · pytest | 200 tests · ASan/UBSan · CI |
| **[NoCap](https://github.com/SreyaThota/nocap)**<br>E-invoices | Validates German e-invoices (XRechnung, ZUGFeRD) against the official KoSIT rules and explains errors in plain German or English | Python · Docker · KoSIT validator | In development: terminal check works; explanations tested with a fake model only |
| **[ClauseLens](https://github.com/SreyaThota/clauselens)**<br>Contract extraction | Extracts 8 commercial terms from supplier contracts, checks each against its source page, and flags uncertain extractions for human review | FastAPI · Next.js · TypeScript · RapidFuzz | 86.8% accuracy and 100% grounding on 18 synthetic contracts (144 fields) |

<details>
<summary><b>More projects</b></summary>
<br>

| Project | Type | Summary |
|---|---|---|
| [Alzheimer's MRI classification](https://github.com/SreyaThota/alzheimers-mri-detection) | Deep learning | CNN for four dementia stages from brain MRI, rebuilt with held-out evaluation and Grad-CAM |
| [Breadcrumb](https://github.com/SreyaThota/breadcrumb) | Desktop tool | Local-first Windows app that shows where you left off in your work |
| [HydraBuddy](https://github.com/SreyaThota/HydraBuddy) | Desktop tool | Offline Windows break reminder (water, eyes, movement) in Python/Tkinter |
| [ABS AI](https://github.com/SreyaThota/ABS) | Hackathon · Top 5 | Lecture notes to summaries, quizzes and career insights. My part: CI/CD and Google Cloud deployment |
| [ArchCipher](https://github.com/SreyaThota/archcipher) | Hackathon | Coding agent on local LLMs for a compiler task. My part: compiler v2 pipeline |
| [HeatMap.Wohnen](https://github.com/SreyaThota/heatmap-wohnen) | Hackathon | Heat-stress score per apartment for property managers. My part: idea, UI and demo |
| [Ora](https://github.com/SreyaThota/ora-ai-calls) | Hackathon prototype | Front-end demo of an AI phone system with human handoff |
| [Job Genie AI](https://github.com/SreyaThota/job-seeker-buddy-90) | Web app | Scores jobs against a resume and drafts tailored applications |
| [Conversational AI course work](https://github.com/SreyaThota/cai-squadron-lecun) | M.Sc. course | Attention and KV-cache, DPO/SimPO, HNSW vector search implemented from scratch |

</details>

---

## Experience

**Mindverse, Berlin** · AI/ML Engineering Intern · Present
- RAG over company documents: OCR, embeddings, Pinecone vector search, token budgeting, Langfuse tracing

**Nav Tech Electronics, Hyderabad** · Associate Engineer – Software (Jul 2024 – Nov 2025) · ML Engineer Intern (Jan – Jun 2024)
- Fine-tuned **Flan-T5** to turn requirements into ECU test cases; grew training data from 650 to ~100K examples; **~30% less** manual test writing
- Trained a **50-class YOLOv8** detector for dashboard icons (mAP@0.5 0.453)
- Built Bitbucket/Jenkins CI/CD (**40% faster** deployments), Jira automation and a PDF-to-CSV data tool

---

## Skills

| | |
|---|---|
| **ML & LLMs** | PyTorch · TensorFlow · scikit-learn · Hugging Face · OpenCV · YOLOv8 |
| **RAG & agents** | LangGraph · MCP · ChromaDB · Pinecone · Langfuse · Ollama · retrieval evaluation (Recall@k, MRR) |
| **Backend & tools** | Python · FastAPI · Flask · Streamlit · SQL · pandas · Java · C++ |
| **Engineering** | Docker · GitHub Actions · Jenkins · pytest · Git · Linux |

**How I work:** I compare every change against a simple baseline, and I report negative results in the README instead of hiding them.
