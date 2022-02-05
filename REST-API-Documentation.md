# Table of Contents
- [Login](#login)

# API Documentation

## Login

### Target URL

`"localhost:3000" + "/login"`

### Request

Method: `POST`

Example

```json
{
   "username" : "myUserName",
   "password" : "myPASSW1234!"
}
```

Fields

| Elements | Descriptions                   | Type | Required |
| -------- | ------------------------------ |------| -------- |
| username | The username cannot be empty  |String|  true    |
| password | The password cannot be empty   |String|  true    |

### Response

Possible status: 200, 400, 401

Message format: json

Example

`Code: 200 OK`
```json
{
    "result": "login success"
}
```
