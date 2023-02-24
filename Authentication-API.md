# Register an account
## Request
```javascript
fetch("http://localhost:8000/api/auth/register", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    username: "username",
    email: "username@domain.com,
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

Responses also return errors, in the format of 

```json
{"error": "error information"}
```

# Login

## Request
```javascript
```

## Response
```json
```

# Logout

## Request
```javascript
```

## Response
```json
```
