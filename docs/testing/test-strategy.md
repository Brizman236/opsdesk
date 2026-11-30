# Stratégie de tests — OpsDesk

## 1. État actuel

Les tests automatisés utilisent le module natif `node:test` de Node.js et se lancent avec :

```sh
npm test
```

Les tests du cycle de vie du serveur se trouvent dans `test/server-lifecycle.test.js`. Ils couvrent :

- `SIGTERM` : une requête HTTP active se termine avant la fermeture du pool; des signaux répétés ne déclenchent qu'une seule fermeture.
- `SIGINT` : une erreur de `pool.end()` est signalée et entraîne un code de sortie non nul.
- Dépassement du délai : le test vérifie l'interruption du client, la fermeture du pool simulé et la terminaison du processus après le déclenchement du délai de grâce.

Le délai de 30 secondes est raccourci dans le test pour éviter d'attendre aussi longtemps. Le serveur HTTP et le pool PostgreSQL sont simulés dans ces tests de cycle de vie : ils ne requièrent pas de base de données et ne valident ni les routes réelles ni les échanges avec PostgreSQL.

Le fichier `test/tickets.integration.test.js` contient également un test d'intégration qui démarre l'application Express et utilise une vraie base PostgreSQL. Il vérifie qu'un ticket créé par `POST /api/tickets` est bien enregistré. Ce test a besoin d'une base accessible via `TEST_DATABASE_URL` et des migrations appliquées.

Le workflow GitHub Actions démarre un service PostgreSQL dédié, applique les migrations avec `npm run db:migrate` puis exécute `npm test`. Cet environnement CI est isolé du déploiement local avec Docker Compose.

## 2. Cycle de vie du serveur

`src/app.js` configure et exporte l'application Express sans démarrer de serveur. `src/server.js` démarre le serveur HTTP et orchestre l'arrêt sur `SIGINT` et `SIGTERM`. Lors d'un arrêt gracieux, il cesse d'accepter de nouvelles connexions, attend la fin des requêtes en cours, puis ferme le pool centralisé avec `pool.end()`. L'arrêt est idempotent.

Après 30 secondes, le code prévoit de fermer les connexions HTTP restantes et de fermer le pool. La couverture actuelle vérifie l'interruption de la requête simulée et la fin du processus, mais ne prouve pas directement que `server.closeAllConnections()` a été appelé. Le garde-fou de cette fermeture dépend de `server.listening`, qui devient faux après l'appel à `server.close()`; ce chemin doit donc être confirmé avant de considérer la fermeture forcée comme garantie.

## 3. Limites

La suite ne constitue pas une couverture complète de la logique applicative. Le test d'intégration vérifie le parcours principal de création et de persistance d'un ticket, mais ne couvre pas tous les endpoints, toutes les erreurs ni tous les scénarios fonctionnels.

Les tests du cycle de vie utilisent des ressources simulées; ils ne remplacent pas un test de l'application réellement déployée. Inversement, les tests d'intégration CI ne vérifient pas le démarrage de l'image publiée dans Docker Compose.
