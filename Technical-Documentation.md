# Technical Documentation
# Home

Bienvenue dans la documentation du backend modulaire basé sur Express, qui permet de gérer plusieurs services API externes de manière flexible.

## Table des matières
- [Structure des Dossiers](#structure-des-dossiers)
- [API de Base](#api-de-base)
- [Classes API existantes](#classes-api-existantes)
  - [MeteoApi](#meteoapi)
  - [GmailRoutes](#gmailroutes)
- [Ajouter un nouveau service API](#ajouter-un-nouveau-service-api)
- [Gestion des Tokens et Authentification](#gestion-des-tokens-et-authentification)
  - [OAuth2 Google](#oauth2-google)
  - [JWT](#jwt)
- [Routes d'authentification Google](#routes-dauthentification-google)
- [Conclusion](#conclusion)

---

## Structure des Dossiers

Voici un aperçu des dossiers clés du projet backend :

- **controllers/** : Contient les contrôleurs des services API externes.
- **models/** : Gère les modèles de données et les interactions avec la base de données.
- **routes/** : Contient les routes spécifiques pour les différents services API.
- **config/** : Fichier de configuration et gestion des variables d'environnement (ex: clés API).

---

## API de Base

Tous les services qui communiquent avec des APIs externes héritent de la classe de base `API`. Cette classe centralise la logique de gestion des routes et rend l'ajout de nouveaux services simple et modulable.

### Interface `API`

```typescript
interface API {
  ApiMap: Map<string, API>;

  /**
   * Redirige une requête vers un service API avec des paramètres spécifiques.
   * @param name Nom du service API.
   * @param routes Chemin de l'API (ex: 'gmail.send').
   * @param params Paramètres à envoyer à l'API.
   * @param access_token Token d'accès pour l'authentification.
   * @returns Données de l'API ou null en cas d'échec.
   */
  redirect_to(name: string, routes: string, params?: any, access_token?: string): any;
}
```

## Classes API existantes

Ce backend inclut plusieurs classes API qui gèrent différents services. Chaque classe hérite de la classe de base `API`, qui fournit une structure standard pour la redirection des requêtes. 

## 1. MeteoApi

La classe `MeteoApi` est responsable de l'intégration avec l'API de météo. Elle permet de récupérer les données météo pour une localisation donnée.

### Méthodes

- **`redirect_to(name: string, routes: string, params?: any, access_token?: string): Promise<any>`**
  
  - **Description :** Récupère les données météo en fonction des paramètres fournis.
  - **Paramètres :**
    - `name`: Le nom du service (non utilisé dans cette classe).
    - `routes`: Le chemin de la requête (non utilisé dans cette classe).
    - `params`: La localisation pour laquelle récupérer les données météo.
    - `access_token`: (non utilisé dans cette classe).
  - **Retourne :** Un objet JSON contenant les données météo.

## 2. GmailRoutes

La classe `GmailRoutes` gère les routes liées à l'API Gmail, y compris la vérification des emails et l'envoi d'emails.

### Méthodes

- **`redirect_to(name: string, routes: string, params?: any, access_token?: string): Promise<any>`**

  - **Description :** Redirige vers les routes spécifiées pour gérer les opérations liées aux emails.
  - **Paramètres :**
    - `name`: Le nom du service (non utilisé dans cette classe).
    - `routes`: Le chemin de la route à accéder (`recep_email` ou `send`).
    - `params`: Les paramètres nécessaires pour la méthode (par exemple, le contenu d'un email).
    - `access_token`: (non utilisé dans cette classe).
  - **Retourne :** Le résultat de la route spécifiée.

## Ajouter un nouveau service API

Pour ajouter un nouveau service API, il suffit de créer une nouvelle classe qui hérite de la classe `API` et d'implémenter la méthode `redirect_to` selon les besoins du service. Cette approche modulaire permet une intégration facile et maintenable des différents services API.


