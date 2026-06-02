# Questions fréquentes (utilisateurs)

Réponses aux questions courantes lors de **l'utilisation** d'InventorFlow.
*(Présentation, installation et architecture : voir le README du dépôt.)*

---

## Postes & agent

**Comment ajouter un poste ?**
Deux façons : manuellement (**Parc informatique → Nouveau poste**) ou automatiquement en déployant l'**agent** sur la machine (**fiche client → Déployer l'agent**). L'agent crée/complète le poste tout seul.

**Comment déployer l'agent sur un poste Windows / macOS / Linux ?**
Bouton **« Déployer l'agent »** sur la fiche du client : il fournit une commande prête à coller (clé du client déjà incluse). macOS/Linux = script bash ; **Windows = PowerShell (installé en service)**.

**Un poste n'apparaît pas après le déploiement de l'agent.**
- Vérifiez que l'agent a bien la **clé d'API** du bon client.
- Vérifiez que le poste peut joindre le serveur (HTTPS/port).
- Le premier envoi se fait au prochain cycle (≈ horaire) — patientez ou relancez l'agent.

**Pourquoi un poste est marqué « hors ligne » ?**
Le statut dépend du dernier *heartbeat* : **en ligne < 65 min**, *récemment vu* < 24 h, sinon *possiblement éteint*. Un poste éteint ou dont l'agent ne tourne plus passe hors ligne.

**Comment supprimer ou (ré)attribuer plusieurs postes d'un coup ?**
Cochez les postes dans le Parc → la **barre d'actions** apparaît : *Attribuer licences* (machine) ou *Supprimer la sélection* (rouge, avec confirmation).

---

## Licences

**Différence entre licence « Machine » et « Utilisateur » ?**
- **Machine** = liée au poste (antivirus, OS…).
- **Utilisateur** = nominative (Office, Adobe…).
Le type se choisit dans l'édition de la licence (champ « Attribuable à ») ; à l'attribution, l'onglet s'adapte (Postes ou Utilisateurs).

**Comment attribuer une licence ?**
Depuis la fiche licence, le panneau d'attribution, ou en lot via la sélection multiple (postes) / le bouton clé (employés). Le compteur de **sièges** se met à jour automatiquement.

**Pourquoi « sièges insuffisants » m'empêche d'attribuer ?**
La licence n'a plus de sièges libres (utilisés = total). Augmentez le nombre de sièges ou révoquez une attribution existante.

---

## Employés & rapports

**Comment importer mes utilisateurs depuis Active Directory (ou un CSV) ?**
**Utilisateurs → Importer CSV** : export AD via PowerShell, ou CSV générique (modèle fourni). Détails et format : **[[Import-export-CSV]]**.

**Comment recevoir des alertes par email (sauvegardes) ?**
**Paramètres → Notifications email** (presets Gmail / Outlook / Brevo / SMTP custom) + bouton de test. Détails : **[[Notifications-email]]**.

**Que se passe-t-il quand je désactive/supprime un employé ?**
L'**assistant d'offboarding** propose, par ressource : remettre ses **postes** en stock (ou réattribuer) et **révoquer/transférer** ses **licences**. Les sièges sont recomptés automatiquement.

**Quelle différence entre rapport « interne » et « client » ?**
- *Interne* : marges, coûts et marge nette visibles.
- *Client* : prix de vente seulement (marges masquées). Choisissez la version au moment de la génération.

---

## Administration

**Comment changer le mot de passe admin / gérer les comptes ?**
**Paramètres → Utilisateurs** (superadmin). Rôles : superadmin (tous clients), admin (1 client), viewer (lecture seule).

**Comment basculer entre clients ?**
Sélecteur **« Client actif »** dans la barre latérale (ou page **Clients → Accéder au tableau de bord**).

**Comment changer le port ou l'URL de l'application ?**
Le port se règle à l'installation (`APP_PORT`) ; l'URL publique se définit dans **Paramètres**. Voir aussi le README (variables de `install.sh`).

---

## Scripts, sauvegardes & droits

**Comment lancer l'installeur sans interaction / quelles sont ses options ?**
`-y` (non-interactif, saute l'avertissement), `--help` (aide + config). Les paramètres (port, base, mot de passe admin) se règlent en tête du script. Détails : **[[Maintenance-et-Sauvegardes]]**.

**Pourquoi l'installeur me demande de taper « OUI » puis « SUPPRIMER » ?**
« OUI » = consentement (serveur adapté). « SUPPRIMER » n'apparaît que si vous choisissez d'**écraser une base existante** — et un `mysqldump` de sauvegarde est tenté avant toute purge.

**Comment sauvegarder et restaurer la base ?**
`sudo bash maintenance/backup.sh` (dump compressé dans `backups/`). Restauration : `gunzip -c … | mysql -u inventorflow -p inventorflow`. Voir **[[Maintenance-et-Sauvegardes]]**.

**« Permission denied » ou le script se bloque (cron/SSH).**
Les scripts tournent **en root** (`sudo`). En contexte non-interactif (cron, `screen`), `sudo` peut exiger un terminal : lancez en root direct ou configurez `sudo` NOPASSWD. Pour la base, utilisez l'**utilisateur applicatif** (jamais root). Tableau complet des pièges de droits : **[[Maintenance-et-Sauvegardes]]**.

## Dépannage

**Un changement (CSS/affichage) n'apparaît pas.**
C'est presque toujours un **cache** (navigateur ou reverse-proxy). Rechargement forcé ; le cache-busting automatique (`?v=…`) règle le cas côté serveur. Derrière un proxy : voir **[[Reverse-proxy-nginx-HTTPS]]**.

**Comment mettre InventorFlow en HTTPS / derrière nginx ?**
Reverse proxy nginx (ou OpenResty) avec l'en-tête `X-Forwarded-Proto` indispensable, plus les pièges cache et hairpin NAT : **[[Reverse-proxy-nginx-HTTPS]]**.

**Erreur à l'installation** (`Invalid command 'DirectoryIndex'`, `pdo_mysql: undefined symbol`, PHP affiché en texte brut)
Ces cas viennent d'une stack PHP/Apache incomplète. L'installeur les corrige (PHP-FPM + `proxy_fcgi`, `a2enmod dir`, cœur PDO). Sur un serveur **propre/dédié**, l'installation passe directement — voir le README.

**Comment repartir d'une installation propre (test) ?**
Sur une VM jetable uniquement : remise à zéro puis réinstallation. Voir **[[Maintenance-et-Sauvegardes]]**.
