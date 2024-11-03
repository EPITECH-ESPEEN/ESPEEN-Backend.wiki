# Database Documentation


## Overview

This document provides a detailed description of the MongoDB schema for the application, including models for `User`, `Service`, and `ApiKey`. Each model is defined with specific fields, some of which are required, optional, or have default values. The database is designed to support multiple services and actions/reactions associated with each service, as well as API keys for user authentication.

## Diagram

![espeen_database_diagram](https://github.com/user-attachments/assets/2c953950-5c11-4f47-a6b2-c3982d321d41)

## Models

### 1. User Model

The `User` model stores information about each user, including role, username, and credentials. It also supports an array for action-reaction pairs that the user has configured.

#### Schema Definition

- **uid**: `number`
  - Required: `true`
  - Description: Unique identifier for the user.
  
- **role**: `string`
  - Required: `true`
  - Enum: `"admin"`, `"user"`
  - Default: `"user"`
  - Description: Defines the user's role in the system, either as an admin or a regular user.

- **username**: `string`
  - Required: `true`
  - Unique: `true`
  - MaxLength: `50`
  - Description: Unique username chosen by the user.
  
- **email**: `string`
  - Required: `true`
  - Unique: `true`
  - Description: User's email address.

- **password**: `string`
  - Required: `true`
  - MinLength: `8`
  - Description: User's password, stored securely.

- **actionReaction**: `Array of Arrays of strings`
  - Required: `false`
  - Description: Stores pairs of actions and reactions set by the user.

- **user_token**: `string`
  - Required: `false`
  - Description: Token used for user authentication.

#### Example Document

```json
{
  "uid": 1,
  "role": "user",
  "username": "john_doe",
  "email": "john.doe@example.com",
  "password": "hashed_password",
  "actionReaction": [["action1", "reaction1"]],
  "user_token": "jwt_token_here"
}
```

---

### 2. Service Model

The `Service` model defines external services integrated into the application. Each service can have associated actions and reactions, represented by unique identifiers and fields.

#### Schema Definition

- **uid**: `number`
  - Required: `true`
  - Unique: `true`
  - Description: Unique identifier for the service.

- **name**: `string`
  - Required: `true`
  - Description: Name of the service.

- **icon**: `string`
  - Required: `true`
  - Description: URL to the service's icon.

- **buttons**: `Array of objects`
  - Required: `false`
  - Description: UI buttons related to the service, each with a `name` and a `path`.

  - **Fields**:
    - **name**: `string` - Name of the button.
    - **path**: `string` - Path or endpoint associated with the button.

- **actions**: `Array of objects`
  - Required: `true`
  - Description: List of actions supported by the service.

  - **Fields**:
    - **action_id**: `string` - Unique identifier for the action.
    - **name**: `string` - Name of the action.
    - **fields**: `Array of objects` - Fields associated with the action, each with a `name` and `type`.

- **reactions**: `Array of objects`
  - Required: `true`
  - Description: List of reactions supported by the service.

  - **Fields**:
    - **reaction_id**: `string` - Unique identifier for the reaction.
    - **name**: `string` - Name of the reaction.
    - **fields**: `Array of objects` - Fields associated with the reaction, each with a `name` and `type`.

#### Example Document

```json
{
  "uid": 3,
  "name": "Twitch",
  "icon": "https://cdn.icon-icons.com/icons2/2699/PNG/512/twitch_logo_icon_170383.png",
  "buttons": [
    { "name": "not_linked", "path": "twitch/auth" },
    { "name": "logout", "path": "twitch/logout" }
  ],
  "actions": [],
  "reactions": [
    {
      "reaction_id": "3",
      "name": "Twitch.update_description",
      "fields": [{ "name": "description", "type": "text" }]
    }
  ]
}
```

---

### 3. ApiKey Model

The `ApiKey` model stores information about API keys used for authenticating with external services. Each key is associated with a specific user and service.

#### Schema Definition

- **user_id**: `number`
  - Required: `true`
  - Description: Identifier linking the API key to a specific user.

- **api_key**: `string`
  - Required: `true`
  - Description: The API key used to authenticate requests.

- **refresh_token**: `string`
  - Required: `true`
  - Description: Token used to refresh the API key when it expires.

- **service**: `string`
  - Required: `true`
  - Description: Name of the service associated with the API key.

- **webhook**: `string`
  - Required: `false`
  - Description: Webhook URL, if configured by the user.

- **channel**: `string`
  - Required: `false`
  - Description: Specific channel, if applicable, for the service.

- **description**: `string`
  - Required: `false`
  - Description: Description of the key or its purpose.

- **city**: `string`
  - Required: `false`
  - Description: Optional city information, if relevant to the service.

#### Example Document

```json
{
  "user_id": 2,
  "api_key": "d8junke37qfbmws666btj5srkat92k",
  "refresh_token": "p8vgs83ooeq7g1pxrcq9ny5k3oyb7qref8w63ax0kvjwttrf53",
  "service": "twitch",
  "webhook": null,
  "channel": null,
  "description": "Hello",
  "city": null
}
```

---

## Enum Definition

### UserRole Enum

Defines the roles that a user can have.

- **ADMIN**: `"admin"`
- **USER**: `"user"`

---

## Relationships

1. **User - ApiKey**: A `User` can have multiple `ApiKey` records, each linking the user to a specific service through an API key.
2. **Service - ApiKey**: Each `ApiKey` references a `Service`, linking the key to a specific external integration.
3. **User - Service (Action-Reaction)**: Through the `actionReaction` field in the `User` model, users can configure action-reaction pairs that link actions from one service to reactions in another, stored as pairs of strings.

## Timestamps

All models include timestamps (`createdAt` and `updatedAt`) to track the creation and modification dates of each document.

---

This documentation provides a base understanding of the data structure in the MongoDB database and how each model interacts with others in the application.