# E-Commerce Microservices Platform

Plateforme e-commerce composée de 3 microservices Spring Boot (Java 21) isolés selon le principe _une base par service_.

## Architecture

```mermaid
flowchart LR
    Client[Client / Bruno] --> Order[order-service :8080]
    Client --> Product[product-service :8082]
    Client --> Inventory[inventory-service :8081]
    Order -->|HTTP skuCode| Inventory
    Order --> OrderDB[(order-db MySQL 8.4)]
    Inventory --> InventoryDB[(inventory-db MySQL 8.4)]
    Product --> ProductDB[(product-db MongoDB 8.0)]
```

## Prérequis et structure de dossiers

- Docker et le plugin `docker compose` installés.
- Les 4 dépôts clonés côte à côte dans un même dossier parent :

```text
microservices-app/
├── ecom_platform/
├── ecom-inventory-service/
├── ecom-order-service/
└── ecom-product-service/
```

## Variables d'environnement (`.env.example`)

| Variable                     | Rôle                                                                        |
| :--------------------------- | :-------------------------------------------------------------------------- |
| `INVENTORY_DB_ROOT_PASSWORD` | Mot de passe `root` de `inventory-db`                                       |
| `ORDER_DB_ROOT_PASSWORD`     | Mot de passe `root` de `order-db`                                           |
| `PRODUCT_DB_ROOT_USERNAME`   | Utilisateur administrateur de `product-db`                                  |
| `PRODUCT_DB_ROOT_PASSWORD`   | Mot de passe administrateur de `product-db`                                 |
| `PRODUCT_DB_NAME`            | Nom de la base MongoDB (`product_db`)                                       |
| `MONGO_USERNAME`             | Utilisateur de connexion utilisé par `product-service`                      |
| `MONGO_PASSWORD`             | Mot de passe de connexion utilisé par `product-service`                     |
| `MONGO_HOST`                 | Hôte MongoDB en local (`localhost`, surchargé par `product-db` dans Docker) |
| `MONGO_PORT`                 | Port MongoDB (`27017`)                                                      |
| `MONGO_DB`                   | Base cible de `product-service` (`product_db`)                              |

## Exemple d'appel

```bash
curl -X POST http://127.0.0 \
  -H "Content-Type: application/json" \
  -d '{"skuCode": "CLAV-001", "quantity": 3}'
```

## Démarrage

```bash
cd ecom_platform
cp .env.example .env
# Renseigne des mots de passe dans .env
docker compose up --build -d
```

## Ports exposés

| Service             | Port local        | Usage                  |
| :------------------ | :---------------- | :--------------------- |
| `order-service`     | `8080`            | API commandes          |
| `inventory-service` | `127.0.0.1:8081`  | API stock              |
| `product-service`   | `127.0.0.1:8082`  | API catalogue produits |
| `inventory-db`      | `127.0.0.1:3307`  | MySQL `inventory_db`   |
| `order-db`          | `127.0.0.1:3308`  | MySQL `order_db`       |
| `product-db`        | `127.0.0.1:27017` | MongoDB `product_db`   |

## Exemple d'appel

```bash
curl -X POST http://localhost:8080/order \
  -H "Content-Type: application/json" \
  -d '{"skuCode": "CLAV-001", "quantity": 3}'
```

## Authentification et autorisation (Keycloak)

Les 3 microservices fonctionnent en **OAuth2 Resource Server** sans état (_stateless_) et valident les JWT émis par le realm `ecom` de Keycloak (`26.1`). Le realm et les utilisateurs de test sont importés automatiquement au démarrage via `keycloak/ecom-realm.json` (`--import-realm`).

### Flux d'authentification et d'autorisation

```mermaid
sequenceDiagram
    participant Client as Client (Bruno)
    participant KC as Keycloak (:8180)
    participant Order as order-service (:8080)
    participant Inv as inventory-service (:8081)

    Client->>KC: POST /realms/ecom/protocol/openid-connect/token
    KC-->>Client: JWT signé (iss=http://localhost:8180/realms/ecom)
    Client->>Order: POST /order (Authorization: Bearer JWT)
    Order->>KC: Récupération JWKS (http://keycloak:8080/.../certs)
    Order->>Order: Vérification signature, iss, exp et ROLE_user
    Order->>Inv: GET/POST /inventory (token relay Bearer JWT)
    Inv->>Inv: Vérification JWT et rôle (user ou admin)
    Inv-->>Order: Stock mis à jour
    Order-->>Client: 201 Created (status: PLACED)
```

### Obtenir un jeton d'accès (développement)

Envoie une requête `POST` en `application/x-www-form-urlencoded` vers :

```text
http://127.0.0.1:8180/realms/ecom/protocol/openid-connect/token
```

Paramètres du corps :

| Clé          | Valeur                                              |
| :----------- | :-------------------------------------------------- |
| `grant_type` | `password`                                          |
| `client_id`  | `ecom-client` (client public, sans secret)          |
| `username`   | `alice` ou `aya`                                    |
| `password`   | Mot de passe défini dans `keycloak/ecom-realm.json` |

Ajoute ensuite le champ `access_token` reçu dans l'en-tête HTTP des requêtes vers les APIs :

```text
Authorization: Bearer <access_token>
```

> **Note :** `Direct access grants` (`grant_type=password`) est activé uniquement pour faciliter les tests locaux. En production, une application cliente utilise **Authorization Code + PKCE**.

### Utilisateurs de test

| Utilisateur | Rôles realm | Accès autorisés                                                                     |
| :---------- | :---------- | :---------------------------------------------------------------------------------- |
| `alice`     | `user`      | Lecture (`GET`) sur `products` et `inventory`, création de commande (`POST /order`) |
| `aya`       | `admin`     | Gestion complète du catalogue (`POST`, `PUT`, `DELETE /products`) et lecture        |

### Décision d'architecture : token relay

Lorsqu'un utilisateur passe une commande sur `POST /order`, `order-service` relaie le JWT reçu vers `inventory-service` via un intercepteur `RestClient` (_token relay_). Ce choix implique d'autoriser temporairement les rôles `user` et `admin` en écriture sur `/inventory`, ce qui permet aussi à un `user` de modifier le stock directement.

L'évolution prévue consiste à attribuer à `order-service` sa propre identité machine (`client_credentials`) avec un rôle limité à la décrémentation, puis à découpler la mise à jour du stock par événement asynchrone.

## Limites connues et évolutions

- **Cohérence éventuelle et concurrence sur le stock (TOCTOU)** : `order-service` vérifie le stock via un `GET` synchrone avant de publier `OrderPlacedEvent`. Si deux commandes concurrentes passent en même temps pour le dernier article, la seconde est acceptée côté `order-service` puis rejetée en DLQ côté `inventory-service` (`InsufficientStockException`). _Évolution :_ réservation optimiste du stock (`@Version`) ou pattern Saga avec événement compensatoire `OrderCancelled` pour repasser la commande en `REJECTED`.
- **Double écriture base + broker (Dual Write)** : `order-service` enregistre la commande en MySQL puis publie dans RabbitMQ sans transaction distribuée. Si RabbitMQ est indisponible juste après le `save()`, la commande reste en base sans événement émis. _Évolution :_ implémenter le pattern **Transactional Outbox** (écriture de l'événement dans une table `outbox` dans la même transaction SQL, relayée ensuite vers RabbitMQ).
