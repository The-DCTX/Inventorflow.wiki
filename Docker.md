# 🐳 Déploiement Docker

Pile complète (application + base MariaDB) via **Docker Compose**.

## Démarrage
```bash
cp .env.example .env      # réglez les mots de passe, le port, etc.

# Image officielle pré-construite (rapide, multi-arch amd64/arm64 — recommandé) :
docker compose pull && docker compose up -d

# — ou — compiler depuis les sources (développement) :
docker compose up -d --build
```

> L'image officielle est publiée sur **GHCR** à chaque release : `ghcr.io/the-dctx/inventorflow:<version>` (et `:latest`). Elle évite toute compilation locale — appréciable sur ARM (Raspberry Pi, Freebox…).
- **Application** : http://localhost:8080 *(ou `http://<IP_DU_SERVEUR>:8080` si Docker tourne sur une autre machine)*
- **Login** : `admin` / valeur de `ADMIN_PASS`

La base de données, le compte administrateur et les migrations sont initialisés **automatiquement** au premier démarrage.

## Stockage persistant (données & sauvegardes)

Les données **survivent** aux redémarrages et aux reconstructions d'image grâce à deux **volumes Docker nommés**, déclarés dans `docker-compose.yml` :

| Volume | Contenu | Emplacement dans le conteneur |
|--------|---------|-------------------------------|
| `db_data` | la base MariaDB : tout l'inventaire, employés, licences, facturation, utilisateurs… | `db` → `/var/lib/mysql` |
| `app_backups` | les sauvegardes générées (`db-*.sql.gz`, `files-*.tar.gz`, `presafe-*`) | `app` → `/var/www/html/backups` |

```bash
docker volume ls                          # lister les volumes
docker volume inspect <projet>_db_data    # voir l'emplacement réel sur l'hôte
```
*(le préfixe `<projet>` correspond au nom du dossier contenant le `docker-compose.yml`).*

> ⚠️ `docker compose down` **conserve** les volumes (données intactes au redémarrage).
> `docker compose down -v` **supprime** les volumes → **perte totale des données**. À réserver à une remise à zéro volontaire.

### Accéder aux sauvegardes depuis l'hôte (option pratique)
Par défaut les sauvegardes restent dans le volume `app_backups`. Pour les retrouver dans un dossier de la machine (et les copier ailleurs facilement), remplacez la ligne du service `app` dans `docker-compose.yml` :
```yaml
    volumes:
      - ./backups:/var/www/html/backups    # dossier ./backups de l'hôte (bind mount)
```
à la place de `- app_backups:/var/www/html/backups`.

### Sauvegarder un volume vers une archive
```bash
docker run --rm -v <projet>_db_data:/data -v "$PWD":/out alpine \
  tar czf /out/db_data-backup.tar.gz -C /data .
```

## Variables d'environnement (`.env`)

Toutes ces variables sont lues **au démarrage** du conteneur (l'*entrypoint* génère `config/db.php` et, si fourni, `config/recovery.php`). Modifier `.env` puis relancer `docker compose up -d` applique les changements.

| Variable | Rôle | Défaut |
|----------|------|--------|
| `APP_PORT` | port HTTP exposé sur l'hôte | `8080` |
| `DB_NAME` / `DB_USER` | base et utilisateur MariaDB | `inventorflow` |
| `DB_PASS` | mot de passe de l'utilisateur applicatif | — |
| `DB_ROOT_PASS` | mot de passe root MariaDB | — |
| `ADMIN_PASS` | mot de passe du compte `admin` (1er démarrage) | `AdminTest2024!` |
| `RECOVERY_PASS` | mot de passe de la page de secours `/recovery.php` (vide = désactivée) | *(vide)* |

> 🔐 Changez **tous** les mots de passe par défaut avant une mise en service réelle.

## Mise à jour
```bash
git pull                       # récupérez la nouvelle version
docker compose up -d --build
```
Les migrations additives s'appliquent automatiquement ; les volumes (données) sont préservés.

## Exploitation
```bash
docker compose logs -f app     # journaux de l'application
docker compose ps              # état des conteneurs
docker compose down            # arrêt (données conservées)
```

> Pour une exposition publique, placez un **reverse-proxy HTTPS** (Caddy, Traefik, nginx) devant le port de l'application.
