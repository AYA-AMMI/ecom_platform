# E-Commerce Microservices Platform

Plateforme e-commerce composée de 3 microservices Spring Boot (Java 21) isolés selon le principe *une base par service*.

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

| Variable | Rôle |
| :--- | :--- |
| `INVENTORY_DB_ROOT_PASSWORD` | Mot de passe `root` de `inventory-db` |
| `ORDER_DB_ROOT_PASSWORD` | Mot de passe `root` de `order-db` |
| `PRODUCT_DB_ROOT_USERNAME` | Utilisateur administrateur de `product-db` |
| `PRODUCT_DB_ROOT_PASSWORD` | Mot de passe administrateur de `product-db` |
| `PRODUCT_DB_NAME` | Nom de la base MongoDB (`product_db`) |
| `MONGO_USERNAME` | Utilisateur de connexion utilisé par `product-service` |
| `MONGO_PASSWORD` | Mot de passe de connexion utilisé par `product-service` |
| `MONGO_HOST` | Hôte MongoDB en local (`localhost`, surchargé par `product-db` dans Docker) |
| `MONGO_PORT` | Port MongoDB (`27017`) |
| `MONGO_DB` | Base cible de `product-service` (`product_db`) |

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

| Service | Port local | Usage |
| :--- | :--- | :--- |
| `order-service` | `8080` | API commandes |
| `inventory-service` | `127.0.0.1:8081` | API stock |
| `product-service` | `127.0.0.1:8082` | API catalogue produits |
| `inventory-db` | `127.0.0.1:3307` | MySQL `inventory_db` |
| `order-db` | `127.0.0.1:3308` | MySQL `order_db` |
| `product-db` | `127.0.0.1:27017` | MongoDB `product_db` |

## Exemple d'appel

```bash
curl -X POST http://localhost:8080/order \
  -H "Content-Type: application/json" \
  -d '{"skuCode": "CLAV-001", "quantity": 3}'
```
