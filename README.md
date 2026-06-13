# 🏨 Système de Gestion Hôtelière

## 📌 Description

Ce projet consiste à développer une base de données relationnelle sous MySQL pour gérer les activités d'un hôtel. Elle permet de centraliser les informations relatives aux clients, aux chambres, aux réservations et aux paiements.

## 🎯 Objectifs

- Centraliser les données de l'hôtel.
- Faciliter la gestion des réservations et des séjours.
- Réduire les erreurs de traitement des informations.
- Générer des statistiques et des rapports rapidement.

## 🚀 Fonctionnalités

- Gestion des clients
- Gestion des chambres
- Gestion des réservations
- Gestion des paiements
- Consultation des données
- Analyse et statistiques

## 👥 Acteurs

### Réceptionniste

- Gérer les clients
- Gérer les réservations
- Consulter les chambres disponibles
- Enregistrer les paiements

### Gestionnaire

- Consulter les informations
- Produire des statistiques
- Analyser les réservations et les paiements

### Administrateur de Base de Données

- Créer la base de données
- Gérer les tables et les relations
- Assurer l'intégrité et la cohérence des données

## 🗄️ Structure de la Base de Données

La base de données contient les tables suivantes :

| Table       | Description               |
| ----------- | ------------------------- |
| CLIENT      | Informations des clients  |
| CHAMBRE     | Informations des chambres |
| RESERVATION | Gestion des réservations  |
| PAIEMENT    | Gestion des paiements     |

## 🔗 Relations

- Un client peut effectuer plusieurs réservations.
- Une réservation appartient à un seul client.
- Une chambre peut être réservée plusieurs fois.
- Une réservation concerne une seule chambre.
- Une réservation peut avoir plusieurs paiements.
- Un paiement est associé à une seule réservation.

## 🛠️ Technologies Utilisées

- MySQL
- SQL
- Looping
- Visual Studio Code

## 📂 Structure du Projet

```text
Hotel-Management-System/
│
├── README.md
├── database.sql
├── MCD.png
├── MLD.png
└── Documentation/
```

## ⚙️ Installation

1. Cloner le projet :

```bash
git clone https://github.com/votre-utilisateur/hotel-management-system.git
```

2. Importer le fichier `database.sql` dans MySQL.

3. Exécuter les scripts SQL pour créer les tables et les relations.

## 📊 Résultat

Cette base de données permet une gestion efficace des informations de l'hôtel grâce à une structure relationnelle fiable et cohérente.

## 📄 Auteur

Projet réalisé dans le cadre d'un projet académique de gestion de bases de données.
