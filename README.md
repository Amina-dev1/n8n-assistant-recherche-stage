# n8n-assistant-recherche-stage
# Assistant de recherche de stage (n8n)

Workflow n8n qui collecte chaque matin des offres de stage, les note avec un LLM selon mon profil, les enregistre dans un Google Sheet et m'envoie un résumé par e-mail.

![Workflow n8n](docs/workflow.png)

## Étapes

Schedule 8h → Config → Recherche d'offres (API Adzuna) → Nettoyage et dédoublonnage → Scoring par LLM (Gemini) → Google Sheet → E-mail (Gmail)

## Technologies

n8n, API REST (Adzuna), JavaScript, API Gemini, Google Sheets, Gmail

## Installation

1. Importer `workflows/recherche-stage.json` dans n8n.
2. Créer les credentials : Adzuna, Gemini, Google Sheets, Gmail (aucune clé n'est dans le fichier).
3. Créer un Google Sheet avec un onglet `Offres` et cet en-tête :
   `id, date, titre, entreprise, lieu, contrat, score, resume, points_forts, manques, url, statut`
4. Renseigner le nœud **Config**, l'ID du Sheet et l'adresse e-mail, puis publier le workflow.

L'outil trie des offres pour moi : il n'envoie aucune candidature.
