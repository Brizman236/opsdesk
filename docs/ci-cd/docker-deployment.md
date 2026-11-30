# Docker et validation du déploiement — OpsDesk

## 1. Objectif du laboratoire

Cette étape suit le parcours d'une application depuis son empaquetage jusqu'à son exécution à partir d'une image publiée. L'objectif est de comprendre les rôles du Dockerfile, de Docker Compose, de GitHub Actions et du registre Docker Hub, sans chercher à construire une plateforme de production complexe.

Une **image** est un artefact construit à partir d'instructions et de fichiers; elle sert de modèle reproductible. Un **conteneur** est une instance en cours d'exécution de cette image, avec son propre processus et son environnement. Construire ou télécharger une image ne démarre donc pas l'application.

## 2. Construction de l'image

Le Dockerfile part de `node:24-alpine`. Cette image de base fournit Node.js 24 sur Alpine Linux; les instructions suivantes ajoutent les éléments propres à OpsDesk. Les instructions de construction forment des couches d'image. La copie des manifestes npm et l'installation des dépendances précèdent la copie du reste de l'application, ce qui permet de réutiliser les couches de dépendances lorsque seuls les fichiers applicatifs changent.

Les principaux choix sont les suivants :

| Instruction ou choix | Rôle |
|---|---|
| `FROM node:24-alpine` | Fournir Node.js 24 et un système de base Alpine. |
| `WORKDIR /app` | Définir le répertoire de travail des prochaines instructions et du processus. |
| Création de `nodejs`, puis `USER nodejs` | Exécuter les instructions suivantes et l'application sans être root. Un utilisateur non privilégié limite les privilèges du processus en cas de problème; ce choix ne remplace pas les autres contrôles de sécurité. |
| `COPY package*.json .` puis `npm ci --omit=dev` | Installer à partir du manifeste et du lockfile sans embarquer les dépendances de développement. Les outils de développement ne sont pas nécessaires à l'exécution normale de l'API. |
| `COPY . .` | Copier le code et les fichiers de l'application dans l'image. `.dockerignore` exclut notamment `.env`, `node_modules` et `.git` du contexte envoyé à Docker. |
| `EXPOSE 3000` | Déclarer le port utilisé par l'application dans le conteneur; cette instruction ne publie pas à elle seule le port sur l'hôte. |
| `CMD ["npm", "start"]` | Démarrer l'application avec le script `start` du projet. |

Le Dockerfile décrit comment construire une image. Docker Compose décrit comment configurer et démarrer ensemble plusieurs services à partir d'images, de volumes, de ports et de variables d'environnement.

## 3. Environnement Docker Compose

Le `compose.yaml` versionné décrit deux services :

- `app`, construit à partir du Dockerfile et destiné à exécuter l'API OpsDesk;
- `db`, basé sur PostgreSQL 17.6 Alpine.

Compose crée un réseau pour le projet. Les conteneurs de ce réseau peuvent communiquer entre eux et résoudre les noms de services par DNS. L'application doit donc utiliser `db` comme nom d'hôte PostgreSQL sur le réseau interne, plutôt que `localhost` : dans un conteneur, `localhost` désigne ce même conteneur.

Les variables `POSTGRES_DB`, `POSTGRES_USER` et `POSTGRES_PASSWORD` configurent PostgreSQL; le service `app` reçoit les variables du fichier `.env`. La configuration est ainsi séparée de l'image. Les valeurs d'environnement appropriées doivent correspondre à l'environnement d'exécution : une adresse de base destinée à une application lancée sur l'hôte n'est pas nécessairement celle à utiliser depuis le conteneur `app`.

### Ports internes et ports de l'hôte

Le port interne est celui sur lequel un service écoute dans son conteneur. Une publication de port associe un port de l'hôte à ce port interne :

- l'API écoute sur le port 3000 du conteneur `app`, publié sur le port 3000 de l'hôte;
- PostgreSQL écoute sur le port 5432 du conteneur `db`, publié sur `127.0.0.1:5432` de l'hôte dans la configuration versionnée.

Les conteneurs se joignent directement sur le réseau Compose, par exemple `db:5432`; la publication vers l'hôte sert aux clients exécutés hors de ce réseau.

### Persistance et disponibilité de PostgreSQL

Le volume nommé `opsdesk_postgres_data` est monté sur le répertoire de données PostgreSQL. Il conserve les données au-delà de la suppression ou du remplacement du conteneur de base; les données ne résident donc pas seulement dans la couche éphémère du conteneur.

Le service `db` définit un healthcheck fondé sur `pg_isready`. Un healthcheck indique si la base répond au contrôle configuré. Pour attendre que ce contrôle soit réussi avant de démarrer l'application, Compose doit exprimer une dépendance conditionnée à l'état `healthy`.

**État du fichier versionné :** `app` déclare actuellement `depends_on: - db`. Cette forme ordonne le démarrage des services, mais n'attend pas l'état `healthy`. Il ne faut donc pas interpréter le healthcheck présent comme une dépendance effective à l'état sain dans cette version du fichier.

## 4. Publication de l'image

Le workflow `.github/workflows/opsdesk-ci.yml` valide d'abord le code, puis exécute les tests avec un service PostgreSQL et ses migrations. Après la réussite de ces deux jobs, il construit l'image et la publie sur Docker Hub. Les étapes et leurs limites sont détaillées dans la [documentation de la pipeline](./ci-pipeline.md).

Deux références sont publiées : `latest`, pratique mais susceptible d'évoluer, et le SHA du commit GitHub, qui rattache une image au commit ayant déclenché la construction. Le registre d'images est le service distant où les images sont stockées et depuis lequel elles peuvent être récupérées pour un déploiement.

## 5. Scénario de validation réalisé

Le scénario rapporté pendant le laboratoire s'est déroulé ainsi :

1. Récupération de l'image publiée depuis Docker Hub.
2. Démarrage de l'environnement comprenant l'API et PostgreSQL avec Docker Compose.
3. Vérification de `GET /health`, qui a répondu avec le statut HTTP 200.
4. Première tentative de création d'un ticket dans l'environnement de test. La requête a révélé que la table `tickets` n'existait pas.
5. Analyse de l'erreur PostgreSQL `42P01` (`undefined_table`) : la base était joignable, mais son schéma n'avait pas encore été créé.
6. Identification de la migration comme étape préalable nécessaire. Les fichiers de migration Drizzle versionnés définissent les changements de schéma; `npm run db:migrate` les applique à la base cible avant l'utilisation des tables par l'application.
7. Simplification de l'architecture de test : les services temporaires `db-test` et `app-test`, utilisés pour les tests d'intégration locaux, ont été abandonnés au profit d'un environnement Compose unique pour `app` et `db`.
8. Validation de cet environnement Compose unique.
9. Création réussie d'un ticket, puis vérification de sa persistance dans PostgreSQL.

L'erreur initiale a servi au diagnostic : elle a distingué un endpoint de santé répondant d'un schéma de base prêt pour les opérations métier. La vérification finale du ticket a validé le parcours HTTP et l'écriture en base, au-delà du simple démarrage des conteneurs.

Les tests d'intégration GitHub Actions et ce déploiement local ont des objectifs différents. En CI, PostgreSQL est un service isolé pour le job; les migrations sont appliquées avant les tests automatisés. Compose sert à démarrer l'environnement local d'exécution et à vérifier le comportement de l'application et la persistance entre services.

### Éléments à rapprocher du Compose versionné

Le scénario de validation décrit une récupération de l'image publiée, mais le `compose.yaml` versionné configure actuellement `app` avec `build` à partir des fichiers locaux, et non avec une référence `image` à Docker Hub. De même, `.env.example` donne une adresse PostgreSQL sur `127.0.0.1`, alors que l'application conteneurisée doit joindre le service par le nom `db`. Ces écarts ne permettent pas de conclure, à partir des fichiers seuls, quelle configuration exacte a été utilisée pendant la validation.

Le démarrage du conteneur `app` lance `npm start`; le Dockerfile ne lance pas les migrations. Il faut donc s'assurer que `npm run db:migrate` a été exécuté contre la base cible avant le démarrage qui utilise le schéma.

## 6. Bilan pédagogique

Ce laboratoire a permis de pratiquer et de comprendre comment :

- construire une image Docker pour une application Node.js;
- réduire les privilèges du processus en exécutant le conteneur avec un utilisateur non-root;
- orchestrer l'API et PostgreSQL avec Docker Compose;
- conserver les données PostgreSQL avec un volume nommé;
- publier et récupérer une image depuis un registre;
- relier validation CI, tests, publication d'image et exécution locale;
- diagnostiquer un problème de schéma de base de données à partir de l'erreur `42P01`;
- vérifier le fonctionnement réel d'une application déployée, y compris la création et la persistance d'un ticket.

Ce laboratoire constitue une première étape vers la compréhension de la chaîne de livraison logicielle. Des contrôles de sécurité supplémentaires pourront être étudiés ultérieurement; ils ne sont pas présentés ici comme ayant été mis en place.
