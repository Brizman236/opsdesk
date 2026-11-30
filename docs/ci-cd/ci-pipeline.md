# Pipeline CI/CD — OpsDesk

## 1. Objectif et déclenchement

Le workflow GitHub Actions `.github/workflows/opsdesk-ci.yml` contrôle les changements et publie l'image Docker d'OpsDesk. Il est déclenché sur les Pull Requests vers `main`, les pushs sur `main` et manuellement avec `workflow_dispatch`.

La publication n'est lancée qu'après la réussite de la validation et des tests :

```mermaid
flowchart LR
    A[Push sur main] --> B[validate]
    B --> C[test avec PostgreSQL]
    C --> D[Construction de l'image]
    D --> E[Authentification Docker Hub]
    E --> F[Publication des tags]
```

Le workflow définit trois jobs dépendants : `validate`, `test`, puis `push_to_registry`.

## 2. Validation du code

Le job `validate` s'exécute sur un runner GitHub `ubuntu-latest` avec Node.js 24. Il récupère le dépôt, installe les dépendances avec `npm ci --omit=dev`, puis lance `node --check` sur les fichiers JavaScript de `src/`.

`npm ci` installe les versions enregistrées dans `package-lock.json`. L'option `--omit=dev` laisse de côté les dépendances de développement, qui ne sont pas nécessaires à cette vérification syntaxique.

## 3. Tests automatisés avec PostgreSQL

Le job `test` attend la réussite de `validate`. Il démarre un service PostgreSQL 17.6 dédié au job, vérifie sa disponibilité avec `pg_isready`, installe les dépendances nécessaires aux tests, applique les migrations avec `npm run db:migrate`, puis exécute `npm test`.

Ces tests couvrent notamment le parcours réel de création d'un ticket par `POST /api/tickets` et vérifient sa persistance dans PostgreSQL. La base du job CI est un environnement de test séparé : elle ne remplace pas la base lancée localement avec Docker Compose.

## 4. Construction et publication sur Docker Hub

Le job `push_to_registry` ne démarre qu'après la réussite de `validate` et `test`. Il construit l'image à partir du dépôt et du Dockerfile, s'authentifie sur Docker Hub avec `docker/login-action`, puis publie deux tags avec `docker/build-push-action`.

L'identifiant de connexion est lu dans la variable GitHub `DOCKER_USERNAME` et le jeton dans le secret `DOCKERHUB_TOKEN`. Les valeurs sensibles ne sont pas intégrées au dépôt.

Les tags publiés sont :

| Tag | Signification |
|---|---|
| `latest` | Référence pratique à l'image publiée comme dernière version. Elle peut désigner une image différente après une nouvelle publication. |
| `${{ github.sha }}` | SHA du commit à l'origine de l'exécution. Il permet de retrouver le code source correspondant à une version précise de l'image. |

Un registre comme Docker Hub conserve et distribue des images. Le tag SHA facilite la traçabilité entre commit, image et déploiement, contrairement à `latest` qui est une référence mobile. Le tag identifie le commit, mais son caractère immuable dépend des règles appliquées au registre.

## 5. CI, tests et déploiement local

Les tests exécutés dans GitHub Actions vérifient l'application contre une base PostgreSQL créée pour le job et migrée avant les tests. Le déploiement local avec Compose est un autre environnement : il démarre les services `app` et `db`, et ses données sont conservées dans un volume nommé.

La réussite des tests CI ne signifie donc pas que l'image a été démarrée dans Compose ni qu'un déploiement a été effectué. Le scénario de conteneurisation et de validation locale est décrit dans [Docker et validation du déploiement](./docker-deployment.md).

## 6. Garanties et limites

Le workflow actuel automatise la validation syntaxique, les tests avec PostgreSQL et la construction/publication de l'image. Il ne lance pas de déploiement après la publication. Il ne réalise pas non plus d'analyse de vulnérabilités du code, des dépendances ou de l'image, ni de test de démarrage de l'image construite.

Ce pipeline constitue une première chaîne de livraison : les changements validés et testés peuvent produire une image identifiable dans un registre. Il ne constitue pas à lui seul une qualification de production.
