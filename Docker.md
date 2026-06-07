# 🐳 Déploiement Docker

Pile complète (application + base MariaDB) via **Docker Compose**.

## Démarrage
```bash
cp .env.example .env      # réglez les mots de passe, le port, etc.
docker compose up -d --build
```
- **Application** : http://localhost:8080 *(ou `http://<IP_DU_SERVEUR>:8080` si Docker tourne sur une autre machine)*
- **Login** : `admin` / valeur de `ADMIN_PASS`

La base de données, le compte administrateur et les migrations sont initialisés **automatiquement** au premier démarrage.

## Réglages (`.env`)
| Variable | Rôle |
|----------|------|
| `APP_PORT` | port HTTP exposé (défaut `8080`) |
| `DB_PASS` / `DB_ROOT_PASS` | mots de passe MariaDB |
| `ADMIN_PASS` | mot de passe du compte `admin` |
| `RECOVERY_PASS` | mot de passe de la page de secours `/recovery.php` (laisser vide pour ne pas l'activer) |

## Données & persistance
Les données survivent aux redémarrages grâce à deux volumes Docker :
- **`db_data`** — la base de données ;
- **`app_backups`** — les sauvegardes (`backups/`).

> ⚠️ `docker compose down -v` supprime les volumes **et donc toutes les données**. Un simple `docker compose down` les conserve.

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
