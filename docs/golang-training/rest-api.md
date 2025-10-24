## REST API - golang-training

Base URL: http://localhost:8080

### Authentication

Endpoints under `/user` require JWT via `Authorization: Bearer <token>`.

### Endpoints

- GET `/` (Welcome)
  - 200: text
- POST `/user/sign-up`
  - Body: `{ "fullname": string, "email": string, "password": string }`
  - 200: `{ code, mesage, data: User }` with `token`
- POST `/user/sign-in`
  - Body: `{ "email": string, "password": string }`
  - 200: `{ code, mesage, data: User }` with `token`
- GET `/user/profile`
  - Auth: Bearer token
  - 200: `{ code, mesage, data: User }`
- PUT `/user/profile/update`
  - Auth: Bearer token
  - Body: `{ "fullName": string, "email": string }`
  - 201: `{ code, mesage, data: User }`
- GET `/random-image`
  - 200: `{ code, mesage, data: Image }`
- PUT `/update-image`
  - Body: `{ "id": string, "description": string }`
  - 201: `{ code, mesage, data: Image }`
- PUT `/show-image`
  - 200: `{ code, mesage, data: Image[] }`

### Models

- User: `{ fullName, email, role, token }`
- Image: `{ id, urls_full, urls_raw, urls_regular, width, height, description }`
- Response: `{ code, mesage, data }`

### Examples

- Sign up
```bash
curl -X POST http://localhost:8080/user/sign-up \
  -H 'Content-Type: application/json' \
  -d '{"fullname":"Alice","email":"alice@example.com","password":"hunter42"}'
```

- Sign in
```bash
TOKEN=$(curl -s -X POST http://localhost:8080/user/sign-in \
  -H 'Content-Type: application/json' \
  -d '{"email":"alice@example.com","password":"hunter42"}' | jq -r .data.token)
```

- Get profile
```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/user/profile
```

- Update profile
```bash
curl -X PUT http://localhost:8080/user/profile/update \
  -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"fullName":"Alice B.","email":"aliceb@example.com"}'
```

- Random image
```bash
curl http://localhost:8080/random-image
```

- Update image
```bash
curl -X PUT http://localhost:8080/update-image \
  -H 'Content-Type: application/json' \
  -d '{"id":"abc","description":"New caption"}'
```

- Show images
```bash
curl -X PUT http://localhost:8080/show-image
```
