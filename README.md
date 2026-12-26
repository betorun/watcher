# watcher

L'agent que Bisocloud pose dans **chaque cluster Kubernetes** qu'il pilote.
Il regarde les pods des projets clients et prévient l'API (betorunapi)
quand l'un d'eux va mal : plantage en boucle, mémoire dépassée, image
introuvable, pod expulsé…

Vous arrivez dans l'équipe ? Les noms du projet (Bisorun, Bisocloud,
betorun, kubemanager) et la liste des dépôts sont expliqués dans le README
de **betorunapi**. Côté API, le watcher est décrit dans
`docs/modules/clusters.md` de betorunapi (ADR 0004 : pourquoi un programme
à part).

## Ce qu'il fait

Au démarrage, puis en continu :

1. **S'enregistre** auprès de l'API : `ClusterService/Enroll`.
2. **Lit sa configuration** à distance : `ConfigService/<cluster>/Get`
   (motifs suivis, délai anti-doublon, taille des lots), relue toutes les
   5 minutes.
3. **Regarde les pods** des namespaces gérés (label
   `kubemanager.io/managed=true`) et envoie leurs incidents par lots :
   `ProjectService/<cluster>/onPodEvent`.
4. **Publie les clés de signature** des comptes de service du cluster :
   `ClusterService/<cluster>/ServiceAccountKeys`. L'API s'en sert pour
   accepter les jetons des applications qui tournent sous un compte de
   service Bisocloud.

Motifs suivis par défaut : `CrashLoopBackOff`, `ImagePullBackOff`,
`CreateContainerConfigError`, `OOMKilled`, `Failed`, `Evicted`.

Une seule copie travaille à la fois (élection par *Lease* Kubernetes). Les
appels à l'API sont protégés par un coupe-circuit et des reprises
espacées : si l'API tombe, le watcher ne la noie pas.

**Attention au nom « restate ».** Le dossier `internal/restate`, l'option
`--restate-url` et la forme des chemins (`Service/<clé>/méthode`) viennent
d'un ancien choix. Aujourd'hui, le watcher parle directement à l'API
Bisocloud, sous `/kmanager/v1/clusters`. Il n'y a pas de serveur Restate.

## Le code

| Dossier | Contenu |
|---|---|
| `cmd/server` | Point d'entrée : signaux, élection, serveur santé et mesures. |
| `internal/kubernetes` | Le moteur : surveillance des pods, filtre, anti-doublon, lots ; clés OIDC du cluster. |
| `internal/restate` | Le client de l'API Bisocloud (voir plus haut pour le nom). |
| `internal/auth` | Connexion à l'API : fichier de clé ou clé d'API. |
| `internal/config` | Réglages : options, variables d'environnement, `config.yaml`. |
| `internal/metrics` | Mesures Prometheus. |
| `chart/` | Chart Helm d'installation dans un cluster. |

## Lancer en local

Prérequis : Go 1.27, un cluster de dev (k3d) dans `KUBECONFIG`, l'API qui
tourne en local.

```sh
go build -o bin/watcher ./cmd/server
./bin/watcher \
  --restate-url http://127.0.0.1:8080/kmanager/v1/clusters \
  --cluster-id dev-local \
  --key-file ./key.json
```

Le fichier de clé se crée dans la console, page des clés de cluster (type
« fichier de clé »). Ne le commitez jamais.

## Connexion à l'API

Le watcher se connecte comme **compte de service de son cluster**. Une clé
ne marche que pour le cluster pour lequel elle a été créée. Deux façons,
jamais les deux à la fois :

- **Fichier de clé (recommandé)** : `--key-file` ou `WATCHER_KEY_FILE`. Le
  watcher signe une courte preuve avec sa clé privée et l'échange contre un
  jeton d'une heure (RFC 7523). Aucun secret durable ne passe sur le
  réseau. Le jeton est renouvelé 5 minutes avant la fin, et après un 401.
- **Clé d'API** : `--api-key` ou `WATCHER_API_KEY` (`btr_live_…`), envoyée
  dans l'en-tête `X-API-Key`.

Avec le chart Helm :

```sh
kubectl -n <namespace> create secret generic watcher-key-file --from-file=key.json=<fichier>
# puis, dans les valeurs : kubemanager.keyFileExistingSecret=watcher-key-file
```

## Réglages

| Option | Variable | Rôle |
|---|---|---|
| `--restate-url` | `RESTATE_URL` | Adresse de l'API, jusqu'à `/clusters` inclus (obligatoire). |
| `--cluster-id` | `CLUSTER_ID` | Identifiant du cluster, stable (obligatoire). |
| `--key-file` | `WATCHER_KEY_FILE` | Fichier de clé du compte de service. |
| `--api-key` | `WATCHER_API_KEY` | Clé d'API, si pas de fichier de clé. |
| `--watch-namespace-mode` | `WATCH_NAMESPACE_MODE` | `single` (un namespace) ou `label` (tous ceux qui portent le label). |
| `--watch-namespace` | `WATCH_NAMESPACE` | Le namespace, en mode `single`. |
| `--managed-ns-label` | `MANAGED_NS_LABEL` | Le label, en mode `label`. |
| `--http-listen` | `HTTP_LISTEN` | Adresse du serveur santé et mesures (défaut `:8080`). |
| `--restate-timeout` | `RESTATE_TIMEOUT` | Délai des appels à l'API (défaut `5s`). |
| `--remote-config-fetch` | `REMOTE_CONFIG_FETCH` | Intervalle de relecture de la configuration (défaut `5m`). |

Le détail est dans [`internal/config/README.md`](internal/config/README.md).

## Surveiller le watcher

Sur `:8080` :

- `/metrics` : mesures Prometheus ;
- `/healthz` et `/readyz` : sondes de vie et de disponibilité ;
- `/debug/pprof` : profilage.

Chaque incident envoyé laisse une ligne `AUDIT EVENT` dans les journaux.
L'API, elle, suit le dernier signe de vie de chaque watcher et alerte s'il
se tait.

## Vérifier et publier

```sh
go vet ./...
go test ./...
```

La CI ne fait que ces tests. L'image de production est construite,
scannée et poussée depuis le poste, par les scripts de betorun-prod-bundle
(`scripts/build-push.sh watcher`). Elle est ensuite posée sur le cluster
depuis le back-office (« Préparer le cluster »).

## Règles de l'équipe

- On travaille sur `dev`. `main` est la production : on n'y va que par une
  PR.
- Commits signés (`git commit -s`). Le sujet suit la forme
  `<domaine> : <ce qui change>`. Lancez `gitleaks protect --staged` avant
  chaque commit. Pas de force-push.
- Aucun secret dans le dépôt ni dans `values.yaml` : clés et fichiers de clé
  passent par des Secrets Kubernetes.
