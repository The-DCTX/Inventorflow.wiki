# Sécurité & mots de passe

> ⚠️ **À faire dès l'installation.** InventorFlow est livré avec des identifiants **par défaut, publics** (visibles dans le dépôt). Tant qu'ils ne sont pas changés, **n'importe qui connaissant le projet peut accéder à votre installation.**

Valeurs par défaut (en tête de `install.sh`) :

| Identifiant | Valeur par défaut | Où il sert |
|---|---|---|
| `DB_PASS` | `InventorFlow2024!` | mot de passe de l'utilisateur MariaDB `inventorflow` |
| `ADMIN_PASS` | `AdminTest2024!` | mot de passe du compte **admin** de l'application |

---

## Le plus simple : changer AVANT d'installer

Éditez les valeurs en tête de `install.sh` **avant** de lancer l'installeur :

```bash
DB_PASS="UnMotDePasseBaseFort_#2026"
ADMIN_PASS="UnMotDePasseAdminFort_#2026"
```

Puis `sudo bash install.sh`. L'installeur créera l'utilisateur MariaDB et le compte admin directement avec **vos** mots de passe.

---

## Changer APRÈS une installation déjà faite

### 1. Mot de passe administrateur de l'application

Le plus simple, depuis l'interface :

1. Connectez-vous (`admin` / mot de passe par défaut).
2. **Paramètres → Utilisateurs** → éditez le compte admin → **nouveau mot de passe**.

Le mot de passe est stocké en **bcrypt** (jamais en clair).

### 2. Mot de passe de la base de données

Deux étapes — changez-le dans MariaDB **et** dans la config de l'app, sinon l'app ne pourra plus se connecter.

```bash
# a) Dans MariaDB
sudo mysql -e "ALTER USER 'inventorflow'@'localhost' IDENTIFIED BY 'NOUVEAU_MOT_DE_PASSE'; FLUSH PRIVILEGES;"

# b) Dans la config de l'app (adaptez le chemin d'installation)
sudo nano /var/www/inventor-flow/config/db.php
#   -> remplacez la ligne :  define('DB_PASS', '...');  par votre nouveau mot de passe
```

Vérifiez ensuite que l'app se reconnecte (rechargez le tableau de bord). En cas d'erreur de connexion, c'est que les deux valeurs ne correspondent pas.

---

## Bonnes pratiques

- Utilisez des mots de passe **longs et uniques** (gestionnaire de mots de passe recommandé).
- Ne committez **jamais** `config/db.php` (il est déjà exclu du dépôt par `.gitignore`).
- Mettez InventorFlow **derrière HTTPS** (voir **[[Reverse-proxy-nginx-HTTPS]]**).
- Limitez l'accès réseau au serveur (pare-feu, VPN, réseau interne).
- Les **clés d'API** d'enrôlement des agents sont propres à chaque client : révoquez/régénérez-les depuis **Clés API** si besoin.
