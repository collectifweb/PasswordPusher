## Déploiement - RunCloud / VPS OVH « CW apps »

**Serveur** : 51.222.220.6 (VPS « CW apps » chez OVH, Ubuntu 26.04), depuis le 27/11/2026. Avant : 159.89.118.112
(DigitalOcean) ; la copie de Secrets (conteneur, base, `.env`, image) y a été effacée le 01/12/2026.
**User** : cwsecretsdaddou (connexion par clé ; ni sudo général ni accès direct à Docker : `sudo cw-secrets <verbe>`)
**Administration** : compte `ubuntu` du VPS (compose, nginx, `.env`)
**URL** : secrets.collectifweb.ca
**Gestion serveur** : RunCloud
**App** : Docker (pglombardo/pwpush:2.20.1, version épinglée ; 2.14.3 le 17/10/2026, 2.17.2 le 16/11/2026,
2.19.1 le 01/12/2026, 2.20.1 le 15/12/2026)
**Upstream** : https://github.com/pglombardo/PasswordPusher.git

### Fichiers sur le serveur

```
/opt/cw-docker/secrets/          # root, lisible par tous
  compose.yml                    # = deploy/docker-compose.yml (image épinglée par empreinte)
  custom.css                     # CSS Collectif (monté dans le conteneur)
  cw-custom.js                   # JS custom (servi par nginx)
/srv/cw/secrets/.env             # secrets et variables (root, 600)
/usr/local/sbin/cw-secrets       # script root : etat, sante, version, journaux, demarrer, arreter, redemarrer, installer-fichiers
/etc/sudoers.d/cw-deploiement    # cwsecretsdaddou n'a droit qu'à ces 8 verbes
~cwsecretsdaddou/pwpush/         # dépôt du compte : custom.css et cw-custom.js à installer
```

Base : SQLite dans le volume Docker `cw-secrets-storage` (`db/production.sqlite3`). Le conteneur tourne en UID 1000,
sans aucune capacité Linux (`cap_drop: ALL`), plafonné à 1 Go de mémoire.

### Sauvegarde

Pas de sauvegarde propre à Secrets (décision d'Alexandre, 30/11/2026). La base ne garde que des partages de courte
durée, et une copie de la base rangée près des clés serait une copie lisible de tous les secrets en cours.
- VPS entier : sauvegarde automatique OVH Premium (7 jours) et instantané, dans l'espace client OVH.
- Clés (`.env`) : une copie hors serveur, hors du dépôt (même empreinte que la prod le 30/11/2026).
- Réglages et personnalisations : ce dépôt (`deploy/`).

Avant une mise à jour de l'image, copie ponctuelle de la base et du `.env` (étape 3 de la procédure plus bas),
effacée une fois la nouvelle version validée.

### Configs nginx (RunCloud)

```
/etc/nginx-rc/extra.d/
  app-secrets.location.http.cwnonce.conf        # Relit le nonce de la CSP (niveau http, directive map)
  app-secrets.location.main-before.secrets.conf # Reverse proxy vers Docker + injection de cw-custom.js avec le nonce
  app-secrets.location.main-before.assets.conf  # Proxy des assets statiques
  app-secrets.location.main-before.cwjs.conf    # Sert le fichier cw-custom.js
  app-secrets.location.main-before.cable.conf   # Ferme /cable (websocket ActionCable, inutilisé)
  app-secrets.location.main-before.pfb.conf     # Ferme /pfb (envoi et lecture de fichiers, partage de fichiers désactivé)
  app-secrets.headers.hsts.conf                 # HSTS : le navigateur reste en HTTPS (inclus par le headers.conf de RunCloud)
```

Les fichiers de `deploy/nginx/` portent les mêmes noms que sur le serveur.

Les deux blocs proxy (`secrets` et `assets`) donnent à l'appli l'adresse que nginx voit, jamais celle que
le visiteur annonce : `Forwarded` et `Client-IP` retirés, `X-Forwarded-For` remplacé par `$remote_addr`.
Sinon un visiteur choisit son IP et échappe aux limites par IP de l'appli. Ça suppose qu'aucun proxy (CDN)
ne se trouve devant nginx : en ajouter un obligerait à revoir ces lignes.

nginx-rc : 1.31.9.1 sur le VPS « CW apps » (Ubuntu 26.04), relevé le 27/11/2026 (paquet RunCloud,
`apt-get install nginx-rc`, qui ajoute `libmodsecurity3`). Avant une mise à jour, tester le nouveau programme
sans l'installer : `apt-get download`, `dpkg-deb -x`, puis `nginx-rc -t -c /etc/nginx-rc/nginx.conf` avec ses
bibliothèques (`LD_LIBRARY_PATH`).

La CSP de la 2.x (`strict-dynamic`) n'exécute que les scripts qui portent son nonce. nginx le relit
dans l'en-tête de la réponse et le recopie sur la balise de `cw-custom.js`. Si cette recopie se perd,
le script est bloqué sans bruit : plus de menus d'expiration ni de bouton « Copier le lien ».

### Personnalisations CW

Toutes les customisations sont externes au container Docker :
- **Branding** : variables d'env dans .env (PWP__BRAND__*)
- **CSS** : custom.css monté en volume (recompilé au boot via PWP_PRECOMPILE=true)
- **Labels/textes** : cw-custom.js injecté par nginx sub_filter
- **Footer** : liens cachés via CSS
- **Thème** : clair seulement, sans bascule (`PWP__THEME_MODE=light`)
- **Comptes** : fermés (`PWP__DISABLE_LOGINS=true`, `PWP__DISABLE_SIGNUPS=true` ; sans eux, la 2.x
  renvoie vers `/first_run` tant que la base n'a aucun compte)
- **Étape de clic** (depuis le 15/12/2026) : `PWP__PW__RETRIEVAL_STEP_DEFAULT: "true"` dans le compose (il l'emporte sur
  la ligne `false` du `.env`, qui reste identique à sa copie hors serveur) et case cochée de force par cw-custom.js. Le lien
  donné finit par `/r` : il ouvre une page « Afficher le contenu », qui ne compte pas comme une vue, puis le contenu.
  Les robots d'aperçu des messageries (Outlook et Teams : `SkypeUriPreview`) ouvraient le lien direct et usaient la
  vue (14/12/2026). Vaut aussi pour l'API quand l'option n'est pas précisée. La page de clic est construite par
  cw-custom.js (`customizeRetrievalStep`) : l'image n'y met qu'un lien nu, gardé tel quel. `GET /p/<jeton>` sans `/r`
  use toujours une vue, comme `GET /p/<jeton>.json`.

Les mises à jour upstream (`docker compose pull`) n'écrasent rien.

Depuis la 2.18, l'appli interroge chaque nuit le site de l'auteur pour annoncer les nouvelles versions dans `/admin`
(fermé ici). Le compose la coupe (`PWP__CHECK_FOR_UPDATES: "false"`) : la tâche reste au calendrier, mais s'arrête
aussitôt, sans appel réseau. Les versions se suivent à la main (notes de version de l'amont).

---

## Procédure de mise à jour

L'app a deux axes de mise à jour indépendants :

### 1. Mise à jour de l'image Docker (app upstream)

L'image `pglombardo/pwpush` est publiée sur DockerHub par l'auteur upstream. La version est épinglée
dans `deploy/docker-compose.yml` : ne jamais revenir à `stable`, qui change de version sans prévenir.

Pour appliquer une nouvelle version :

1. Essayer d'abord la nouvelle image en local, avec les réglages de prod et des clés de test : le CSS
   et le JS custom visent la structure HTML de l'image, et la CSP peut changer.
2. Changer l'étiquette dans `deploy/docker-compose.yml`, copier le fichier sur le serveur.
3. Sauvegarder la base (volume `cw-secrets-storage`, conteneur arrêté) et le `.env`.
4. Appliquer, avec le compte `ubuntu` (le compose appartient à root) :

```bash
scp -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519_vps3_ubuntu deploy/docker-compose.yml ubuntu@51.222.220.6:/tmp/compose.yml
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519_vps3_ubuntu ubuntu@51.222.220.6
sudo install -o root -g root -m 0644 /tmp/compose.yml /opt/cw-docker/secrets/compose.yml
sudo cw-secrets redemarrer          # télécharge l'image et recrée le conteneur (sain en 21 s le 27/11/2026)
sudo cw-secrets journaux | grep -E "Version|migrat"
```

Vérification :
```bash
ssh cwsecretsdaddou@51.222.220.6 "sudo cw-secrets sante; sudo cw-secrets version"
```

Les bascules passent par un script gardé hors git, avec le parcours de contrôle dans le navigateur (le mode
`complet` crée et lit un partage témoin) : contrôles, copie d'avant bascule (`.env`, compose, base), bascule, retour
automatique à l'ancienne version et à l'ancienne base en cas d'échec.
- 16/11/2026, 2.14.3 -> 2.17.2, 33 s de coupure, ancien serveur : `tasks/bascule-217.sh`.
- 15/12/2026, 2.19.1 -> 2.20.1 avec l'étape de clic, 27 s de coupure : `tasks/bascule-2201.sh`. Une seule recréation : il
  pose aussi `custom.css` et `cw-custom.js` (lus dans `~cwsecretsdaddou/pwpush/`, empreintes contrôlées) et les remet en
  cas de retour. Les contrôles seuls, sans coupure : `sed -n '1,/^echo "OK"/p' tasks/bascule-2201.sh | ssh ... 'sudo -n bash -s'`.
- 01/12/2026, 2.17.2 -> 2.19.1, 26 s de coupure, VPS « CW apps » : `tasks/bascule-2191.sh`. Il se lance avec le compte
  `ubuntu` (`ssh -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519_vps3_ubuntu ubuntu@51.222.220.6 'sudo -n bash -s' < tasks/bascule-2191.sh`), lit le nouveau compose déposé dans
  `/tmp`, et range sa copie dans `/srv/cw/secrets/sauvegardes/` (root, 700). Modèle pour la prochaine version : changer
  les empreintes, les numéros de version et le nom du dossier de copie.
- Parcours : `tasks/parcours-secrets.js` (`node tasks/parcours-secrets.js <adresse> <dossier> lecture|complet`).

Les personnalisations CW (CSS, JS, env vars) survivent car elles sont montées en volume ou injectées par nginx, pas dans l'image.

> **Attention** : si l'upstream modifie la structure HTML du formulaire, le CSS ou le JS custom pourrait ne plus cibler les bons éléments. Vérifier visuellement le site après chaque update.

> **Attention** : `/cable` est fermé par nginx (`app-secrets.location.main-before.cable.conf`). Si une nouvelle version de l'image se sert du websocket, ce blocage la cassera : vérifier dans le navigateur qu'aucune page ne tente d'ouvrir `/cable`.

> **Attention** : `/pfb` (adresses internes d'envoi et de lecture de fichiers, dont les `/pfb/multipart_uploads*` de la 2.20) est fermé par nginx (`app-secrets.location.main-before.pfb.conf`). Pour activer le partage de fichiers (`PWP__ENABLE_FILE_PUSHES`), il faut d'abord retirer ce fichier.

### 2. Mise à jour du repo local (sync avec upstream)

Le repo local est un fork de `pglombardo/PasswordPusher`. Il suit **l'étiquette de la version épinglée
en prod**, pas `master` : son code est celui de l'image en service, et les alertes Dependabot du dépôt
portent donc sur les dépendances de la prod. Les personnalisations CW ne touchent aucun fichier de
l'application : elles vivent dans `deploy/`, `CLAUDE.md`, `DEPLOY.md` (et une ligne de `.gitignore`).

À chaque changement de version épinglée (exemple : vX.Y.Z) :

```bash
cd /home/alexandre/Apps-coding/CW/CW_secrets
git fetch upstream --tags
git merge --no-ff --no-commit vX.Y.Z
git checkout vX.Y.Z -- .            # version officielle de tout fichier de l'application
git diff --cached --stat vX.Y.Z     # ne doit lister que les fichiers CW
git commit
git push origin master
```

### 3. Déploiement des fichiers custom modifiés localement

Si tu modifies `deploy/custom.css`, `deploy/cw-custom.js` ou les configs nginx en local :

```bash
# CSS ou JS custom : déposés dans le dépôt du compte, puis installés par root et conteneur recréé
# (nécessaire pour le CSS, que PWP_PRECOMPILE recompile au démarrage)
scp deploy/custom.css deploy/cw-custom.js cwsecretsdaddou@51.222.220.6:~/pwpush/
ssh cwsecretsdaddou@51.222.220.6 "sudo cw-secrets installer-fichiers"

# Configs nginx (si modifiées), avec le compte ubuntu
scp -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519_vps3_ubuntu deploy/nginx/*.conf ubuntu@51.222.220.6:/tmp/
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519_vps3_ubuntu ubuntu@51.222.220.6 "sudo cp /tmp/app-secrets.*.conf /etc/nginx-rc/extra.d/ && sudo nginx-rc -t && sudo systemctl reload nginx-rc"
```

---

## Commandes utiles

```bash
# Logs du container (200 dernières lignes)
ssh cwsecretsdaddou@51.222.220.6 "sudo cw-secrets journaux"

# Redémarrer
ssh cwsecretsdaddou@51.222.220.6 "sudo cw-secrets redemarrer"

# Voir la version en cours
curl -s https://secrets.collectifweb.ca/api/v1/version.json

# Recharger nginx (compte ubuntu)
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519_vps3_ubuntu ubuntu@51.222.220.6 "sudo nginx-rc -t && sudo systemctl reload nginx-rc"

# Health check
ssh cwsecretsdaddou@51.222.220.6 "sudo cw-secrets sante"

# Vérifier que /cable reste fermé (attendu : 404). Toujours en HTTP/1.1 : en HTTP/2, la réponse trompe.
curl -s -o /dev/null -w '%{http_code}\n' --http1.1 --max-time 4 -H 'Connection: Upgrade' -H 'Upgrade: websocket' -H 'Sec-WebSocket-Version: 13' -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' https://secrets.collectifweb.ca/cable

# Vérifier que /pfb reste fermé (attendu : 404 sans en-tête x-request-id, donc servi par nginx et non par Rails)
curl -s -o /dev/null -D - -X POST https://secrets.collectifweb.ca/pfb/direct_uploads | grep -iE '^HTTP|x-request-id'
```
