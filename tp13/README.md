# Projet TP13 - Application Spring Boot avec Service SOAP

Ce projet est une application Java Spring Boot qui implémente un service web SOAP pour la gestion des comptes bancaires.

## Description
L'application fournit des services de gestion de comptes (création, suppression, consultation) via une interface SOAP. Les données sont stockées en base de données H2 en mémoire.

## Structure du projet
- `src/main/java/` - Code source Java
  - `config/` - Configuration Spring (CXF pour SOAP)
  - `entities/` - Entités JPA (modèle de données)
  - `enums/` - Énumérations (types de comptes)
  - `repositories/` - Interfaces d'accès aux données
  - `ws/` - Services web SOAP
- `src/main/resources/` - Ressources de l'application
- `src/test/java/` - Tests unitaires
- `pom.xml` - Configuration Maven

## Configuration
- **Base de données**: H2 en mémoire
- **Java**: Version 17
- **Spring Boot**: Version 3.5.7
- **Frameworks**: CXF pour SOAP, JPA/Hibernate, Lombok

## Fonctionnalités
- Récupérer tous les comptes
- Récupérer un compte par identifiant
- Créer un nouveau compte
- Supprimer un compte

## Compilation et exécution

### Prérequis
- Java 17 ou supérieur
- Maven

### Instructions
1. Naviguez dans le répertoire du projet
2. Exécutez: `mvnw clean install`
3. Démarrez l'application: `mvnw spring-boot:run`
4. L'application sera accessible sur `http://localhost:8080`
5. Le WSDL du service SOAP est accessible sur `http://localhost:8080/ws`
6. La console H2 est disponible sur `http://localhost:8080/h2-console`

## Technologies utilisées
- Spring Boot 3.5.7
- Spring Data JPA
- Apache CXF
- H2 Database
- Lombok
- JUnit 5
