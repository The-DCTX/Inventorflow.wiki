# Authentification — TOTP (2FA) & LDAP/LDAPS

InventorFlow gère deux mécanismes d'authentification complémentaires, configurables par un **super-administrateur**.

## Double authentification (TOTP / 2FA)

Compatible avec Google Authenticator, Aegis, Bitwarden, etc.

### Politique globale
**Paramètres → Politique TOTP globale** (super-admin) :

| Politique | Effet |
|---|---|
| **Désactivé** | Personne n'utilise le TOTP. |
| **Optionnel** | Chaque utilisateur peut l'activer ; s'il est activé, il est exigé à la connexion. |
| **Obligatoire pour tous** | Tout compte ayant configuré son TOTP doit le saisir ; un bandeau invite les autres à le configurer. |

### Activer le TOTP sur son compte
1. **Paramètres → Double authentification → Configurer le TOTP**.
2. Scannez le **QR code** avec votre application d'authentification.
3. Saisissez le code à 6 chiffres pour confirmer.
4. **Conservez les 8 codes de secours** affichés : ils permettent de se connecter en cas de perte du téléphone (chacun n'est utilisable qu'une fois).

À la connexion suivante, après l'identifiant et le mot de passe, une **deuxième étape** demande le code à 6 chiffres (ou un code de secours).

### Réinitialiser le TOTP d'un utilisateur
Un super-administrateur peut réinitialiser le TOTP d'un compte depuis **Comptes utilisateurs** (bouton dédié) — utile si l'utilisateur a perdu son application et ses codes de secours.

## Authentification LDAP / LDAPS

Permet de déléguer la vérification du mot de passe à un annuaire (**Active Directory**, **OpenLDAP**). Le rôle et le client restent gérés dans InventorFlow.

### Configuration
**Paramètres → Annuaire LDAP / LDAPS** (super-admin) :
- **Hôte** et **port** (389 ou 636).
- **Base DN** (ex. `dc=exemple,dc=com`).
- **Compte de service** (DN + mot de passe) pour rechercher l'utilisateur — optionnel.
- **Filtre utilisateur** : `(sAMAccountName={username})` pour AD, `(uid={username})` pour OpenLDAP. `{username}` est remplacé par l'identifiant saisi.
- Bouton **Tester la connexion**.

### Sécurité TLS
- **StartTLS** (port 389) ou **LDAPS natif** (port 636).
- **Certificat CA** : collez le certificat **PEM** ou importez un fichier, ou désactivez la vérification pour un certificat auto-signé.

### Rattacher un utilisateur à l'annuaire
Dans **Comptes utilisateurs**, réglez la **source d'authentification** du compte sur **LDAP**. Son mot de passe sera alors vérifié par l'annuaire ; le compte local conserve son rôle et son client.

> 💡 Gardez au moins un compte **super-administrateur local** (non-LDAP) pour ne pas perdre l'accès si l'annuaire devient indisponible.
