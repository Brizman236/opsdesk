# OpsDesk

OpsDesk est une API REST de gestion de tickets de support informatique développée avec Node.js, Express et PostgreSQL.

Le projet sert de démonstrateur concret pour le développement backend et les pratiques DevOps/DevSecOps : conteneurisation, migrations, tests automatisés, intégration continue, publication d'images et analyse de sécurité. Il ne s'agit pas d'une application SaaS complète ni d'un système prêt pour un déploiement de production.

## 1. Présentation

OpsDesk expose actuellement un endpoint de santé et un endpoint de création de tickets. Les données sont persistées dans PostgreSQL à travers Drizzle ORM.

Le dépôt illustre également :

- l'organisation d'une API Express en routes, contrôleurs, services et repositories ;
- l'exécution locale de l'application et de PostgreSQL ;
- la construction d'une image Docker ;
- l'exécution des tests et de la publication via GitHub Actions ;
- l'analyse et le durcissement progressif d'une image conteneurisée.

## 2. Fonctionnalités actuelles

| Fonctionnalité | État |
|---|---|
| Vérification de disponibilité de l'API | Implémentée : `GET /health` |
| Création et persistance d'un ticket | Implémentée : `POST /api/tickets` |
| Validation des champs du ticket | Implémentée côté applicatif |
| Migrations de base PostgreSQL | Implémentées avec Drizzle Kit |
| Arrêt gracieux de l'API | Implémenté pour `SIGINT` et `SIGTERM` |
| Tests du cycle de vie du serveur | Implémentés avec des ressources simulées |
| Test d'intégration HTTP/PostgreSQL | Implémenté pour la création d'un ticket |
| Construction et publication d'une image Docker | Implémentées dans GitHub Actions |

À ce stade, le dépôt ne fournit pas d'interface graphique, d'authentification, de liste de tickets, de consultation par identifiant ni de modification du statut. Ces capacités ne sont pas présentées comme disponibles.

## 3. Stack technique

| Technologie | Rôle |
|---|---|
| Node.js 24 | Exécution de l'application |
| Express 5 | Serveur HTTP, routes et middlewares |
| PostgreSQL 17.6 | Base de données relationnelle |
| Drizzle ORM | Requêtes SQL et accès aux données |
| Drizzle Kit | Génération et application des migrations |
| `node:test` | Tests du cycle de vie et tests d'intégration |
| Docker | Construction de l'image applicative |
| Docker Compose | Exécution locale de l'API et de PostgreSQL |
| GitHub Actions | Validation, tests et publication |
| Docker Hub | Registre de publication des images |

Les dépendances déclarées et les scripts npm sont définis dans [`package.json`](package.json).

## 4. Architecture

Une requête HTTP suit actuellement les couches suivantes :

```mermaid
flowchart LR
    A[Client HTTP] --> B[API Express]
    B --> C[Routes]
    C --> D[Controllers]
    D --> E[Services]
    E --> F[Repositories]
    F --> G[Drizzle ORM]
    G --> H[(PostgreSQL)]
```

| Couche | Responsabilité |
|---|---|
| Routes | Associe les méthodes et chemins HTTP aux contrôleurs |
| Contrôleurs | Reçoit la requête et applique le contrat HTTP |
| Services | Porte la logique du cas d'utilisation |
| Repositories | Encapsule l'écriture PostgreSQL |
| Drizzle ORM | Traduit les opérations définies par le schéma |
| PostgreSQL | Persiste les tickets |

`src/app.js` configure Express et exporte l'application sans démarrer le serveur. `src/server.js` démarre HTTP, gère `SIGINT` et `SIGTERM`, attend les requêtes actives puis ferme le pool PostgreSQL. Après 30 secondes, le processus peut interrompre le serveur et fermer les connexions restantes.

Le schéma applicatif est décrit dans [`src/db/schema.js`](src/db/schema.js). Les migrations versionnées sont conservées dans [`drizzle/`](drizzle/).

## 5. Démarrage rapide

### Prérequis

- Git.
- Node.js 24.
- npm.
- Docker avec Docker Compose pour les parcours PostgreSQL et conteneurisés.

### Exécution locale avec PostgreSQL

1. Copier le fichier d'environnement :

```sh
cp .env.example .env
```

2. Définir dans `.env` un mot de passe local, puis utiliser la même valeur dans `DATABASE_URL` :

```dotenv
POSTGRES_DB=opsdesk
POSTGRES_USER=opsdesk
POSTGRES_PASSWORD=replace_with_a_local_password
DATABASE_URL=postgresql://opsdesk:replace_with_a_local_password@127.0.0.1:5432/opsdesk
```

`127.0.0.1` est adapté à une application Node.js exécutée directement sur l'hôte.

3. Installer les dépendances :

```sh
npm ci
```

4. Démarrer uniquement PostgreSQL :

```sh
docker compose up -d db
docker compose ps
docker compose exec db sh -c 'pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

5. Appliquer les migrations :

```sh
npm run db:migrate
```

Après une modification de `src/db/schema.js`, les nouvelles migrations peuvent être générées avec :

```sh
npm run db:generate
```

Cette commande génère le SQL versionné sans modifier automatiquement la base.

6. Démarrer l'API :

```sh
npm run dev
# ou
npm start
```

7. Vérifier l'état :

```sh
curl -i http://localhost:3000/health
```

Le volume Docker nommé `opsdesk_postgres_data` conserve les données lorsque les conteneurs sont arrêtés ou remplacés. `docker compose down -v` supprime ce volume et ses données.

### Exécution avec Docker Compose

Le fichier `compose.yaml` démarre deux services :

- `db` : PostgreSQL 17.6 Alpine ;
- `app` : API construite depuis le `Dockerfile`.

Une application exécutée dans le conteneur `app` doit joindre PostgreSQL via le nom de service Compose `db`, pas via `127.0.0.1`. Exemple :

```dotenv
DATABASE_URL=postgresql://opsdesk:replace_with_a_local_password@db:5432/opsdesk
```

Cette variable doit être cohérente avec `POSTGRES_DB`, `POSTGRES_USER` et `POSTGRES_PASSWORD`.

Docker Compose ne lance pas automatiquement les migrations. Avec PostgreSQL démarré et publié sur l'hôte, appliquer les migrations depuis l'hôte avant de démarrer puis d'utiliser l'API :

```sh
docker compose up -d db
npm run db:migrate
docker compose up -d app
```

Le service `db` dispose d'un healthcheck `pg_isready`, mais la forme actuelle `depends_on: - db` ordonne le démarrage sans attendre l'état `healthy`.

## 6. API

### Endpoints disponibles

| Méthode | Chemin | Succès | Description |
|---|---|---|---|
| `GET` | `/health` | `200` | Indique que l'API répond |
| `POST` | `/api/tickets` | `201` | Crée et persiste un ticket |

#### Vérifier l'API

```sh
curl -i http://localhost:3000/health
```

Réponse attendue :

```json
{
  "status": "ok",
  "service": "opsdesk-api"
}
```

#### Créer un ticket

```sh
curl -i http://localhost:3000/api/tickets \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "Ada Lovelace",
    "email": "ada@example.com",
    "subject": "Accès au VPN",
    "description": "Je ne parviens pas à me connecter au VPN depuis ce matin."
  }'
```

Une réussite retourne `201 Created` avec le ticket dans `data`. PostgreSQL fournit `id`, `status` et `created_at`; le client ne doit pas définir ces champs.

| Champ | Format | Contraintes |
|---|---|---|
| `name` | Chaîne | 2 à 100 caractères |
| `email` | Chaîne | 3 à 254 caractères, format courant attendu |
| `subject` | Chaîne | 5 à 150 caractères |
| `description` | Chaîne | 10 à 5000 caractères |

Les espaces aux extrémités sont retirés avant validation. Aucun champ inconnu n'est accepté.

| Situation | Statut |
|---|---|
| JSON mal formé | `400` |
| Contrat JSON invalide | `422` |
| Erreur interne | `500` |
| Indisponibilité temporaire reconnue de PostgreSQL | `503` |

Exemple de requête invalide :

```sh
curl -i http://localhost:3000/api/tickets \
  -H 'Content-Type: application/json' \
  -d '{"name":'
```

## 7. Conteneurisation

Le Dockerfile construit une image Node.js 24 Alpine :

- met à jour les paquets Alpine ;
- installe globalement la dernière version publiée de npm ;
- crée un utilisateur non-root `nodejs` ;
- installe les dépendances de production avec `npm ci --omit=dev` ;
- copie les fichiers applicatifs ;
- déclare le port `3000` ;
- démarre l'application avec `node src/server.js`.

L'utilisateur non-root réduit les privilèges du processus applicatif. Il ne remplace pas les contrôles applicatifs, les mises à jour de composants ni les analyses de sécurité.

Docker Compose configure :

- `app` : API publiée sur le port hôte `3000` ;
- `db` : PostgreSQL publié sur `127.0.0.1:5432` ;
- `opsdesk_postgres_data` : volume nommé pour les données PostgreSQL.

Le registre Docker Hub reçoit les images construites par GitHub Actions. Deux références sont publiées :

| Tag | Usage |
|---|---|
| `latest` | Référence pratique, susceptible d'évoluer |
| SHA du commit GitHub | Rattache l'image au commit ayant déclenché la construction |

Docker Hub est utilisé comme registre de publication. Le workflow ne déclenche pas de déploiement sur un environnement applicatif.

## 8. CI/CD

Le workflow `.github/workflows/opsdesk-ci.yml` est déclenché sur les Pull Requests vers `main`, les pushes sur `main` et une exécution manuelle.

```mermaid
flowchart LR
    A[Pull Request ou Push main] --> B[validate]
    B --> C[test avec PostgreSQL]
    C --> D[push_to_registry]
    D --> E[Docker Hub]
```

| Job | Vérifications réalisées |
|---|---|
| `validate` | Node.js 24, `npm ci --omit=dev`, syntaxe JavaScript de `src/` |
| `test` | PostgreSQL 17.6, migrations Drizzle, `npm test` |
| `push_to_registry` | Construction Docker, connexion Docker Hub, publication `latest` et SHA |

Les tests CI démarrent une base PostgreSQL dédiée au job et appliquent les migrations avant d'exécuter la suite.

La suite couvre les tests du cycle de vie avec ressources simulées et un test d'intégration qui vérifie la création puis la persistance d'un ticket. Elle ne vérifie pas tous les scénarios applicatifs ni le démarrage de l'image dans Docker Compose.

Le workflow ne réalise pas actuellement :

- de déploiement après la publication ;
- de SAST ;
- de SCA automatisé ;
- de secret scanning ;
- d'analyse automatisée de l'image dans GitHub Actions ;
- de test de démarrage de l'image construite ;
- de génération SBOM, de signature ou d'attestation.

La documentation du ruleset GitHub mentionne une configuration d'ancien nom de status check `build`, tandis que le workflow actuel nomme son job `validate`. Sans vérification de la configuration GitHub active, il n'est pas possible d'affirmer que `validate` est imposé comme statut obligatoire avant fusion.

## 9. Sécurité

Les mesures suivantes sont présentes dans les fichiers actuels du dépôt :

- validation stricte du type, des longueurs et des champs autorisés pour les tickets ;
- désactivation de l'en-tête Express `x-powered-by` ;
- gestion centralisée des erreurs sans exposer les détails PostgreSQL ;
- journalisation des erreurs limitée à des informations techniques non liées aux valeurs soumises ;
- exécution Docker sous l'utilisateur non-root `nodejs` ;
- dépendances de production installées avec `npm ci --omit=dev` ;
- mises à jour explicites des paquets Alpine dans le Dockerfile ;
- secrets et fichiers locaux exclus du contexte Docker et du suivi Git ;
- séparation entre variables utilisées pour l'application sur l'hôte et dans Compose.

Des analyses de sécurité ont également été réalisées hors de la CI actuelle :

- un audit `npm audit --omit=dev` visant les dépendances de production déclarées par l'application a retourné zéro vulnérabilité ;
- cette vérification ne couvre pas nécessairement tous les paquets présents dans l'image ;
- une analyse initiale Trivy a rapporté des vulnérabilités Alpine et Node.js ;
- après mise à jour des paquets Alpine, un scan documenté a rapporté zéro vulnérabilité OS ;
- le même rapport Trivy documentait cinq vulnérabilités Node résiduelles : deux concernant `glob`, deux concernant `minimatch` et une concernant `tar`, avec quatre alertes MEDIUM et une HIGH.

Ces cinq alertes sont localisées dans l'arborescence globale du CLI npm selon le rapport observé, distincte des dépendances applicatives sous `app/node_modules`. Elles restent des vulnérabilités détectées dans le scan ; leur présence ne démontre ni leur exploitabilité ni leur absence d'exploitation dans un contexte donné.

Les audits npm et les scans Trivy ne sont pas intégrés comme contrôles bloquants du pipeline GitHub Actions actuel. Les résultats doivent être associés à une image, une base d'avis et une date précises pour rester interprétables.

La méthodologie, les résultats détaillés et les risques résiduels sont documentés dans [`docs/docker-image-hardening.md`](docs/docker-image-hardening.md).

## 10. Structure du dépôt

```text
src/                    Application Express et couches backend
test/                   Tests du cycle de vie et test d'intégration
drizzle/                Migrations SQL et métadonnées Drizzle
docs/                   Architecture, tests, CI/CD et sécurité
.github/workflows/      Workflows GitHub Actions
Dockerfile              Construction de l'image applicative
compose.yaml            Services app et db
.env.example            Variables d'environnement locales
package.json            Dépendances et scripts npm
```

## 11. Documentation complémentaire

| Sujet | Document |
|---|---|
| Contexte du projet | [`docs/project-context.md`](docs/project-context.md) |
| Architecture détaillée | [`docs/architecture.md`](docs/architecture.md) |
| Stratégie de tests | [`docs/testing/test-strategy.md`](docs/testing/test-strategy.md) |
| Pipeline CI/CD | [`docs/ci-cd/ci-pipeline.md`](docs/ci-cd/ci-pipeline.md) |
| Docker et validation du déploiement | [`docs/ci-cd/docker-deployment.md`](docs/ci-cd/docker-deployment.md) |
| Protection de la branche principale | [`docs/branch-protection.md`](docs/branch-protection.md) |
| Analyse et durcissement Docker | [`docs/docker-image-hardening.md`](docs/docker-image-hardening.md) |
| Roadmap DevOps/DevSecOps | [`docs/ci-cd/roadmap.md`](docs/ci-cd/roadmap.md) |

Les rapports bruts des analyses Trivy sont également conservés dans [`docs/trivy_reports/`](docs/trivy_reports/).

## 12. Roadmap

Les orientations suivantes sont envisagées dans la documentation du projet, mais ne sont pas toutes réalisées :

| Évolution envisagée | État actuel |
|---|---|
| GitHub Actions et tests automatisés | Réalisé |
| Dockerfile, Docker Compose et publication Docker Hub | Réalisé |
| Analyse et durcissement manuel de l'image | Réalisé partiellement et documenté |
| Analyses SAST, SCA et secret scanning | Envisagé, non intégré au workflow actuel |
| Analyse automatisée des images | Envisagée, non intégrée au workflow actuel |
| SBOM, signature et attestations | Envisagés |
| GitHub Container Registry | Envisagé |
| Cluster Kubernetes local | Envisagé |
| Déploiement continu sur Kubernetes | Envisagé |
| RBAC, NetworkPolicies et Security Context | Envisagés |
| Observabilité et détection des incidents | Envisagées |
| Extension vers des environnements AWS sécurisés | Envisagée |
