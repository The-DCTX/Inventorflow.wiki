# Reverse proxy nginx & HTTPS

En production, on place généralement InventorFlow **derrière un reverse proxy** (nginx, ou OpenResty qui en dérive) pour le **HTTPS** et un nom de domaine. Voici la marche à suivre et les pièges rencontrés.

## Exemple de configuration nginx

```nginx
server {
    listen 443 ssl;
    server_name inventorflow.example.com;        # votre domaine

    ssl_certificate     /etc/letsencrypt/live/inventorflow.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/inventorflow.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8083;        # InventorFlow (port applicatif)
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;   # ⚠️ INDISPENSABLE
    }
}

# Redirige le HTTP vers HTTPS
server {
    listen 80;
    server_name inventorflow.example.com;
    return 301 https://$host$request_uri;
}
```

## Points indispensables

- **`X-Forwarded-Proto $scheme`** : sans cet en-tête, l'app croit être en HTTP et génère des URL/liens en `http://` (l'enrôlement d'agent et `deploy.php` cassent). `deploy.php` s'appuie dessus pour détecter le HTTPS.
- **URL publique** : dans **Paramètres**, renseignez l'URL publique (`https://inventorflow.example.com`) pour que les commandes de déploiement et les liens soient corrects.
- **Agent : même scheme que le serveur.** L'agent doit joindre le serveur dans le **même protocole** que celui par lequel il a été déployé (HTTPS). `deploy.php` règle ça automatiquement via `X-Forwarded-Proto` (voir le piège ci-dessous).

## ⚠️ Piège : l'agent en `http://` derrière le proxy (POST vidé par le 301)

Cas réellement rencontré : l'agent se déploie mais la **supervision échoue** avec `HTTP 400 — Invalid JSON body`, alors que le JSON envoyé est valide.

- **Cause** : l'agent avait été généré avec une URL en `http://`. Le proxy répond `301 → https://`, et `curl -L` **suit la redirection mais abandonne le corps du POST** (comportement standard de curl sur un 301). Le serveur reçoit donc un corps **vide** → `Invalid JSON body`.
- **Correctif** : l'agent doit pointer directement en `https://`. `deploy.php` détecte le scheme réel via **`X-Forwarded-Proto`** (et `X-Forwarded-Ssl` / port 443) — d'où l'importance de l'en-tête `proxy_set_header X-Forwarded-Proto $scheme;`.
- **Vérifier** : la 1ʳᵉ ligne de l'agent généré doit contenir `IF_SERVER="https://…"`. Si c'est `http://`, c'est que le proxy ne transmet pas `X-Forwarded-Proto` — corrigez la conf nginx puis re-déployez l'agent.

> Disponible à partir de la **v1.0.5**. Pour un agent déjà installé en `http://`, il suffit de **re-déployer** depuis la fiche client.

## ⚠️ Piège : le cache du proxy (statiques)

Cas réellement rencontré : **un changement de CSS/JS n'apparaît pas** alors que le fichier est à jour côté serveur — c'est le **reverse proxy qui sert une version en cache**.

- L'app applique un **cache-busting automatique** (`app.css?v=<filemtime>`) : à chaque modification, l'URL change → le cache (navigateur **et** proxy) est invalidé.
- Si le proxy cache quand même de façon agressive : **purger son cache** ou désactiver le cache des assets versionnés.
- Pour vérifier ce qui est réellement servi : comparer le **direct** (`http://IP:8083/assets/css/app.css`) et le **via-proxy** (`https://domaine/assets/css/app.css`).

## ⚠️ Piège : hairpin NAT (accès depuis le LAN)

Si le domaine public n'est pas routé depuis l'intérieur du réseau (**hairpin NAT non configuré**) :
- **Depuis le LAN** → déployer/joindre l'app via l'**IP locale** (`http://IP_LOCALE:8083`).
- **Depuis l'extérieur** → via le **domaine** (`https://inventorflow.example.com`).
