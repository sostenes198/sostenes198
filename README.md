**English** | [Português (Brasil)](README.pt-BR.md)

<img src="assets/banner.png" alt="Sóstenes Gonçalves de Souza. Software Engineer, Machine Learning Engineer and LLM. End-to-end distributed systems. Machine Learning / AI / MLOps, from training to production." width="100%">

Software and Machine Learning Engineer with 7+ years building payment, banking and fraud-prevention platforms in fintech. I have led engineering as a tech lead and now as a technology manager, and I build ML and LLM systems end to end: data, training, evaluation, serving, infrastructure as code and monitoring.

## Experience

- **VOLL** (2023 to now). Technology manager for the Banking, FinOps and Integrations platforms. Before that, tech lead of the payments platform used by several products: I led its move to an architecture that serves Banking as a Service and Cards as a Service, and cut production incidents and rollbacks with architecture standards, tests, code review and observability.
  - **Fraud risk score:** built a purchase categorization model and an XGBoost model that scores the fraud risk of each purchase, an extra signal in the transaction's risk assessment. Each month it catches, on average, 3% to 4% of purchases that are confirmed as fraud.
- **XP Inc.** (2021 to 2023). Fraud-prevention platform focused on authentication: facial biometrics, fingerprint and electronic signature. Scalable, secure APIs that helped cut fraud costs by about 15%. Mentor to other engineers.
- **Squadra Tecnologia** (2018 to 2021). Tech lead of a .NET team: microservices, REST, GraphQL, RabbitMQ, Docker and CI/CD.
- Postgraduate degrees in Distributed Software Architecture (PUC Minas) and Machine Learning Engineering (FIAP). Computer Engineering at UEMG.

## How I work

Baselines before models, limitations written next to results, tests and CI from the first commit, infrastructure as code, and decisions written down. I mentor engineers, take part in hiring, write technical articles, and founded Connection Day, a tech community event in Divinópolis and the region.

## Stack

- **ML and LLM:** Python, PyTorch, TensorFlow/Keras, scikit-learn, XGBoost, LightGBM, MLflow, LangChain, Claude API, RAG.
- **Platform:** AWS, Azure, Terraform, Docker, GitHub Actions, CloudWatch.
- **Services:** C# and .NET (my longest-running stack), FastAPI, Rust, SQL, messaging with Kafka and RabbitMQ.

## Selected work

**[tokred](https://github.com/sostenes198/tokred)**
A Rust CLI that measures and reduces the token cost of Claude Code: model-routing subagents, fail-open hooks, a measure-only proxy and a live dashboard. Cross-platform releases, 1,300+ tests.

**[adaptive-experimentation-bandit](https://github.com/sostenes198/adaptive-experimentation-bandit)**
Contextual bandits (Thompson Sampling, LinUCB) for next-best-offer decisions, with offline replay evaluation, an auditable FastAPI decision API, an MLflow promote and rollback lifecycle, model and system cards, and a RAG assistant (LangChain + Claude).

**[stock-lstm-mlops-aws](https://github.com/sostenes198/stock-lstm-mlops-aws)**
Next-day PETR4 forecast served on AWS: FastAPI on ECS Fargate, modular Terraform, OIDC CI/CD and CloudWatch alarms. Evaluated against a naive baseline, which the LSTM does not beat; the README shows both.

**[flight-delay-prediction](https://github.com/sostenes198/flight-delay-prediction)**
US flight delay classifier and regressor (scikit-learn, LightGBM) behind FastAPI and a Streamlit dashboard, with an honest read of the metrics: ROC-AUC 0.67 for the classifier.

**[bovespa-batch-pipeline](https://github.com/sostenes198/bovespa-batch-pipeline)**
A daily batch pipeline for B3 prices: Airflow to S3, then SQS, Lambda, Glue and Athena, with the transform unit tested.

**[TCC, 2013](https://github.com/sostenes198/TCC-Redes-Neurais-Artificiais-Reconhecimento-de-Caracteres).** A desktop application that uses a neural network to read hand-drawn vowels. Best published validation: 70%.

## Looking for

Machine Learning Engineer and LLM Engineer roles.

## Contact

[LinkedIn](https://www.linkedin.com/in/sostenesgsouza/)
