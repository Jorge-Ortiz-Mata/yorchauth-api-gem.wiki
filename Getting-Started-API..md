Before getting started, I suggest reading the below workflow which explains the user authentication path using this ruby gem.

## Sign Up

This endpoint describes the user registration.

```
URL: http://127.0.0.1:3000/yorchauthapi/api/users
METHOD: POST
```

Headers:
```
"Content-type": "application/json"
```

Body:
```json
{
    "user": {
        "email": "jorge@email.com",
        "password": "mypassword1231",
        "password_confirmation": "mypassword1231"
    }
}
```

Response: `status 200`
```json
{
    "auth_token": "eyJhbGciOiJIUzI1NiJ9.eyJlbWFpbCI6ImpvcmdlMTBAZW1haWwuY29tIiwiYXV0aF90b2tlbiI6Ik1ITHJTVXROc2dDNW5RZERmYTdGbk1GZ1VxVGdBOVM0Wno1bjI1SG1va3ZSNzNGd2s4In0.e8LocPzXp9qCfQp5AIw-MVuQobUnJ9Uf2dL-nD9qmd4"
}
```

Possible errors: `status 422`

```json
{
    "errors": {
        "password_confirmation": [
            "doesn't match Password",
            "is too short (minimum is 6 characters)"
        ],
        "email": [                             // Emails can not be repeated - uniqueness validation
            "has already been taken"
        ],
        "password": [
            "is too short (minimum is 6 characters)"
        ],
        "expiration_date": [                   // Emails should include @
            "should be a valid email"
        ]
    }
}
```

## Log out.

This endpoint destroys the user authentication token from the database.

```
URL: http://127.0.0.1:3000/yorchauthapi/api/logout
METHOD: DELETE
```

Headers:
```
"Authorization": "eyWNF124FakeUserToken23490"
```

Response: `status 200`
```json
{
    "response": "Authentication token was successfully deleted"
}
```

Possible errors: `status 422`

```json
{
    "errors": [                   // Authentication token invalid.
        "Authentication token was not found"
    ]
}
```

## Login.

This endpoint authenticates users. Once you get the token, the previous one will be deleted if exists.

```
URL: http://127.0.0.1:3000/yorchauthapi/api/login
METHOD: POST
```

Headers:
```
"Content-type": "application/json"
```

Body:
```json
{
    "email": "jorge1@email.com",
    "password": "1234password",
}
```

Response: `status 200`
```json
{
    "auth_token": "eyJhbGciOiJIUzI1NiJ9.eyJlbWFpbCI6ImpvcmdlMUBlbWFpbC5jb20iLCJhdXRoX3Rva2VuIjoiRmNrWERudWtuM2htSERGQjN3TmIyOVl0akhuYmJEU0JoZnVKVE1yU3dRQlpoMzYzQ3MifQ.kdVb0DwUJBLPB8iCcmB1Vn_whbKuKAYFz_MxvbQPhhQ"
}
```

Possible errors: `status 422`

```json
{
    "errors": [
        "Email or password is incorrect"
    ]
}
```

## Show - Get User.

In order to get or update the user record, the id must be the same as the user from the `auth_token`:

```
URL: http://127.0.0.1:3000/yorchauthapi/api/users/:id
METHOD: GET
```

Headers:
```json
"Authorization": "eyWNF124FakeUserToken23490"
```

Response: `status 200`
```json
{
    "id": 6,
    "email": "jorge1@email.com"
}
```

Possible errors: `status 422`

```json
{
    "errors": [                   // The id is different from the user id specified within the auth token.
        "You are not allowed to perform this action"
    ]
}

{
    "errors": [                   // This occurs when the user is authenticated but uses an old authentication token. 
        "Your JWT is invalid. Please, close the session and request a new token"
    ]
}
```

## Update.

Description.

This endpoint allows users to update their accounts.

```
URL: http://127.0.0.1:3000/yorchauthapi/api/users/6
METHOD: PATCH
```

Headers:
```json
"Authorization": "eyWNF124FakeUserToken23490"
"Content-type": "application/json"
```

Body:
```json
{
    "user": {
        "email": "jorge123@email.com"
    }
}
```

Response: `status 200`
```json
{
    "id": 6,
    "email": "jorge123@email.com"
}
```

Possible errors: `status 422`

```json
{
    "errors": {
        "expiration_date": [                   // Emails should include @
            "should be a valid email"
        ]
    }
}
```

## Delete.

This endpoint allows users to delete their user accounts.

```
URL: http://127.0.0.1:3000/yorchauthapi/api/users/:id
METHOD: DELETE
```

Headers:
```
"Authorization": "eyWNF124FakeUserToken23490"
```

Response: `status 200`
```json
{
    "response": [
        "Email has been deleted succesfully"
    ]
}
```

Possible errors: `status 422`

```json
{
    "errors": [                   // With no JWT specified
        "JWT was not provided"
    ],

    "errors": [                   // Trying to delete a different user
        "You are not allowed to perform this action"
    ]
}
```