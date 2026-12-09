# YSDA Recommender Systems Course

This repository contains materials for the Recommender Systems course taught at the [Yandex School of Data Analysis](https://shad.yandex.ru) (2026 spring semester). A web view with direct PDF links is hosted at [rmnigm.github.io/recsys-course](https://rmnigm.github.io/recsys-course/).

## Syllabus

- [Week 1: Intro](week01_intro/)
    - Lecture: course overview and organizational details, intro to the Recommender Systems problem
    - Practice: basic recommenders, user-item latent space
- [Week 2: Candidate generation & metrics](week02_candgen/)
    - Lecture: RecSys metrics & candidate generation — classic ML, ANN (HNSW), mixing
    - Practice: Yambda contest overview & baseline solution
- [Week 3: Ranking, diversity & metrics](week03_ranking/)
    - Lecture: ranking & reranking — losses, algorithms, metrics; diversity control and MMR / DPP
    - Practice: classic algorithms (MF, SLIM, EASE); ranking — pool building, undersampling, composite targets
- [Week 4: Deep learning for RecSys & neural candidate generation](week04_dl_candgen/)
    - Lecture: two-tower architecture, softmax model & sampled softmax loss, contrastive learning, negative sampling and LogQ
    - Practice: paper review on LogQ correction and negative sampling techniques
- [Week 5: Neural candidate generation, pt. 2](week05_dl_candgen/)
    - Lecture: cold start and long-tail, user / item encoding strategies, sequential models, beyond two-tower (GPU retrieval, generative retrieval)
    - Practice: aspects of training neural networks for RecSys
- [Week 6: Neural ranking, pt. 1](week06_dl_ranking/)
    - Lecture: why use DL, feature encoding (categorical, embedding, scalar), model composition
    - Practice: paper review on Piecewise Linear Encoding and Unified Embeddings
- [Week 7: Neural ranking, pt. 2](week07_dl_ranking/)
    - Lecture: feature interaction modelling, MLP, multi-task & knowledge distillation
    - Practice: paper review on DCNv2 architecture
- [Week 8: System Design, pt. 1](week08_dataflow/)
    - Lecture: data architectures, logging, biases, data drift and monitoring
    - Practice: feature storages for different scales
- [Week 9: System Design, pt. 2](week09_runtime/)
    - Lecture: runtime design, candidate funnel, GPU inference, data delivery, controlled degradation, cold start
    - Practice: paper review on GPU retrieval — LiNR, SilverTorch
- [Week 10: RecSys Transformers applications](week10_transformers/)
    - Lecture: sequential models (transformers) on user action history
    - Practice: paper review on PinnerFormer & TransAct (by Pinterest)
- [Week 11: Reinforcement Learning in RecSys](week11_rl/)
    - Lecture: bandits — algorithms, Thompson sampling, contextual bandits, off-policy RL
    - Practice: applications of bandits & off-policy evaluation for e-grocery
- [Week 12: Case Studies of Yandex's services](week12_case_studies/)
    - Lecture: RecSys design for e-grocery, movie streaming platform, blogpost & news feed
    - Practice: deep dive in Lavka (Yandex's e-grocery) recommender system
- [Week 13: Trends in RecSys](week13_trends/)
    - Lecture: state-of-the-art approaches & novel papers in RecSys
    - Practice: best contest solutions on Yambda retrieval

## Homeworks

Weeks 1–3 build an end-to-end recommender service inside [`minirec`](minirec/); weeks 4–13 are standalone PyTorch notebooks with unit tests:

- Week 1: [minirec: basics and services](minirec/tasks/basics_and_services/) - storages, simple components & service runtime
- Week 2: [minirec: candidate generators](minirec/tasks/candgens/) - metrics, classic models (ALS, BPR, SLIM), vector indexes
- Week 3: [minirec: ranking](minirec/tasks/ranking/) - candidate logging, training pool construction, model ranker, Mixigen
- Week 4: [two-tower models](week04_dl_candgen/homework/homework.ipynb) - metrics, loss functions and negative sampling for candidate generation
- Week 7: [neural ranking](week07_dl_ranking/homework/homework.ipynb) - feature encoding and a multi-task DCN V2 ranker with a mixture of experts
- Week 10: [transformers for candidate generation](week10_transformers/homework/homework.ipynb) - dataset, architecture, training and inference
- Week 13: [Semantic IDs](week13_trends/homework/homework.ipynb) - bonus homework on generative retrieval

## Self-study

- **Prerequisites**: Python, PyTorch, and basic ML (linear models, GBDT, neural nets).
- **Language**: READMEs and [`minirec`](minirec/) are in English; lecture slides and notebooks are currently in Russian.
- **Local setup**: Weeks 1–3 run in [`minirec`](minirec/) with `uv` + `pytest` (see [`minirec/SETUP.md`](minirec/SETUP.md); unit tests run without downloading the dataset). Weeks 4, 7, 10, and 13 are standalone PyTorch notebooks with local `tests.py` checks (GPU recommended).
- **Data**: notebooks use the public [Yambda dataset](https://huggingface.co/datasets/yandex/yambda); optional data for running the full `minirec` service is linked in [`minirec/README.md`](minirec/README.md).

## Staff

- [Daniil Tkachenko](https://github.com/deadpadre)
- [Kirill Khrylchenko](https://github.com/KhrylchenkoKirill)
- [Roma Nigmatullin](https://github.com/rmnigm)
- [Alexey Krasilnikov](https://github.com/KrasilnikovAV)
- [Artem Matveev](https://github.com/matfu-pixel)
- [Vladimir Baikalov](https://github.com/NonameUntitled)
- [Vlad Tytskiy](https://github.com/Tytskiy)
- [Ruslan Kuliev](https://github.com/kuliev-r)
