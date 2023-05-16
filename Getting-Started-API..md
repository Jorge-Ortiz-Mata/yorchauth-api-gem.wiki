Before getting started, I suggest reading the below workflow which explains the user authentication path using this ruby gem.

## Sign Up

This endpoint describes the user registration.

```
URL: http://127.0.0.1:3000/yorchauthapi/api/users
METHOD: POST
```

Body:
```json
{
    "user": {
        "email": "zaira@email.com",
        "password": "mypassword1231",
        "password_confirmation": "mypassword1231"
    }
}
```