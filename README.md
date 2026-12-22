<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0,1d4d2e,16a34a&height=230&section=header&text=Rishika%20Garg&fontSize=56&fontColor=ffffff&fontAlignY=36&animation=fadeIn&desc=Backend%20Engineer%20%7C%20Distributed%20Systems%20%7C%20Java%20and%20Kotlin&descAlignY=58&descSize=17&descColor=bbf7d0" alt="Rishika Garg" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1000&color=16A34A&center=true&vCenter=true&width=700&height=45&lines=Hi+%F0%9F%91%8B+I'm+Rishika;Backend+Engineer+%40+SBS+%F0%9F%8F%A6;Java+%C2%B7+Kotlin+%C2%B7+Spring+Boot+%E2%98%95;Kafka+%C2%B7+MongoDB+%C2%B7+Kubernetes+%E2%98%B8%EF%B8%8F;Event-driven+batch+systems+%E2%9A%99%EF%B8%8F;REST+and+async+APIs+for+core+banking+%F0%9F%92%B3;Spec-driven%2C+AI-assisted+development+%F0%9F%A4%96" alt="Typing animation" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-1d4d2e?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rishika-garg05)
[![LeetCode](https://img.shields.io/badge/LeetCode-1d4d2e?style=for-the-badge&logo=leetcode&logoColor=white)](https://leetcode.com/u/riki05/)
[![Email](https://img.shields.io/badge/Email-1d4d2e?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gargrishika50@gmail.com)
[![Resume](https://img.shields.io/badge/%F0%9F%93%84_Resume_(PDF)-16a34a?style=for-the-badge)](https://github.com/RIKI-05/RIKI-05/blob/main/resume/Rishika_SDE-2.pdf)

<br/>

<img src="https://skillicons.dev/icons?i=java,kotlin,spring,kafka,mongodb,postgres,redis,docker,kubernetes,aws,gitlab,jenkins,python&perline=13" alt="Tech stack icons" />

</div>

---

## About

Backend engineer at **SBS (formerly Sopra Banking Software)**, Delhi/NCR, with 3+ years of experience building event-driven, distributed batch systems and REST and async APIs for core banking. Currently an SDE-2.

- Tech owner of a batch ingestion service built on S3, an outbox-based Kafka flow and MongoDB, used by 15+ components.
- Sole developer of a GDPR and PCI-DSS data anonymization tool adopted by 12+ teams.
- Day to day: Java, Kotlin, Spring Boot, Kafka, MongoDB, PostgreSQL, Kubernetes.
- Practitioner of spec-driven, AI-assisted development with Kiro and GitHub Copilot.

---

## Work at SBS

| Area | What I built |
|:--|:--|
| **Generic Ingestion Tool** | Kotlin and Spring Boot batch service that streams large data files from S3 and publishes them to Kafka through the outbox pattern. Includes per-chunk MongoDB transactions, resume from the last committed line, delayed retries, an error threshold and chunked, retried S3 reads. |
| **Data Anonymization Tool** | GDPR and PCI-DSS anonymization of sensitive data with in-place queries on MongoDB and PostgreSQL. Uses a custom SHA-256-based scheme seeded from the Kubernetes namespace. |
| **Customer Referential Data** | REST and async APIs exposing customer data to downstream services, automated release health checks, and a shared token service that replaced duplicate per-team deployments. |
| **AI-assisted engineering** | LLM prompt library for log analysis and test generation. Delivered a GDPR dormant-account detection batch job in an organization-wide spec-driven development pilot. |

---

## Featured Project

### [log-insight-assistant](https://github.com/RIKI-05/log-insight-assistant)

A Python and FastAPI service that answers plain-language questions about application logs. It splits logs into overlapping line ranges, retrieves the relevant ones with a TF-IDF index, and asks an LLM to answer using only those excerpts, citing line ranges. If nothing relevant is found, it says so instead of guessing. The LLM provider is configurable (Anthropic, Ollama or Kiro CLI).

![Python](https://img.shields.io/badge/Python-1d4d2e?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-1d4d2e?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1d4d2e?style=flat-square&logo=docker&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-1d4d2e?style=flat-square&logo=pytest&logoColor=white)

---

## Repositories by Topic

GitHub has no folders, so this is the index.

### AI and Machine Learning

| Repository | About |
|:--|:--|
| [log-insight-assistant](https://github.com/RIKI-05/log-insight-assistant) | Question answering over application logs |
| [VIRTUAL-ASSISTANT](https://github.com/RIKI-05/VIRTUAL-ASSISTANT) | Voice-driven virtual assistant in Python |
| [Practicing-ML](https://github.com/RIKI-05/Practicing-ML) | Collection of small machine learning projects |
| [Sign-Language-Recognition-using-CNN](https://github.com/RIKI-05/Sign-Language-Recognition-using-CNN) | Sign language classification with a CNN |
| [Pneumonia-detection-through-chest-x-ray](https://github.com/RIKI-05/Pneumonia-detection-through-chest-x-ray) | Chest X-ray classification |
| [Chatbot-using-NLTK-in-Python](https://github.com/RIKI-05/Chatbot-using-NLTK-in-Python) | Rule-based chatbot with NLTK |
| [Build-a-ML-Workflow-For-Scones-Unlimited-On-Amazon-SageMaker](https://github.com/RIKI-05/Build-a-ML-Workflow-For-Scones-Unlimited-On-Amazon-SageMaker) | Image classification workflow on Amazon SageMaker |
| [Predict-Bike-Sharing-Demand-](https://github.com/RIKI-05/Predict-Bike-Sharing-Demand-) | Demand prediction with AutoGluon |

### Web

| Repository | About |
|:--|:--|
| [RIKI-05.github.io](https://github.com/RIKI-05/RIKI-05.github.io) | Portfolio website |
| [Sahara.github.io](https://github.com/RIKI-05/Sahara.github.io) | Responsive front end for an emotional support platform (Hack-O-Uplift, Top 10) |
| [Chat-For-Her](https://github.com/RIKI-05/Chat-For-Her) | Chat platform for women's safety (Code for Her Hackathon, 1st Prize) |
| [JavaScript-BasicProjects](https://github.com/RIKI-05/JavaScript-BasicProjects) | Small JavaScript exercises |
| [login-form](https://github.com/RIKI-05/login-form) · [Donation-site](https://github.com/RIKI-05/Donation-site) | Early HTML and CSS projects |

### Problem Solving

| Repository | About |
|:--|:--|
| [RishikaSolvesDSA](https://github.com/RIKI-05/RishikaSolvesDSA) | Data structures and algorithms solutions in C++ |
| [75DaysChallengeWithTM](https://github.com/RIKI-05/75DaysChallengeWithTM) | 75-day coding challenge |

Forked repositories are bookmarks from hackathons and learning events, not my own work.

---

## Skills

![Java](https://img.shields.io/badge/Java-1d4d2e?style=for-the-badge&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-1d4d2e?style=for-the-badge&logo=kotlin&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-1d4d2e?style=for-the-badge&logo=springboot&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-1d4d2e?style=for-the-badge&logo=apachekafka&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-1d4d2e?style=for-the-badge&logo=mongodb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1d4d2e?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-1d4d2e?style=for-the-badge&logo=redis&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_S3-1d4d2e?style=for-the-badge&logo=amazons3&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1d4d2e?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1d4d2e?style=for-the-badge&logo=kubernetes&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI/CD-1d4d2e?style=for-the-badge&logo=gitlab&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-1d4d2e?style=for-the-badge&logo=jenkins&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-1d4d2e?style=for-the-badge&logo=javascript&logoColor=white)
![Python](https://img.shields.io/badge/Python-1d4d2e?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-1d4d2e?style=for-the-badge&logo=cplusplus&logoColor=white)

**Testing and performance:** JUnit, Mockito, k6, JVM profiling, Dynatrace, Grafana.
**AI coding tools:** Kiro, GitHub Copilot.

---

## Recognition

- Three company-wide Spot Awards
- Company-wide Dhyanchand Award and Kalam Award
- 1st Prize, Code for Her Hackathon (200+ teams)
- Top 10, Hack-O-Uplift (150+ teams)

---

## Education

B.Tech in Computer Science and Engineering, Dr. A.P.J. Abdul Kalam Technical University, 2019 to 2023.

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RIKI-05/RIKI-05/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/RIKI-05/RIKI-05/output/github-contribution-grid-snake.svg" />
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/RIKI-05/RIKI-05/output/github-contribution-grid-snake.svg" />
</picture>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0,1d4d2e,16a34a&height=120&section=footer&animation=twinkling&text=Thanks%20for%20visiting&fontSize=20&fontColor=ffffff&fontAlignY=65" alt="" />

</div>
