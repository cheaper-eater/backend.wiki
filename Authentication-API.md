Note: These responses can also return errors, in the format of 

```json
{"error": "error information"}
```

# Register an account
## Request
```javascript
fetch("http://localhost:8000/api/auth/register", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    username: "username",
    email: "username@domain.com",
    password: "password",
  }),
})
  .then((res) => res.json())
  .then((json) => console.log(json))
  .catch((err) => console.error("error:" + err));
```

## Response
```json
{"message": "account created"}
```

# Login

## Request
```javascript
fetch("http://localhost:8000/api/auth/login", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify(
     {"email":"email@domain.com","password":"password"}
  ),
})
  .then((res) => res.json())
  .then((json) => console.log(json))
  .catch((err) => console.error("error:" + err));
```

## Response
```json
{
  "accessToken": "JWTaccessToken",
  "refreshToken": "JWTRefreshToken"
}
```

# Logout

## Request
```javascript
fetch("http://localhost:8000/api/auth/logout", {
  method: "POST",
  headers: {
    Authorization: "Bear JWTAccessToken" 
  }
})
  .then((res) => res.json())
  .then((json) => console.log(json))
  .catch((err) => console.error("error:" + err));
```

- The `JWTAccessToken` can be obtained from the `/auth/login` API endpoint or the `/aut/refreshToken` API endpoint

## Response
```json
none
```

# Refresh Token 

## Request
```javascript
fetch("http://localhost:8000/api/auth/refreshToken ", {
  method: "POST",
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify(
     {"refreshToken":"JWTRefreshToken"}
  ),
})
  .then((res) => res.json())
  .then((json) => console.log(json))
  .catch((err) => console.error("error:" + err));
```

- The `JWTRefreshToken` can be obtained from the `/auth/login` API endpoint API endpoint.
- A `JWTRefreshToken` can only be used once. For security purposes, If a `JWTRefreshToken` is used more than once,
all tokens for the account belonging to that `JWTRefreshToken` will be revoked. As such, a user will be forced to log back in
to regain access.

## Response
```json
{
  "accessToken": "JWTaccessToken",
  "refreshToken": "JWTRefreshToken"
}
```



