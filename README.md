
# 🧱 NF16 - Workspace

> 💡 Environnement Docker prêt à l’emploi pour le module **NF16 – Bases de données relationnelles**  
> Simplifie les TP et projets sans avoir besoin de **WampServer** 💻

---

## ⚙️ Stack incluse

- 🐬 **MySQL 8** — moteur de base de données relationnel  
- 🧮 **phpMyAdmin** — interface web pour gérer les bases et requêtes SQL

---

## 🧩 Prérequis

- [🐳 Docker Desktop](https://www.docker.com/) ou Docker Engine + Docker Compose Plugin  
- Ports disponibles :
  - **3306** → MySQL  
  - **8080** → phpMyAdmin

---

## 🚀 Installation & Configuration

1. **Cloner** le dépôt :

   ```bash
   git clone https://github.com/ton-compte/nf16-workspace.git
   cd nf16-workspace
   ```

2. Créer le fichier .env :

   ```bash
   cp .env.example .env
   ```

   => (Optionnel) Modifier les variables dans .env selon vos besoins
   **NB : Si aucun mot de passe n'est défini dans le .env il suffira de renseigner uniquement "root" en user**

=> Ensuite, éditez ou non les variables

## ▶️ Lancer les services

   ```bash
   docker compose up -d 
   ```

   => 📦 Les conteneurs MySQL et phpMyAdmin seront automatiquement créés et lancés.

## ⏹️ Arrêter les services

   ```bash
   docker compose down 
   ```

=> 💾 Les données MySQL sont conservées dans un volume Docker nommé mysql_data

## 🌐 Accès à phpMyAdmin

🔗 <http://localhost:8080>

| Paramètre        | Valeur                     |
| ---------------- | -------------------------- |
| **Serveur**      | `mysql` *(ou `localhost`)* |
| **Utilisateur**  | `nf16` *(ou `root`)*       |
| **Mot de passe** | celui défini dans `.env`   |

## Auteur : Nathan NICART
