
<h1 align="center">Kabeer Altamash Mahboob</h1>

<h3 align="center">Cloud Engineering | Machine Learning | Data Analytics | Software Engineering</h3>

<p align="center">
Building intelligent systems, automating cloud infrastructure, and engineering reliable software.
</p>

<p align="center">
  <a href="https://1kab1.github.io/">
    <img src="https://img.shields.io/badge/Portfolio-23483E?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio">
  </a>
  <a href="https://www.linkedin.com/in/kabeer-altamash-mahboob-a43204211/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="mailto:kabeer0504@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
  </a>
  <a href="https://github.com/1kab1">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  </a>
</p>

---

## About Me

Computer Science Engineering student at the Budapest University of Technology and Economics (BME), Hungary, with professional experience in data analytics and business intelligence.

My primary interests are cloud-native infrastructure, machine learning, MLOps, DevOps, and software engineering.

I develop projects that combine practical engineering, reproducible workflows, automated testing, infrastructure automation, and measurable results.

- Professional experience as a Data Analyst Intern at RD Hotels Management Kft.
- Experience with Power BI, SQL, Python, ETL pipelines, and automated data validation.
- AWS Academy graduate in Cloud Foundations and Cloud Developing.
- Based in Budapest, Hungary.

## Engineering Portfolio

**[Explore my personal website](https://1kab1.github.io/)**

A custom React and TypeScript portfolio featuring detailed engineering case studies, architecture diagrams, authentic project screenshots, professional experience, and technical results.

| Lighthouse Category | Production Score |
|---|---:|
| Performance | 99/100 |
| Accessibility | 100/100 |
| Best Practices | 100/100 |
| SEO | 100/100 |

- 16 passing automated browser tests
- Responsive validation across six screen sizes
- Automated accessibility testing with axe-core
- GitHub Actions CI/CD and GitHub Pages deployment

[Website](https://1kab1.github.io/) · [Source Code](https://github.com/1kab1/1kab1.github.io)

---

## Featured Projects

### 01. [CloudML Ops](https://github.com/1kab1/cloudml-ops)

**MLOps | Machine Learning | Cloud-Native Infrastructure | Observability**

An end-to-end machine learning engineering platform demonstrating reproducible model training, experiment tracking, containerized inference, infrastructure automation, and operational monitoring.

| Engineering Metric | Result |
|---|---:|
| Automated tests | 58 passed |
| Statement coverage | 70.02% |
| API and monitoring module coverage | 100% |
| Test ROC-AUC | 0.8434 |
| Test accuracy | 80.62% |
| Kubernetes API replicas | 2 |

**Key implementations**

- Customer churn prediction using the IBM Telco dataset
- Logistic Regression, Random Forest, and Gradient Boosting comparison
- Stratified cross-validation and model selection
- MLflow experiment tracking and persistent storage
- FastAPI inference endpoints with input validation
- Individual and batch prediction support
- Docker and Docker Compose orchestration
- GitHub Actions automated testing and container publishing
- Public container images through GHCR
- Local Kubernetes deployment with persistent volumes
- Terraform infrastructure management
- Prometheus metrics and Grafana dashboards
- Synthetic traffic generation and operational validation

`Python` `Scikit-learn` `MLflow` `FastAPI` `Docker` `Kubernetes` `Terraform` `Prometheus` `Grafana` `Pytest` `GitHub Actions`

[![Release](https://img.shields.io/github/v/release/1kab1/cloudml-ops?style=flat-square)](https://github.com/1kab1/cloudml-ops/releases)

[Repository](https://github.com/1kab1/cloudml-ops) · [Release v1.0.0](https://github.com/1kab1/cloudml-ops/releases/tag/v1.0.0)

---

### 02. [Network Traffic Classifier](https://github.com/1kab1/network-traffic-classifier)

**Machine Learning | Cybersecurity | Data Science**

An experimental network intrusion detection system using the CIC-IDS2017 dataset to classify benign and malicious network traffic.

| Evaluation Metric | Result |
|---|---:|
| Original dataset scale | ~2.8 million flows |
| Prepared dataset | 439,002 flows |
| Numerical features | 78 |
| Held-out test accuracy | 99.94% |
| Web Attack recall | 91.61% |
| Thursday benign false-positive rate | 0.0214% |

**Key implementations**

- Data preprocessing and exploratory data analysis
- Decision Tree and Random Forest model comparison
- Four-class traffic classification: Benign, DDoS, PortScan, and Web Attack
- Class imbalance and feature importance analysis
- Data leakage investigation
- Cross-day benign traffic evaluation
- False-positive reduction through model selection
- Model serialization using Joblib
- Interactive Streamlit inference application
- CSV upload, prediction visualization, and result export

The reported classification accuracy is based on a stratified held-out split from the prepared dataset, not independent validation on unseen attack environments.

`Python` `Scikit-learn` `Pandas` `NumPy` `Matplotlib` `Seaborn` `Joblib` `Streamlit`

[![Live Demo](https://img.shields.io/badge/Live_Demo-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://network-traffic-classifier-1kab1.streamlit.app/)

[Repository](https://github.com/1kab1/network-traffic-classifier) · [Evaluation Report](https://github.com/1kab1/network-traffic-classifier/blob/HEAD/EVALUATION.md)

---

### 03. [Voice FAQ Assistant](https://github.com/1kab1/voice-faq-assistant)

**Applied AI | Speech Processing | Cloud Deployment**

A cloud-deployed FAQ assistant integrating pretrained AI models, speech recognition, and conversational interfaces.

**Key implementations**

- Voice, text, and audio file inputs
- Cloud-based speech recognition using the Groq Whisper API
- Keyword-based FAQ matching with LLM-generated response fallback
- Context-aware conversation handling
- Optional local AI inference through Ollama
- Browser-based text-to-speech
- SQLite-backed conversation history
- Docker containerization
- Gunicorn application serving
- Render cloud deployment
- Migration from local speech inference to cloud APIs to reduce memory requirements

`Python` `Flask` `JavaScript` `Whisper` `GroqCloud` `Ollama` `SQLite` `Docker` `Gunicorn` `Render`

[![Live Demo](https://img.shields.io/badge/Live_Demo-Render-46E3B7?style=flat-square&logo=render&logoColor=black)](https://voice-faq-assistant.onrender.com/)

[Repository](https://github.com/1kab1/voice-faq-assistant)

*Experimental demonstration. Free-tier hosting may introduce cold starts. Avoid submitting sensitive information.*

---

### 04. [CloudOps CI/CD](https://github.com/1kab1/cloudops-cicd)

**Cloud Infrastructure | DevOps | Kubernetes | Infrastructure as Code**

A DevOps engineering project demonstrating automated application testing, container image delivery, and declarative infrastructure provisioning in a local Kubernetes environment.

**Key implementations**

- REST API development using FastAPI
- Automated application testing with Pytest
- GitHub Actions continuous integration
- Automated container image builds and GHCR publishing
- Latest and commit-specific image tags
- Kubernetes deployment with two application replicas
- Liveness and readiness probes
- Pod-level self-healing
- Declarative infrastructure provisioning using Terraform
- Separation of application, infrastructure, and CI configurations

Container delivery is automated, while local Kubernetes deployment is initiated through Terraform.

`Python` `FastAPI` `Docker` `Kubernetes` `Terraform` `HCL` `GitHub Actions` `GHCR` `Pytest`

[Repository](https://github.com/1kab1/cloudops-cicd)

---

### 05. [MiniLang](https://github.com/1kab1/MiniLang)

**Systems Programming | Modern C++ | Software Architecture**

A C++17 tree-walking programming language interpreter built using modern software engineering principles.

**Key implementations**

- Handwritten lexer
- Recursive descent parser
- Operator precedence and expression evaluation
- Polymorphic abstract syntax tree
- Visitor design pattern
- RAII and smart pointer ownership
- Integer arithmetic and variable management
- Syntax and runtime error handling
- AST visualization
- 16 passing GoogleTest unit tests
- Verified Windows, Linux, and macOS CI builds

`C++17` `CMake` `GoogleTest` `GitHub Actions`

[![CI](https://github.com/1kab1/MiniLang/actions/workflows/ci.yml/badge.svg)](https://github.com/1kab1/MiniLang/actions)
[![Release](https://img.shields.io/github/v/release/1kab1/MiniLang)](https://github.com/1kab1/MiniLang/releases)

[Repository](https://github.com/1kab1/MiniLang)

---

## Technical Stack

### Cloud Computing & DevOps

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![GHCR](https://img.shields.io/badge/GHCR-181717?style=for-the-badge&logo=github&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)

### MLOps & Observability

![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Joblib](https://img.shields.io/badge/Joblib-456789?style=for-the-badge)

### Artificial Intelligence & Machine Learning

![Scikit Learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Whisper](https://img.shields.io/badge/Whisper-412991?style=for-the-badge)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)

### Data Analytics & Business Intelligence

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logoColor=black)
![Power Query](https://img.shields.io/badge/Power_Query-217346?style=for-the-badge)
![Oracle SQL](https://img.shields.io/badge/Oracle_SQL-F80000?style=for-the-badge)
![ETL](https://img.shields.io/badge/ETL_Pipelines-23483E?style=for-the-badge)
![Data Validation](https://img.shields.io/badge/Data_Validation-526E85?style=for-the-badge)

### Programming Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)

### Application Development & Databases

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Gunicorn](https://img.shields.io/badge/Gunicorn-499848?style=for-the-badge&logo=gunicorn&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)

### Software Engineering & Testing

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![GoogleTest](https://img.shields.io/badge/GoogleTest-4285F4?style=for-the-badge)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)
![Lighthouse](https://img.shields.io/badge/Lighthouse-F44B21?style=for-the-badge&logo=lighthouse&logoColor=white)

---

## Professional Experience

### Data Analyst Intern | RD Hotels Management Kft.

**July 2025 - July 2026 | Budapest, Hungary**

- Developed Power BI dashboards supporting operational decision-making across multiple hotel properties.
- Worked with occupancy, revenue, and operational cost reporting.
- Developed Python and SQL-based ETL workflows.
- Automated data quality checks and cross-source validation.
- Translated business requirements into technical reporting solutions.
- Supported testing and rollout of an AI-assisted system.

### Customer Support & Operations | NewTravel Kft.

**December 2024 - July 2025 | Budapest, Hungary**

- Supported operational workflows and structured record management.
- Maintained booking, voucher, and billing records.
- Verified data consistency and identified operational discrepancies.

---

## Education

**Budapest University of Technology and Economics (BME)**

Computer Science Engineering

September 2023 - Expected 2028

Selected coursework:

`Databases & SQL` `Probability & Statistics` `Software Engineering` `Cloud Native Development` `Information Systems Management` `Business Economics`

## Credentials

- AWS Academy Graduate - Cloud Developing (2026)
- AWS Academy Graduate - Cloud Foundations (2026)

## Community

- Solutions Team Member, Google Developer Student Club, BME
- Member, BME International Mathematics Support Society

---

## Additional Projects

| Project | Description | Technologies |
|---|---|---|
| [Student Task Manager](https://github.com/1kab1/StudentTaskManager) | Desktop task and deadline management application | Java, Swing |
| [C++ Snake Game](https://github.com/1kab1/cpp-snake-game) | Object-oriented console game with persistent high scores | C++ |

## Currently Exploring

- Cloud-native architectures and distributed systems
- Production-oriented MLOps workflows
- Automated model deployment and lifecycle management
- Infrastructure automation and orchestration
- System observability and reliability
- Cloud architecture and scalability
- Data engineering and automated analytics pipelines

---

<p align="center">
  <b>Cloud Engineering · Machine Learning · Data Analytics · Software Engineering</b>
</p>

<p align="center">
  Budapest, Hungary
</p>

<p align="center">
  <a href="https://1kab1.github.io/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/kabeer-altamash-mahboob-a43204211/">LinkedIn</a> ·
  <a href="mailto:kabeer0504@gmail.com">Email</a>
</p>
