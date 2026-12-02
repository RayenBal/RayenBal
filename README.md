<img src="./assets/hero.svg" width="100%" alt="Mohamed Rayen Balghouthi joined the party. Class: AI/ML engineer. Subclass: DevSecOps and security. Base: Tunis, Tunisia. Builds machine-learning models for climate and environmental time series, secures the pipelines they run on, and automates the boring parts with n8n.">

<p>
<a href="https://linkedin.com/in/rayen-balghouthi-b3465418b"><img src="https://img.shields.io/badge/LinkedIn-3b5dc9?style=for-the-badge&logo=linkedin&logoColor=f4f4f4" alt="LinkedIn"></a>
<a href="mailto:medrayen.balghouthi@gmail.com"><img src="https://img.shields.io/badge/Email-ef7d57?style=for-the-badge&logo=gmail&logoColor=1a1c2c" alt="Email"></a>
<a href="https://sisal-gap-filler.vercel.app/"><img src="https://img.shields.io/badge/Play_the_web_app-ffcd75?style=for-the-badge&logo=vercel&logoColor=1a1c2c" alt="Web app"></a>
<a href="https://github.com/RayenBal/Sisalv3-Paper"><img src="https://img.shields.io/badge/Paper_code-a7f070?style=for-the-badge&logo=github&logoColor=1a1c2c" alt="Paper code"></a>
</p>

<img src="./assets/stats.svg" width="100%" alt="Stats: machine learning, time series and forecasting, research and reproducibility, automation with n8n, DevSecOps, security operations. Equipped: Python, n8n, PyTorch and TensorFlow, Docker and Ansible, Splunk and Wazuh, Burp Suite. Guild: Abu Dhabi University and UCL. Languages: English, French, Arabic, Portuguese.">

## Quest log

<a href="https://github.com/RayenBal/Sisalv3-Paper"><img src="./assets/quest-sisal.svg" width="100%" alt="Main quest: gap filling in speleothem records. Five models fill gaps in 59 stalagmites from 41 caves and are tested on caves they have never seen. Paper in Applied Computing and Geosciences, in review."></a>
<img src="./assets/quest-rain.svg" width="100%" alt="Main quest: rainfall forecasting in the Medjerda Basin, Tunisia, with hybrid deep-learning models.">
<img src="./assets/quest-n8n.svg" width="100%" alt="Side quest: automation with n8n, chaining workflows, sub-workflows and webhooks to connect APIs, AI models and data.">
<img src="./assets/quest-soc.svg" width="100%" alt="Side quest: automated SOC for a banking network with Splunk, the Elastic Stack, SOAR and a T-Pot honeypot.">
<img src="./assets/quest-cicd.svg" width="100%" alt="Side quest: secure delivery pipeline with Jenkins, Docker, Nexus, OWASP Top 10 checks, Ansible, Prometheus and Grafana.">

<details>
<summary><b>Quest notes: how the speleothem study is evaluated</b></summary>
<br>

- **Data:** SISALv3, 18,004 samples from 59 stalagmites in 41 caves. Targets: δ¹⁸O, δ¹³C, Mg/Ca and Sr/Ca.
- **Party:** random forest, XGBoost, CatBoost, BiLSTM and Transformer, against linear interpolation and a ridge
  baseline on climate covariates.
- **Unseen caves (41 folds):** each cave is held out in turn and predicted without the models having seen it.
- **Gaps in measured records (46 folds):** a contiguous block is removed from a record and predicted from the rest.
- **No leakage:** all preprocessing is fitted inside each training fold; hyper-parameters are tuned with cave-grouped
  inner cross-validation.
- **Loot:** [code, data and results](https://github.com/RayenBal/Sisalv3-Paper) and a
  [web app](https://sisal-gap-filler.vercel.app/) that runs the trained models.

</details>

## Journey

<img src="./assets/journey.svg" width="100%" alt="Journey: engineering degree at ESPRIT, 2020 to 2025, top 5 of the class; network and security engineering internship in Fortaleza, Brazil, 2023; DevSecOps engineering internship at ESPRIT, 2024; AI/ML researcher and research consultant with Abu Dhabi University and UCL since 2025.">

<img src="./assets/inventory.svg" width="100%" alt="Inventory. Modelling: Python, PyTorch, TensorFlow, Keras, scikit-learn, XGBoost, CatBoost, LSTM and BiLSTM, Transformers, pandas, NumPy, Jupyter. Automation: n8n, webhooks, REST APIs, Python scripting, Ansible, GitHub Actions. Delivery: FastAPI, React, Docker, Jenkins, GitLab CI, Nexus, Prometheus, Grafana, AWS, Azure. Security: Splunk, Elastic Stack, Wazuh, Burp Suite, Wireshark, OWASP ZAP, pfSense, Snort, Keycloak, Active Directory, PingCastle, T-Pot.">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RayenBal/RayenBal/output/github-snake-dark.svg">
  <img alt="Contribution graph" src="https://raw.githubusercontent.com/RayenBal/RayenBal/output/github-snake.svg">
</picture>
