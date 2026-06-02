# Premiers pas

Guide d'utilisation après installation. *(Installer le serveur : voir le README.)*

## 1. Se connecter
Ouvrez `http://<IP_DU_SERVEUR>:8080`, connectez-vous (`admin` / mot de passe défini à l'install) et **changez le mot de passe** (Paramètres → Utilisateurs).

## 2. Créer un client
**Clients → Nouveau client** (nom + code). En multi-client, tout le reste (postes, employés, licences) est rattaché au **client actif** (sélecteur dans la barre latérale).

## 3. Ajouter des postes
- **Manuellement** : Parc informatique → Nouveau poste.
- **Automatiquement (recommandé)** : fiche client → **Déployer l'agent** → coller la commande sur le poste. Le poste remonte ensuite ses infos et métriques tout seul.

## 4. Ajouter des employés
**Utilisateurs → Nouveau** (ou import). Rattachez-les à un **département**, puis **attribuez-leur un poste** depuis le Parc.

## 5. Gérer les licences
**Licences → Nouvelle** (ou depuis la **Bibliothèque** de produits). Choisissez la cible **Machine** ou **Utilisateur**, puis attribuez les sièges (par poste ou par employé, à l'unité ou en lot).

## 6. Superviser
Dès que les agents tournent, **Supervision** affiche l'état temps réel (CPU, RAM, disque, température, alertes). Le **Tableau de bord** donne la vue d'ensemble (parc, conformité licences, facturation).

## 7. Facturation & rapports
**Facturation** : associez des services aux clients (MRR/ARR auto). **Rapports** : générez un PDF *interne* (avec marges) ou *client* (sans marges).

➡️ Questions précises : voir **[[Questions-frequentes]]**.
