# Exercice 02 — Sous le capot (Partie B)

## 1. `actions/checkout` et `actions/setup-node`
- **`actions/checkout`** clone le dépôt GitHub dans l'espace de travail du runner (`$GITHUB_WORKSPACE`) sur le commit déclencheur. Sans lui, le répertoire de travail est vide et `npm ci` échoue faute de `package.json` et `package-lock.json`.
- **`actions/setup-node`** installe la version demandée de Node.js (v24) sur le runner, l'ajoute au `PATH` et configure le cache `npm`. Sans lui, `node` et `npm` ne sont pas installés ou configurés selon la version attendue du projet.

## 2. Tag `sha-…` vs `latest` en production
- `latest` est mutable : il est écrasé à chaque build, ne permet pas d'identifier avec certitude quelle révision tourne en production et empêche un retour arrière propre.
- Le tag `sha-…` est lié à un commit précis : en cas d'incident ou de régression, on peut redéployer l'image correspondant à un ancien `sha-…` via le Deploy Hook (`imgURL`) pour revenir immédiatement à une version saine.

## 3. `GITHUB_TOKEN` vs Personal Access Token (PAT)
- `GITHUB_TOKEN` est généré automatiquement pour chaque run et expire dès la fin du job (durée de vie courte), limitant l'impact en cas de compromission.
- Ses droits (`scope`) sont restreints au dépôt courant et aux permissions déclarées dans le workflow (`packages: write`), contrairement à un PAT qui a souvent des droits plus larges et une durée de vie prolongée.

## 4. Secrets vs Variables (`RENDER_DEPLOY_HOOK` vs `APP_URL`)
- `APP_URL` est l'URL publique de l'application (`https://...onrender.com`) : ce n'est pas un secret et elle peut être exposée dans les logs (`vars.APP_URL`).
- `RENDER_DEPLOY_HOOK` contient une clé qui permet de déclencher des déploiements sur le service Render : il doit rester masqué (`secrets.RENDER_DEPLOY_HOOK`). En cas de fuite, il faut régénérer le hook dans Render (**Regenerate**) et mettre à jour le secret sur GitHub.

## 5. CI vs CD, livraison continue vs déploiement continu
- **CI (`test` et `image`)** : vérifie automatiquement le code (`npm ci`, lint, build, tests unitaires et e2e avec Postgres) et construit l'image conteneur.
- **CD (`deploy`)** : déclenche le déploiement de l'image en production et vérifie que `/version` correspond bien au commit attendu.
- **Livraison continue** : l'artefact est prêt et validé, mais le déploiement en production est déclenché manuellement. **Déploiement continu** : chaque push validé sur `main` est déployé automatiquement en production. Ce pipeline met en œuvre le **déploiement continu**.

## 6. `if: failure()` au niveau du job vs dans un step
- Mis au niveau du **job** (`notify-ko` avec `needs: [test, image, deploy]`), `if: failure()` permet au job de s'exécuter dès qu'un job dont il dépend échoue.
- Mis uniquement dans un **step**, le job ne se lancerait pas si un job précédent a échoué (car par défaut un job dépendant d'autres jobs via `needs:` ne démarre que si ses dépendances ont réussi).
