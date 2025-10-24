## Packages - backend-test

### `router`
- `API.SetupRouter()`
  - Registers routes:
    - POST `/user/sign-in`, POST `/user/sign-up`
    - GET `/user/profile`, PUT `/user/profile/update` (JWT)
    - GET `/github/trending` (JWT)

### `handler`
- `Welcome(c echo.Context) error`
- `UserHandler`
  - `HandleSignIn(echo.Context) error`
  - `HandleSignUp(echo.Context) error`
  - `Profile(echo.Context) error`
  - `UpdateProfile(echo.Context) error`
- `RepoHandler`
  - `RepoTrending(echo.Context) error`
  - `SelectBookmarks(echo.Context) error`
  - `Bookmark(echo.Context) error`
  - `DelBookmark(echo.Context) error`

### `model`
- `User`
- `GithubRepo`
- `Response`
- `JwtCustomClaims`
- `Role` with `String()`
- `req` models: `ReqSignIn`, `ReqSignUp`, `ReqUpdateUser`, `ReqBookmark`

### `repository`
- `UserRepo` interface
- `GithubRepo` interface
- `repo_impl`
  - `NewUserRepo(*db.Sql) UserRepo`
  - `NewGithubRepo(*db.Sql) GithubRepo`

### `middleware`
- `JWTMiddleware() echo.MiddlewareFunc`
- `IsAdmin() echo.MiddlewareFunc`

### `security`
- `GenToken(user model.User) (string, error)`
- `HashAndSalt(pwd []byte) string`
- `ComparePasswords(hashedPwd string, plainPwd []byte) bool`

### `db`
- `Sql` with `Connect()`, `Close()`

### `helper`
- `StructValidator` with `RegisterValidate()`, `Validate(i interface{}) error`
- `CrawlRepo(githubRepo repository.GithubRepo)`
- Job queue: `Job`, `Worker`, `JobQueue` with `Start()`, `Stop()`, `Submit(Job)`

### `log`
- Logger setup and functions: `InitLogger`, `LoggerHandler`, `Info`, `Error`, etc.
