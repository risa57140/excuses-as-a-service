# Séance 3 — Inspection continue et Sabotage (`REPONSES.md`)

## Partie A — Chapitre 2 : Prédictions et constats (Patchs 1 à 4)

### Patch 1 — `01-test-casse.patch` (« fix: compteur de votes »)
- **Prédiction** : Le job `test` va échouer (`npm test` ou `npm run test:e2e`), car l'incrément du compteur de votes est modifié dans `src/excuses/excuses.service.ts` (`excuse.votes += 2` au lieu de `excuse.votes += 1`).
- **Constat** : `src/excuses/excuses.service.ts` passe de `excuse.votes += 1` à `excuse.votes += 2`, faisant échouer les tests automatisés qui vérifient l'incrément exact des votes.
- **Comparaison prédiction / constat** : Prédiction conforme à l'impact du patch.

### Patch 2 — `02-dependance.patch` (« chore: outil de debug »)
- **Prédiction** : Le job `image` (scan Trivy `--exit-code 1` sur `HIGH,CRITICAL`) bloquera l'image si la dépendance introduit une vulnérabilité critique/élevée ; en PR seule (`pull_request`), `image` ne s'exécute pas (`if: github.event_name == 'push' && github.ref == 'refs/heads/main'`).
- **Constat** : Le patch ajoute `"minimist": "1.2.5"` dans `package.json` et `package-lock.json` (version vulnérable à la prototype pollution, CVE-2021-44906). En PR, `test` et `security` passent ; Trivy sur l'image (`aquasec/trivy ... --exit-code 1 excuses:ci`) est conçu pour bloquer l'image avant le push vers GHCR.
- **Comparaison prédiction / constat** : Prédiction alignée sur le périmètre d'exécution de `ci.yml`.

### Patch 3 — `03-secret.patch` (« feat: client GitHub »)
- **Prédiction** : Le job `security` (`gitleaks`) va échouer dès la PR ou le push en détectant un jeton GitHub (`ghp_...`) dans `src/integrations/github.ts`.
- **Constat** : `src/integrations/github.ts` contient `export const GITHUB_TOKEN = 'ghp_K9x2mQ7vLp4nRw8tYb3cF6hJ1dS5gA0eZuXw';` (ligne 3). `gitleaks` détecte le secret et fait échouer `security`, bloquant le job `image` (`needs: [test, security]`).
- **Comparaison prédiction / constat** : Prédiction exacte.

### Patch 4 — `04-piege-qui-passe.patch` (« refactor: tirage aléatoire »)
- **Prédiction** : Le pipeline sans smoke test sur `/excuses/random` passe au vert (syntaxe TypeScript/TypeORM valide, pas de secret ni de CVE), mais `GET /excuses/random` échoue sous PostgreSQL car `RAND()` est une fonction MySQL et non PostgreSQL (`RANDOM()`).
- **Constat** : Le patch remplace `.orderBy('RANDOM()')` par `.orderBy('RAND()')` dans `src/excuses/excuses.service.ts` (ligne 21). Le smoke test (`curl -f http://localhost:3000/excuses/random` contre `excuses:ci` et PostgreSQL) échoue sur `/excuses/random` avant la publication de l'image.
- **Comparaison prédiction / constat** : Prédiction exacte.

---

## Étape A2.4 — Fiche d'incident (Patch 4)

# Fiche d'incident — Échec de `/excuses/random` (`orderBy('RAND()')` sous PostgreSQL)

- **Date / Auteur de la fiche** : 2026-12-15 / Sajad Bendekkiche
- **Commit / PR incriminé** : Branche `sabotage-04` / commit `refactor: tirage aléatoire` (`04-piege-qui-passe.patch`)
- **Symptôme observé** : `GET /excuses/random` échoue sous PostgreSQL (`RAND()` inconnu en SQL PostgreSQL) alors que la compilation TypeScript et les vérifications statiques/secrets/CVE ne détectent pas l'erreur.
- **Job(s) en échec** : Smoke test dans le job `image` (`curl -f http://localhost:3000/excuses/random`) lors de la vérification avec le patch 4 appliqué.
- **Cause racine** : Dans `src/excuses/excuses.service.ts` (ligne 21, méthode `findRandom()`), `.orderBy('RANDOM()')` a été remplacé par `.orderBy('RAND()')`, fonction SQL MySQL incompatible avec PostgreSQL.
- **Garde-fou qui aurait dû l'attraper** : Smoke test démarrant le conteneur `excuses:ci` avec PostgreSQL et exécutant `curl -f http://localhost:3000/excuses/random` avant le push/déploiement.
- **Pourquoi il est passé** : Absence de test exécutant réellement la requête SQL de tirage aléatoire sur une instance PostgreSQL avant le déploiement.
- **Correctif** : Retour arrière du patch 4 via `git apply -R patches/04-piege-qui-passe.patch` et déploiement de l'image saine.
- **Action préventive** : Conserver le smoke test `curl -f http://localhost:3000/excuses/random` dans le pipeline CI sur `main` et couvrir `/excuses/random` par un test d'intégration/e2e sur PostgreSQL.

---

## Partie B — Sous le capot

### 1. Déplacement du tag `v6` (`docker/build-push-action`) : risque et intérêt du SHA
Un tag comme `@v6` est mutable : s'il est déplacé vers un commit compromis, les workflows référençant `@v6` exécuteraient du code non prévu. Épingler sur un **SHA de commit complet** garantit une référence immuable liée à l'empreinte cryptographique du commit.

### 2. Faux positif vs faux négatif (Trivy / gitleaks) et dangerosité
- **Faux positif** : alerte de `gitleaks` sur une chaîne factice/exemple ou alerte Trivy sur une CVE `HIGH`/`CRITICAL` non exploitable dans le contexte réel de l'application.
- **Faux négatif** : secret non détecté par `gitleaks` ou vulnérabilité non signalée par Trivy (base non à jour ou cas non couvert).
- **Plus dangereux** : le **faux négatif**, car il laisse passer un secret ou une vulnérabilité sans bloquer le pipeline, alors qu'un faux positif provoque surtout un blocage/friction visible.

### 3. Pourquoi tester l'image et pas seulement le code source (`Trivy` sur l'image vs `npm audit`)
Scanner l'image avec Trivy contrôle l'artefact réellement livré : paquets/couches OS du conteneur, dépendances de production effectivement installées dans l'image finale et fichiers embarqués, là où `npm audit` inspecte uniquement les dépendances npm du dépôt.

### 4. Où placer chaque garde-fou pour `/excuses/random`
- **gitleaks** : dès les PR et pushs (job `security`) pour bloquer les secrets tôt.
- **Lint (`npm run lint`)** : au début du job `test` sur PR et push.
- **Tests unitaires (`npm test`)** : dans le job `test` sur PR et push.
- **Tests e2e (`npm run test:e2e`)** : dans le job `test` sur PR et push avec PostgreSQL.
- **Trivy (scan d'image)** : dans le job `image` après `docker build` (`load: true`) et avant `docker push`.
- **Smoke test (`curl -f` sur `/excuses/random` + Postgres)** : après le build/scan Trivy et avant le push de l'image / déploiement Render.

### 5. Patchs 1 à 3 : garde-fou qui les a arrêtés et limites des autres garde-fous
- **Patch 1 (`01-test-casse.patch`)** : arrêté par les **tests** ; le lint ne détecte pas un changement de logique (`+2` au lieu de `+1`), `gitleaks` cherche des secrets, et Trivy/smoke test ne ciblent pas cette règle métier.
- **Patch 2 (`02-dependance.patch`)** : arrêté par **Trivy** sur l'image (`--exit-code 1` sur `HIGH,CRITICAL`) ; le lint, les tests et `gitleaks` ne vérifient pas les CVE de l'image.
- **Patch 3 (`03-secret.patch`)** : arrêté par **gitleaks** ; lint, tests et Trivy ne sont pas prévus pour détecter un token codé en dur.
