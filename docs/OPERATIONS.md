# Exploitation — sauvegarde, restauration et migrations

Mise à jour : 4 octobre 2026 (OPS-01). Toutes les procédures ci-dessous sont couvertes par `scripts/test-backup-restore.sh`, exécuté en CI (job « Migrations, sauvegarde et restauration »).

**Règle : ne jamais tester sur la base des joueurs.** Les essais de restauration se font sur une base isolée (autre nom, idéalement autre serveur).

## Migrations versionnées

Le schéma de référence est `packages/database/prisma/schema.prisma` ; les migrations SQL versionnées sont dans `packages/database/prisma/migrations/` (migration initiale `20261004000000_init`).

| Situation | Commande |
|---|---|
| Développement : modifier le schéma puis créer la migration | `cd packages/database && npx prisma migrate dev --name <nom>` |
| Production, CI, nouvelle base : appliquer les migrations | `npm run db:migrate:deploy` (équivaut à `prisma migrate deploy`) |
| État des migrations | `cd packages/database && npx prisma migrate status` |

`npm run db:push` reste réservé au développement local jetable : il ne laisse aucune trace versionnée. **Toute modification de `schema.prisma` doit être accompagnée de sa migration** ; la CI échoue sinon (`prisma migrate diff --exit-code` sur base d'ombre).

### Base existante créée avec `db push` (une seule fois)

Les environnements déjà en service ont été créés par `db push`, sans table `_prisma_migrations`. Pour les aligner, **après une sauvegarde** :

```bash
cd packages/database
npx prisma migrate resolve --applied 20261004000000_init   # déclare la migration initiale comme déjà appliquée
npx prisma migrate deploy                                   # doit indiquer qu'aucune migration n'est en attente
```

Prérequis : la base correspond au schéma de la migration initiale (vérifiable avec `prisma migrate diff --from-url "$DATABASE_URL" --to-schema-datamodel prisma/schema.prisma --exit-code`). Sinon, appliquer d'abord `db push` pour l'aligner, puis refaire la vérification.

### Déployer une migration

1. Sauvegarder (voir ci-dessous) et **conserver le nom du fichier produit**.
2. `npm run db:migrate:deploy`.
3. Vérifier `prisma migrate status` et le démarrage de l'API.

### Retour arrière

Prisma ne génère pas de migrations « down ». Le retour arrière se fait **par restauration de la sauvegarde prise juste avant le déploiement** :

```bash
scripts/restore-db.sh --yes backups/xnova_backup_<horodatage>.sql.gz   # base remise dans l'état d'avant, historique des migrations compris
```

Conséquence : les données écrites entre la sauvegarde et le retour arrière sont perdues. Pour les migrations destructrices (suppression de colonne ou de table), prévoir une fenêtre sans écriture (API arrêtée) entre la sauvegarde et le déploiement. Le test `test-backup-restore.sh` répète ce scénario : migration de test appliquée, restauration, colonne retirée, historique revenu à une migration, données identiques.

## Sauvegarde

```bash
DATABASE_URL=postgresql://... scripts/backup-db.sh      # écrit backups/xnova_backup_<horodatage>.sql.gz
```

- Variables : `DATABASE_URL` (obligatoire, lue aussi depuis `.env`), `BACKUP_DIR` (défaut `./backups`), `BACKUP_RETENTION_DAYS` (défaut 7).
- Le script s'arrête au premier échec (connexion, `pg_dump`, compression). L'archive est écrite sous un nom temporaire, vérifiée (`gzip -t`, fin de dump présente) puis renommée en permissions `600` : un fichier final n'existe que s'il est valide. La purge des anciennes sauvegardes n'a lieu qu'après une sauvegarde réussie.
- La sauvegarde quotidienne planifiée est `.github/workflows/backup.yml` (02:00 UTC, nécessite le secret `PROD_DATABASE_URL`). Sans ce secret, le job de sauvegarde est ignoré lors des exécutions planifiées, avec un avertissement et un résumé indiquant qu'aucune sauvegarde n'a été créée. Un lancement manuel sans secret échoue avec un message de configuration ; une erreur de connexion, de dump ou d'archivage reste un échec.
- Pour activer les sauvegardes GitHub : dans **Settings → Secrets and variables → Actions → New repository secret**, créer `PROD_DATABASE_URL` avec l'URL PostgreSQL de production, accessible depuis le runner GitHub (le `.env` du serveur n'est pas transmis à GitHub). Puis lancer **Actions → Database Backup → Run workflow** sur `main` et vérifier la présence de l'artefact `database-backup-…`. Si PostgreSQL n'est accessible que localement sur le serveur, planifier `scripts/backup-db.sh` sur ce serveur par cron/timer comme indiqué dans le README.

## Restauration

```bash
scripts/restore-db.sh [--yes] <sauvegarde.sql.gz> [URL_BASE_CIBLE]
```

- Cible : argument, sinon `RESTORE_DATABASE_URL`, sinon `DATABASE_URL`. **Pour un test, toujours passer l'URL d'une base isolée.**
- Sans `--yes`, une confirmation interactive est exigée ; sans terminal, le script refuse.
- Avant d'écrire, l'archive est vérifiée (lisible, dump complet). La restauration s'exécute dans **une seule transaction** avec arrêt à la première erreur SQL : en cas d'échec, la cible reste inchangée et le code de sortie est non nul.
- Le dump contient `DROP … IF EXISTS` : la restauration remplace les objets de la cible.

## Test automatisé

```bash
TEST_PG_ADMIN_URL=postgresql://utilisateur:motdepasse@hote:5432/postgres npm run test:backup
```

Crée des bases jetables (supprimées en fin de test), puis vérifie : migrations sur base vierge sans écart avec `schema.prisma` ; alignement d'une base `db push` (baseline) ; sauvegarde valide et en permissions 600 ; restauration avec données identiques (comptes et empreinte) ; archive corrompue, tronquée, SQL invalide, fichier absent, absence de confirmation et source injoignable → échec sans effet partiel ; retour arrière d'une migration.

## Limites connues

- Les sauvegardes planifiées sont déposées comme artefacts GitHub non chiffrés (30 jours) : elles contiennent les données des joueurs et les empreintes de mots de passe ; accès limité à qui peut lire les artefacts du dépôt. Un chiffrement (GPG ou stockage externe chiffré) reste à mettre en place avant l'ouverture publique.
- Aucune restauration depuis les sauvegardes de production n'a été répétée (le test utilise des données synthétiques).
- Pas de sauvegarde continue (PITR) : la perte maximale est l'intervalle entre deux sauvegardes (24 h).
- Redis ne contient que des caches : il n'est pas sauvegardé.

## Inscriptions et confirmation d'adresse email

La confirmation de l'adresse est obligatoire pour créer un compte (`EMAIL_VERIFICATION_REQUIRED`, défaut : activée).
Avant d'ouvrir les inscriptions : configurer le SMTP (administration, onglet « Configurer SMTP », compte super admin),
envoyer un email de test, puis vérifier qu'une inscription reçoit bien son lien. Sans SMTP actif, `POST /auth/register`
répond 503 et ne crée aucun compte. `EMAIL_VERIFICATION_REQUIRED=false` est réservé au développement et aux tests.
Les comptes antérieurs à cette règle ont été marqués confirmés par la migration `20261004200000_existing_emails_considered_verified`.

## Assistant d'installation (première connexion)

Voir aussi la section « Première connexion » du `README.md`. Rappels d'exploitation :

- Le code d'installation est lu dans le journal de l'API (`journalctl -u xnova-api | grep -A3 "Code d'installation"`)
  ou émis par `npm run setup:token`. Il n'existe qu'en terminal : la personne qui installe doit avoir accès au serveur.
- Étapes : SMTP testé → réglages → super admin → clic sur le lien de confirmation reçu par email (verrouillage).
- État stocké dans `GameConfig` (`setup.completedAt`, `setup.tokenHash`, `setup.tokenExpiresAt`). Une fois
  `setup.completedAt` posé, `/setup/*` répond 404 et plus aucun code n'est accepté.
- Relancer : uniquement `npm run setup:reset` sur le serveur (ne supprime ni comptes ni réglages).
- Perte du mot de passe super admin : `npm run admin:reset-password -- --username <nom>` ; perte du compte :
  `npm run setup:create-admin -- --username <nom> --email <adresse>`.
- Automatisation/tests : `SETUP_TOKEN` impose le code (à ne jamais utiliser en production, il est alors connu).
- Migration d'un serveur existant : `20261006100000_setup_completed_for_existing_installs` marque l'installation
  terminée dès qu'un compte joueur existe.

## Remise à zéro de l'univers

`npm run universe:reset` remet les planètes à zéro en gardant les comptes (jeu arrêté, confirmation `RESET`, sauvegarde vérifiée avant toute modification, une seule transaction). Politique, déroulé et effets : [REMISE_A_ZERO.md](REMISE_A_ZERO.md). `--dry-run` affiche ce qui serait effacé sans rien changer.

## Support et signalement de bugs

La page publique `/support` (et `/assistance` dans le menu du jeu) affiche l'adresse `LEGAL_CONTACT` et, si `SUPPORT_URL` est renseigné (lien `https://` seulement, par exemple une invitation Discord), un lien vers la communauté ; sans valeur, un texte « non renseignée » s'affiche. Les joueurs connectés y envoient un signalement (bug, question, suggestion, mon compte), joint automatiquement à la page ouverte, à la version du jeu et au navigateur. Console admin → onglet **Support** : liste filtrée par statut, pastille du nombre de nouveaux signalements, boutons « Marquer lu », « Traité », « Classer », « Rouvrir » (journalisés dans l'audit). Chaque joueur voit l'état de ses signalements. **Réponse intégrée** : bouton « Répondre » sur chaque carte ; la réponse est enregistrée sur le signalement (le joueur la lit dans « Mes signalements »), envoyée en message privé du jeu (il est prévenu comme pour tout message) et fait passer un signalement « nouveau » à « lu » ; plusieurs réponses possibles, journal d'audit sans le texte. Le joueur ne peut pas répondre dans le fil (il peut répondre au message en jeu ou envoyer un nouveau signalement). Limites : 5 signalements en attente par joueur, 5 envois par heure et par IP. Les signalements sont effacés avec le compte de leur auteur et cités dans la politique de confidentialité.

## Conditions d'utilisation et confidentialité

Les pages publiques `/terms` et `/privacy` (5 langues, textes dans `apps/web/content/legal/`) affichent l'éditeur et l'adresse de contact lus dans le `.env` du serveur web : `LEGAL_OPERATOR_NAME` (nom ou raison sociale) et `LEGAL_CONTACT` (adresse email). Sans ces variables, la page indique « non renseigné » : à compléter avant d'inviter des joueurs, puis redémarrer le service web. Les durées citées (adresses IP 90 jours, incidents 30 jours) sont les valeurs par défaut des onglets « Comptes liés » et « Supervision » : si vous les changez, mettez les textes à jour. Les demandes d'accès ou de suppression de données arrivent à l'adresse de contact (il n'existe pas de bouton de suppression de compte). Faire relire les textes par un juriste avant l'ouverture publique.

## Événements du monde (bonus temporaires)

Console d'administration → onglet **Événements** (ADMIN et SUPER_ADMIN). Un événement donne un bonus temporaire à tous les joueurs : **production des mines** (+100 % au plus au total) et/ou **taxe du marché réduite**. Une bannière le signale aux joueurs.

- **Rappels** : cinq modèles saisonniers (fête du printemps, solstice d'été, lune des moissons, nébuleuse sombre, fête de l'hiver) ont une période annuelle recommandée. Quand la période approche (14 jours avant) ou est en cours et que rien n'est lancé, l'onglet affiche un badge et un rappel. **Rien ne démarre seul par défaut.**
- **Automatique** : la case **Automatique** d'un modèle (décochée par défaut) le fait lancer par la tâche `world-events` au début de sa période, une fois par an. Un événement arrêté à la main n'est pas relancé.
- **Lancement manuel** : « Lancer maintenant » sur un modèle (durée facultative) ou un événement personnalisé (nom, durée, bonus de production, réduction de taxe).
- **Cohérence de la production** : à chaque lancement et arrêt, la production de **toutes les planètes** est réglée avec les bonus encore en vigueur avant le changement. Sur un serveur très chargé, cela prend quelques secondes ; le temps écoulé n'est jamais recalculé avec un autre bonus. Une production en cours de calcul au moment exact du basculement peut être décalée de quelques millisecondes (sans effet visible).
- Les lancements, arrêts et changements de case sont écrits dans le journal d'audit.

## Supervision locale intégrée

Toujours active, sans service extérieur ni variable : console admin → onglet **Supervision** (ADMIN en lecture, SUPER_ADMIN pour modifier).

- **État** : PostgreSQL, Redis, API, site web, WebSockets, SMTP (dernier test), disque, mémoire (la charge CPU n'est qu'indicative : en conteneur LXC/Docker elle reflète l'hôte), tâches planifiées (battement par tâche, alerte si silence prolongé), files de construction/recherche/chantier/flotte, version, commit, dernier démarrage, dernière sauvegarde connue. Contrôles parallèles, timeout 2,5 s ; critiques : PostgreSQL et API (« indisponible »), le reste « dégradé ».
- **Incidents** : erreurs 5xx, erreurs journalisées par l'API, tâches planifiées, exceptions non rattrapées, erreurs critiques du navigateur. Regroupés par empreinte (compteur), statuts nouveau/consulté/résolu/ignoré, détail avec trace filtrée. Données sensibles masquées avant écriture (fonction centrale `apps/api/src/supervision/redact.ts`).
- **Rétention** : 30 jours par défaut, 5 000 incidents distincts maximum, purge automatique horaire (désactivable), purge manuelle confirmée, export JSON/CSV (5 000 lignes max).
- **Base indisponible** : l'incident est écrit sur la sortie standard (journald : `journalctl -u xnova-api | grep '"supervision":"incident"'`) puis réessayé ; la requête du joueur n'est jamais affectée.
- **Sentry optionnel** : onglet Supervision ou étape de l'assistant. DSN chiffrés avec `SECRETS_ENCRYPTION_KEY`, jamais réaffichés. Priorité : `SENTRY_DSN` (environnement) > configuration chiffrée > désactivé. Bouton « Tester Sentry » : envoie un événement de test identifiable et conserve le résultat et la date. Si Sentry est injoignable, le jeu et le journal local continuent. Le DSN du navigateur est servi à l'exécution par `GET /monitoring/public-config` (aucune recompilation).
- **Mise à jour d'une installation existante** : la migration `20261012100000_local_supervision` ajoute la table `Incident` ; `scripts/update.sh` l'applique, la supervision locale démarre avec ses valeurs par défaut, un Sentry déjà fourni par variable reste actif.

## Mesure de disponibilité (uptime)

L'API écrit **un échantillon de santé par minute** (table `HealthSample`, tâche `uptime-sample`, conservés 90 jours). La console admin → Supervision affiche la disponibilité sur 24 h, 7 j et 30 j, le nombre de minutes d'indisponibilité et de pannes.

- **Disponible** = minute avec un échantillon « sain » ou « dégradé » ; **indisponible** = « indisponible » (PostgreSQL ou API en panne) **ou aucun échantillon** (processus arrêté, redémarrage, base injoignable).
- La mesure commence au premier échantillon : un serveur neuf n'affiche pas 0 %. Objectif du projet : > 99 %, à juger après plusieurs jours (99 % sur 7 jours = 100 minutes d'arrêt maximum).
- Limite : la mesure est faite **depuis le serveur lui-même** ; une coupure réseau ou du proxy devant le site n'est pas vue. Pour une mesure externe, ajouter un moniteur HTTP (par exemple sur `/health/ready`).
- Les redémarrages de `scripts/update.sh` comptent comme quelques minutes d'indisponibilité.

## Suivi d'erreurs (Sentry)

L'intégration est **optionnelle et inactive par défaut** : sans DSN, rien n'est initialisé et aucune erreur n'est produite.
Le DSN est fourni **exclusivement par variable d'environnement** (jamais dans Git ; un test unitaire échoue si un DSN est versionné).

| Variable | Rôle |
|---|---|
| `SENTRY_DSN` | API NestJS (et serveur Next, avant `NEXT_PUBLIC_SENTRY_DSN`) |
| `NEXT_PUBLIC_SENTRY_DSN` | navigateur (DSN public) et repli du serveur Next |
| `SENTRY_ENV` / `NEXT_PUBLIC_SENTRY_ENV` | environnement (défaut : `NODE_ENV`) |
| `SENTRY_ORG`, `SENTRY_PROJECT`, `SENTRY_AUTH_TOKEN` | envoi des source maps à la compilation uniquement (secret : jamais versionné) |

Côté web : `instrumentation.ts` (serveur Node et edge, `onRequestError`), `instrumentation-client.ts` (navigateur, transitions du routeur),
`app/global-error.tsx` (erreurs de rendu), tunnel `/monitoring` exclu de la redirection de langue. Côté API : `src/monitoring/sentry.ts`
(profilage chargé seulement avec un DSN ; son échec n'empêche pas le démarrage). Node ≥ 20.19 requis ; le profilage Node demande la
compilation native de `@sentry/profiling-node` (`npm ci` sans `--ignore-scripts` en production).
**Activer le suivi sur un serveur installé par l'installateur** : le fichier `.env` est géré par l'installateur (toute clé inconnue est refusée) ; le DSN se fournit donc par un fichier de surcharge systemd, hors du dépôt :

```bash
sudo systemctl edit xnova-api     # crée /etc/systemd/system/xnova-api.service.d/override.conf
# contenu :
#   [Service]
#   Environment="SENTRY_DSN=https://<clé>@<hôte>/<projet>"
sudo systemctl edit xnova-web     # même contenu : erreurs du serveur Next (SENTRY_DSN)
sudo systemctl restart xnova-api xnova-web
sudo chmod 600 /etc/systemd/system/xnova-*.service.d/override.conf
```

Vérification : `SENTRY_DSN='https://…' npm run sentry:test` (depuis le dossier du projet) envoie un événement de test, attend la
confirmation d'envoi et affiche son identifiant — sans jamais afficher le DSN. Le journal de l'API affiche « Sentry initialisé pour
l'environnement : … » au démarrage ; en production sans DSN, il affiche un avertissement. Les erreurs du **navigateur** exigent
`NEXT_PUBLIC_SENTRY_DSN` **à la compilation** du site web (`npm run build -w @xnova/web`) : tant qu'il n'est pas fourni à ce moment,
seuls l'API et le serveur Next sont suivis.
**À valider avant l'ouverture publique** : fournir un DSN réel dans l'environnement de production et vérifier qu'une erreur de test apparaît (commande ci-dessus).

## Déploiement : procédure et vérification de l'installation

Pour une installation existante Ubuntu / LXC avec les services `xnova-api` et `xnova-web`, la commande recommandée est désormais :

```bash
sudo bash scripts/update.sh
```

Le [guide de mise à jour](UPDATE.md) décrit les contrôles, sauvegardes, vérifications et procédures de reprise. `--check` vérifie et affiche la version disponible sans arrêter les services. L’installateur initial `scripts/install.sh` n’est pas utilisé pour les mises à jour.

La procédure manuelle ci-dessous reste disponible :

```bash
git pull
npm ci --include=dev            # sans --ignore-scripts (module natif Sentry) ; --include=dev : turbo et la CLI Nest servent à compiler.
                                # Lancer AVANT de charger .env (NODE_ENV=production ferait sauter les devDependencies : « turbo: not found »)
npx prisma generate --schema packages/database/prisma/schema.prisma   # client de base de données (sinon l'API plante : IsEnum / undefined)
bash scripts/verify-install.sh  # Node, arbre de dépendances, versions de @sentry/nextjs, @sentry/node et next
npm run build
npx prisma migrate deploy --schema packages/database/prisma/schema.prisma   # avec DATABASE_URL de production
sudo systemctl restart xnova-api xnova-web
```

La migration `20261007190000_require_admin_email_verification` doit être appliquée avant de redémarrer la nouvelle API. Elle ajoute le suivi des vérifications obligatoires après une correction d’email par un administrateur ; les comptes existants restent accessibles. Dans Administration → Joueurs, le changement révoque les sessions et bloque la connexion jusqu’à confirmation du nouvel email. Un SMTP fonctionnel est nécessaire : si l’envoi échoue, l’ancienne adresse et les sessions sont conservées.

`npm install` à la place de `npm ci`, ou l'absence de réinstallation après un `git pull`, laisse des `node_modules` différents du `package-lock.json`.
Incident du 6 octobre 2026 : le service web redémarrait en boucle (`Package subpath './config' is not defined by "exports"` dans
`@sentry/nextjs`) parce que la version installée n'était pas celle du lockfile (Sentry 11.4). `next.config.mjs` ne dépend plus du sous-chemin
`@sentry/nextjs/config` : il essaie le sous-chemin puis l'export du paquet et, à défaut, sert la configuration Next sans Sentry avec un
avertissement. Le suivi d'erreurs ne peut donc plus empêcher le site de démarrer ; `scripts/verify-install.sh` signale le décalage.

## Adresse publique, proxy inverse et variables d'environnement

Le navigateur appelle l'API directement (HTTP et WebSocket). `NEXT_PUBLIC_API_URL` est **figée à la compilation** du web : la modifier
impose un `npm run build`. Une adresse privée (`http://192.168.x.x:3001`) ou `localhost` ne marche pas pour un site public en https
(contenu mixte bloqué, port non exposé). Deux montages possibles ; le premier est recommandé (une seule origine, pas de CORS, pas de
certificat supplémentaire).

### Option A (recommandée) : même origine, API sous `/api`

Variables (`.env`, chargé avant `npm run build` et par les services) :

```
NEXT_PUBLIC_API_URL=/api
WEB_ORIGINS=https://xnova.exemple.fr
TRUST_PROXY=1
NODE_ENV=production
```

nginx (dans le `server` de `xnova.exemple.fr`, en plus du `location /` qui envoie vers le web sur le port 3000) :

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3001/;          # la barre finale retire le préfixe /api
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;     # WebSocket (Socket.io, chemin /api/socket.io)
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_read_timeout 3600s;
}
```

### Option B : sous-domaine dédié pour l'API

```
NEXT_PUBLIC_API_URL=https://api.xnova.exemple.fr
WEB_ORIGINS=https://xnova.exemple.fr
TRUST_PROXY=1
```

Un `server` nginx `api.xnova.exemple.fr` (certificat TLS propre) avec le même bloc de proxy, `proxy_pass http://127.0.0.1:3001;` sans préfixe.

### Points de contrôle

- `TRUST_PROXY=1` : sans lui, la limitation de débit voit l'adresse du proxy et non celle des joueurs.
- `WEB_ORIGINS` : l'origine exacte du site (schéma, nom d'hôte, port), séparée par des virgules s'il y en a plusieurs ; l'API refuse toute autre origine en production.
- Après tout changement de `NEXT_PUBLIC_API_URL` : `npm run build` puis redémarrage du web.
- Vérification : depuis le navigateur (F12, onglet Réseau), la requête de connexion doit partir vers `https://<site>/api/auth/login` (option A) et le WebSocket vers `wss://<site>/api/socket.io/`.
- En cas d'échec de connexion sans message : le navigateur n'a pas pu joindre l'API (l'interface affiche désormais « Impossible de joindre le serveur »).


## Fiche joueur et gestion administrative

Le panneau admin ouvre par défaut la liste des joueurs. « Fiche joueur » ouvre une page dédiée, accessible aussi par son URL `/fr/admin/players/<id>`. La fiche expose les ressources actualisées de chaque planète, niveaux des bâtiments et technologies, vaisseaux à quai, défenses, constructions et recherches en cours, flottes actives et entrantes. Les identifiants de session, jetons et mots de passe ne sont jamais exposés.

Bannir (permanent ou durée en jours) et débannir sont disponibles dans la fiche. Réinitialiser et supprimer sont réservés aux administrateurs et super administrateurs, uniquement sur des comptes de rang inférieur et jamais sur leur propre compte. Chaque action demande une confirmation ; les actions destructives exigent le pseudo exact et un motif, vérifiés également par l’API. Elles sont journalisées.

La réinitialisation conserve les accès, le rôle, les éventuels bannissements, l’alliance et les messages. Elle conserve la première planète et ses coordonnées, remet bâtiments/recherches/unités à zéro, efface les colonies et files, remet les stocks à 500 métal/500 cristal/0 deutérium et les points à zéro. Les sessions sont révoquées. La suppression retire définitivement le compte et ses données associées ; les actions administratives antérieures du compte sont archivées dans le journal de suppression.

Une flotte active appartenant au joueur ou visant ses planètes bloque ces deux actions. Les missions doivent terminer ou être rappelées. Un fondateur d’alliance ne peut être supprimé avant transfert de la fondation ou dissolution de l’alliance. Les opérations sont transactionnelles et empêchent les écritures concurrentes pendant leur exécution.
