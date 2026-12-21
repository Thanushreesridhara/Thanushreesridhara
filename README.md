# Thanushree Sridhara

M.Sc. Computer & Systems Engineering, TU Ilmenau (Germany) · Bochum

I work on the security and evaluation of AI systems: how claims about AI-enabled systems can be verified, how unauthorized actions of LLM agents can be attributed, and how to evaluate such methods honestly (frozen protocols, held-out data, ablations, reported failures). Background in RAG and information retrieval, computer vision and cloud ML systems.

**Research direction:** How can claims about AI systems, whether declared in a bill of materials or inferred from an agent trace, be verified, and where do verification signals fail?

## Research projects

**UniBOM-Verify: Checking SBOM, CBOM and AI-BOM Claims Against Device Evidence** ([code](https://github.com/Thanushreesridhara/unibom-verify)) · built for the SafeIoT Hackathon, Track 2, Dec 2026, co-authored
- Question: can the claims of an SBOM, CBOM and AI-BOM be tested against firmware evidence and against each other, statically, without executing code or loading models?
- Method: 18-class verifier with CONFIRMED / REVIEW / UNVERIFIABLE statuses; seeded synthetic benchmark, rules frozen by git tag, one held-out run.
- Result: 100 of 103 injected faults, 0 false positives, against 16 of 103 for a union of Syft+diff, picklescan and a crypto script. On real AI container images the frozen rules failed (1294 of 1304 findings on one image false); fixes are labelled post hoc.
- Limits: synthetic benchmark written by the same authors; one unblinded audit.

**Operator or Injection? Attributing Unauthorized Actions in a Two-Agent Pipeline** · built for the Apart Research Rogue AI Hackathon, Dec 2026, co-authored; report and code available after the infohazard review (repository not public)
- Question: which trace signals separate an operator-directed action from an indirect prompt injection, and how early?
- Method: sealed Triage-Executor testbed, 8 synthetic scenarios, 210 pre-specified runs, local qwen3:8b; exploratory analyses labelled.
- Result: provenance 53/53 but only as an upper bound by construction (macro F1 0.63 with 40% label noise); counterfactual masking macro F1 0.58 and fully evaded by an adaptive injection (0 of 27); pre-execution LLM monitor 0.63 macro F1 with 0-4.2% benign false positives.
- Limits: small model, scripted scenarios; results map where signals break and do not predict deployed performance.

## Engineering projects

Ordered by relevance to AI security and LLM systems.
- [Self-hosted LLM inference lab](https://github.com/Thanushreesridhara/Self-hosted_LLM_inference_lab): Ollama vs vLLM on one consumer GPU, then vLLM on k3s with Prometheus and Grafana; includes a fault-injection evaluation of a read-only operations agent. Single machine, not a production platform.
- [AI digital twin: security evaluation](https://github.com/Thanushreesridhara/AI-Digital-Twin-Security-Evaluated-Conversational-Agent): tool-using chat agent with a threat model, an evaluation harness and layered defenses against prompt injection and tool misuse. The defenses are not yet analysed and the held-out split has not been run.
- [RAG-QA-PLATFORM](https://github.com/Thanushreesridhara/RAG-QA-PLATFORM): document question answering with GPT-4o and LangChain; Docker, GitHub Actions CI/CD, AWS.
- [Multi-source RAG + text-to-SQL](https://github.com/Thanushreesridhara/multidata_rag_project): FastAPI service that routes queries to document retrieval, SQL or both; RAGAS evaluation; AWS Lambda.
- [GraphRAG](https://github.com/Thanushreesridhara/Ulimate_Retrieval-Augmented-Generation_Journey/tree/main/graphrag): PDF to Neo4j knowledge graph with hybrid vector and graph retrieval (LangChain, LangGraph).
- [Cyber-attack detection on AKS](https://github.com/Thanushreesridhara/iot-intrusion-detection-kan-mlp_Research_Project_ML): prediction service on Azure Kubernetes Service (Docker, Terraform, GitHub Actions); see the research project below.
- Cybersecurity fine-tuning project, in progress: [ontology-shaped rewards for small LLMs](https://github.com/Thanushreesridhara/llm-threat-intel-reward-shaping) (GRPO on a CTI taxonomy). No research model trained and no results yet.

Learning and experiment repositories: [temporal RAG reliability](https://github.com/Thanushreesridhara/temporal-rag-reliability) (experiment plan), [agentic AI track](https://github.com/Thanushreesridhara/agentic-ai-track), [NLP and deep learning](https://github.com/Thanushreesridhara/nlp-deep-learning-journey), [TryHackMe notes](https://github.com/Thanushreesridhara/Cybersecurity_Tryhackme).

## Earlier research and industry experience
- Master's research project: IoT cybersecurity, comparing KAN, MLP and XGBoost for 8-class attack detection on CICIoT2023, with cloud deployment ([code](https://github.com/Thanushreesridhara/iot-intrusion-detection-kan-mlp_Research_Project_ML)). XGBoost reached 0.837 macro-F1 against 0.651 for the best KAN; rare classes (brute force, web-based) were hardest, with F1 of 0.53 or less.
- Bosch Research: image classification on Audi A2D2 with PyTorch.
- Industry experience at Truemetrics and Verzeo.

## Skills
- **Languages:** Python, SQL
- **ML and LLMs:** PyTorch, TensorFlow, Hugging Face, LangChain, LlamaIndex, Qdrant
- **Security:** static analysis, software supply-chain verification, prompt-injection evaluation, TryHackMe practice
- **Infrastructure:** Docker, Kubernetes/AKS, AWS, Azure, GitHub Actions, Ollama, vLLM

## Certificates
Microsoft Azure AI-900; DeepLearning.AI courses.

## TryHackMe

[![TryHackMe](https://img.shields.io/badge/TryHackMe-SudoPrompt-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/SudoPrompt)

[![TryHackMe streak](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FThanushreesridhara%2FThanushreesridhara%2Fmain%2Fdata%2Ftryhackme-streak.json&style=for-the-badge)](https://tryhackme.com/p/SudoPrompt)

Hands-on security practice on [TryHackMe](https://tryhackme.com/p/SudoPrompt).

## Open to
Master's thesis, research positions and PhD openings in AI security and trustworthy LLM systems; applied ML / NLP roles. Open to relocating.

## Connect
[LinkedIn](https://linkedin.com/in/thanushree-sridhara) · [GitHub](https://github.com/Thanushreesridhara)
