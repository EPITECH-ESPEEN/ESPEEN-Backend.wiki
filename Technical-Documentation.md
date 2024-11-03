
# Technical Documentation
# Home

Welcome to the documentation for the modular backend based on Express, designed to manage multiple external API services flexibly.

## Table of Contents
- [Directory Structure](#directory-structure)
- [Base API](#base-api)
- [Existing API Classes](#existing-api-classes)
  - [DiscordApi](#discordapi)
  - [GoogleApi](#googleapi)
  - [GithubApi](#githubapi)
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

#### API Overview

The `DiscordApi` class extends the base `API` class and integrates `DiscordWebhookApi` and `DiscordBotApi` to handle interactions with the Discord platform. This structure uses a `RouteMap` and `ApiMap` to define specific routes and handler functions. The `redirect_to` method facilitates routing requests to defined Discord API actions based on the given parameters.

#### Classes

- **DiscordWebhookApi**: Manages webhook-based messaging for Discord channels.
- **DiscordBotApi**: Handles bot-based actions, such as receiving messages from specified Discord channels.

#### Methods

- **`redirect_to(name: string, routes: string, params?: any, access_token?: string, user_uid?: string): Promise<any>`**
  - **Description**: Directs requests to specific Discord API actions based on provided route information.
  - **Parameters**:
    - `name`: Service name (e.g., `webhook` or `bot`).
    - `routes`: Route path, indicating the action (e.g., `send_message`, `receive_message`).
    - `params`: Optional parameters for the action.
    - `access_token`: Optional access token for authentication.
    - `user_uid`: User identifier for relevant actions.
  - **Returns**: Result of the specified Discord operation.

#### Discord API Routes

##### DiscordWebhookApi Routes
- **`send_message`**: Sends a message to a specified Discord channel via webhook.
  - **Handler**: `discordMessageWebhook`
  - **Parameters**: Expects a message object with a `user_uid` and `data` (message content).
  - **Description**: Uses the stored webhook URL to send JSON-formatted messages to a Discord channel.

##### DiscordBotApi Routes
- **`receive_message`**: Retrieves the most recent message from a specified Discord channel.
  - **Handler**: `checkMessageChannel`
  - **Parameters**: Expects a user UID.
  - **Description**: Fetches messages from a specified channel using the Discord bot token. Returns details of the latest message, including the writer and content.

#### OAuth2 Authentication

OAuth2 authentication is configured using the `passport-discord` strategy, allowing secure login through Discord. This includes:
1. **Session Configuration**: Uses `express-session` to manage user sessions.
2. **OAuth2 Strategy Setup**: Configures `passport` with Discord’s OAuth2 client credentials and callback URL.
3. **Scopes**: Requires `identify` and `email` scopes.
4. **Serialization and Deserialization**: Manages user sessions using `serializeUser` and `deserializeUser` functions in `passport`.

#### Routes

- **`/discord/auth`**: Initiates the OAuth2 login flow with Discord.
- **`/discord/callback`**: Callback route for Discord OAuth. On successful login, stores access and refresh tokens linked to the user's UID.
- **`/discord/check-auth`**: Checks if the user is authenticated with Discord.
- **`/discord/discord-data`**: Retrieves the user’s Discord data if authenticated.
- **`/discord/logout`**: Logs the user out by removing their Discord token from the database.

#### Route Handlers

Each route handler manages specific Discord API actions:

- **discordMessageWebhook**: Sends a message to a Discord channel using a webhook, if configured.
- **checkMessageChannel**: Retrieves the most recent message in a specified Discord channel, including the writer’s username and message content.

#### Error Handling

Error handling is implemented to ensure smooth API operations:
- **Webhook and Bot Actions**: Validates if webhook and bot tokens are configured; logs errors if message delivery fails.
- **OAuth Errors**: Logs errors encountered during OAuth, with fallback responses for failed authentication.

#### Example Error Handling
- If fetching messages fails, a detailed error is logged, and a fallback message is returned.
- Failed message posts due to missing or invalid webhook are logged, with `null` returned to indicate failure.

#### Logout and Session Management

The `logout` route removes the user's Discord token from the database, effectively logging them out of Discord within the application.

- **Logout Endpoint (`/discord/logout`)**: Clears the user’s Discord tokens from the database, terminating their session within the application.

### 2. GoogleApi

#### API Overview

The `GoogleApi` class extends the base `API` class, incorporating `GmailRoutes` to handle Gmail-based actions, such as sending and receiving emails. This structure uses a `RouteMap` and `ApiMap` to define specific routes and corresponding handler functions. The `redirect_to` method enables routing requests to appropriate Google API actions based on the given parameters.

#### Classes

- **GmailRoutes**: Manages Gmail actions like checking for unread emails and sending messages.

#### Methods

- **`redirect_to(name: string, routes: string, params?: any, access_token?: string, user_uid?: string): Promise<any>`**
  - **Description**: Routes to specific Google API actions based on provided parameters.
  - **Parameters**:
    - `name`: Service name (e.g., `gmail`).
    - `routes`: Route path, indicating the action (e.g., `receive_email`, `send_email`).
    - `params`: Optional parameters for the action.
    - `access_token`: Optional access token for authentication.
    - `user_uid`: User identifier for relevant actions.
  - **Returns**: Result of the specified Google operation.

#### Google API Routes

##### GmailRoutes Routes
- **`receive_email`**: Checks for unread emails in the user’s Gmail account.
  - **Handler**: `checkEmails`
  - **Parameters**: Expects a user UID.
  - **Description**: Fetches unread messages from the user’s Gmail inbox, returning the content of the latest unread message if available.

- **`send_email`**: Sends an email using the user’s Gmail account.
  - **Handler**: `sendEmails`
  - **Parameters**: Requires a message object containing `user_uid` and `data` (email content).
  - **Description**: Sends an email to the user’s Gmail account based on the stored access token and provided message content.

#### OAuth2 Authentication

OAuth2 authentication is configured using the `google-auth-library` for secure login through Google. This includes:
1. **Session Configuration**: Uses `express-session` to manage user sessions.
2. **OAuth2 Setup**: Configures `google.auth.OAuth2` with Google client credentials, callback URL, and required scopes.
3. **Scopes**: Requires permissions for Gmail read, send, and profile access.
4. **Token Management**: Access and refresh tokens are securely stored and refreshed as needed.

#### Routes

- **`/google/auth`**: Initiates the OAuth2 login flow with Google, requesting permissions specified in the required scopes.
- **`/google/oauth2callback`**: Callback route for Google OAuth. On successful login, it retrieves and stores access and refresh tokens linked to the user's UID.
- **`/google/logout`**: Logs the user out by removing their Google token from the database.

#### Route Handlers

Each route handler manages specific Google API actions:

- **checkEmails**: Retrieves unread messages from the user’s Gmail inbox.
- **sendEmails**: Sends an email to the user’s Gmail account based on the specified message content.

#### Error Handling

Error handling is implemented to ensure smooth API operations:
- **Token Management**: If the access token is expired, a refresh token is used to obtain a new one.
- **OAuth Errors**: Logs errors encountered during OAuth, providing fallback responses for failed authentication.

#### Example Error Handling
- When fetching unread messages, if the token is invalid or expired, a token refresh attempt is made. If unsuccessful, an error message is returned.
- Failed email sends due to missing or invalid tokens are logged, with `null` returned to indicate failure.

#### Logout and Session Management

The `logout` route removes the user's Google token from the database, effectively logging them out of Google within the application.

- **Logout Endpoint (`/google/logout`)**: Clears the user’s Google tokens from the database, terminating their session within the application.


### 3. GithubApi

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


#### API Overview

The `MeteoApi` class extends the base `API` class and uses a `RouteMap` to define supported routes and their corresponding handler functions. The `redirect_to` method facilitates routing requests to specific weather-related actions based on the provided route name.

#### Methods

- **`redirect_to(name: string, routes: string, params?: any, access_token?: string, user_uid?: string): Promise<any>`**
  - **Description**: Routes to specific Meteo API actions based on provided parameters.
  - **Parameters**:
    - `name`: Service name.
    - `routes`: Route path (e.g., `get_weather`).
    - `params`: Necessary parameters.
    - `access_token`: Optional access token for authentication.
    - `user_uid`: User identifier for relevant actions.
  - **Returns**: Result of the specified weather operation.

#### Meteo API Routes

##### MeteoApi Routes
- **`get_weather`**: Retrieves current weather information for a specified city.
  - **Handler**: `getWeather`
  - **Parameters**: Expects a message object containing `user_uid` for identifying the user.
  - **Description**: Fetches the current weather data for the city associated with the user’s `user_uid` from `ApiKey`. Returns the current temperature and city name in a formatted message.

#### Weather Retrieval Functions

- **`getCurrentWeather`**
  - **Description**: Fetches weather data from OpenWeatherMap for a city specified in the URL parameters.
  - **Route**: Accessible via an HTTP GET request at `/weather/:city`.
  - **Returns**: JSON response with current weather data for the specified city.

- **`getWeather`**
  - **Description**: Uses stored user data (city and API key) to retrieve weather information from `WeatherAPI`.
  - **Parameters**:
    - `message`: Message object containing `user_uid` to identify the user and retrieve associated city information.
  - **Returns**: A message object containing the current temperature for the user's city in a structured format.

#### Error Handling

Error handling is implemented across functions to ensure smooth API operations:
- **Invalid User or API Key**: If a user or API key is not found, a fallback message is returned.
- **API Request Errors**: Logs errors if the weather API request fails and returns a default message.

#### Example Error Handling
- If `getWeather` fails to retrieve data due to an invalid API key or missing city, the error is logged, and a default message is returned.
- `getCurrentWeather` returns a JSON error response if the request to OpenWeatherMap fails.

#### Example Route

- **GET `/weather/:city`**
  - Fetches weather information for the specified `city` parameter.
  - **Example Response**: `{ "temperature": 18, "city": "Paris" }`



### 6. YoutubeApi

#### API Overview

The `YoutubeApi` class extends the base `API` class, utilizing `RouteMap` to define available routes and their handler functions. The `redirect_to` method enables routing requests to specific YouTube API actions based on provided parameters.

#### Methods

- **`redirect_to(name: string, routes: string, params?: any, access_token?: string, user_uid?: string): Promise<any>`**
  - **Description**: Routes to specific YouTube API actions based on the provided parameters.
  - **Parameters**:
    - `name`: Service name (e.g., "new_video").
    - `routes`: Route path indicating the action (e.g., `new_video`).
    - `params`: Additional parameters for the action.
    - `access_token`: Access token for authentication.
    - `user_uid`: User identifier for relevant actions.
  - **Returns**: Result of the specified YouTube operation.

#### YouTube API Routes

##### YoutubeApi Routes
- **`new_video`**: Checks for recent videos from the user’s subscribed YouTube channels.
  - **Handler**: `checkRecentVideosFromSubscriptions`
  - **Parameters**: Expects a `user_uid` to identify the user.
  - **Description**: Retrieves the latest videos from the first subscribed channel of the user. Returns a structured message including the channel name, channel ID, and details of recent videos.

#### YouTube Utility Functions

- **`getSubscribedChannels`**
  - **Description**: Retrieves the list of YouTube channels that the user is subscribed to.
  - **Parameters**:
    - `user_uid`: Unique identifier for the user, used to retrieve their stored YouTube API key.
  - **Returns**: An array of `ChannelInfo` objects, each containing the `id` and `name` of a subscribed channel.

- **`getRecentVideos`**
  - **Description**: Retrieves recent videos from a specific YouTube channel.
  - **Parameters**:
    - `channelId`: The ID of the channel from which to fetch recent videos.
  - **Returns**: List of video items with each containing details such as the title and video ID.

#### Example Usage

1. **Route `new_video`**: Fetches recent videos from the user's subscribed channels.
   - **Example Input**: User ID as `user_uid`.
   - **Example Output**:
     ```json
     {
       "data": "Channel: ExampleChannel (ID: exampleChannelID)\nRecent Videos:\nTitle: VideoTitle1, Video ID: VideoID1\nTitle: VideoTitle2, Video ID: VideoID2",
       "user_uid": "user123"
     }
     ```

2. **getSubscribedChannels**: Called internally to fetch a list of channels the user is subscribed to.
   - **Output**: List of `ChannelInfo` objects with channel `id` and `name`.

3. **getRecentVideos**: Retrieves the latest videos from a specific channel, typically identified via `getSubscribedChannels`.

#### Error Handling

Error handling is implemented throughout:
- **Missing API Key**: Logs an error if the user's API key is missing and returns an empty channel list.
- **API Request Failures**: Logs errors if requests to the YouTube API fail, with fallback `null` values returned to the calling function.

#### Example Error Handling
- When `getSubscribedChannels` fails to retrieve channels due to an invalid or missing token, an error is logged, and an empty list is returned.
- If `getRecentVideos` encounters an issue, such as an invalid channel ID, the error is logged, and `null` is returned to indicate failure.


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