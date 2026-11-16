## Déploiement - RunCloud / Digital Ocean

**Serveur** : 159.89.118.112
**User** : cwsecretsdaddou
**URL** : secrets.collectifweb.ca
**Gestion serveur** : RunCloud
**App** : Docker (pglombardo/pwpush:2.17.2, version épinglée ; 2.14.3 le 17/10/2026, 2.17.2 le 16/11/2026)
**Upstream** : https://github.com/pglombardo/PasswordPusher.git

### Fichiers sur le serveur

```
~/pwpush/
  docker-compose.yml   # Container config
  .env                 # Secrets et variables (chmod 600)
  custom.css           # CSS Collectif (volume mount)
  cw-custom.js         # JS custom (servi par nginx)
```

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

nginx-rc : 1.31.1 depuis le 16/11/2026 (paquet RunCloud, `apt-get install nginx-rc`, qui ajoute
`libmodsecurity3`). Avant une mise à jour, tester le nouveau programme sans l'installer :
`apt-get download`, `dpkg-deb -x`, puis `nginx-rc -t -c /etc/nginx-rc/nginx.conf` avec ses bibliothèques
(`LD_LIBRARY_PATH`). Au 16/11/2026, le dépôt RunCloud pour Ubuntu 20.04 n'avait rien de plus récent.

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

Les mises à jour upstream (`docker compose pull`) n'écrasent rien.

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
3. Sauvegarder la base (volume `pwpush_pwpush-storage`, conteneur arrêté) et le `.env`.
4. Appliquer :

```bash
ssh cwsecretsdaddou@159.89.118.112
cd ~/pwpush
docker compose pull                 # Télécharge l'image épinglée
docker compose up -d --wait         # Redémarre (≈ 1 min avec la précompilation CSS, mesuré le 17/10/2026)
docker compose logs pwpush | grep -E "Version|migrat"
```

Vérification :
```bash
curl -sf -H 'Host: secrets.collectifweb.ca' http://127.0.0.1:5100/up && echo "OK"
```

Le 16/11/2026 (2.14.3 -> 2.17.2, 33 s de coupure), la bascule est passée par un script : contrôles, sauvegarde
(`.env`, compose, base) dans `~/sauvegardes/`, bascule, retour automatique à l'ancienne version en cas d'échec.
Il est gardé hors git, avec le parcours de contrôle dans le navigateur (le mode `complet` crée et lit un partage
témoin) : `tasks/bascule-217.sh` et `tasks/parcours-secrets.js`. Bons modèles pour la prochaine version ou la migration.

Les personnalisations CW (CSS, JS, env vars) survivent car elles sont montées en volume ou injectées par nginx, pas dans l'image.

> **Attention** : si l'upstream modifie la structure HTML du formulaire, le CSS ou le JS custom pourrait ne plus cibler les bons éléments. Vérifier visuellement le site après chaque update.

> **Attention** : `/cable` est fermé par nginx (`app-secrets.location.main-before.cable.conf`). Si une nouvelle version de l'image se sert du websocket, ce blocage la cassera : vérifier dans le navigateur qu'aucune page ne tente d'ouvrir `/cable`.

> **Attention** : `/pfb` (adresses internes d'envoi et de lecture de fichiers) est fermé par nginx (`app-secrets.location.main-before.pfb.conf`). Pour activer le partage de fichiers (`PWP__ENABLE_FILE_PUSHES`), il faut d'abord retirer ce fichier.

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
# CSS ou JS custom
scp deploy/custom.css cwsecretsdaddou@159.89.118.112:~/pwpush/
scp deploy/cw-custom.js cwsecretsdaddou@159.89.118.112:~/pwpush/

# Redémarrer le container (nécessaire pour le CSS car PWP_PRECOMPILE recompile au boot)
ssh cwsecretsdaddou@159.89.118.112 "cd ~/pwpush && docker compose down && docker compose up -d"

# Configs nginx (si modifiées)
scp deploy/nginx/*.conf cwsecretsdaddou@159.89.118.112:/tmp/
ssh cwsecretsdaddou@159.89.118.112 "sudo cp /tmp/app-secrets.*.conf /etc/nginx-rc/extra.d/ && sudo nginx-rc -t && sudo systemctl reload nginx-rc"
```

---

## Commandes utiles

```bash
# Logs du container
ssh cwsecretsdaddou@159.89.118.112 "cd ~/pwpush && docker compose logs -f"

# Redémarrer
ssh cwsecretsdaddou@159.89.118.112 "cd ~/pwpush && docker compose restart"

# Voir la version en cours
curl -s https://secrets.collectifweb.ca/api/v1/version.json

# Recharger nginx
ssh cwsecretsdaddou@159.89.118.112 "sudo nginx-rc -t && sudo systemctl reload nginx-rc"

# Health check
ssh cwsecretsdaddou@159.89.118.112 "curl -sf -H 'Host: secrets.collectifweb.ca' http://127.0.0.1:5100/up && echo OK"

# Vérifier que /cable reste fermé (attendu : 404). Toujours en HTTP/1.1 : en HTTP/2, la réponse trompe.
curl -s -o /dev/null -w '%{http_code}\n' --http1.1 --max-time 4 -H 'Connection: Upgrade' -H 'Upgrade: websocket' -H 'Sec-WebSocket-Version: 13' -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' https://secrets.collectifweb.ca/cable

# Vérifier que /pfb reste fermé (attendu : 404 sans en-tête x-request-id, donc servi par nginx et non par Rails)
curl -s -o /dev/null -D - -X POST https://secrets.collectifweb.ca/pfb/direct_uploads | grep -iE '^HTTP|x-request-id'
```
