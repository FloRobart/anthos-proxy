# Anthos — Proxy

Le reverse proxy Traefik du serveur d'Anthos : le seul point d'entrée sur les ports 80 et 443. `anthos-wrapper` le déploie avec le reste de l'écosystème.

Ce dépôt déclare tout ce qui est exposé : les routes, et ce qui leur est commun (HTTPS, certificats Let's Encrypt, options TLS, en-têtes de sécurité et limite de requêtes). Traefik n'a aucun accès à l'API Docker, et les autres dépôts n'ont aucun label Traefik.

C'est le même proxy que `hollylist-proxy`, avec les routes d'Anthos et les réglages qu'exige la musique : les gros envois de fichiers et la lecture en continu. Chaque écosystème tourne sur son propre serveur. Sur un même serveur, un seul Traefik peut écouter les ports 80 et 443 : il faudrait alors réunir les routes dans un seul proxy.

# Table des matières

- [Anthos — Proxy](#anthos--proxy)
- [Table des matières](#table-des-matières)
- [Structure](#structure)
- [Ce qui est exposé](#ce-qui-est-exposé)
- [Mettre en service](#mettre-en-service)
- [Exposer un service](#exposer-un-service)
- [Envois et lectures de musique](#envois-et-lectures-de-musique)
  - [Durée d'un envoi](#durée-dun-envoi)
  - [Taille d'un envoi](#taille-dun-envoi)
  - [Lecture en continu](#lecture-en-continu)
  - [Journal d'accès](#journal-daccès)
  - [Vérifier après un déploiement](#vérifier-après-un-déploiement)
- [Limite de requêtes](#limite-de-requêtes)
- [Mettre à jour Traefik](#mettre-à-jour-traefik)
- [Sécurité](#sécurité)

# Structure

```
anthos-proxy/
├── docker-compose.yml          ← Traefik
├── .env.example                ← réglages de cette machine
└── dynamic/
    ├── routes.yml              ← tout ce qui est exposé : domaines et services
    ├── rate-limit.yml          ← limite de requêtes par IP
    ├── security-headers.yml    ← en-têtes appliqués à toutes les routes
    └── tls.yml                 ← options TLS de toutes les routes
```

# Ce qui est exposé

| Domaine | Service |
|---|---|
| `app.anthos.florobart.fr` | `anthos-app`, port 8080 |
| `api.anthos.florobart.fr` | `anthos-api`, port 80 |

Les deux domaines doivent pointer vers le serveur (enregistrements `A`, et `AAAA` si le serveur a une adresse IPv6) avant le premier démarrage : Let's Encrypt vérifie chaque domaine en HTTP avant de délivrer son certificat.

L'API a deux routeurs vers le même service : `anthos-api-streams` prend les adresses qui commencent par `/streams` (fichiers de musique, pochettes et jetons de lecture), `anthos-api` tout le reste. Seuls le [journal d'accès](#journal-daccès) et le compteur de la [limite de requêtes](#limite-de-requêtes) les distinguent.

# Mettre en service

Il n'y a rien à lancer depuis ce dépôt : tout passe par `anthos-wrapper`, dont le README décrit la mise en service.

Les réglages de cette machine se trouvent dans `env/proxy/.env` du wrapper. `LETSENCRYPT_EMAIL` doit y être rempli.

Compose crée le réseau `traefik-net` avec IPv6. Sans IPv6 sur ce réseau, Docker relaierait les visiteurs IPv6 en IPv4 et leur adresse serait perdue : ils partageraient tous la même limite de requêtes.

# Exposer un service

1. Dans le `docker-compose.yml` du dépôt, le service rejoint son propre réseau interne :

    ```yaml
    services:
      anthos-mon-service:
        networks:
          - anthos-mon-service-net

    networks:
      anthos-mon-service-net:
        name: anthos-mon-service-net
        internal: true
    ```

2. Dans `docker-compose.override.yml` du wrapper, Traefik rejoint ce réseau :

    ```yaml
    services:
      traefik:
        networks:
          - anthos-mon-service-net
    ```

3. Dans `dynamic/routes.yml` de ce dépôt, déclarer son routeur et son service. Traefik joint le service par son nom :

    ```yaml
    http:
      routers:
        anthos-mon-service:
          rule: "Host(`mon-service.anthos.florobart.fr`)"
          entryPoints:
            - websecure
          service: anthos-mon-service

      services:
        anthos-mon-service:
          loadBalancer:
            servers:
              - url: "http://anthos-mon-service:8080"
            healthCheck:
              path: /
              interval: 10s
              timeout: 5s
    ```

Il n'y a rien d'autre à déclarer : le certificat `le`, les en-têtes de sécurité et la limite de requêtes s'appliquent par défaut.

⚠️ **Ne pas écrire de clé `tls` dans un routeur.** Traefik n'applique le certificat par défaut qu'aux routes sans aucune configuration TLS : la route servirait un certificat invalide. Si la route doit préciser son TLS, utiliser `tls.certResolver: le`.

**Le service ne publie aucun port.** C'est la responsabilité de chaque dépôt : un port publié contourne Traefik, donc le HTTPS et la limite de requêtes, et Docker l'ouvre même si le pare-feu du serveur le bloque.

Si un service est arrêté, sa route reste déclarée : le visiteur reçoit une erreur `502` ou `503`.

# Envois et lectures de musique

Ces réglages n'existent pas dans `hollylist-proxy` : l'API d'Anthos les demande (voir « Réglages de Traefik » dans son README).

## Durée d'un envoi

Traefik coupe par défaut une requête qui n'est pas reçue en entier en 60 secondes, corps compris. Un fichier de 512 Mio, la plus grande taille acceptée, demande environ 15 minutes à 5 Mbit/s : le point d'entrée `websecure` attend donc **16 minutes** (`TRAEFIK_READ_TIMEOUT` dans `env/proxy/.env`).

C'est un peu plus que `REQUEST_TIMEOUT` de l'API (15 minutes) : l'API reste celle qui refuse un envoi trop lent, avec une réponse `408`, au lieu d'une connexion coupée sans explication par Traefik. Si `REQUEST_TIMEOUT` change dans `env/api/.env`, changer aussi `TRAEFIK_READ_TIMEOUT`, toujours un peu au-dessus.

## Taille d'un envoi

**Traefik ne limite pas la taille des corps** : la limite est celle de l'API, `MAX_TRACK_FILE_MEBIBYTES` (512 Mio). L'API la vérifie sur l'en-tête `Content-Length`, avec le compte, le quota et la place libre, avant de lire le moindre octet : un fichier trop gros reçoit `413` sans que rien soit écrit sur le disque.

**Les corps ne sont pas mis en tampon**, contrairement à `subrosa-proxy`. Le middleware `buffering` recevrait chaque fichier en entier avant de le transmettre à l'API :

- un fichier de 512 Mio ne tient pas dans un `tmpfs` en mémoire, comme celui de `subrosa-proxy` (128 Mio pour des coffres de 32 Mio) ;
- sur le disque, le tampon n'aurait aucune limite, et il se remplirait avant que l'API ait vérifié le compte : n'importe qui pourrait remplir le disque, que partagent la base et les fichiers de musique.

Sans tampon, un envoi lent garde l'une des places d'envoi de l'API jusqu'à sa fin. Le README de l'API le prévoit : `REQUEST_TIMEOUT` et ses limites par utilisateur (2 envois à la fois par défaut) protègent déjà ces places.

## Lecture en continu

- **Aucune durée maximale pour une réponse** (`writeTimeout` à `0s`, écrit dans `docker-compose.yml` pour qu'il ne change pas sans qu'on le voie) : un fichier est envoyé pendant qu'il est joué, aussi longtemps que dure le morceau.
- **Rien n'est compressé ni mis en tampon** : les requêtes `Range` et les réponses `206` passent telles quelles, morceau par morceau. Un saut dans la musique ne télécharge pas ce qui précède.
- **Les en-têtes de l'API sont gardés**, en particulier `Cross-Origin-Resource-Policy: cross-origin` : sans lui, le navigateur refuserait à l'application web les fichiers de musique et les pochettes, servis depuis une autre origine. Traefik écrase les en-têtes qu'il définit lui-même : `security-headers.yml` ne doit donc jamais définir celui-là.
- Entre Traefik et les services, aucun délai par défaut ne coupe une réponse en cours : une lecture mise en pause ne coupe pas le flux.

## Journal d'accès

Les adresses des fichiers de musique portent le jeton de lecture (`?token=…`), qui ouvre tous les fichiers de son utilisateur pendant 12 heures. Le routeur `anthos-api-streams` est donc **exclu du journal d'accès** de Traefik (`observability.accessLogs: false`). L'API journalise elle-même ces requêtes, jeton masqué.

⚠️ Toute nouvelle route vers `/streams` doit garder cette option, sinon les jetons de lecture apparaissent dans `docker compose logs traefik`.

## Vérifier après un déploiement

1. Envoyer depuis l'application un fichier de musique dont l'envoi dure plus d'une minute : il doit réussir.
2. Lire un morceau, puis sauter plus loin : la lecture reprend sans recharger le début.
3. Vérifier que le journal de Traefik ne contient aucune ligne `/streams` :

    ```bash
    docker compose logs traefik | grep /streams
    ```

# Limite de requêtes

Chaque adresse IP a droit à **30 requêtes par seconde en continu, avec des pics jusqu'à 150**. Au-delà, Traefik répond `429`. Le compteur est séparé pour chaque route : les lectures et les pochettes (`anthos-api-streams`) ont donc le leur, distinct de celui des synchronisations et des envois. En IPv6, toutes les adresses d'un même `/64` comptent pour une seule.

La limite compte des requêtes, pas des octets : elle ne ralentit jamais une lecture ou un envoi en cours.

Le réglage est dans `dynamic/rate-limit.yml`, où le calcul est expliqué. Une modification part au prochain `deploy.sh` du wrapper, une fois sur `main`.

# Mettre à jour Traefik

L'image est figée sur une version et un digest, donc **les correctifs de sécurité ne s'installent pas seuls**. Dependabot ([.github/dependabot.yml](.github/dependabot.yml)) vérifie chaque mois les nouvelles versions et ouvre une pull request vers `dev` qui change la version et le digest dans les deux services de `docker-compose.yml`. Pour une faille urgente, suivre [les releases de Traefik](https://github.com/traefik/traefik/releases) sans attendre Dependabot.

Pour mettre à jour à la main, changer la version et le digest des deux lignes `image: traefik:…` de `docker-compose.yml`, toujours ensemble. Une fois la mise à jour publiée sur `main`, lancer le `deploy.sh` du wrapper.

Après une mise à jour, refaire les [vérifications des envois et des lectures](#vérifier-après-un-déploiement) : elles reposent sur des réglages de Traefik (durées, journal d'accès par routeur).

# Sécurité

- **Traefik n'a aucun accès à l'API Docker.** Le socket Docker n'est monté dans aucun conteneur. Si Traefik était compromis, il ne pourrait ni lire les variables, les journaux et les fichiers des autres conteneurs, ni agir sur eux.
- **Un conteneur ne peut pas se déclarer une route.** Seul `dynamic/routes.yml` expose un service : une image piégée ne peut ni s'exposer, ni détourner un domaine.
- **Traefik est le seul lien entre les services exposés.** Chacun a son réseau, sans accès à Internet si possible, et aucun ne peut en joindre un autre. Traefik, lui, les atteint tous : une base de données n'a jamais sa place sur un réseau de Traefik.
- **Le HSTS couvre les sous-domaines** : un navigateur qui a visité un domaine refusera le HTTP sur tous ses sous-domaines pendant un an. Tout nouveau sous-domaine doit donc être en HTTPS dès le départ.
- **Une requête peut mettre 16 minutes à arriver**, au lieu d'une minute par défaut : c'est le prix des gros envois, et cela vaut pour toutes les routes. Une connexion qui envoie sa requête au compte-gouttes reste donc ouverte plus longtemps. Traefik reste borné par sa limite mémoire (256 Mio), et Docker le redémarre s'il la dépasse.
- **Traefik ne garde aucun envoi** : il le transmet à l'API morceau par morceau, sans rien écrire sur le disque. Seule l'API écrit un fichier, une fois le compte, le quota et la place libre vérifiés.
- **Les jetons de lecture n'apparaissent jamais dans le journal de Traefik.**
