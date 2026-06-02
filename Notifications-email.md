# Notifications email

InventorFlow peut envoyer des **alertes par email** — principalement l'**état des sauvegardes** (succès / échec).

## Configurer l'envoi

**Paramètres → Notifications email.** Renseignez l'expéditeur et le serveur d'envoi. Des **presets** facilitent la configuration :

| Preset | Usage |
|---|---|
| **Gmail** | compte Google (mot de passe d'application requis) |
| **Outlook / Hotmail** | compte Microsoft |
| **Brevo** | envoi via l'API/SMTP Brevo (Sendinblue) |
| **SMTP custom** | n'importe quel serveur SMTP (hôte, port, utilisateur, mot de passe) |

Champs clés : `admin_email` (destinataire des alertes), expéditeur (`smtp_from` / nom), et les paramètres SMTP.

## Tester
Un bouton **« Test de notification »** envoie un email de vérification à l'adresse admin pour confirmer que la configuration fonctionne.

## Ce qui déclenche un email

- **Alertes de sauvegarde** : le script `maintenance/backup.sh` appelle `api/backup-notify.php` à la fin d'un backup ; en cas d'**échec** (ou de succès, selon les options `notif_backup_error` / mots-clés succès/échec), une notification est envoyée à l'admin.
- Le **test** manuel ci-dessus.

## Bon à savoir
- Les **identifiants SMTP** sont stockés dans les réglages de l'app (table `app_settings`) — ils ne doivent **jamais** être committés (ils ne le sont pas : la config locale est exclue du dépôt).
- Pour Gmail/Outlook, utilisez un **mot de passe d'application** (l'auth simple est souvent bloquée).
