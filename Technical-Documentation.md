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

## Gestion des Tokens et Authentification

Ce backend gère l'authentification des utilisateurs et le stockage des tokens pour l'accès aux API externes, notamment l'API Gmail. Voici comment fonctionne le système d'authentification et de gestion des tokens.

## Authentification des utilisateurs

L'authentification des utilisateurs se fait via des cookies. Lorsqu'un utilisateur se connecte, un token JWT (JSON Web Token) est généré et stocké dans un cookie pour maintenir la session de l'utilisateur.

### Processus d'authentification

1. **Connexion de l'utilisateur :**
   - L'utilisateur envoie ses informations d'identification (nom d'utilisateur et mot de passe).
   - Si les informations sont valides, un token JWT est créé et renvoyé au client sous forme de cookie.

2. **Vérification du token :**
   - Pour chaque requête nécessitant une authentification, le token JWT est vérifié.
   - Si le token est valide, l'accès aux routes sécurisées est accordé.
   - Sinon, une réponse 401 (Non autorisé) est renvoyée.

## Gestion des Tokens d'API

Pour interagir avec des services externes, des tokens d'API sont nécessaires. Dans ce projet, les tokens pour l'API Gmail sont récupérés et stockés pour chaque utilisateur.

### Processus de gestion des tokens

1. **Obtention des tokens :**
   - Lors de l'authentification de l'utilisateur avec Google, les tokens d'accès et de rafraîchissement sont récupérés.

2. **Stockage des tokens :**
   - Les tokens sont stockés dans la base de données à l'aide du modèle `apiKeyModels`, associé à l'utilisateur.

3. **Rafraîchissement des tokens :**
   - Avant chaque requête à l'API Gmail, le backend vérifie si le token d'accès est expiré.
   - Si le token est expiré, le token de rafraîchissement est utilisé pour obtenir un nouveau token d'accès.
   - Les nouveaux tokens sont ensuite mis à jour dans la base de données.

## Sécurité

Il est important de sécuriser les tokens JWT et les tokens d'API. Assurez-vous que :

- Les tokens JWT sont signés avec une clé secrète.
- Les tokens d'API sont stockés de manière sécurisée dans la base de données.
- Les cookies contenant les tokens JWT sont configurés avec les attributs `HttpOnly` et `Secure` pour éviter les attaques XSS et CSRF.

# Routes d'authentification Google

Cette section décrit les routes d'authentification utilisées pour intégrer l'API Google, en particulier l'API Gmail. Ces routes gèrent l'autorisation OAuth 2.0 et permettent aux utilisateurs d'accéder à leurs emails via le backend.

## Routes disponibles

### 1. Authentification (GET `/auth`)

Cette route redirige l'utilisateur vers l'URL d'autorisation de Google, où il peut accorder l'accès à ses données Gmail.


#### Comportement

- Un lien vers l'URL d'autorisation de Google est généré à l'aide des identifiants client et des scopes définis.
- L'utilisateur est redirigé vers cette URL pour se connecter et accorder l'accès.

### 2. Callback OAuth (GET `/oauth2callback`)

Cette route est appelée par Google après que l'utilisateur a autorisé l'accès. Elle récupère le code d'autorisation et échange ce code contre des tokens d'accès et de rafraîchissement.


#### Comportement

- Le code d'autorisation est récupéré depuis la requête.
- Les tokens d'accès et de rafraîchissement sont obtenus en utilisant le code.
- Les tokens sont stockés dans la base de données pour l'utilisateur correspondant.
- Si l'utilisateur n'est pas authentifié, une réponse 401 (Non autorisé) est renvoyée.
- Une fois l'authentification réussie, l'utilisateur est redirigé vers une page de services.

## Gestion des erreurs

- Si le code d'autorisation est manquant, une réponse 400 (Bad Request) est renvoyée.
- En cas d'erreur lors de la récupération des tokens, une réponse 500 (Internal Server Error) est renvoyée.

## Sécurité

- Les tokens d'accès et de rafraîchissement doivent être stockés en toute sécurité.
- Assurez-vous de vérifier que l'utilisateur est authentifié avant de tenter d'échanger le code d'autorisation.


## Conclusion

Les routes d'authentification Google permettent une intégration fluide avec l'API Gmail, offrant aux utilisateurs la possibilité d'accéder à leurs emails de manière sécurisée et efficace. En suivant le processus OAuth 2.0, nous garantissons que les données des utilisateurs sont protégées tout en leur fournissant une expérience utilisateur optimale.

Pour toute modification ou ajout de nouvelles fonctionnalités concernant l'authentification, il est recommandé de suivre les bonnes pratiques de sécurité et de validation des données. N'hésitez pas à consulter la documentation officielle de Google pour des informations supplémentaires sur l'API Gmail et les meilleures pratiques d'utilisation.




