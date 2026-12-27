<p align="center"><a href="https://sunilmehta.si/roadmap.pdf"><img src="assets/banner.jpg" width="100%" alt="How to become a Super Intelligence Engineer: 11 stages along a sunrise, from Orientation to Career. Free PDF, free courses, one project each."></a></p>

<p align="center">
  <a href="https://sunilmehta.si/roadmap.pdf"><b>Get the PDF</b></a> ·
  <a href="https://www.instagram.com/super.intelligence.engineer/">Daily lessons on Instagram</a> ·
  <a href="https://www.youtube.com/@sunilmehta_si">YouTube</a> ·
  <a href="https://x.com/sunilmehta_si">X</a>
</p>

A free roadmap from zero to the full AI stack: chips, clusters, models, serving, agents and security. Every stage has free places to start and one project to prove you can do it.

> **First, the honest part.** Superintelligence does not exist yet. "Super Intelligence Engineer" is the name of my channel, not a job title. The jobs are real: AI infrastructure engineer, inference engineer, MLOps engineer, AI agent engineer and AI security engineer. This roadmap covers the engineering that today's most advanced AI systems run on.

## The 11 stages

| Stage | Topic | What you build |
| :---: | :--- | :--- |
| 0 | 🧭 [Orientation](#stage-0-orientation) | Draw the full stack for one AI product you use. |
| 1 | 🐧 [Foundations](#stage-1-foundations) | Run your own Python script on a Linux server over SSH, with the code in Git. |
| 2 | ☁️ [Cloud + DevOps](#stage-2-cloud--devops) | Deploy a small API on Kubernetes with a pipeline and a dashboard. |
| 3 | 📊 [ML + GPU basics](#stage-3-ml--gpu-basics) | Train a small model on a GPU and keep a record of every run. |
| 4 | 💬 [LLMs](#stage-4-llms) | Build a RAG app over your own notes, with a small eval set. |
| 5 | 🔁 [MLOps](#stage-5-mlops) | A pipeline that retrains, registers and deploys a model with no manual step. |
| 6 | ⚡ [Serving + GPU infrastructure](#stage-6-serving--gpu-infrastructure) | Serve an open model on Kubernetes. Measure tokens per second and cost. |
| 7 | 🤖 [AI agents](#stage-7-ai-agents) | Build an agent with three tools and an eval that catches its failures. |
| 8 | 🛡️ [Security for AI](#stage-8-security-for-ai) | Attack your own stage 7 agent. Then fix everything that worked. |
| 9 | 📈 [Scale, reliability and cost](#stage-9-scale-reliability-and-cost) | Write a capacity and cost plan: one million users, how many GPUs? |
| 10 | 🎯 [Career](#stage-10-career) | Publish three stage projects on GitHub, each with a short write-up. |

## How to use it

1. **Follow the stages in order.** If you already work in DevOps, review stages 1 and 2 quickly and start at stage 3.
2. **Do the project at the end of every stage.** Reading gives you the map. Projects give you the skill.
3. **Start stage 10 (career) alongside stage 2.** Don't leave it for the end.

### Track your progress

Fork this repo, then change `[ ]` to `[x]` in your copy each time you finish a project.

- [ ] Stage 0: Orientation
- [ ] Stage 1: Foundations
- [ ] Stage 2: Cloud + DevOps
- [ ] Stage 3: ML + GPU basics
- [ ] Stage 4: LLMs
- [ ] Stage 5: MLOps
- [ ] Stage 6: Serving + GPU infrastructure
- [ ] Stage 7: AI agents
- [ ] Stage 8: Security for AI
- [ ] Stage 9: Scale, reliability and cost
- [ ] Stage 10: Career

---

## Stage 0: Orientation

**What you learn**

- The AI stack in one picture
- The jobs inside it
- AI vs AGI vs superintelligence
- Training vs inference
- How chat models write answers

**Free places to start**

- [roadmap.sh · AI Engineer roadmap](https://roadmap.sh/ai-engineer)
- [Microsoft · Generative AI for Beginners (lessons 1–3)](https://github.com/microsoft/generative-ai-for-beginners)

**🛠️ Project:** Draw the full stack for one AI product you use.

**✅ Done when:** You can point at any box in your drawing, say what it does, and say what stops working without it.

## Stage 1: Foundations

**What you learn**

- Linux and the terminal
- Bash and SSH
- Git
- Python
- Networking: IP, DNS, HTTP, TLS

**Free places to start**

- [roadmap.sh · Linux roadmap](https://roadmap.sh/linux)
- [roadmap.sh · Python roadmap](https://roadmap.sh/python)

**🛠️ Project:** Run your own Python script on a Linux server over SSH, with the code in Git.

**✅ Done when:** You can delete the server, make a new one, and have the script running again from your Git repo.

## Stage 2: Cloud + DevOps

**What you learn**

- Docker and containers
- Kubernetes
- Terraform
- CI/CD and GitOps
- Monitoring and SLOs

**Free places to start**

- [roadmap.sh · DevOps roadmap](https://roadmap.sh/devops)
- [roadmap.sh · Kubernetes roadmap](https://roadmap.sh/kubernetes)
- [CKA exam topics, as a study list](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)

**🛠️ Project:** Deploy a small API on Kubernetes with a pipeline and a dashboard.

**✅ Done when:** A push to Git puts a new version live, and the dashboard shows requests, errors and response time.

**Code to read, from my GitHub**

- [kube-diagnose](https://github.com/sunilmehta-si/kube-diagnose): finds why a Kubernetes workload is broken, and shows its evidence
- [ai-devsecops-cicd](https://github.com/sunilmehta-si/ai-devsecops-cicd): a reference pipeline: scan, sign, gate, deploy

## Stage 3: ML + GPU basics

**What you learn**

- What machine learning is
- Neural networks
- Training and evaluation
- PyTorch basics
- GPUs, VRAM and CUDA

**Free places to start**

- [DataTalksClub · Machine Learning Zoomcamp](https://datatalks.club/courses/)
- [fast.ai · Practical Deep Learning (2022)](https://course.fast.ai/)

**🛠️ Project:** Train a small model on a GPU and keep a record of every run.

**✅ Done when:** You can open any old run and say which data, settings and score it had.

## Stage 4: LLMs

**What you learn**

- Tokens and the context window
- Embeddings and transformers
- Prompts and function calling
- RAG and vector databases
- Fine-tuning, quantization, evals

**Free places to start**

- [Hugging Face · LLM Course](https://huggingface.co/learn)
- [DataTalksClub · LLM Zoomcamp](https://github.com/DataTalksClub/llm-zoomcamp)

**🛠️ Project:** Build a RAG app over your own notes, with a small eval set.

**✅ Done when:** When you change the prompt, you get a score for the change, not just a feeling.

**Code to read, from my GitHub**

- [llm-semantic-cache](https://github.com/sunilmehta-si/llm-semantic-cache): a cache in front of LLM servers that also matches by meaning

## Stage 5: MLOps

**What you learn**

- Model registry
- Training and release pipelines
- Batch vs online deployment
- Monitoring and drift
- LLM gateways and cost per request

**Free places to start**

- [DataTalksClub · MLOps Zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp)
- [Made With ML](https://madewithml.com/)
- [roadmap.sh · MLOps roadmap](https://roadmap.sh/mlops)

**🛠️ Project:** A pipeline that retrains, registers and deploys a model with no manual step.

**✅ Done when:** The pipeline stops a worse model before it goes live.

**Code to read, from my GitHub**

- [kubernetes-secure-mlops-pipeline](https://github.com/sunilmehta-si/kubernetes-secure-mlops-pipeline): every model is reproducible, tested against the current one, signed, and rolled back if it gets worse

## Stage 6: Serving + GPU infrastructure

**This is the core of the roadmap.**

**What you learn**

- Time to first token, KV cache, batching
- Serving engines, KServe, Ray
- Autoscaling and routing
- GPU Operator, GPU sharing, Slurm
- Fast networks, storage, cluster bring-up

**Free places to start**

- [roadmap.sh · Inference Engineering roadmap](https://roadmap.sh/inference-engineering)
- [NVIDIA NCA-AIIO exam topics, as a checklist](https://www.nvidia.com/en-us/learn/certification/ai-infrastructure-operations-associate/)
- [Stanford CS336 · systems lectures](https://cs336.stanford.edu/)

**🛠️ Project:** Serve an open model on Kubernetes. Measure tokens per second and cost.

**✅ Done when:** You can show how time to first token and tokens per second change as more people ask at the same time.

**Code to read, from my GitHub**

- [llm-inference-platform](https://github.com/sunilmehta-si/llm-inference-platform): LLM serving on Apple Silicon, with benchmarks and Kubernetes templates
- [k8s-inference-routing-benchmark](https://github.com/sunilmehta-si/k8s-inference-routing-benchmark): compares ways to route LLM requests, no GPUs needed
- [k8s-inference-autoscaling-benchmark](https://github.com/sunilmehta-si/k8s-inference-autoscaling-benchmark): compares autoscaling signals for LLM serving, no GPUs needed
- [k8s-gpu-scheduler-benchmark](https://github.com/sunilmehta-si/k8s-gpu-scheduler-benchmark): compares Kubernetes GPU schedulers, no GPUs needed

## Stage 7: AI agents

**What you learn**

- The agent loop
- Tools and MCP
- Memory and context
- Multi-agent patterns
- Sandboxing and agent evals

**Free places to start**

- [Hugging Face · Agents Course and MCP Course](https://huggingface.co/learn)
- [Microsoft · AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners)
- [roadmap.sh · AI Agents roadmap](https://roadmap.sh/ai-agents)

**🛠️ Project:** Build an agent with three tools and an eval that catches its failures.

**✅ Done when:** Your eval includes tasks the agent fails, and you can explain each failure.

## Stage 8: Security for AI

**What you learn**

- Prompt injection and jailbreaks
- OWASP Top 10 for LLM apps and agents
- Supply chain and data poisoning
- Guardrails and least privilege
- Red teaming

**Free places to start**

- [OWASP · Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP · Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)
- [roadmap.sh · AI Red Teaming roadmap](https://roadmap.sh/ai-red-teaming)

**🛠️ Project:** Attack your own stage 7 agent. Then fix everything that worked.

**✅ Done when:** You have a list of attacks, what worked, and each fix, and the same attacks fail when you run them again.

> Only attack systems you own, or have written permission to test.

**Code to read, from my GitHub**

- [agentic-code-review-tool](https://github.com/sunilmehta-si/agentic-code-review-tool): reviews app, infrastructure and AI agent code for security problems
- [k8s-agent-identity-benchmark](https://github.com/sunilmehta-si/k8s-agent-identity-benchmark): checks if a tool still knows which user and agent a request came from

## Stage 9: Scale, reliability and cost

**What you learn**

- Capacity planning
- Cost per million tokens
- GPU cost control
- Rollouts with no downtime
- Incident response

**Free places to start**

- [Google · SRE books, free to read online](https://sre.google/books/)
- Real job posts from AI infrastructure teams
- Engineering blogs of teams that run GPU fleets

**🛠️ Project:** Write a capacity and cost plan: one million users, how many GPUs?

**✅ Done when:** Someone else can change one number in your plan, such as tokens per user, and get a new GPU count and cost.

**Code to read, from my GitHub**

- [k8s-gpu-cost-scanner](https://github.com/sunilmehta-si/k8s-gpu-cost-scanner): finds GPUs you pay for and do not use, and the cost per million tokens

## Stage 10: Career

**What you learn**

- Which certificate to take first
- A portfolio of stage projects
- How to read a real job post
- Moving from DevOps to AI infrastructure

**Free places to start**

- [CKA exam topics](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)
- [NVIDIA NCA-AIIO exam topics](https://www.nvidia.com/en-us/learn/certification/ai-infrastructure-operations-associate/)
- [roadmap.sh · Forward Deployed Engineer roadmap](https://roadmap.sh/forward-deployed-engineer)

**🛠️ Project:** Publish three stage projects on GitHub, each with a short write-up.

**✅ Done when:** A stranger can read each write-up and run the project without asking you anything.

---

## The jobs this leads to

| Job | What they do | Tools and skills | Stages |
| :--- | :--- | :--- | :--- |
| 🔁 **MLOps / ML platform engineer** | Gets models from a notebook into production, and keeps them healthy. | Python · Docker · Kubernetes · CI/CD · MLflow | 1, 2, 3, 5 |
| 🧩 **AI engineer** | Builds apps on top of models: RAG, prompts and evals. | Python · LLM APIs · vector databases · evals | 1, 4, 7 |
| ⚡ **Inference engineer** | Makes models answer fast, and cheaply. | Serving engines · batching · quantization · autoscaling | 2, 4, 6, 9 |
| 🖥️ **AI infrastructure engineer** | Builds and runs the GPU clusters that everything else sits on. | Linux · Kubernetes · Slurm · GPU Operator · fast networks | 1, 2, 6, 9 |
| 🏭 **Data center roles** | The hardware side: racks, cabling, power, cooling and bring-up. | Cabling and optics · power · cooling · burn-in tests | 6 |
| 🤖 **AI agent engineer** | Builds agents that use tools to finish whole tasks. | Tool calling · MCP · memory · evals · guardrails | 4, 7, 8 |
| 💼 **Forward deployed engineer** | Builds AI solutions on site, side by side with the customer. | Full-stack · LLMs and agents · cloud · people skills | 1, 2, 4, 7, 10 |
| 🛡️ **AI security engineer** | Attacks AI systems first, then defends them. | Prompt injection · agent attacks · OWASP · red teaming | 1, 4, 7, 8 |

Job titles and tools come from public job posts and public roadmaps read in December 2026. Titles differ between companies.

## Help improve it

Found a dead link, a mistake, or a better free course? Open an issue or a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md).

If this roadmap helps you, a ⭐ helps other people find it.

## About

Made by [Sunil Mehta](https://sunilmehta.si), a DevOps and MLOps engineer with 10+ years of running production systems.

Links were checked in December 2026. The courses belong to their authors. Certification exams cost money, but their topic lists are free to read and make good study guides.

Roadmap text and banner: [CC BY 4.0](LICENSE). Share it and adapt it, with credit.
