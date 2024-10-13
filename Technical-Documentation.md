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
