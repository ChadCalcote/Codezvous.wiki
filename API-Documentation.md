The Codezvous API is organized around REST. The API has predictable resource
oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded
responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

Resources:

- [Users](#users)
- [Groups](#groups)
- [Events](#events)
- [RSVPs](#rsvps)
- [Comments](#comments)
- [Users_Groups](#users_groups)

---

## Users

Endpoints for the `Users` resource:

- [Log In](#log-in) - `POST /api/auth/login`
- [Sign Up](#sign-up) - `POST /api/auth/signup`
- [Log Out](#log-out) - `GET /api/auth/logout`
- [Authenticate](#authenticate) - `GET /api/auth`
- [Unauthorized](#unauthorized) - `GET /api/auth/unauthorized`
- [Retrieve All Users](#retrieve-all-users) - `GET /api/users`
- [Retrieve Single User](#retrieve-single-user) - `GET /api/users/<int:id>`

---

### Log In

_Logs an existing user into the application_

#### `POST /api/auth/login`

#### Body Parameters

| Parameter    | Type     | Description                                  | Notes    |
| :----------- | :------- | :------------------------------------------- | :------- |
| `email`      | `string` | `email` of the user logging in               | required |
| `password`   | `string` | `password` of the user logging in            | required |

#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
HTTP-only auth cookie, and returns an error otherwise.

---

### Sign Up

_Creates a new user and logs them into the application_

#### `POST /api/auth/signup`

#### Body Parameters

| Parameter         | Type     | Description                         | Notes                        |
| :---------------- | :------- | :---------------------------------- | :--------------------------- |
| `username`        | `string` | Desired `username` of the new user  | required                     |
| `email`           | `string` | Desired `email` of the new user     | required                     |
| `password`        | `string` | Desired `password` of the new user  | required                     |

#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
HTTP-only auth cookie, and returns an error otherwise.

---

### Log Out

_Logs out the current user_

#### `GET /api/auth/logout`

#### Returns

Returns a [success message](#success-message).

---

### Authenticate

_Authenticates a user_

#### `GET /api/auth/`

#### Path Parameters

| Parameter | Type | Description      | Notes    |
| :-------- | :--- | :--------------- | :------- |
| `id`      | `ID` | `id` of the user | required |


#### Returns

Returns a [user object](#user-object) if successful, and returns an error
otherwise.

---

### Unauthorized

_Returns unauthorized JSON when flask-login authentication fails_

#### `GET /api/auth/unauthorized`

#### Returns

Returns an unauthorized error message.

---

### Retrieve All Users

_Returns all users stored in the database._

#### `GET /api/users`

#### Returns

Returns an object of all users.

---

### Retrieve Single User

_Returns user specified by id provided in URL_

#### `GET /api/users/:id`

#### Path Parameters

| Parameter | Type | Description      | Notes    |
| :-------- | :--- | :--------------- | :------- |
| `id`      | `ID` | `id` of the user | required |

#### Returns

Returns a [user object](#user-object).


---

## Groups

Endpoints for the `Groups` resource:

- [Retrieve All Groups](#retrieve-all-groups) - `GET /api/groups`
- [Retrieve a Single Group](#retrieve-a-single-group) - `GET /api/groups/:id`
- [Create a Group](#create-a-group) - `POST /api/groups`
- [Edit a Group](#edit-a-group) - `PUT /api/groups/:id`
- [Delete a Group](#delete-a-group) - `DELETE /api/groups/:id`

---

### Retrieve All Groups

_Retrieves all the groups_

#### `GET /api/groups`

#### Returns

Returns an array of [group object](#group-object)s if successful, and returns
an error otherwise

---

### Retrieve a Single Group

_Retrieves a single group with the specified id_

#### `GET /api/groups/:id`

#### Path Parameters

| Parameter | Type | Description                   | Notes    |
| :-------- | :--- | :---------------------------- | :------- |
| `id`      | `ID` | `id` of the group to retrieve | required |

#### Returns

Returns a [group object](#group-object) if successful, and returns an error
otherwise.

---

### Create a Group

_Creates a new group_

#### `POST /api/groups`

#### Body Parameters

| Parameter        |        Type        | Description                               | Notes    |
| :--------        | :----------------: | :---------------------------------------- | :------- |
| `group_name`     |     `string`       | `group_name` of the group being created   | required |
| `description`    |     `text`         | `description` of the group being created  | required |
| `location`       |     `string`       | `location` of the group being created     | required |
| `leader_id`      |     `integer`      | `leader_id` of the group being created    | required |

#### Returns

Returns the created [group object](#group-object) if successful, and returns an
error otherwise.

---

### Edit a Group

_Edits an existing group of that the current user is the leader of, **requires authentication with a_
_cookie**_

#### `PUT /api/groups/:id`

#### Path Parameters

| Parameter | Type | Description               | Notes    |
| :-------- | :--- | :------------------------ | :------- |
| `id`      | `ID` | `id` of the group to edit | required |

#### Body Parameters

| Parameter       |        Type        | Description                              | Notes    |
| :--------       | :----------------: | :--------------------------------------- | :------- |
| `group_name`    |     `string`       | `group_name` of the group being edited   | required |
| `description`   |     `text`         | `description` of the group being edited  | required |
| `location`      |     `string`       | `location` of the group being edited     | required |
| `leader_id`     |     `integer`      | `leader_id` of the group being edited    | required |

#### Returns

Returns the edited [group object](#group-object) if successful, and returns an
error otherwise.

---

### Delete a Group

_Deletes an existing group of that the current user is the leader of, **requires authentication with a_
_cookie**_

#### `DELETE /api/groups/:id`

#### Path Parameters

| Parameter | Type | Description               | Notes    |
| :-------- | :--- | :------------------------ | :------- |
| `id`      | `ID` | `id` of the group to edit | required |

#### Returns

Returns a [success message](#success-message) if successful, and returns an
error otherwise.

---

## Likes

Endpoints for the `Likes` resource:

- [Like a Chirp](#like-a-chirp) - `POST /api/chirps/:id/likes`
- [Unlike a Chirp](#unlike-a-chirp) - `DELETE /api/chirps/:id/likes`

---

### Like a Chirp

Creates a like between the current user and the specified chirp that the user
has not liked yet and did not create, **requires authentication with a cookie**

#### `POST /api/chirps/:id/likes`

#### Path Parameters

| Parameter | Type | Description               | Notes    |
| :-------- | :--- | :------------------------ | :------- |
| `id`      | `ID` | `id` of the chirp to like | required |

#### Returns

Returns the chirp liked as a [chirp object](#chirp-object) with the `liked` key
set to `true` if successful, and returns an error otherwise.

---

### Unlike a Chirp

Deletes a like between the current user and the specified chirp that the user
has liked and did not create, **requires authentication with a cookie**

#### `DELETE /api/chirps/:id/likes`

#### Path Parameters

| Parameter | Type | Description                 | Notes    |
| :-------- | :--- | :-------------------------- | :------- |
| `id`      | `ID` | `id` of the chirp to unlike | required |

#### Returns

Returns the chirp unliked as a [chirp object](#chirp-object) with the `liked`
key set to `false` if successful, and returns an error otherwise.

---

## Objects

### Current User Object

```json
{
  "id": 1,
  "username": "zagreus",
  "email": "zagreus@bluebird.com"
}
```

### User Object

```json
{
  "id": 1,
  "username": "zagreus"
}
```

### Success Message

```json
{
  "message": "success"
}
```

### Chirp Object

```json
{
  "id": 41,
  "body": "Hello World!",
  "authorId": 1,
  "createdAt": "2020-10-18T20:26:34.256Z",
  "updatedAt": "2020-10-18T20:26:34.256Z",
  "Author": {
    "id": 1,
    "username": "zagreus"
  },
  "numLikes": 24,
  "liked": false
}
```
