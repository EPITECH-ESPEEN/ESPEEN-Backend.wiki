
# Technical Documentation
# Home

Welcome to the documentation for the modular backend based on Express, designed to manage multiple external API services flexibly.

## Table of Contents
- [Directory Structure](#directory-structure)
- [Base API](#base-api)
- [Existing API Classes](#existing-api-classes)
  - [DiscordApi](#discordapi)
  - [GithubRoutes](#githubroutes)
  - [GoogleApi](#googleapi)
  - [TwitchApi](#twitchapi)
  - [MeteoApi](#meteoapi)
  - [YoutubeApi](#youtubeapi)
- [Adding a New API Service](#adding-a-new-api-service)
- [Token and Authentication Management](#token-and-authentication-management)
  - [OAuth2 Authentication](#oauth2-authentication)
  - [JWT](#jwt)
- [Authentication Routes](#authentication-routes)
- [Conclusion](#conclusion)

---

## Directory Structure

The following are the key folders in the backend project:

- **controllers/** : Contains controllers for the external API services.
- **models/** : Manages data models and interactions with the database.
- **routes/** : Contains specific routes for different API services.
- **config/** : Configuration file and management of environment variables (e.g., API keys).

---

## Base API

All services that communicate with external APIs inherit from the `API` base class. This class centralizes route management logic, making it easy and modular to add new services.

### Interface `API`

```typescript
interface API {
  ApiMap: Map<string, API>;

  /**
   * Redirects a request to an API service with specific parameters.
   * @param name Name of the API service.
   * @param routes API route path (e.g., 'discord.send_message').
   * @param params Parameters to send to the API.
   * @param access_token Access token for authentication.
   * @returns API data or null if unsuccessful.
   */
  redirect_to(name: string, routes: string, params?: any, access_token?: string): any;
}
```

## Existing API Classes

This backend includes several API classes that manage different services. Each class inherits from the base `API` class, providing a standard structure for request redirection.

### 1. DiscordApi

The `DiscordApi` class manages integration with the Discord API, including message webhook and channel message fetching.

#### Methods

- **`redirect_to(name: string, routes: string, params?: any, access_token?: string): Promise<any>`**
  
  - **Description :** Routes requests to specific Discord operations based on parameters provided.
  - **Parameters :**
    - `name`: The service name.
    - `routes`: Specific route (`send_message` or `receive_message`).
    - `params`: Necessary parameters for the method (e.g., message content).
    - `access_token`: Access token for authentication.
  - **Returns :** Result of the specified route.

### 2. GithubRoutes

#### API Overview

The `GithubRoutes` class implements the `API` interface and leverages a `RouteMap` to define the available routes and their corresponding handler functions. The `redirect_to` method directs requests to specific GitHub API routes based on the provided route name.

#### Methods

- **`redirect_to(name: string, routes: string, params?: any, access_token?: string, user_uid?: string): Promise<any>`**
  
  - **Description**: Routes requests to specific GitHub API actions based on given parameters.
  - **Parameters**:
    - `name`: Service name.
    - `routes`: Route path (e.g., `push_events`).
    - `params`: Optional parameters required by the route.
    - `access_token`: Access token for authentication.
    - `user_uid`: Unique user identifier.
  - **Returns**: Result of the specified GitHub operation.

#### GitHub API Routes

- `push_events`: Retrieves the latest push events for the authenticated user.

#### OAuth2 Authentication

OAuth2 authentication is set up to allow secure login with GitHub. The following steps outline the configuration:
1. **Redirect URI**: Set up to handle the OAuth2 callback.
2. **Access and Refresh Tokens**: Manages tokens to facilitate API access.
3. **Scopes**: Required scopes include access to user activity and events.

#### Routes

- **`/github/auth`**: Initiates the OAuth2 flow with GitHub, requesting necessary permissions.
- **`/github/callback`**: Callback URL for GitHub OAuth. After successful authentication, retrieves the access token and associates it with the user in the database.
- **`/github/logout`**: Logs the user out by deleting the associated GitHub token from the database.

#### Route Handlers

Each route handler interacts with specific GitHub API endpoints and returns data in a structured format.

- **getPushEvents**: Retrieves recent push events for the user, filtering out duplicate events. 
- **GitHub Auth Handler**: Redirects the user to GitHub's OAuth authorization page to obtain an authorization code.
- **GitHub Callback Handler**: Exchanges the authorization code for an access token and saves it in the database for future API calls.
- **GitHub Logout Handler**: Deletes the user's GitHub token, effectively logging them out of the GitHub service within the application.

#### Helper Functions

1. **isAlreadyInArray**: Checks if a push event with a specific ID is already recorded to prevent duplicate entries.

    ```typescript
    function isAlreadyInArray(id: any, push_id: any) { ... }
    ```

#### Error Handling and Token Refresh

Error handling is implemented across all functions to ensure reliable operation:
- **Token Expiry**: If an access token expires, appropriate error messages are logged, and the token is removed from the database.
- **Error Logging**: Detailed logs are generated for failed requests, aiding in debugging.

#### Example Error Handling

When fetching user push events, if the token is invalid or expired, an error is logged, and the function returns an empty response. The user remains informed if any issues arise.

#### Logout and Session Management

The `logout` route removes the user's GitHub token from the database, effectively logging them out of the GitHub service within the application.

- **Logout Endpoint (`/github/logout`)**: Clears the user’s GitHub tokens from the database, ending their session.

### 4. TwitchApi

#### API Overview

The `TwitchApi` class extends the base `API` class and utilizes a `RouteMap` to define supported routes and corresponding handler functions. The `redirect_to` method redirects requests to specific Twitch API routes based on the provided route name.

#### Methods

- **`redirect_to(name: string, routes: string, params?: any, access_token?: string): Promise<any>`**
  
  - **Description :** Routes to specific Twitch API actions based on provided parameters.
  - **Parameters :**
    - `name`: Service name.
    - `routes`: Route path (e.g., `getUserIdFromAccessToken`, `update_description`).
    - `params`: Necessary parameters.
    - `access_token`: Access token for authentication.
  - **Returns :** Result of the specified Twitch operation.
  
#### Twitch API Routes

- `getUserIdFromAccessToken`: Retrieves the Twitch user ID using the access token.
- `update_description`: Updates the user’s Twitch profile description.
- `get_banned_users`: Retrieves a list of users banned from a specified channel.
- `get_modos`: Retrieves the list of moderators for a channel.
- `get_channel_infos`: Retrieves information about a Twitch channel.
- `get_user_clips`: Fetches user-created clips.
- `get_top_games`: Retrieves the top games on Twitch.
- `get_followed_channels`: Retrieves channels followed by the user.
- `get_channel_subscriptions`: Retrieves subscriptions for the user’s channel.
- `send_chat_announcement`: Sends a chat announcement in the broadcaster’s channel.

#### OAuth2 Authentication

OAuth2 authentication is set up using the `passport-oauth2` strategy, enabling secure login with Twitch. This includes:
1. **Session Configuration**: Uses `express-session` to manage user sessions.
2. **OAuth2 Strategy Setup**: Configures `passport` with Twitch’s OAuth2 URLs, client credentials, and callback URL.
3. **Scopes**: Required scopes include managing moderators, reading subscriptions, editing user profiles, and more.
4. **Serialization and Deserialization**: `serializeUser` and `deserializeUser` functions manage sessions in `passport`.

#### Routes
- **`/twitch/auth`**: Initiates the OAuth2 flow with Twitch, requesting permissions specified in the required scopes.
- **`/twitch/callback`**: Callback URL for Twitch OAuth. On successful authentication, it retrieves access and refresh tokens and links the Twitch account to the user in the database.
- **`/twitch/logout`**: Logs the user out by deleting the associated Twitch token from the database.

#### Route Handlers

Each route handler interacts with a specific Twitch API endpoint and returns data in a structured format.

- **getUserIdFromAccessToken**: Fetches the user ID from Twitch using the access token. This ID is required for accessing other resources linked to the user.
- **updateTwitchUserDescription**: Updates the user’s profile description on Twitch.
- **getTwitchBannedUser**: Retrieves a list of banned users from the broadcaster’s channel.
- **getTwitchModerators**: Retrieves the list of moderators for a channel.
- **getTwitchChannelInfo**: Retrieves information about a Twitch channel.
- **getTwitchUserClips**: Fetches clips created by the user, with a default limit of 5 clips.
- **getTwitchTopGames**: Fetches the top games currently on Twitch.
- **getTwitchFollowedChannels**: Fetches a list of channels followed by the authenticated user.
- **getTwitchChannelSubscriptions**: Retrieves subscriptions for a user’s channel.
- **sendTwitchChatAnnouncement**: Sends a chat announcement to the broadcaster’s channel.

#### Twitch API Utility Functions

1. **refreshTwitchAccessToken**: Refreshes the access token using the stored refresh token. If the refresh token is invalid, the user is logged out by deleting the token from the database.
2. **getFormattedToken**: Utility function that retrieves and formats the token from request headers.

These utility functions help manage the access token lifecycle, ensuring that API requests remain authenticated even if the token expires.

#### Error Handling and Token Refresh

Error handling is implemented across all functions to ensure smooth operations:
- **Token Expiry**: If an access token expires, `refreshTwitchAccessToken` is called to obtain a new access token. If the refresh attempt fails, the token is removed from the database, and the user is logged out.
- **Error Logging**: Detailed logs are provided for failed requests and token refresh errors, aiding in debugging.

#### Example Error Handling
- When fetching user information, if the token is invalid or expired, a refresh attempt is made. If refreshing fails, the function returns `null`, and the user is logged out.
- Responses are formatted to include the `user_uid` and data from the Twitch API or a failure message if the request was unsuccessful.

#### Logout and Session Management

The `logout` route removes the user's Twitch token from the database, effectively logging them out of Twitch within the application.

- **Logout Endpoint (`/twitch/logout`)**: Clears the user’s Twitch tokens from the database, terminating their session.

### 5. MeteoApi

The `MeteoApi` class manages weather data requests, integrating with an external weather API.

#### Methods

- **`redirect_to(name: string, routes: string, params?: any, access_token?: string): Promise<any>`**
  
  - **Description :** Fetches weather data for a specified location.
  - **Parameters :**
    - `name`: Service name.
    - `routes`: Route path (`get_weather`).
    - `params`: Location details.
    - `access_token`: (Not used).
  - **Returns :** JSON object with weather data.

### 6. YoutubeApi

The `YoutubeApi` class handles YouTube API interactions, specifically checking for new videos on subscribed channels.

#### Methods

- **`redirect_to(name: string, routes: string, params?: any, access_token?: string): Promise<any>`**
  
  - **Description :** Checks for recent videos from subscribed YouTube channels.
  - **Parameters :**
    - `name`: Service name.
    - `routes`: Route path (`new_video`).
    - `params`: Necessary parameters.
    - `access_token`: Access token for YouTube API.
  - **Returns :** Recent video data.

---

## Adding a New API Service

To add a new API service, create a new class that inherits from the `API` class and implement the `redirect_to` method according to the service's needs. This modular approach allows for easy and maintainable integration of different API services.

## Token and Authentication Management

This backend manages user authentication and API token storage for accessing external APIs, such as Discord, Google, GitHub, Twitch, and YouTube.

## OAuth2 Authentication

User authentication for services such as Discord, Google, and Twitch is handled via OAuth2. The following is an overview of the OAuth2 process for these services.

1. **User Authentication**:
   - The user authenticates through the external service's OAuth2 flow.
   - Access and refresh tokens are obtained for API access.

2. **Token Storage**:
   - Access and refresh tokens are securely stored in the database for each user.
   - Tokens are refreshed as necessary to maintain access.

## Authentication Routes

The backend provides routes for user authentication, token management, and logout.

### Available Routes

#### 1. Discord Authentication (GET `/discord/auth`)

Redirects the user to the Discord authorization URL to log in and grant access.

#### 2. GitHub Authentication (GET `/github/auth`)

Redirects the user to GitHub's authorization URL for login.

#### 3. Google Authentication (GET `/google/auth`)

Redirects the user to Google's authorization URL for login.

#### 4. Twitch Authentication (GET `/twitch/auth`)

Redirects the user to Twitch's authorization URL for login.

#### 5. Weather Data Retrieval (GET `/weather/:city`)

Fetches weather data for a specified city.

#### 6. YouTube Subscriptions Check (GET `/youtube/check-subscriptions`)

Checks recent videos from the user's YouTube subscriptions.

## Conclusion

This documentation provides an overview of integrating with external API services in a modular backend. Each service follows a standardized implementation for easy maintenance and scalability. For further security and best practices, ensure tokens are stored securely and user authentication is properly handled.

For additional resources and service-specific API details, refer to each external API’s official documentation.