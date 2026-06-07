# Maintenance, scripts & sauvegardes

Tout ce qui concerne l'**exploitation** : options du script d'installation, sauvegardes/restauration, entretien, et les **pièges de droits** à connaître.

---

## Script d'installation — options & comportement

`install/install.sh` (lancé en **root**) :

```bash
sudo bash install/install.sh            # interactif : affiche un avertissement, attend "OUI"
sudo bash install/install.sh -y         # non-interactif : saute l'avertissement (serveurs dédiés / tests)
bash install/install.sh --help          # aide complète + valeurs de config actuelles
```

- **Avertissement / consentement** : en interactif, il faut taper **`OUI`** pour confirmer une install sur un serveur adapté (l'option `-y` saute cette étape).
- **Base existante** : si une base MariaDB/MySQL est détectée, le script propose **1) Tout écraser** / **2) Conserver**.
  - L'option « Tout écraser » exige de taper **`SUPPRIMER`** en toutes lettres, et tente d'abord un **`mysqldump` de sauvegarde** dans `/var/backups/` avant toute purge.
  - Par défaut → **conservation** des données.
- **Configuration** : port, répertoire, identifiants DB, mot de passe admin se règlent **en tête du script** (`APP_PORT`, `INSTALL_DIR`, `DB_*`, `ADMIN_PASS`).

> ⛔ **`install.sh` est réservé aux installations NEUVES.** Il réimporte le schéma (`install.sql` fait des `DROP TABLE`) : le relancer sur une install en production **effacerait vos données**. Par sécurité, le script **refuse** désormais de s'exécuter s'il détecte une base InventorFlow déjà peuplée (sauf choix explicite « Tout écraser »). **Pour mettre à jour, voir ci-dessous — jamais `install.sh`.**

---

## Mises à jour

**Ne relancez jamais `install.sh`** pour mettre à jour (voir l'avertissement ci-dessus). Utilisez l'une de ces méthodes **non destructives** (sauvegarde auto avant migration, `config/` préservé) :

### En un clic (recommandé)
**Administration → Mises à jour** : recherche la dernière version, affiche les notes, et installe en un clic.

Si le bouton indique que la **règle sudo** n'est pas configurée (install antérieure à la fonctionnalité), activez-la **une fois** — opération **sûre, sans toucher aux données** :
```bash
sudo bash maintenance/enable-oneclick.sh          # serveur web = www-data (défaut)
sudo bash maintenance/enable-oneclick.sh nginx    # ou un autre utilisateur web
```

### En ligne de commande
```bash
sudo bash maintenance/update.sh            # vers la dernière release
sudo bash maintenance/update.sh --dry-run  # simulation, ne modifie rien
```

> Les **agents** déployés se mettent à jour **automatiquement** (ils comparent leur version au serveur) — aucun re-déploiement manuel.

---

## Sauvegardes

```bash
sudo bash maintenance/backup.sh
```
- Lit les identifiants **depuis `config/db.php`** (pas besoin du compte root MySQL).
- Produit un dump SQL **compressé** dans `<INSTALL_DIR>/backups/`.
- Déclenchable aussi depuis l'app (API `backup.php`).

**Restauration — depuis l'interface (recommandé) :**

**Sauvegardes → Restaurer une sauvegarde** : choisissez un jeu de sauvegarde, **explorez** son contenu (arborescence des fichiers, tables de la base) puis restaurez la **base de données et/ou les fichiers**, au choix. Une **sauvegarde de sécurité horodatée** (`presafe-AAAA-MM-JJ_HHMMSS`) est créée automatiquement **avant** toute restauration : un retour en arrière est toujours possible.

**Page de restauration de secours :**

Si l'application est inaccessible (interface cassée), ouvrez **`/recovery.php`** — une page autonome protégée par un **mot de passe de secours dédié**, indépendant de la base de données (défini dans **Sauvegardes → Restauration de secours**). Elle permet d'explorer et de restaurer une sauvegarde sans passer par la connexion habituelle, et fonctionne même si le reste du site est cassé.

**Restauration manuelle (ligne de commande) :**
```bash
sudo bash maintenance/restore.sh --db db-AAAA-MM-JJ.sql.gz                                   # base seule
sudo bash maintenance/restore.sh --files files-AAAA-MM-JJ.tar.gz                             # fichiers seuls
sudo bash maintenance/restore.sh --db db-AAAA-MM-JJ.sql.gz --files files-AAAA-MM-JJ.tar.gz   # les deux
sudo bash maintenance/restore.sh --db db-AAAA-MM-JJ.sql.gz --dry-run                         # vérifier sans appliquer
```
*(les sauvegardes sont dans `<INSTALL_DIR>/backups/` ; `config/db.php` est préservé lors de la restauration des fichiers).*

**Rétention automatique (cron, 3 h chaque nuit) :**
```bash
sudo bash maintenance/purge.sh
```
- `monitoring_snapshots` purgés > 90 jours · `security_events` > 180 jours.

---

## Tuning MariaDB
```bash
sudo bash maintenance/tune_mariadb.sh
```
Buffer pool 128 Mo → 4 Go (serveur 16 Go), `event_scheduler`, caches. Écrit `/etc/mysql/mariadb.conf.d/99-inventorflow.cnf`.

---

## Remise à zéro (tests uniquement)
Sur une **VM jetable** : `sudo bash nuke-inventorflow.sh --yes` purge Apache/PHP/MySQL **et** l'app.
> ⚠️ Toujours **purge des paquets PUIS suppression des dossiers** (jamais l'inverse — voir « Droits & permissions »).

---

## ⚠️ Droits & permissions — pièges à connaître

Basé sur des cas réellement rencontrés :

| Problème | Cause | Solution |
|---|---|---|
| `Permission denied` au lancement d'un script | pas exécuté en root | préfixer par `sudo` (install/backup/purge/tune le nécessitent) |
| Script qui **se bloque ou échoue en cron / `screen` / SSH non-interactif** | `sudo` exige un terminal (tty) | exécuter **en root directement**, ou configurer un `sudo` **NOPASSWD**, ou lancer dans une vraie session |
| `mysqldump`/restauration : **accès refusé** | mauvais compte MySQL | utiliser l'**utilisateur de l'app** (`config/db.php`), **pas** `root` |
| `Cannot write` / l'app ne peut pas écrire | propriété/permissions du dossier | `chown -R www-data:www-data <INSTALL_DIR>` ; `backups/` et `data/` doivent être **inscriptibles** |
| Après suppression manuelle de `/etc/mysql` ou `/var/lib/mysql` : **dpkg cassé** (état `iU`) | `rm` sans purge des paquets | **ne jamais** `rm` ces dossiers seuls : faire `apt-get purge` **+** `rm` **ensemble** (c'est ce que fait le script de remise à zéro) |
| `dpkg`/`apt` verrouillé pendant l'install | un autre apt tourne | attendre la fin (l'installeur libère les verrous obsolètes au démarrage) |

**Règle d'or** : les scripts d'exploitation tournent **en root**, accèdent à la base via l'**utilisateur applicatif**, et toute purge de paquets/dossiers système doit rester **atomique** (purge + rm ensemble).
