TP 23 : Migration de Eureka vers Consul

## 🎯 Objectifs

- Comprendre la logique d’une migration **Eureka ➜ Consul**
- Configurer Consul pour :
  - enregistrer les microservices
  - permettre leur découverte
- Conteneuriser l’ensemble avec **Docker / Docker Compose (base)**

## 🧰 Prérequis

- Docker & Docker Compose installés
- Java **11+**
- Maven
- Git
- Un IDE (IntelliJ / Eclipse / VS Code)

Le dépôt Git contient les projets :
- Client
- Gateway
- Server_Eureka

## ✅ Résultat attendu

- Consul lancé localement (interface Web accessible)
- Les microservices démarrent et se déclarent automatiquement
- La découverte de services passe maintenant par **Consul** (au lieu d’Eureka)
- Base prête pour la conteneurisation Docker

<img width="918" height="423" alt="TP23" src="https://github.com/user-attachments/assets/b7f377bc-4cf1-4ad8-8515-1c6d10825d29" />
<img width="910" height="363" alt="tp23-1" src="https://github.com/user-attachments/assets/79e86e65-dea1-40fa-90d0-8039816eb651" />

