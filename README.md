# Artificial Intelligence: Foundations to Generative AI

A hands-on, progressively structured learning repository covering classical artificial intelligence, mathematics, data science, machine learning, deep learning, reinforcement learning, natural language processing, generative AI, AI engineering, and AI systems research.

The goal is to understand the algorithms, mathematics, implementation details, and computing infrastructure behind intelligent systems, not merely to use pre-trained models or APIs. Selected algorithms will be implemented from scratch, tested, benchmarked, and compared with established libraries.

## Learning objectives

- Build a strong mathematical, statistical, and computational foundation.
- Understand classical search, reasoning, knowledge representation, and planning.
- Collect, clean, explore, analyze, visualize, and interpret real-world data.
- Implement and evaluate learning algorithms, neural networks, and generative models.
- Understand tokenization, attention, transformer architecture, LLM training, and inference.
- Develop RAG applications, tool-using agents, and multimodal systems.
- Deploy, operate, secure, and optimize AI systems.
- Apply AI to telecommunications, software testing, network performance, and research.

## Development environment

| Area | Tools |
| --- | --- |
| Operating system | Linux Mint |
| Primary language | Python 3 |
| Supplementary languages | C, C++, Bash, SQL, R; Go for engineering exercises |
| Editors | Vim, Emacs, VS Code |
| Environment management | venv, pip, optional Conda/uv |
| Scientific computing | NumPy, SciPy, SymPy, pandas, Polars |
| Notebooks and visualization | JupyterLab, Matplotlib, Seaborn, Plotly |
| Statistics and ML | statsmodels, scikit-learn, XGBoost, LightGBM |
| Deep learning | PyTorch, TensorFlow/Keras, JAX (extension) |
| NLP and LLMs | NLTK, spaCy, Hugging Face, SentenceTransformers, llama.cpp |
| Databases | SQLite, PostgreSQL, DuckDB; selected vector databases |
| Engineering | Git, GitHub, pytest, Docker/Podman, Kubernetes, MLflow |
| Performance | GCC/G++, GDB, perf, Valgrind, profiling tools; CUDA when supported |

### Initial setup on Linux Mint

```bash
sudo apt update
sudo apt install -y git python3 python3-pip python3-venv build-essential gdb

git --version
python3 --version

git config --global user.name "Ramakrishna Kommineni"
git config --global user.email "93928324+imramakrishnak@users.noreply.github.com"

mkdir -p ~/workspace/learning
cd ~/workspace/learning
git clone https://github.com/imramakrishnak/artificial-intelligence.git
cd artificial-intelligence

python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install numpy scipy sympy pandas matplotlib seaborn jupyterlab pytest
```

Install later-phase dependencies only when needed. Use CPU-based exercises first; configure GPU-specific packages according to the hardware and compatible driver versions. Do not commit virtual environments, credentials, private data, large checkpoints, or generated caches.

## Curriculum and progress tracker

All checkboxes are initially unchecked; mark a topic complete only after studying it, implementing relevant exercises, and validating the results. The phases are ordered by prerequisites, with mathematics and programming revisited throughout.

### 00 — Linux, programming, and computer science

- [ ] Linux terminal, filesystem, permissions, processes, shell scripting, package management, virtual environments, Git and GitHub.
- [ ] Python syntax, collections, functions, modules, OOP, exceptions, iterators, generators, decorators, type hints, dataclasses, files, logging and testing.
- [ ] Data structures: arrays, lists, stacks, queues, heaps, hash tables, sets, trees, tries, graphs and priority queues.
- [ ] Algorithms: recursion, sorting, searching, greedy methods, divide and conquer, dynamic programming, backtracking, complexity and asymptotic notation.
- [ ] Numerical computing, vectorization, floating-point precision, reproducibility, random seeds, memory layout, profiling and debugging.
- [ ] SQL and database foundations; basic HTTP, REST, JSON, backend services and API design.
- [ ] R fundamentals, C/C++ and Go interoperability or supplementary implementations where valuable.

### 01 — Mathematics for AI

- [ ] Arithmetic, fractions, ratios, percentages, roots, exponents, logarithms, equations, functions, graphs and trigonometry.
- [ ] Discrete mathematics: sets, relations, logic, proof, induction, counting, combinatorics and graph theory.
- [ ] Linear algebra: scalars, vectors, matrices, tensors, dot products, matrix multiplication, rank, inverses, determinant, systems of equations, basis, projections, orthogonality, norms and distances.
- [ ] Eigenvalues/eigenvectors, matrix decompositions (LU, QR, SVD), covariance matrices, numerical linear algebra.
- [ ] Mathematical analysis: limits, continuity, sequences, series, differentiation, integration, Taylor approximations.
- [ ] Multivariable calculus: partial derivatives, chain rule, gradient, Jacobian, Hessian and automatic differentiation.
- [ ] Optimization: unconstrained/constrained optimization, convexity, Lagrange multipliers, duality, gradient methods, stochastic optimization.
- [ ] Information theory: entropy, cross-entropy, KL divergence, mutual information and compression.

### 02 — Classical artificial intelligence

- [ ] AI history, symbolic vs statistical AI, AI vs AGI, agent types, rationality, PEAS, environments and problem formulation.
- [ ] State spaces, transition models, goal tests, path costs, graph and tree search.
- [ ] BFS, DFS, uniform-cost search, depth-limited and iterative deepening search, bidirectional search, Dijkstra, greedy best-first search, A*, IDA*, heuristics, admissibility and consistency.
- [ ] Hill climbing, beam search, simulated annealing, tabu search, genetic algorithms, genetic programming, swarm optimization.
- [ ] Adversarial search: minimax, alpha-beta pruning, expectimax, evaluation functions and Monte Carlo tree search.
- [ ] CSPs: backtracking, MRV, degree heuristic, least-constraining value, forward checking, AC-3 and constraint propagation; SAT/SMT, constraint programming.
- [ ] Propositional and first-order logic, inference, CNF, resolution, unification, theorem proving, description logic and non-monotonic reasoning.
- [ ] Knowledge graphs, ontologies, semantic networks, frames, RDF/SPARQL, rule engines, forward/backward chaining and expert systems.
- [ ] Probabilistic inference, Bayesian networks, belief propagation, Bayesian decision theory, utility, Markov chains, HMMs, filtering and fuzzy systems.
- [ ] Planning: STRIPS/PDDL, goal regression, partial-order and hierarchical planning, planning graphs, scheduling, uncertain planning, game theory and multi-agent coordination.
- [ ] Applications: robotics, navigation, diagnosis, reasoning, optimization and test planning.

### 03 — Statistics, experimentation, and econometrics

- [ ] Statistical populations/samples, data types, descriptive measures, quantiles, dispersion, skewness, kurtosis, visualization of distributions.
- [ ] Probability rules, conditional probabilities, Bayes' theorem, independence, random variables, expectation and variance; joint and marginal distributions.
- [ ] Bernoulli, binomial, Poisson, uniform, normal, exponential, beta, gamma and other common distributions; fitting and goodness of fit.
- [ ] Law of large numbers, central limit theorem, sampling methods, sampling distributions, standard error, bootstrapping and Monte Carlo.
- [ ] Statistical inference, confidence intervals, point estimates, MLE, MAP, Bayesian estimation, priors and posterior distributions.
- [ ] Hypothesis testing, p-values, Type I/II errors, power, effect sizes, multiple testing, z/t/chi-square tests, ANOVA and nonparametric tests.
- [ ] Experimental design, randomized trials, A/B and multivariate tests, sample-size estimation, minimum detectable effect, sequential testing and experiment quality checks.
- [ ] Variance reduction and sensitivity: stratified experiments, CUPED, CUPAC, ratio metrics and delta method uncertainty.
- [ ] Correlation and regression, residual diagnostics, heteroskedasticity, multicollinearity, endogeneity, confounding and causal inference.
- [ ] Econometrics: ordinary least squares, generalized linear models, fixed/random effects, panel data, instrumental variables, difference-in-differences and regression discontinuity.
- [ ] Time-series fundamentals: trends, seasonality, autocorrelation, stationarity, decomposition, exponential smoothing, ARIMA/SARIMA, forecast validation and uncertainty.

### 04 — Data science and analytics

- [ ] Data science lifecycle (CRISP-DM), problem definition, analytical questions, metrics, business/domain understanding; descriptive, diagnostic, predictive and prescriptive analysis.
- [ ] Data sources: files, APIs, databases, logs, sensors, public datasets, web scraping with permission, dataset licenses and provenance.
- [ ] Formats: CSV, TSV, JSON, XML, Excel, Parquet, Arrow and Avro; schema validation and data types.
- [ ] NumPy arrays, broadcasting, indexing, masking, aggregation, vectorization, matrix operations, random sampling and numerical routines.
- [ ] pandas Series/DataFrames, reading/writing, filtering, sorting, joins, merging, concatenation, groupby, aggregation, pivot/melt, time indexes and windows; Polars alternative.
- [ ] Data cleaning: missing values/imputation, duplicates, noisy or invalid records, outliers, inconsistent types, normalization, encoding, discretization, category handling and text/date transformations.
- [ ] SQL: SELECT, filtering, joins, aggregation, GROUP BY/HAVING, subqueries, CTEs, window functions, indexing and query plans; SQLite, PostgreSQL and DuckDB labs.
- [ ] Exploratory analysis: distributions, univariate/bivariate/multivariate analysis, relationships, correlation, segmentation and data profiling.
- [ ] Visualization: bar, line, scatter, histogram, box, violin, funnel, stacked charts, heatmaps, pie charts, geospatial and interactive plots; chart selection, accessibility and data storytelling.
- [ ] Dashboard and BI practice: KPIs, pivot tables, spreadsheet formulas (SUM, COUNT, AVERAGE, MIN/MAX, IF, DATEDIF, VLOOKUP/HLOOKUP, string processing), Power BI/Tableau concepts, Linux-friendly Plotly and spreadsheet alternatives.
- [ ] R data analysis: vectors, data frames, dplyr, tidyr and ggplot2.
- [ ] Statistical modeling, feature engineering, time-series analysis, reproducible notebooks, reports and communicating uncertainty.
- [ ] Data quality, privacy, governance, anonymization, versioning, documentation and exploratory analysis portfolio.
- [ ] Data mining: association rules, frequent patterns, anomaly detection, dimensionality reduction and recommendation fundamentals.

### 05 — Data engineering and scalable data processing

- [ ] Batch vs streaming ingestion, ETL/ELT, pipelines, CDC, API ingestion, event-driven systems and orchestration.
- [ ] Relational, document, key-value, graph and analytical databases; data modeling, normalization, dimensional models, star/snowflake schemas.
- [ ] OLTP/OLAP, warehouses, data lakes, lakehouses, object storage, partitioning, compression and catalogs.
- [ ] Big data fundamentals, Hadoop/HDFS, MapReduce, Spark/PySpark, Kafka, Flink and distributed/parallel processing including MPI concepts.
- [ ] Airflow, dbt, workflow scheduling, dependencies, retries, idempotence, backfills, lineage and data contracts.
- [ ] Data validation/tests, schema evolution, quality monitoring, access controls, retention, governance and cost/performance tradeoffs.
- [ ] Build a local pipeline for collecting, transforming, storing and analyzing synthetic network metrics.

### 06 — Machine learning

- [ ] ML terminology, learning paradigms, problem framing, data splits, baseline models, preprocessing pipelines, feature scaling/encoding, leakage prevention.
- [ ] Bias-variance tradeoff, over/underfitting, regularization (L1/L2/elastic net), optimization, learning curves, feature selection and model interpretability.
- [ ] Regression: linear, polynomial, ridge, lasso, robust and generalized regression; gradient and closed-form solutions.
- [ ] Classification: logistic regression, perceptron, k-nearest neighbors, naive Bayes, decision trees, SVM/kernel methods and probabilistic classifiers.
- [ ] Ensembles: bagging, random forests, AdaBoost, gradient boosting, XGBoost, LightGBM, CatBoost, stacking and voting.
- [ ] Clustering: k-means, hierarchical, DBSCAN/HDBSCAN, mean shift, Gaussian mixtures and expectation maximization.
- [ ] Representation: PCA, SVD, ICA, manifold learning, t-SNE, UMAP, anomaly detection (isolation forest, one-class SVM), association mining.
- [ ] Semi-supervised, self-supervised, transfer, online, active, inductive and transductive learning; imbalanced data and synthetic sampling.
- [ ] Recommenders: collaborative filtering, content-based approaches, matrix factorization and ranking.
- [ ] Time-series ML, spatial data, uncertainty estimation, calibration, causal ML and probabilistic models.
- [ ] Evaluation: MAE/MSE/RMSE/R², confusion matrix, accuracy, precision, recall, F1, ROC-AUC, PR-AUC, log loss, calibration, clustering metrics, cross-validation and time-aware validation.
- [ ] Hyperparameter search (grid, random, Bayesian), experiment tracking, fairness evaluation, SHAP/LIME, drift and reproducibility.

### 07 — Deep learning and computer vision

- [ ] Perceptron, multilayer perceptrons, activation/loss functions, computational graphs, forward pass, backpropagation and initialization.
- [ ] SGD, momentum, RMSProp, Adam/AdamW, schedulers, normalization, dropout, residual connections, early stopping and gradient stabilization.
- [ ] PyTorch tensors, datasets, dataloaders, autograd, modules, training loops, checkpoints, evaluation; TensorFlow/Keras and JAX comparison.
- [ ] CNNs: convolution, stride, padding, pooling, receptive field, architectures (LeNet, AlexNet, VGG, ResNet, EfficientNet).
- [ ] Image preprocessing/augmentation, OpenCV, classification, detection, segmentation, tracking, IoU/mAP, YOLO-style detectors, U-Net and vision transformers.
- [ ] Sequence networks: RNN, LSTM, GRU, bidirectional models, sequence-to-sequence and temporal convolutions.
- [ ] Autoencoders, denoising, sparse representations, transfer learning, fine-tuning, metric/contrastive learning and graph neural networks.
- [ ] Attention, self-attention, multi-head attention, positional information, transformer encoder/decoder architecture.
- [ ] Neural architecture selection, uncertainty, adversarial robustness, mixed precision and distributed training foundations.

### 08 — Reinforcement learning and sequential decisions

- [ ] Rewards, states/actions, policies, returns, discounting, exploration/exploitation and multi-armed bandits.
- [ ] MDPs and POMDPs, Bellman equations, dynamic programming, value/policy iteration.
- [ ] Monte Carlo control, temporal difference learning, SARSA, Q-learning, eligibility traces and function approximation.
- [ ] DQN, replay buffers, target networks, policy gradients, REINFORCE, actor-critic, PPO, SAC and model-based RL.
- [ ] Offline RL, imitation learning, inverse RL, multi-agent RL, reward design, safe exploration and evaluation.
- [ ] Gymnasium-based simulation and network resource/test scheduling experiments.

### 09 — Natural language processing

- [ ] Text processing, Unicode, regular expressions, sentence splitting, stemming, lemmatization, stopwords and linguistic fundamentals.
- [ ] N-grams, bag-of-words, TF-IDF, smoothing, statistical language models, POS tagging, parsing, NER and sentiment analysis.
- [ ] Word2Vec, GloVe, FastText, contextual and sentence embeddings; semantic similarity and retrieval.
- [ ] Sequence-to-sequence models, attention, encoder-only/decoder-only/encoder-decoder approaches, BERT, T5 and GPT-style models.
- [ ] BPE, WordPiece, Unigram, SentencePiece, vocabulary, special tokens, padding, truncation and masking.
- [ ] Text classification, translation, summarization, question answering, information extraction, multilingual NLP and evaluation (BLEU, ROUGE, perplexity and task-specific metrics).

### 10 — Generative AI and large language models

- [ ] Discriminative vs generative models, latent variables, autoregression, energy-based and probabilistic generative models.
- [ ] VAEs, GANs, normalizing flows, diffusion/score-based models, denoising, image/audio/video generation and evaluation.
- [ ] Implement tokenizer, embeddings, scaled dot-product attention, causal masking, transformer blocks and a small language model from scratch.
- [ ] Transformer internals: Q/K/V, multi-head/grouped-query/multi-query attention, residual streams, layer/RMS normalization, positional encoding and RoPE, FFNs, MoE.
- [ ] Pretraining objectives, next-token prediction, masked modeling, dataset curation/deduplication, data mixtures, scaling laws, checkpoints and distributed training.
- [ ] Instruction tuning, supervised fine-tuning, PEFT, adapters, LoRA/QLoRA, preference data, RLHF, RLAIF, DPO and distillation.
- [ ] Inference: greedy/beam/stochastic decoding, temperature, top-k/top-p, repetition/frequency/presence penalties, stopping criteria, streaming, context/token limits, KV caches.
- [ ] Model capabilities and limitations, reasoning vs standard models, open vs closed weights, licensing, model cards, safety, hallucinations, knowledge limits and evaluation benchmarks.
- [ ] Local inference, Hugging Face Hub/Transformers and model tasks; managed model APIs, SDKs, pricing/token accounting, model selection and comparison across providers.

### 11 — Prompt and context engineering, retrieval, and AI agents

- [ ] Prompt design: zero/one/few-shot, roles, system/context instructions, examples, delimiters, templates, constraints, structured JSON/schema outputs and validation.
- [ ] Decomposition, step-back, self-consistency, tree search and ReAct approaches; prompt ensembling, automated prompt optimization, debiasing, calibration, evaluation and versioning.
- [ ] Context engineering: context budgets, selection, compression, grounding, session state, context hygiene and cost/latency optimization.
- [ ] Embeddings: semantic search, classification, recommenders and anomaly detection; sentence-transformer and managed embedding APIs.
- [ ] Vector retrieval: cosine/dot-product similarity, ANN, HNSW, indexing, metadata filtering; FAISS, Chroma, Qdrant, pgvector and comparison with Pinecone, Weaviate, LanceDB, Supabase and MongoDB Atlas.
- [ ] RAG: ingestion, parsing, chunking, embedding, query transformation, lexical/BM25 and hybrid retrieval, reranking, generation, citations, evaluation, GraphRAG and retrieval vs fine-tuning.
- [ ] Agent loop: observe, plan, act/tools, observe results, reflect and stop; manual implementation with direct SDK calls and robust output parsing.
- [ ] Tool interfaces: names, schemas, validation, errors, retries/rate limits, REST requests, database access, file operations, search and code execution in controlled environments; approval for messaging and consequential actions.
- [ ] Memory: working, episodic and semantic memory; persistence with SQL/vector stores, summaries, context compression, retention and deletion.
- [ ] Architectures: ReAct, planner/executor, DAG workflows, RAG agents, tree search and multi-agent collaboration; sandboxing, least privilege and human approval.
- [ ] MCP hosts/clients/servers, tools/resources/prompts, local and remote deployment, agent-to-agent interoperability concepts.
- [ ] Frameworks: LangChain/LangGraph, LlamaIndex, Haystack, AutoGen, CrewAI, smolagents; provider tool calling and managed agent APIs (including historical interfaces and their current alternatives).
- [ ] Multimodal pipelines for text, image, video, speech and audio; ASR, TTS, vision-language models, embeddings and model fusion.
- [ ] AI-assisted coding, code review, testing agents, AI product prototyping, UX, reliability, human feedback, model selection and evaluation.
- [ ] Agent tests, workflow metrics, human review, structured tracing, RAGAS/DeepEval and observability tools such as LangSmith, Langfuse and OpenTelemetry.

### 12 — AI engineering, MLOps, LLMOps, and safety

- [ ] Model packaging, REST services, FastAPI, asynchronous processing, streaming, queues, caching, scalability and model serving.
- [ ] Git workflows, CI/CD/continuous training, reproducible builds, containers (Docker/Podman), orchestration (Kubernetes), infrastructure as code, cloud fundamentals and managed ML platforms (AWS/Azure/GCP).
- [ ] MLflow or equivalent, experiment tracking, dataset/model versioning, model registry, feature stores, data lineage, training/serving parity and promotion gates.
- [ ] Deployment strategies, batch/online/edge inference, A/B/canary/shadow releases, rollback, drift detection, retraining, monitoring and observability.
- [ ] LLMOps: prompts/configuration, model routing, fallback, caching, budgets, guardrails, quality metrics, hallucination/grounding checks, regression sets and service-level objectives.
- [ ] Responsible AI: fairness, explainability, transparency, accessibility, privacy, consent, documentation, model and data licenses, auditability and human oversight.
- [ ] Defensive AI red teaming: threat modeling, prompt injection, jailbreak resistance, unsafe output testing, PII leakage, tool misuse, retrieval/data poisoning and model supply-chain risk.
- [ ] Secure design: trust boundaries, least privilege, output validation, secrets management, data minimization, moderation, authorization, sandboxing, monitoring and incident response.
- [ ] Authorized security evaluation in isolated labs, adversarial test coverage, measuring defenses, reporting findings and mitigation verification.

### 13 — AI systems, inference engineering, and performance

- [ ] Computer architecture, CPU/GPU/accelerator computation, cache hierarchy, memory bandwidth, NUMA, multithreading, SIMD and vectorization.
- [ ] C/C++ numerical kernels, GCC, BLAS/OpenBLAS, profiling and benchmarking; CUDA concepts, GPU kernels, scheduling, memory coalescing and optional Triton.
- [ ] Arithmetic precision (FP32, FP16, BF16, INT8, INT4), numerical stability, pruning, sparsity, quantization, distillation and compression.
- [ ] Training scalability: data/model/tensor/pipeline parallelism, gradient accumulation/checkpointing, distributed communication and sharding.
- [ ] Inference scalability: TTFT, throughput, latency percentiles, memory consumption, batching/continuous batching, KV-cache allocation, paged attention, prefix caching, speculative decoding and parallel serving.
- [ ] ONNX, ONNX Runtime, llama.cpp, vLLM, TensorRT concepts, CPU/edge inference, model formats and inference server comparisons.
- [ ] GPU vs CPU benchmarks, cost/energy efficiency, profiling with perf and framework profilers, bottleneck identification, optimization and reproducibility.

### 14 — Research and advanced specializations

- [ ] Neuro-symbolic AI, causal reasoning, explainable AI, probabilistic programming and Bayesian ML.
- [ ] Advanced computer vision, robotics, speech processing, multimodal learning, federated learning, differential privacy and continual learning.
- [ ] Quantum computing/quantum ML foundations, neuromorphic computing and efficient AI hardware/software research (exploratory).
- [ ] Reading papers, literature reviews, research questions, hypotheses, implementation, replication, baselines, controlled experiments, ablation, statistics and reproducible artifacts.
- [ ] Technical reports, research ethics, open-source contributions, publication preparation and documenting original research ideas.

## Roadmap.sh alignment

The curriculum is independently organized around prerequisite knowledge and implementation. These references are used as topic checklists, not as a substitute for mathematical foundations or original exercises. The available topic lists for the AI/data-science, analytics, prompt engineering, agent and MLOps tracks were reviewed. Where the interactive roadmap was not fully accessible, the corresponding module is a preliminary mapping; a node-by-node audit remains to be completed before claiming full coverage. Track changes over time and add missing topics as the course progresses.

| Reference track | Curriculum phases | Coverage audit |
| --- | --- | --- |
| [AI and Data Scientist](https://roadmap.sh/ai-data-scientist) | 00–07, 12 | Published checklist reviewed |
| [Data Analyst](https://roadmap.sh/data-analyst) | 00, 03–07 | Published checklist reviewed |
| [Machine Learning](https://roadmap.sh/machine-learning) | 01, 03, 06–10, 12 | Detailed node audit pending |
| [AI Engineer](https://roadmap.sh/ai-engineer) | 00, 07, 09–13 | Published checklist reviewed |
| [Prompt and context engineering](https://roadmap.sh/prompt-engineering) | 10–12 | Available prompt checklist reviewed |
| [AI Agents](https://roadmap.sh/ai-agents) | 02, 10–12 | Published checklist reviewed |
| [MLOps](https://roadmap.sh/mlops) | 00, 05, 06, 12–13 | Published checklist reviewed |
| [Data Engineer](https://roadmap.sh/data-engineer) | 00, 04–05, 12 | Detailed node audit pending |
| [Python for Data Analysis](https://roadmap.sh/python-data-analysis) | 00, 01, 03–04 | Detailed node audit pending |
| [AI Red Teaming](https://roadmap.sh/ai-red-teaming) | 10–12 | Detailed node audit pending |
| [Other related role/skill tracks](https://roadmap.sh/roadmaps/) | Selected BI, SQL, R, AI product and inference topics in 00, 04–05, 11–14 | Supplementary; detailed audit pending |

Scope: AI and data-related competencies, not every unrelated roadmap on the website. Provider-specific tools are examples; learn transferable concepts first. Historical APIs are studied as context rather than assumed to be current.

## Practical projects

| Milestone | Project | Verification |
| --- | --- | --- |
| Classical AI | Maze/puzzle solver, game AI, constraint scheduler | Correctness, optimality, search expansions |
| Reasoning | Rule-based telecom fault diagnosis | Inference tests and explanation accuracy |
| Data science | Telecom metrics dashboard using synthetic or public data | Reproducible cleaning, KPIs and visualizations |
| Data engineering | Local network telemetry pipeline | Data completeness, throughput and quality checks |
| Machine learning | Network anomaly detection and release performance regression analysis | Held-out metrics, baselines and leakage checks |
| Deep learning | Image classification and privacy-aware object detection | Accuracy, latency and resource usage |
| Reinforcement learning | Simulated test-case scheduling policy | Reward and benchmark against heuristic policy |
| NLP | Log categorization and document search | Classification/retrieval metrics |
| Generative AI | Small tokenizer and GPT-style model | Training curves, validation loss and sampled output |
| AI engineering | Technical knowledge assistant with RAG | Retrieval recall, groundedness, latency and failure analysis |
| AI agents | TTCN-3 test planning/execution agent for a personal lab | Tool correctness, traceability, safeguards and reproducibility |
| AI systems research | CPU-based LLM inference and memory optimization | Peak RSS, TTFT, tokens/sec, output quality and hardware description |

Use synthetic or legitimately accessible public datasets and personal lab systems. Do not commit employer-owned code, subscriber information, private telemetry, secrets or proprietary test artifacts.

## Planned repository structure

```text
artificial-intelligence/
├── README.md
├── 00-programming-foundations/
├── 01-mathematics/
├── 02-classical-ai/
├── 03-statistics-econometrics/
├── 04-data-science/
├── 05-data-engineering/
├── 06-machine-learning/
├── 07-deep-learning/
├── 08-reinforcement-learning/
├── 09-natural-language-processing/
├── 10-generative-ai/
├── 11-ai-agents-rag/
├── 12-ai-engineering-mlops-safety/
├── 13-ai-systems-performance/
├── 14-research/
├── projects/
├── benchmarks/
├── datasets/          # Metadata and download instructions; data only if permitted
└── references/
```

Create directories as each phase begins. Each lesson should have its own README, source code, tests, exercises, worked solutions, results, and references as appropriate.

## Learning workflow

1. Learn the concept and its mathematical foundations.
2. Work through a hand-calculated example and visualize the algorithm.
3. Develop pseudocode and implement the algorithm from scratch where practical.
4. Add unit tests, edge cases, and reproducible execution instructions.
5. Compare the implementation with an established library and measure accuracy, time, and memory.
6. Apply the concept in a small project; record observations and limitations.
7. Update the relevant lesson README and root progress checklist, then commit the work.

Example Git workflow after copying this README into the cloned repository:

```bash
git status
git add README.md
git commit -m "docs: add comprehensive AI and data science learning roadmap"
git push
```

For later lessons, stage only the intended files and use descriptive commit messages such as `feat: implement breadth-first search` or `test: validate logistic regression`. Confirm the remote and branch before pushing.

### Documentation convention

Every README in this repository must end with the Author section shown below. Use the same attribution consistently. Include concept explanations, equations, implementation instructions, testing, conclusions and references where appropriate. All work is planned; no module or project is marked complete without verification.

## Recommended reference books and resources

- Stuart Russell and Peter Norvig, *Artificial Intelligence: A Modern Approach*.
- David Poole and Alan Mackworth, *Artificial Intelligence: Foundations of Computational Agents*.
- Marc Deisenroth, A. Aldo Faisal and Cheng Soon Ong, *Mathematics for Machine Learning*.
- Gareth James et al., *An Introduction to Statistical Learning*.
- Christopher M. Bishop, *Pattern Recognition and Machine Learning*.
- Wes McKinney, *Python for Data Analysis*.
- Ian Goodfellow, Yoshua Bengio and Aaron Courville, *Deep Learning*.
- Richard Sutton and Andrew Barto, *Reinforcement Learning: An Introduction*.
- Daniel Jurafsky and James Martin, *Speech and Language Processing*.
- Aurélien Géron, *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow*.
- The original research papers and official documentation for each algorithm/framework studied.
- [roadmap.sh](https://roadmap.sh/) for supplementary checklists and ongoing curriculum review.

## License and disclaimer

- [CC BY 4.0](LICENSE) — original documentation, explanatory notes and diagrams.
- [MIT License](LICENSE-CODE) — independently developed source code, scripts and examples.
- [Disclaimer and licensing scope](DISCLAIMER.md) — independent personal work; provided as-is; verify before use; third-party rights and existing licenses remain intact.

## Author

**Ramakrishna Kommineni** — [GitHub](https://github.com/imramakrishnak)

This repository is maintained as part of my independent learning and practical exploration of artificial intelligence, data science, machine learning, deep learning, and generative AI.
