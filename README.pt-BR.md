**Português (Brasil)** | [English](README.md)

<img src="assets/banner.pt-BR.png" alt="Sóstenes Gonçalves de Souza. Engenheiro de software, Machine Learning e LLM. Sistemas distribuídos de ponta a ponta. Machine Learning / IA / MLOps, do treino à produção." width="100%">

Engenheiro de software e de machine learning, com mais de 7 anos construindo plataformas de pagamentos, banking e prevenção a fraudes em fintechs. Liderei engenharia como líder técnico e hoje como gerente de tecnologia, e construo sistemas de ML e LLM de ponta a ponta: dados, treino, avaliação, serviço, infraestrutura como código e monitoria.

## Experiência

- **VOLL** (2023 até hoje). Gerente de tecnologia das plataformas de Banking, FinOps e Integrações. Antes, líder técnico da plataforma de pagamentos usada por vários produtos: conduzi a mudança para uma arquitetura que atende Banking as a Service e Cards as a Service, e reduzi incidentes e rollbacks em produção com padrões de arquitetura, testes, code review e observabilidade.
  - **Score de risco de fraude:** criei um modelo de categorização de compras e um modelo preditivo com XGBoost que gera um score de risco para cada compra, uma avaliação a mais no risco de a transação ser fraudulenta. Por mês, ele pega em média de 3% a 4% de compras comprovadamente fraudulentas.
- **XP Inc.** (2021 a 2023). Plataforma de prevenção a fraudes com foco em autenticação: biometria facial, impressão digital e assinatura eletrônica. APIs escaláveis e seguras que contribuíram para reduzir cerca de 15% dos custos com fraude. Mentor de outros engenheiros.
- **Squadra Tecnologia** (2018 a 2021). Líder técnico de um time .NET: microsserviços, REST, GraphQL, RabbitMQ, Docker e CI/CD.
- Pós-graduações em Arquitetura de Software Distribuído (PUC Minas) e Machine Learning Engineering (FIAP). Engenharia da Computação na UEMG.

## Como trabalho

Linha de base antes de modelo, limitações escritas ao lado dos resultados, testes e CI desde o primeiro commit, infraestrutura como código e decisões registradas. Faço mentoria de engenheiros, participo de contratações, escrevo artigos técnicos e fundei o Connection Day, evento da comunidade de tecnologia de Divinópolis e região.

## Stack

- **ML e LLM:** Python, PyTorch, TensorFlow/Keras, scikit-learn, XGBoost, LightGBM, MLflow, LangChain, Claude API, RAG.
- **Plataforma:** AWS, Azure, Terraform, Docker, GitHub Actions, CloudWatch.
- **Serviços:** C# e .NET (minha stack mais longa), FastAPI, Rust, SQL, mensageria com Kafka e RabbitMQ.

## Trabalho em destaque

**[tokred](https://github.com/sostenes198/tokred)**
CLI em Rust que mede e reduz o custo de tokens do Claude Code: subagentes com roteamento de modelo, hooks fail-open, um proxy que só mede e um dashboard ao vivo. Releases multiplataforma, mais de 1.300 testes.

**[adaptive-experimentation-bandit](https://github.com/sostenes198/adaptive-experimentation-bandit)**
Bandits contextuais (Thompson Sampling, LinUCB) para decidir a próxima melhor oferta, com avaliação offline por replay, uma API de decisão auditável em FastAPI, ciclo de promoção e rollback no MLflow, model e system cards, e um assistente RAG (LangChain + Claude).

**[stock-lstm-mlops-aws](https://github.com/sostenes198/stock-lstm-mlops-aws)**
Previsão do fechamento de PETR4 servida na AWS: FastAPI no ECS Fargate, Terraform modular, CI/CD com OIDC e alarmes no CloudWatch. Avaliada contra uma linha de base ingênua, que a LSTM não vence; o README mostra as duas.

**[flight-delay-prediction](https://github.com/sostenes198/flight-delay-prediction)**
Classificador e regressor de atraso de voos nos EUA (scikit-learn, LightGBM) servidos por FastAPI e um dashboard em Streamlit, com leitura honesta das métricas: ROC-AUC 0,67 no classificador.

**[bovespa-batch-pipeline](https://github.com/sostenes198/bovespa-batch-pipeline)**
Pipeline batch diário de preços da B3: Airflow até o S3, depois SQS, Lambda, Glue e Athena, com a transformação coberta por testes unitários.

**[TCC, 2013](https://github.com/sostenes198/TCC-Redes-Neurais-Artificiais-Reconhecimento-de-Caracteres).** Aplicativo desktop que usa uma rede neural para ler vogais desenhadas à mão. Melhor validação publicada: 70%.

## Procuro

Vagas de engenheiro de machine learning e de LLM.

## Contato

[LinkedIn](https://www.linkedin.com/in/sostenesgsouza/)
