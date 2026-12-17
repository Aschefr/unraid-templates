# Unraid Templates - A.SCH3

This repository contains the Unraid Community Applications (CA) XML templates for dockerized applications developed by **A.SCH3** (Aschefr).

---

## 🚀 Applications List

### 🎮 [Alanbix](https://github.com/Aschefr/Alanbix)
* **Description (EN):** Platform to manage tournaments and interact with AIs. Features a rich interface with player management, game tracking, and integrated AI chat via Ollama. *(Note: The application interface is multilingual: French, English, Spanish).*
* **Description (FR):** Plateforme pour gérer des tournois et interagir avec des IA. Interface riche avec gestion des joueurs, des parties, et chat IA intégré via Ollama. *(Note : L'interface de l'application est multilingue : français, anglais, espagnol).*
* **Unraid Template:** [alanbix.xml](https://github.com/Aschefr/unraid-templates/blob/master/alanbix.xml)

### 🏦 [Sesterix](https://github.com/Aschefr/Sesterix) (formerly OmniBank-Local)
* **Description (EN):** Private, local-first personal finance app, also available for Windows and mobile, running autonomously on Unraid via Docker.
* **Description (FR):** Application de finances personnelles privée et locale, aussi disponible sur Windows et mobile, qui fonctionne en autonomie sur Unraid via Docker.
* **Unraid Template:** [sesterix.xml](https://github.com/Aschefr/unraid-templates/blob/master/sesterix.xml)
* **Moving from OmniBank-Local / Vous venez d'OmniBank-Local:** edit your existing container and replace its Repository with `aschefr/sesterix:latest`; the data folder and port stay the same. / modifiez votre conteneur et remplacez son Repository par `aschefr/sesterix:latest` ; le dossier de données et le port ne changent pas. The old `omnibank-local.xml` template is deprecated; its image receives updates until the end of March 2027.

### 🔍 [LogWatchix](https://github.com/Aschefr/log-to-llm-sentinel) (formerly Log-to-LLM Sentinel)
* **Description (EN):** AI-powered log monitoring and analysis tool. Watches logs and automatically uses local AI (Ollama) to detect, analyze, and alert you of anomalies in real-time.
* **Description (FR):** Outil de surveillance et d'analyse de journaux (logs) propulsé par l'IA. Surveille vos logs et utilise automatiquement une IA locale (Ollama) pour détecter, analyser et alerter des anomalies en temps réel.
* **Unraid Template:** [logwatchix.xml](https://github.com/Aschefr/unraid-templates/blob/master/logwatchix.xml)
* **Moving from Log-to-LLM Sentinel / Vous venez de Log-to-LLM Sentinel:** edit your existing container and replace its Repository with `aschefr/logwatchix:latest`; the data folder, ports and settings stay the same. / modifiez votre conteneur et remplacez son Repository par `aschefr/logwatchix:latest` ; le dossier de données, les ports et les réglages ne changent pas. The old `log-to-llm-sentinel.xml` template is deprecated; its image receives updates until the end of March 2027.
---

## ⚠️ Disclaimer
These applications are provided **"as-is"**. They are personal projects in active development, created for specific needs, and **100% vibe coded**. Use at your own risk!

---

## 🛠️ Installation on Unraid
Since this repository is officially approved on the **Unraid Community Applications** store, you can simply:
1. Open your Unraid web GUI.
2. Go to the **Apps** tab.
3. Search for **Alanbix**, **Sesterix**, or **LogWatchix** (or filter by developer **Asch3**).
4. Click **Install**.

