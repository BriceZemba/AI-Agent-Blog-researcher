# 🤖 AI Agent Blog Researcher & Writer

---

## 📄 Technical Report

A detailed technical report describing the architecture, concepts, and implementations used in this project is available below:

➡️ **[Download Technical Report (PDF)](./Technical_report.pdf)**

---


Ce projet utilise **CrewAI** pour orchestrer une équipe d'agents autonomes capables d'effectuer des recherches approfondies sur le web et de rédiger des articles de blog structurés et engageants sur des sujets technologiques complexes.

## 📋 Vue d'ensemble du workflow

L'application repose sur un processus séquentiel impliquant deux agents spécialisés :

1. **Senior Researcher** : Explore le web à la recherche de tendances technologiques, analyse les opportunités de marché et identifie les risques potentiels.
2. **Writer** : Transforme les recherches brutes en un récit narratif captivant, vulgarisant les concepts complexes pour un public large.

## 🛠️ Stack Technique

* **Orchestration** : [CrewAI](https://github.com/joaomdmoura/crewAI)
* **LLM** : Google Gemini 1.5 Flash (via `langchain-google-genai`)
* **Recherche Web** : Serper.dev API
* **Langage** : Python 3.10+

## 🚀 Installation

### 1. Cloner le repository

```bash
git clone https://github.com/BriceZemba/AI-Agent-Blog-researcher.git
cd AI-Agent-Blog-researcher

```

### 2. Configurer l'environnement

Créez un fichier `.env` à la racine du projet :

```env
GOOGLE_API_KEY=votre_cle_gemini
SERPER_API_KEY=votre_cle_serper

```

### 3. Installer les dépendances

```bash
pip install -r requirements.txt

```

## 📂 Structure du projet

* `agents.py` : Configuration des agents (rôles, backstories, outils).
* `tasks.py` : Définition des missions précises pour chaque agent.
* `tools.py` : Intégration de l'outil de recherche `SerperDevTool`.
* `crew.py` : Point d'entrée pour assembler la "Crew" et lancer l'exécution.

## ⚙️ Configuration des Agents

| Agent | Rôle | Objectif |
| --- | --- | --- |
| **Senior Researcher** | Chercheur Senior | Découvrir les technologies révolutionnaires dans le domaine choisi. |
| **Writer** | Rédacteur | Rédiger des histoires technologiques captivantes et éducatives. |

## 📝 Exemple d'exécution

Le sujet par défaut est **"AI in healthcare"**. L'agent chercheur identifie les tendances, et l'agent écrivain génère un fichier nommé `news.md` contenant l'article final.

```python
# Lancement de la Crew
result = crew.kickoff(inputs={'topic': 'AI in healthcare'})

```

## 📊 Résultats (Output)

Le résultat final est sauvegardé automatiquement dans un fichier Markdown (`news.md`), prêt à être publié, incluant :

* Une analyse des pros et cons.
* Les opportunités de marché.
* Une narration engageante et positive.

## 🛡️ Licence

Ce projet est sous licence MIT.

---
