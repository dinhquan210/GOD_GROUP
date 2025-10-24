## REST API - backend-test

Base URL: http://localhost:3000

### Authentication

All endpoints under `/user` (except sign-in/sign-up) and `/github` require JWT via `Authorization: Bearer <token>`.

### Endpoints

- POST `/user/sign-in`
  - Body: `{ "email": string, "password": string }`
  - 200: `{ code, mesage, data: User }` with `token`
- POST `/user/sign-up`
  - Body: `{ "fullname": string, "email": string, "password": string }`
  - 200: `{ code, mesage, data: User }` with `token`
- GET `/user/profile`
  - Auth: Bearer token
  - 200: `{ code, mesage, data: User }`
- PUT `/user/profile/update`
  - Auth: Bearer token
  - Body: `{ "fullName": string, "email": string }`
  - 201: `{ code, mesage, data: User }`
- GET `/github/trending`
  - Auth: Bearer token
  - 200: `{ code, mesage, data: GithubRepo[] }`

### Models

- User: `{ fullName, email, role, token }`
- GithubRepo: `{ name, url, description, color, lang, fork, stars, starsToday, bookmarked, contributors }`
- Response: `{ code, mesage, data }`

### Examples

- Sign up
```bash
curl -X POST http://localhost:3000/user/sign-up \
  -H 'Content-Type: application/json' \
  -d '{"fullname":"Alice","email":"alice@example.com","password":"hunter42"}'
```

- Sign in
```bash
TOKEN=$(curl -s -X POST http://localhost:3000/user/sign-in \
  -H 'Content-Type: application/json' \
  -d '{"email":"alice@example.com","password":"hunter42"}' | jq -r .data.token)
```

- Get profile
```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:3000/user/profile
```

- Update profile
```bash
curl -X PUT http://localhost:3000/user/profile/update \
  -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"fullName":"Alice B.","email":"aliceb@example.com"}'
```

- Trending repos
```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:3000/github/trending
```
