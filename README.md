<p align="center">
  <img src="apps/web/public/logo.png" width="104" alt="WeTalk">
</p>

<h1 align="center">WeTalk</h1>

<p align="center">
  <b>Un réseau social léger pour des posts courts.</b><br>
  Publiez en 280 caractères, suivez d'autres utilisateurs et demandez à l'assistant IA ce que vous avez manqué. L'assistant tourne sur votre propre serveur.
</p>

<p align="center">
  <a href="https://github.com/WeTalk-com/WeTalk/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/WeTalk-com/WeTalk/ci.yml?branch=main&style=flat-square&label=CI" alt="CI"></a>
  <img src="https://img.shields.io/badge/Next.js-React-0A0A0A?style=flat-square" alt="Next.js et React">
  <img src="https://img.shields.io/badge/Node.js-Express-339933?style=flat-square" alt="Node.js et Express">
  <img src="https://img.shields.io/badge/Docker-ready-2496ED?style=flat-square" alt="Prêt pour Docker">
  <img src="https://img.shields.io/badge/AI-local%20LLM-F7931E?style=flat-square" alt="IA locale">
  <img src="https://img.shields.io/badge/MCP-ready-6366F1?style=flat-square" alt="Compatible MCP">
</p>

<p align="center">
  <b>Français</b> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="#fonctionnalités">Fonctionnalités</a> •
  <a href="#wetalk-ai">IA</a> •
  <a href="#démarrer">Démarrer</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#sécurité-et-confidentialité">Sécurité</a>
</p>

## Fonctionnalités

### Posts courts
Un post contient au maximum 280 caractères. Ajoutez des tags pour classer vos posts par thème.

### Fil chronologique
Votre fil affiche les posts des personnes que vous suivez, du plus récent au plus ancien. Aucun algorithme de classement ne choisit ce que vous voyez.

### Commentaires et réponses
Likez un post, commentez-le ou répondez à un commentaire. Chaque réponse s'affiche sous le commentaire auquel elle répond.

### Notifications
WeTalk vous notifie de l'activité sur votre compte. Un compteur indique le nombre de notifications non lues.

### Et aussi

- Votre profil affiche votre nom, une courte bio, votre photo de profil et tous vos posts.
- La recherche d'utilisateurs trouve d'autres comptes.
- Vous pouvez choisir entre un thème clair et un thème sombre.
- L'interface est disponible en français et en anglais.
- La mise en page est pensée d'abord pour le téléphone et s'adapte aux écrans d'ordinateur.

## WeTalk AI

WeTalk a un assistant qui peut agir sur votre compte. Tapez une demande dans le chat, et l'assistant l'exécute.

- **"Qu'est-ce que j'ai raté ?"** L'assistant lit vos notifications non lues et votre fil, puis rédige un court résumé.
- **"Publie ça pour moi."** L'assistant publie le post sur votre compte.
- **"Trouve quelqu'un qui..."** L'assistant cherche parmi les utilisateurs de WeTalk.

L'assistant tourne sur un modèle local via Ollama. Vos conversations restent sur votre serveur. Chaque utilisateur a son propre historique de chat.

<details>
<summary>Comment ça marche</summary>

- **Modèle.** WeTalk utilise `qwen3:4b` avec [Ollama](https://ollama.com) par défaut. Modifiez `AGENT_MODEL` dans `.env` pour le changer. Sur un portable ou une machine sans GPU, utilisez `qwen3:1.7b`.
- **Documents.** Au démarrage, le service agent indexe les fichiers `docs/*.txt` dans ChromaDB, pour que l'assistant puisse répondre à partir de leur contenu. Le code est dans `apps/agent/rag/`.
- **Boucle de l'agent.** `apps/agent/agent.py` exécute une boucle ReAct. Le modèle choisit un outil, l'agent l'exécute, puis le modèle lit le résultat. Tous les utilisateurs partagent un seul `AgentRuntime`, qui contient la connexion MCP, le catalogue d'outils et le client du modèle. Chaque utilisateur a une `Conversation` qui garde ses 10 derniers messages. Plusieurs utilisateurs peuvent discuter en même temps.
- **Outils.** `apps/agent/mcp-server/server.py` est un serveur [MCP](https://modelcontextprotocol.io). Il appelle la gateway avec le JWT de l'utilisateur. Le code ajoute le JWT à chaque appel, et le modèle ne le voit jamais.

| Outil | Ce qu'il fait |
| :--- | :--- |
| `create_post(text)` | Publie un post avec `POST /posts` |
| `get_my_briefing()` | Résume les notifications non lues et le fil |
| `search_users(query)` | Recherche des utilisateurs avec `/users?search=` |

`POST /api/chat` exige un JWT valide, envoyé dans le cookie `wetalk_session` ou dans un header Bearer. Les sessions inactives expirent après un délai fixé. Quand la limite de sessions est atteinte, l'agent supprime d'abord la session utilisée le moins récemment.

</details>

## Démarrer

WeTalk tourne dans Docker. Il vous faut [Docker Desktop](https://www.docker.com/products/docker-desktop/), ou Docker Engine avec Compose.

```bash
cp .env.example .env    # puis renseignez vos secrets
./run.sh                # Windows : .\run.ps1
```

Le script construit et démarre tous les services, puis télécharge le modèle IA. Une fois le script terminé, ouvrez http://localhost.

<details>
<summary>Commandes utiles</summary>

```bash
# Démarrer manuellement
docker compose up --build -d

# Télécharger le modèle IA (une seule fois)
docker compose exec ollama ollama pull qwen3:4b

# Discuter avec l'assistant depuis le terminal
docker compose exec -it agent python -m agent.agent

# Réindexer les documents de l'assistant après modification de docs/*.txt
docker compose exec agent python -m agent.rag.ingest

# Hot-reload du code de l'agent en développement
docker compose watch
```

</details>

## Architecture

WeTalk est découpé en microservices derrière une seule gateway. Chaque service a sa propre base de données, ce qui permet de mettre à jour ou de faire monter en charge un service sans toucher aux autres.

WeTalk utilise Next.js, React, Tailwind CSS, Node.js, Express, PostgreSQL, MongoDB, Redis, Docker, Ollama et ChromaDB.

<details>
<summary>Schéma et services</summary>

![Architecture](img_archi.png)

```mermaid
flowchart TB
    subgraph Client["Client"]
        direction LR
        U["Utilisateur"]
        M["Modérateur"]
        A["Administrateur"]
        FE["Next.js / React<br/>(Mobile-first, Responsive)"]
        U --> FE
        M --> FE
        A --> FE
    end

    subgraph Server["Serveur"]
        GW["API Gateway<br/>(Point d'entrée unique · Nginx)"]

        subgraph Services["Microservices (Node.js / Express)"]
            direction LR
            AUTH["Auth Service<br/>(Authentification JWT)"]
            USER["User Service<br/>(Profils, abonnés)"]
            POST["Post Service<br/>(Posts, likes, commentaires, tags)"]
        end

        GW --> AUTH
        GW --> USER
        GW --> POST
    end

    subgraph Data["Données"]
        direction LR
        PG_AUTH[("PostgreSQL<br/>Auth DB")]
        PG_USER[("PostgreSQL<br/>User DB")]
        MG_POST[("MongoDB<br/>Post DB")]
    end

    FE -->|HTTPS / REST · Axios| GW

    AUTH -->|Sequelize| PG_AUTH
    USER -->|Sequelize| PG_USER
    POST -->|Mongoose| MG_POST
```

| Service | Rôle |
| :--- | :--- |
| Gateway | Serveur Nginx qui redirige chaque requête vers le bon service |
| Auth | Inscription, connexion, sessions |
| Users | Profils, recherche, abonnés |
| Posts | Posts, likes, commentaires, tags, fil |
| Notifications | Notifications d'activité |
| Messages | Messagerie privée |
| Media | Envoi d'images |
| Agent | Assistant IA, avec FastAPI, Ollama et ChromaDB |

Chaque composant tourne dans son propre conteneur Docker. `docker-compose` démarre les conteneurs et les relie entre eux.

</details>

<details>
<summary>Documentation de l'API (Swagger)</summary>

Chaque microservice sert sa documentation OpenAPI interactive via la gateway, sur le port 80. Gardez le slash final dans l'URL.

| Service | URL |
| :--- | :--- |
| Auth | http://localhost/api-docs/auth/ |
| Users | http://localhost/api-docs/users/ |
| Posts | http://localhost/api-docs/posts/ |
| Notifications | http://localhost/api-docs/notifications/ |
| Messages | http://localhost/api-docs/messages/ |
| Media | http://localhost/api-docs/media/ |

</details>

## Sécurité et confidentialité

- Les endpoints protégés exigent un JWT.
- Chaque service n'accepte que les requêtes venant des origines listées dans sa configuration CORS.
- Chaque compte a un rôle : utilisateur, modérateur ou administrateur. Un administrateur peut créer des comptes avec n'importe quel rôle.
- L'assistant tourne sur un modèle local, donc WeTalk n'envoie aucune conversation à un service d'IA externe.
- Vous hébergez WeTalk vous-même, et vos données restent dans vos propres bases.
