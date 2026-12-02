<div align="center">

<img src="./header.svg" width="100%" /> <br>

<br>

[![Email](https://img.shields.io/badge/Email-plianluca6%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:plianluca6@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Luca%20Plian-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/luca-plian-577382215/)
[![GitHub](https://img.shields.io/badge/GitHub-lucaplian-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/lucaplian)

</div>

---

## About Me

M.Sc. Artificial Intelligence student at **POLITEHNICA Bucharest**.

I like AI projects that leave the notebook and do something real: an LLM that plans and executes
multi-step household tasks for a simulated robot, a RAG assistant deployed for a real client and
answering customers on a live website, and synthetic data pipelines evaluated for privacy as much
as for utility.

What draws me to AI is the problem-solving: there is rarely a single right approach, and most of the
work is handling messy, unbalanced or poorly documented data until the result can be trusted.

* 🎓 M.Sc. Artificial Intelligence, POLITEHNICA Bucharest (2026 – present)
* 🎓 B.Sc. Computer Science & Engineering, POLITEHNICA Bucharest (2022 – 2026) — GPA 8.85/10, thesis grade **10/10**

---

## Interests

* LLM Agents, Tool Calling & Task Planning
* Retrieval-Augmented Generation & Semantic Search
* Robotics Simulation & Imitation Learning
* Synthetic Data & Differential Privacy
* Explainable AI (Grad-CAM) & Medical Imaging
* NLP & Conversational AI

---

## Selected Projects

### 🤖 LLM Orchestrator for RoboCasa — Bachelor's Thesis (10/10)

[![repo](https://img.shields.io/badge/repo-LLM__ORCHESTRATOR__ROBOCASA__FINAL-181717?logo=github)](https://github.com/lucaplian/LLM_ORCHESTRATOR_ROBOCASA_FINAL)

An LLM that plans complete household routines for a simulated robot. Given a starting kitchen state
and a goal in natural language, it chains teleoperated atomic actions into a behaviour tree that
runs in RoboCasa (MuJoCo).

* 28 atomic actions recorded through teleoperation, and a symbolic `world_state` plus `action_spec`
  (preconditions / effects) so the LLM can plan against a state it cannot see
* DeepSeek planner with three output modes (tool-calling, simple text, code generation) and an
  **LLM verification loop** that rejects invalid plans and re-plans using feedback
* delta state-chaining between recordings, so actions start from states that were never recorded
* valid goal-reaching plans in all 14 tested scenarios, including randomly combined start states
* tool-calling was fastest and most stable; a targeted optimisation prompt cut redundant actions to
  **≤ 0.8 per plan**; disabling reasoning produced faulty plans in 24% of runs

---

### 🎾 AI Virtual Assistant for a Sports Club — Client Project

[![status](https://img.shields.io/badge/status-live%20in%20production-brightgreen)](https://nastase-marica.ro)
[![website](https://img.shields.io/badge/website-nastase--marica.ro-1f6feb?logo=googlechrome&logoColor=white)](https://nastase-marica.ro)
![code](https://img.shields.io/badge/code-private%20(client)-lightgrey)


A RAG chatbot built for a real sports club. It answers customer questions about pricing, courses and
directions, and checks court availability in real time through the Bookly API. I built a working
demo on my own, then pitched it to the club owner and developed it further around his needs.

* hybrid retrieval: multilingual Sentence Transformers + FAISS + BM25
* **two-stage LLM tool calling** (DeepSeek): stage one extracts intent, constraints and follow-up
  status; stage two answers from the retrieved context and filtered availability
* FastAPI backend, per-session conversation state in Redis (20-minute inactivity expiry)
* Docker Compose, Caddy reverse proxy, HTTPS via Let's Encrypt, deployed on a Linux VPS
* **~85–90% correct answers** on an evaluation set of 182 questions

---

### 🔐 DP-CTGAN Synthesiser & Dataset Quality Score

[![repo](https://img.shields.io/badge/repo-synthetiser--project-181717?logo=github)](https://github.com/lucaplian/synthetiser-project)

Synthetic tabular data with differential privacy, scored on more than "does it look real".

* DP-CTGAN from OpenDP Synthesisers, compared across privacy budgets (ε)
* **DQS** score combining utility, privacy, fidelity and diversity
* modified OpenDP internals to use the GPU more efficiently
* handled zero-inflated columns by changing activation and loss functions (sigmoid columns)

---

### 🏷️ AI Company Classification System — Veridion Challenge

[![repo](https://img.shields.io/badge/repo-Veridion__Company__Classifier__Challenge-181717?logo=github)](https://github.com/lucaplian/Veridion_Company_Classifier_Challenge)

Unsupervised labelling of thousands of companies with hundreds of insurance-taxonomy labels.

* semantic labelling with ConceptNet relationship graphs (synonyms / antonyms); compressed a 20 GB
  embeddings file down to English plus the foreign words actually present in the dataset
* data cleaning: CamelCase splitting, acronym disambiguation via cosine similarity, cross-checking
  unreliable columns against descriptions with FAISS + Sentence Transformers
* FAISS matching with contextual boosting, weighted labels (domain / modifier / core) and
  multi-phase filtering with a fallback
* replaced pairwise similarity loops with vectorised `np.einsum` + CPU parallelism, which cut
  execution time significantly

---

### 🧠 Intracranial Hemorrhage Detection

[![repo](https://img.shields.io/badge/repo-ICH--Detection--1-181717?logo=github)](https://github.com/lucaplian/Intracranial-Hemorrhage-Detection-System-1)
[![repo](https://img.shields.io/badge/repo-ICH--Detection--2-181717?logo=github)](https://github.com/lucaplian/Intracranial-Hemorrhage-Detection-System-2)

Classification of brain hemorrhages from real CT scans (DICOM) with ResNet18.

* class imbalance handled with weighting, oversampling and augmentation, compared in a dedicated study
* **Grad-CAM** to see which regions drove each prediction, both correct and incorrect
* ablation study to select the best techniques and hyperparameters

---

### 🎬 CineReserve — Microservices Cinema Booking

[![repo](https://img.shields.io/badge/repo-CineReserve-181717?logo=github)](https://github.com/lucaplian/CineReserve)

* C# / ASP.NET Core REST API split into 3 microservices (Auth, Booking, Catalogue), JWT with
  Admin / Client roles
* React + TypeScript frontend with search, pagination and CRUD
* Docker Compose & Swarm, Kong API Gateway, Prometheus + Grafana, GitHub Actions, Mailtrap emails

---

### More Projects

| Project | What it is |
| ------- | ---------- |
| [Image-and-Text-Classifier](https://github.com/lucaplian/Image-and-Text-Classifier) | Image and text classification models (Jupyter) |
| [Air-and-News-Classification-Model](https://github.com/lucaplian/Air-and-News-Classification-Model) | Second assignment for the Artificial Intelligence course |
| [Bike-and-Auto-Prediction-Model](https://github.com/lucaplian/Bike-and-Auto-Prediction-Model) | First assignment for the Machine Learning course |
| [Heuristic-based-Sokoban](https://github.com/lucaplian/Heuristic-based-Sokoban) | Heuristic search solver for Sokoban (AI course) |
| [AIMAS-SUMMER-SCHOOL](https://github.com/lucaplian/AIMAS-SUMMER-SCHOOL) | Labs from the AI-MAS Machine Learning Summer School, including neural networks from scratch |
| [PROCESS-SCHEDULER-RUST](https://github.com/lucaplian/PROCESS-SCHEDULER-RUST) | Process scheduler written in Rust |
| [GlobalWaves-Project](https://github.com/lucaplian/GlobalWaves-Project) | A Spotify clone in Java (OOP) |
| [HALITE-TEAM-PROJECT](https://github.com/lucaplian/HALITE-TEAM-PROJECT) | Team bot for Halite, Algorithm Design course |
| [Router-Dataplane](https://github.com/lucaplian/Router-Dataplane) · [HTTP-client](https://github.com/lucaplian/-HTTP-client) · [TCP-UDP-MessageApp](https://github.com/lucaplian/TCP-UDP-MessageApp) | Networking projects in C, C++ and Python |
| [Virtual-Memory-Allocator](https://github.com/lucaplian/Virtual-Memory-Allocator) · [Octave-Matrix-program-C](https://github.com/lucaplian/Octave-Matrix-program-C) | Virtual memory allocator and Octave-style matrix operations, both in C |
| [Weatherapp](https://github.com/lucaplian/Weatherapp) | Weather application in C# with .NET MAUI|
| [Manual_Thread_Pool](https://github.com/lucaplian/Manual_Thread_Pool) · [Tank-Wars](https://github.com/lucaplian/Tank-Wars) · [SmartThermo](https://github.com/lucaplian/SmartThermo) | Java concurrency, C++ graphics game, C++ smart thermostat |

---


## Education & Activities

**M.Sc. Artificial Intelligence — POLITEHNICA Bucharest** · *Oct 2026 – Present*

**B.Sc. Computer Science & Engineering — POLITEHNICA Bucharest** · *Oct 2022 – Jul 2026*
GPA 8.85/10 · Thesis: *LLM-based robot task planner in the RoboCasa simulator* (10/10)

**Machine Learning Summer School — AI-MAS Laboratory, POLITEHNICA Bucharest** · *Jul 2025*

**Volunteer — Early Skills Program** · *Jun 2025 – Sep 2025*
Taught Linux CLI basics and presented introductory AI topics to high-school students.

---

## Technical Stack

<div align="center">

| Domain     | Technologies                                                                 |
| ---------- | ---------------------------------------------------------------------------- |
| Languages  | Python, C, C++, Java, C#, TypeScript / JavaScript, SQL                       |
| AI / LLM   | RAG, LLM tool calling, AI agents, semantic search, DeepSeek API              |
| ML / DL    | PyTorch, TensorFlow / Keras, scikit-learn, Sentence Transformers, FAISS, OpenCV |
| Data       | pandas, NumPy, Matplotlib, Seaborn, SDV, OpenDP / SmartNoise                 |
| Robotics   | RoboCasa, robosuite, MuJoCo, py_trees                                        |
| Backend    | FastAPI, ASP.NET Core, Redis, PostgreSQL, REST APIs, microservices           |
| DevOps     | Docker (Compose, Swarm), Caddy, Kong, Prometheus, Grafana, GitHub Actions    |
| Tooling    | Git, Jupyter, Anaconda, Linux & macOS CLI, LaTeX                             |

</div>

**Spoken languages:** Romanian (native) · English (C1, IELTS 8.0) · French (A2, working towards B1, plan to take the DELF B1 exam in February)

---

## GitHub Analytics

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=lucaplian&theme=tokyonight" width="95%" />

<br>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=lucaplian&theme=tokyonight" width="47%" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=lucaplian&theme=tokyonight" width="47%" />

<br>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=lucaplian&theme=tokyonight" width="47%" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=lucaplian&theme=tokyonight&utcOffset=2" width="47%" />

<br>

<img src="https://streak-stats.demolab.com/?user=lucaplian&theme=tokyonight&hide_border=true" />


---


<div align="center"> <img src="./footer.svg" width="100%" /> </div>

</div>
