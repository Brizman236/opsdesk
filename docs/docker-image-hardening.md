# Analyse et durcissement de l'image Docker OpsDesk

## 1. Contexte et objectifs

Ce document retrace l'analyse de sécurité et les mesures de durcissement observées sur l'image Docker d'OpsDesk. Le travail a consisté à examiner les composants du système Alpine, les dépendances Node.js présentes dans l'image et les dépendances embarquées par le CLI npm, puis à appliquer les mises à jour disponibles sans introduire de mise à niveau majeure applicative non évaluée.

L'objectif n'était pas de faire disparaître artificiellement toutes les alertes d'un scanner. Il s'agissait de réduire les vulnérabilités corrigibles, d'identifier le périmètre concerné par les autres alertes et de documenter les risques qui restent à évaluer.

Les éléments présentés distinguent :

- **les résultats des rapports** : données directement visibles dans les rapports Trivy conservés dans le dépôt ;
- **les vérifications complémentaires** : résultats d'audits npm, de l'inspection de l'arbre npm et de la compatibilité des versions, consignés dans les notes du travail mais pas accompagnés d'un rapport exporté dans le dépôt ;
- **les interprétations et décisions** : conclusions de portée limitée, qui ne remplacent pas une analyse d'exploitabilité.

Les dates et l'ordre calendaire exact des opérations sont **à confirmer** : les rapports fournis ne portent pas de date exploitable.

## 2. Architecture et état initial de l'image

### Dockerfile initial

La version initiale suivie par Git partait de `node:24-alpine`. Elle créait un utilisateur système `nodejs`, exécutait ensuite les instructions sous cet utilisateur, installait les dépendances sans celles de développement, copiait l'application dans `/app`, exposait le port 3000 et lançait le script npm `start`.

| Élément initial | État observé |
|---|---|
| Image de base | `node:24-alpine` |
| Utilisateur applicatif | Utilisateur non privilégié `nodejs` |
| Dépendances installées | `npm ci --omit=dev` |
| Copie des fichiers | Manifestes npm, puis fichiers de l'application, avec propriété `nodejs:nodejs` |
| Répertoire de travail | `/app` |
| Port déclaré | `3000` |
| Démarrage initial | `CMD [ "npm", "start" ]` |
| Mise à jour explicite d'Alpine/npm | Absente du Dockerfile initial |

L'exécution sous un utilisateur non-root réduit les privilèges du processus applicatif, mais ne corrige pas les vulnérabilités des bibliothèques ni celles du système de base. `npm ci --omit=dev` exclut les dépendances de développement de l'installation applicative ; cela n'exclut pas les paquets npm installés globalement avec Node.js, notamment npm lui-même.

Le rapport initial porte sur l'image `brizman236/opsdesk:4f66de19b84d58d4a2b184a887b53c4c5892dd23`. Il s'agit de la référence avant les mises à jour des paquets Alpine.
Une première image locale avait également été construite pour l'analyse ; son nom local exact et sa correspondance avec la référence du rapport sont à confirmer, car ils ne sont pas indiqués dans le fichier v1.

## 3. Méthodologie d'analyse

Deux rapports Trivy constituent les sources de référence pour les résultats avant/après des scans :

- [Rapport Trivy v1 — état initial](./trivy_reports/Report%20Summary%20v1.txt) : scan avant la mise à jour des paquets Alpine.
- [Rapport Trivy v2 — après `apk upgrade`](./trivy_reports/Report%20Summary%20v2%20-%20After%20apk%20upgrad.txt) : scan de l'image locale après la mise à jour Alpine. Il indique encore cinq vulnérabilités dans les paquets npm. Le fichier ne consigne pas la version de npm lui-même ; l'association exacte de ce scan à l'étape d'installation de npm 12.2.3 n'est donc pas établie par le rapport seul.

Les rapports classent les composants en deux catégories pertinentes ici :

- **Alpine** : paquets système de l'image de base ;
- **Node.js (`node-pkg`)** : paquets JavaScript découverts dans l'image. Le scan peut inclure les dépendances de l'application **et** celles d'outils présents dans l'image, tels que le CLI npm.

En complément, les commandes d'audit npm et d'inspection de l'arbre global ont été utilisées, notamment `npm audit --omit=dev` et `npm ls -g glob minimatch tar --all`. Ces résultats couvrent un périmètre et une base de données différents de ceux de Trivy. Les vérifications complémentaires n'ont pas toutes un rapport brut archivé ici ; lorsqu'un détail n'est pas présent dans les deux rapports Trivy, il est signalé comme information complémentaire du travail.

Une alerte de scanner signifie qu'une version détectée correspond à un avis de vulnérabilité. La présence d'une **version corrigée** dans le rapport signifie qu'un correctif est publié pour cette vulnérabilité. Cela ne signifie pas que le correctif est déjà installé : il faut comparer la version installée à la version corrigée, puis rescanner l'image reconstruite.

## 4. Résultats des premières analyses

### Scan Trivy initial — paquets Alpine

Le rapport v1 indique **28 occurrences de vulnérabilités OS** dans Alpine 3.24.4 : 5 UNKNOWN, 8 LOW, 11 MEDIUM, 4 HIGH et aucune CRITICAL. Les mêmes avis OpenSSL sont rapportés pour `libcrypto3` et `libssl3`, ce qui explique que le nombre d'occurrences soit supérieur au nombre d'avis distincts.

| Paquet(s) détecté(s) | Version installée | Avis associés dans le rapport v1 | Sévérités reportées |
|---|---:|---|---|
| `busybox`, `busybox-binsh`, `ssl_client` | `1.37.0-r31` | `CVE-2026-140044` | UNKNOWN |
| `libcrypto3`, `libssl3` | `3.5.9-r0` | HIGH : `CVE-2026-107494`, `CVE-2026-124709` ; MEDIUM : `CVE-2026-107496`, `CVE-2026-121482`, `CVE-2026-84786`, `CVE-2026-95691`, `CVE-2026-95692` ; LOW : `CVE-2026-107493`, `CVE-2026-84785`, `CVE-2026-88822`, `CVE-2026-88823` ; UNKNOWN : `CVE-2026-120666` | Les mêmes avis sont comptabilisés pour chacun des deux paquets |
| `zlib` | `1.3.2-r1` | `CVE-2026-4738` | MEDIUM |

Le rapport fournit notamment `1.37.0-r32` comme version corrigée pour BusyBox, `3.5.10-r0` pour plusieurs avis OpenSSL et `1.4-r0` pour zlib. Pour certains avis OpenSSL, la version corrigée minimale affichée est antérieure à la version Alpine finalement installée. Les valeurs d'avis et de correctifs doivent être lues dans le contexte du paquet et du rapport, plutôt que résumées comme une unique version corrigée pour tout OpenSSL.

### Scan Trivy initial — paquets Node.js

Le rapport v1 recense **22 vulnérabilités Node.js** : 1 LOW, 14 MEDIUM, 7 HIGH et aucune CRITICAL. Les dépendances de l'application sous `app/node_modules` ainsi que `app/package.json` sont indiquées à zéro dans ce rapport. Les vulnérabilités Node recensées apparaissent dans le paquetage npm global de l'image.

| Paquet détecté par Trivy | Version | Vulnérabilités reportées | Sévérités |
|---|---:|---|---|
| `brace-expansion` | `5.0.9` | `CVE-2026-102276`, `CVE-2026-102278`, `CVE-2026-102277` | 2 HIGH, 1 MEDIUM |
| `glob` | `13.0.6` | `CVE-2026-118773`, `CVE-2026-137196` | 2 MEDIUM |
| `ip-address` | `10.5.0` | `CVE-2026-101910`, `CVE-2026-101911`, `CVE-2026-101912`, `CVE-2026-101913`, `CVE-2026-111997` | 5 MEDIUM |
| `minimatch` | `10.2.5` | `CVE-2026-118764`, `CVE-2026-140006` | 2 MEDIUM |
| `postcss-selector-parser` | `7.1.4` | `CVE-2026-104844` | 1 MEDIUM |
| `tar` | `7.5.22` | `CVE-2026-140252` | 1 HIGH |
| `undici` | `6.28.0` | `CVE-2026-109383`, `CVE-2026-109869`, `CVE-2026-19534`, `CVE-2026-87018`, `CVE-2026-109924`, `CVE-2026-109932`, `CVE-2026-85024`, `CVE-2026-18540` | 4 HIGH, 3 MEDIUM, 1 LOW |

Le récapitulatif de sévérité global est vérifiable dans le rapport v1. Pour les lignes dont la sévérité est présentée par cellule fusionnée ou difficile à attribuer individuellement, le tableau ci-dessus ne déduit pas de niveau CVE : consulter le rapport original pour l'association exacte. Des versions corrigées sont proposées pour les paquets signalés, mais la présence de celles-ci dans le rapport ne signifie pas qu'elles ont déjà remplacé les versions installées.

### Audit npm de l'application

L'audit initial `npm audit` a remonté des vulnérabilités **MODERATE** dans une chaîne de dépendances de développement comprenant `drizzle-kit`, `@esbuild-kit/esm-loader`, `@esbuild-kit/core-utils` et `esbuild`. La proposition de `npm audit fix --force` entraînait une mise à niveau majeure de `drizzle-kit`. Cette proposition n'a pas été appliquée : elle aurait pu modifier le comportement et la compatibilité de l'outillage sans évaluation préalable.

Les audits `npm audit --omit=dev`, y compris la vérification des dépendances de production de l'application, ont retourné **zéro vulnérabilité**. Ce résultat porte sur les dépendances npm du projet visées par la commande ; il ne signifie pas que tous les paquets Node présents dans l'image, notamment ceux du npm global, sont exempts d'alertes.
La même commande `npm audit --omit=dev` a aussi été utilisée pour vérifier les dépendances de production dans l'image ; cette vérification a également retourné zéro vulnérabilité.

## 5. Modifications et durcissement réalisés

### Mise à jour des paquets Alpine

Le constat issu de l'analyse était que `node:24-alpine` contenait des paquets pour lesquels des correctifs étaient déjà disponibles dans les dépôts Alpine. La vérification a utilisé `apk update` et `apk list -u`, puis les paquets ont été mis à niveau avec `apk upgrade`. Le Dockerfile observé dans le checkout contient maintenant :

```dockerfile
RUN apk update && apk upgrade && apk cache clean
```

Les changements demandés et confirmés par les versions indiquées sont :

| Paquet | Avant | Après |
|---|---:|---:|
| `busybox` | `1.37.0-r31` | `1.37.0-r32` |
| `libcrypto3` | `3.5.9-r0` | `3.5.10-r0` |
| `libssl3` | `3.5.9-r0` | `3.5.10-r0` |
| `zlib` | `1.3.2-r1` | `1.4-r0` |

Le rapport v2, réalisé après ces mises à jour Alpine, indique **zéro vulnérabilité OS**. Il s'agit du résultat observé lors de ce scan précis ; les dépôts Alpine, l'image de base et les avis de sécurité évoluent. Ce résultat ne garantit donc pas que des scans futurs resteront à zéro.

### Mise à jour du CLI npm

Le npm fourni initialement avec l'image a été identifié comme **11.21.3**. Une mise à jour globale a ensuite installé **npm 12.2.3**. La compatibilité de npm 12.2.3 avec Node.js **24.23.0** a été vérifiée avant de retenir cette version.

Dans le Dockerfile actuellement observé, l'instruction est `RUN npm install -g npm@latest`. Lors de la vérification rapportée, `latest` a résolu vers npm 12.2.3. Ce sélecteur n'épingle toutefois pas explicitement cette version : le résultat de futures constructions peut changer avec la publication d'une nouvelle version de npm.

Cette mise à jour n'a pas supprimé les cinq alertes npm qui subsistent dans le rapport v2. Le tableau v2 les situe dans `/usr/local/lib/node_modules/npm/node_modules/`, et non dans les dépendances applicatives OpsDesk :

| Paquet | Version détectée | Vulnérabilités | Sévérité Trivy v2 |
|---|---:|---|---|
| `glob` | `13.0.6` | `CVE-2026-118773`, `CVE-2026-137196` | 2 MEDIUM |
| `minimatch` | `10.2.5` | `CVE-2026-118764`, `CVE-2026-140006` | 2 MEDIUM |
| `tar` | `7.5.22` | `CVE-2026-140252` | 1 HIGH |
| **Total** | | **5 vulnérabilités** | **4 MEDIUM, 1 HIGH** |

Le statut `fixed` figurant dans le rapport signifie que Trivy connaît des versions correctives ; les versions effectivement détectées (`glob` 13.0.6, `minimatch` 10.2.5 et `tar` 7.5.22) restent les versions vulnérables du scan.

## 6. Analyse des dépendances internes de npm

La commande `npm ls -g glob minimatch tar --all` a été utilisée pour examiner l'arbre global des dépendances npm et identifier les outils qui amènent ces paquets dans l'image. L'inspection a fait ressortir notamment :

- `@npmcli/arborist`
- `@npmcli/map-workspaces`
- `@npmcli/package-json`
- `cacache`
- `libnpmdiff`
- `node-gyp`
- `pacote`
- `@sigstore/tuf`

Un paquet **transitif** est une dépendance installée par l'intermédiaire d'un autre paquet : l'application ou npm dépend d'un composant qui, à son tour, dépend d'autres bibliothèques. Ainsi, `glob`, `minimatch` ou `tar` peuvent apparaître dans l'arbre interne de npm sans être des dépendances déclarées par OpsDesk.

Les bibliothèques internes de npm participent aux fonctions du gestionnaire de paquets, par exemple la résolution des dépendances, la lecture de manifests, la gestion du cache, la comparaison de versions, le téléchargement ou le traitement d'archives. Remplacer manuellement un sous-paquet peut violer la plage de versions attendue par ses appelants, modifier des interfaces ou introduire des incompatibilités qui ne seraient pas visibles dans un simple scan. La mise à jour cohérente de ces composants relève d'une version de npm qui les intègre et les teste comme un ensemble.

Le rapport brut de sortie de `npm ls` n'est pas archivé dans le dépôt. La liste ci-dessus restitue les composants identifiés lors de l'analyse ; l'association exacte de chaque version vulnérable à chaque chemin parent est donc **à confirmer** à partir d'une nouvelle sortie complète si une traçabilité chemin-par-chemin est nécessaire.

## 7. Résultats finaux et comparaison avant/après

Le rapport v2 est le scan **après `apk upgrade`**. Son nom de cible et ses résultats ne suffisent pas à établir s'il a été exécuté avant ou après l'installation de npm 12.2.3 ; il ne donne pas la version du CLI npm. Il montre zéro vulnérabilité Alpine et cinq vulnérabilités dans npm. Une vérification complémentaire après la mise à jour vers npm 12.2.3 a également constaté que ces cinq alertes Trivy persistaient. Les résultats d'audits npm de production ci-dessous sont distincts et ne doivent pas être confondus avec les résultats Node-pkg de Trivy.

| Périmètre | Rapport Trivy v1 — initial | Rapport Trivy v2 — après mise à jour Alpine |
|---|---:|---:|
| Alpine OS | 28 (5 UNKNOWN, 8 LOW, 11 MEDIUM, 4 HIGH, 0 CRITICAL) | **0** |
| Node.js total détecté dans l'image | 22 (1 LOW, 14 MEDIUM, 7 HIGH, 0 CRITICAL) | **5** (4 MEDIUM, 1 HIGH) |
| Dépendances sous `app/node_modules` | Toutes les entrées listées à 0 | Toutes les entrées listées à 0 |
| Paquets npm globaux vulnérables montrés | `brace-expansion`, `glob`, `ip-address`, `minimatch`, `postcss-selector-parser`, `tar`, `undici` | `glob`, `minimatch`, `tar` |
| Audit npm de production (`npm audit --omit=dev`) | Résultat complémentaire : 0 vulnérabilité | Résultat complémentaire : 0 vulnérabilité |

La comparaison des rapports montre :

1. **Alpine** : les 28 occurrences OS du v1 ne sont plus détectées dans le v2 après mise à jour des paquets. En particulier, les versions observées après mise à jour correspondent aux correctifs disponibles pour BusyBox, OpenSSL et zlib.
2. **Paquets npm** : le nombre de vulnérabilités Node passe de 22 à 5. Les alertes v2 qui persistent sont précisément les deux CVE de `glob`, les deux de `minimatch` et la CVE de `tar` listées plus haut.
3. **Paquets npm qui ne figurent plus parmi les alertes du v2** : `brace-expansion`, `ip-address`, `postcss-selector-parser` et `undici`, présents dans v1, ne sont pas signalés dans la table des vulnérabilités v2. Les rapports seuls ne permettent pas d'attribuer chaque disparition à une opération spécifique ; la conclusion certaine est qu'ils ne sont plus détectés dans ce second scan.
4. **Dépendances applicatives** : les entrées sous `app/node_modules` restent à zéro dans les deux rapports. L'audit npm de production donne également zéro, selon la vérification complémentaire.
5. **Périmètre** : v1 cible l'image étiquetée par un SHA et v2 cible `opsdesk:local`. Les deux sont des scans distincts, réalisés à des étapes différentes ; une comparaison d'alertes ne prouve pas à elle seule une équivalence parfaite de construction autre que les éléments explicitement visibles.

### Chronologie des principales opérations

Les étapes ci-dessous décrivent l'ordre établi par les rapports et les éléments du travail. Les dates calendaires sont **à confirmer**.

| Étape | Opération | Résultat ou preuve |
|---|---|---|
| 1 | Construction et scan de la première image `node:24-alpine` | Rapport [v1](./trivy_reports/Report%20Summary%20v1.txt) : 28 vulnérabilités Alpine et 22 vulnérabilités Node-pkg ; les entrées applicatives sont à zéro. |
| 2 | Audit des dépendances npm du projet | Alertes MODERATE dans la chaîne de développement Drizzle/esbuild ; `npm audit fix --force` aurait imposé une mise à niveau majeure de `drizzle-kit`, non appliquée. |
| 3 | Audit de production avec `npm audit --omit=dev` | Zéro vulnérabilité de production déclarée par l'audit npm. |
| 4 | Vérification des mises à jour Alpine avec `apk update` et `apk list -u`, puis `apk upgrade` | Mise à jour de BusyBox, OpenSSL et zlib ; versions comparées dans la section 5. |
| 5 | Reconstruction et scan après mises à jour Alpine | Rapport [v2](./trivy_reports/Report%20Summary%20v2%20-%20After%20apk%20upgrad.txt) : 0 vulnérabilité Alpine et 5 vulnérabilités npm globales. Le rapport n'indique pas la version de npm ; son placement exact par rapport à la mise à jour npm est à confirmer. |
| 6 | Mise à jour du CLI npm et vérification de compatibilité | npm 11.21.3 remplacé par npm 12.2.3, jugé compatible avec Node.js 24.23.0 ; une vérification complémentaire a constaté que les cinq alertes Trivy persistaient. |
| 7 | Inspection de l'arbre global npm | `npm ls -g glob minimatch tar --all` met en évidence des dépendances internes/transitives ; aucune modification manuelle de ces sous-paquets n'est retenue. |

Les rapports Trivy originaux restent inchangés et constituent les artefacts de preuve des étapes 1 et 5. Le Dockerfile suivi par Git contenait initialement la commande de démarrage `npm start`. Dans le checkout consulté pour cette documentation, le Dockerfile contient aussi des modifications locales — dont les commandes de mise à jour Alpine et npm — et le démarrage `node src/server.js`. Cette différence de commande de démarrage est une modification fonctionnelle visible dans le fichier, distincte des conclusions de vulnérabilités décrites ici.

## 8. Décisions techniques et justification

1. **Ne pas appliquer `npm audit fix --force`.** La correction proposée impliquait une mise à niveau majeure de `drizzle-kit`. En l'absence d'évaluation et de tests de compatibilité associés, le risque de régression était supérieur à celui d'appliquer automatiquement une modification non vérifiée.
2. **Mettre à jour les paquets Alpine lorsqu'un correctif est disponible dans les dépôts.** Les vérifications avec `apk update` et `apk list -u` ont montré que des versions corrigées existaient. `apk upgrade` a permis de rapprocher les versions installées des correctifs, ce que confirme le scan v2 sur le périmètre OS.
3. **Mettre à jour npm vers 12.2.3.** La version a été vérifiée compatible avec Node.js 24.23.0 et constitue la version retenue pour cette vérification. La ligne actuelle `npm@latest` ne verrouille cependant pas ce numéro pour de futures constructions.
4. **Ne pas remplacer manuellement les dépendances internes de npm.** Ces composants sont imbriqués dans un outil cohérent ; une substitution isolée risquerait de rompre les contraintes ou les attentes d'API de npm.
5. **Ne pas viser artificiellement un scan Trivy sans aucune alerte.** Le résultat doit refléter l'image réellement construite. Les cinq vulnérabilités résiduelles sont reportées, pas masquées ou supprimées par une modification sans validation.
6. **Distinguer présence et exploitabilité.** Une CVE détectée dans l'image mérite une analyse, mais le seul résultat Trivy ne détermine pas si le chemin de code vulnérable est utilisé, si une entrée contrôlée par un attaquant peut l'atteindre ou si les conditions d'exploitation sont réunies dans le déploiement OpsDesk.

## 9. Limites et risques résiduels

- **Une image officielle récente peut encore contenir des paquets vulnérables.** `node:24-alpine` apportait un socle actuel, mais le scan initial a détecté 28 occurrences Alpine et 22 vulnérabilités Node-pkg.
- **Les dépôts et les images changent dans le temps.** Le résultat Alpine à zéro décrit l'image analysée après les mises à jour à cet instant ; il ne garantit pas les versions qui seront livrées par une reconstruction future.
- **Une mise à jour du CLI npm ne met pas nécessairement à jour toutes ses dépendances transitives.** Après le passage de npm 11.21.3 à 12.2.3, le scan v2 signalait toujours `glob`, `minimatch` et `tar` dans son arborescence globale.
- **Les composants de l'application et ceux de l'image ne sont pas le même périmètre.** Les dépendances de production d'OpsDesk résident sous `app/node_modules`. Le npm global et ses dépendances sont également présents dans l'image et peuvent être détectés par Trivy, même s'ils ne sont pas les bibliothèques exécutées directement par le service OpsDesk dans son flux normal.
- **`npm audit` n'analyse pas nécessairement l'image entière.** `npm audit --omit=dev` évalue le graphe npm du projet selon le lockfile et les données du registre npm. Trivy inspecte notamment le système Alpine et les paquets Node.js découverts dans l'image, y compris les paquets sous `/usr/local/lib/node_modules/npm/node_modules/`.
- **Les cinq alertes npm restantes ne peuvent pas être déclarées sans risque.** Quatre sont classées MEDIUM et une HIGH par le rapport v2. Leur emplacement dans le CLI npm plutôt que dans les dépendances applicatives peut influencer l'analyse de contexte, mais ne suffit pas à les écarter. Le risque dépend notamment de l'utilisation effective du CLI et des fonctions vulnérables, du contrôle des entrées et de l'environnement d'exécution.
- **La présence d'une CVE ne prouve pas son exploitabilité.** Les rapports ne démontrent ni l'absence ni la présence d'un chemin d'exploitation dans le déploiement OpsDesk. Cette conclusion demanderait une analyse technique du contexte d'exécution, des appels et des entrées accessibles.
- **Les deux rapports ne sont pas parfaitement identiques en référence d'image.** v1 mentionne une image associée à un SHA ; v2, `opsdesk:local`. Les rapports permettent la comparaison affichée, mais ne fournissent pas une attestation de reproductibilité complète de toutes les étapes de construction.
- **Certaines vérifications complémentaires n'ont pas de preuve brute versionnée.** Les résultats `npm audit`, la validation de compatibilité Node/npm et la sortie complète de `npm ls` sont rapportés par le travail réalisé ; les résultats détaillés sont à confirmer si une preuve reproductible est requise.

## 10. Enseignements techniques

- Un utilisateur non privilégié réduit les privilèges du processus mais ne remplace ni l'analyse des dépendances ni les mises à jour de sécurité.
- Exclure les dépendances de développement réduit le contenu installé pour l'application ; cela ne supprime pas les outils livrés par l'image de base.
- Un scan doit être interprété en séparant système d'exploitation, dépendances applicatives et dépendances des outils embarqués.
- Une version corrigée publiée et une version corrigée effectivement présente dans l'image sont deux états différents. Le scan après reconstruction permet de vérifier l'effet réel de la mise à jour.
- Une vulnérabilité transitive peut être détectée à l'intérieur d'un outil même si le projet applicatif ne la déclare pas directement.
- Un résultat « zéro vulnérabilité » est toujours lié à un outil, à sa base d'avis, à une image donnée et à un instant donné.
- Le bon objectif est une réduction maîtrisée du risque, avec des alertes restantes comprises et suivies, et non un indicateur de scan artificiellement nul.

## 11. Actions futures et points de surveillance

Les points suivants sont des suivis recommandés, et non des opérations que ce document prétend avoir déjà réalisées :

1. Refaire le scan Trivy sur l'image exacte destinée à être publiée, en conservant l'identifiant immuable de l'image et la date du scan.
2. Surveiller les avis et versions corrigées de `glob`, `minimatch` et `tar` dans les nouvelles versions de npm et réévaluer les cinq alertes restantes.
3. Après toute mise à jour de Node.js, de l'image Alpine ou de npm, reconstruire l'image puis comparer les résultats OS et Node-pkg séparément.
4. Enregistrer les sorties complètes de `npm audit`, `npm audit --omit=dev` et `npm ls -g glob minimatch tar --all` avec les versions de Node.js et npm, afin de rendre les vérifications complémentaires reproductibles.
5. Réévaluer l'utilité du CLI npm dans l'image finale d'exécution et le risque lié à la présence de ses dépendances, sans présumer que leur emplacement les rend inoffensives.
6. Examiner le contexte d'exploitabilité des alertes restantes — fonctions réellement utilisées, données contrôlables et exposition du service — avant de conclure à leur criticité pour OpsDesk.
7. Vérifier que la version npm visée par une construction est maîtrisée : l'instruction `npm@latest` peut aboutir à un contenu différent ultérieurement.

