# Classes API existantes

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

## Ajout d'un nouveau service

Pour ajouter un nouveau service API, il suffit de créer une nouvelle classe qui hérite de la classe `API` et d'implémenter la méthode `redirect_to` selon les besoins du service. Cette approche modulaire permet une intégration facile et maintenable des différents services API.

