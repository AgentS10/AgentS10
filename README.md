<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="M.S.M. Sajidh: software engineer building clinical systems in Sri Lanka" src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <img alt="Location: Sri Lanka" src="https://img.shields.io/badge/location-Sri%20Lanka-1f3b57?style=flat-square">
  <img alt="Focus: clinical software" src="https://img.shields.io/badge/focus-clinical%20software-0f766e?style=flat-square">
  <img alt="Research: ML for health data" src="https://img.shields.io/badge/research-ML%20for%20health%20data-8a6a1f?style=flat-square">
  <img alt="Languages: English, Tamil, Sinhala" src="https://img.shields.io/badge/speaks-English%20%C2%B7%20Tamil%20%C2%B7%20Sinhala-52606d?style=flat-square">
</p>

### Hi, I'm Sajidh 👋

Since 2024 I have built and supported clinical software for **two general practices in Sri Lanka**. Doctors use it every day to record consultations, prescribe with allergy checks, run the dispensary and follow up wound care.

That work taught me what no lecture did: software in a clinic has to keep running through power cuts, rushed data entry and missing information, and a prediction is only useful if a busy doctor can trust it. That is the question I want to research.

> **My research question:** when can a clinical model trained in one health system be trusted in another?

---

### 🏥 In daily use

<table>
<tr>
<td width="50%" valign="top">

**GP Desktop** &nbsp;<sub>private · in daily use at two practices</sub>

Practice-management system for a GP dispensary. Patients, appointments, SOAP notes, prescriptions with allergy and drug-interaction checks, NEWS2 / eGFR / CVD risk tools, dispensary stock, lab results, referrals, billing, backups, multi-PC server mode and FHIR R4 export. Works offline.

<sub>Python · PyQt6 · SQLite / PostgreSQL · automated test suite · Windows installer</sub>

</td>
<td width="50%" valign="top">

**GP-Web (EMR)** &nbsp;<sub>private</sub>

Offline-first electronic medical record for small clinics and OPDs. Token queue with a waiting-room display, NEWS2 triage, SOAP notes, prescriptions, pharmacy stock, lab, billing, role-based access, audit logging, 2FA and automatic backups.

<sub>Next.js · Spring Boot · Python · one-click Windows installer</sub>

</td>
</tr>
</table>

<sub>Both are private because they run in real clinics. I gather requirements from doctors and staff, deploy on clinic hardware, train users and support them.</sub>

### 🔬 Research and public projects

| Project | What it is | What I learnt |
|---|---|---|
| [**TriageAI**](https://github.com/AgentS10/TriageAI) | BSc dissertation. Decision support for emergency triage: XGBoost on **418,100** MIMIC-IV-ED visits, SHAP explanations per patient, and a clinician confirm/override screen with an audit trail. Flask · React · PostgreSQL · 108 tests. | Weighted AUC **0.71** held-out fell to **0.64** on **558,029** visits from another US hospital system. Reading my own pipeline line by line showed constant features that unit tests never caught. That gap is why I want to study dataset shift. |
| [**student-health-risk-ci**](https://github.com/AgentS10/student-health-risk-ci) | Health-risk classification (Kaggle Playground S6E7). Random forest vs XGBoost vs MLP, tuned 5-fold XGBoost ensemble, FastAPI service. | Pick the metric the problem is scored on. Balanced accuracy **0.91** chose a different model than accuracy would have. |
| [**sunrise-dental-clinic**](https://github.com/AgentS10/sunrise-dental-clinic) | Three-tier appointment and billing system for a dental clinic, with REST API, role-based security and reports. | Design patterns and CI on a clean Spring Boot codebase. |

**Questions I want to work on:** detecting and correcting dataset shift between health systems · fairness across patient groups when the deployment population differs · when a model should defer to a clinician.

### 🧰 Tools I use

<p>
  <img alt="Python, Java, TypeScript, JavaScript, Spring, Next.js, React, Flask, PostgreSQL, SQLite, MySQL, Docker, scikit-learn, Git" src="https://skillicons.dev/icons?i=py,java,ts,js,spring,nextjs,react,flask,postgres,sqlite,mysql,docker,sklearn,git&perline=14">
</p>

- **Machine learning:** scikit-learn · XGBoost · SHAP · pandas · calibration and external validation
- **Health data:** MIMIC-IV-ED · FHIR R4/R5 patient resources · LOINC-coded observations · NEWS2 · GP clinical workflows
- **Quality:** pytest · JUnit 5 · JMeter · Locust · CI pipelines

### 📈 Right now

- Studying the maths under machine learning in public: **MIT 18.06 Linear Algebra**, then **18.05 Probability and Statistics** and **Andrew Ng's Machine Learning Specialization**.
- Next: redo TriageAI properly. Real patient age, an outcome target instead of triage level, no SMOTE, calibration, bootstrap confidence intervals, and reporting to **TRIPOD+AI**.

### 📫 Reach me

<a href="mailto:mhdsajidh123@gmail.com"><img alt="Email: mhdsajidh123@gmail.com" src="https://img.shields.io/badge/email-mhdsajidh123%40gmail.com-1f3b57?style=flat-square&logo=gmail&logoColor=white"></a>

---

<p align="center"><sub>BSc (Hons) Software Engineering, Cardiff Metropolitan University · Higher Diploma in Computing and Software Engineering (Merit)</sub></p>
