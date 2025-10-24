## Packages - golang-training

### `router`
- `API.SetupRouter()`
  - Registers routes:
    - GET `/`
    - POST `/user/sign-up`, POST `/user/sign-in`
    - GET `/user/profile`, PUT `/user/profile/update` (JWT)
    - GET `/random-image`, PUT `/update-image`, PUT `/show-image`

### `handler`
- `Welcome(c echo.Context) error`
- `UserHandler`
  - `HandlerSignUp(echo.Context) error`
  - `HandlerSignIn(echo.Context) error`
  - `Profile(echo.Context) error`
  - `UpdateProfile(echo.Context) error`
- `ImageHandler`
  - `RandomImage(echo.Context) error`
  - `UpdateImage(echo.Context) error`
  - `ShowImage(echo.Context) error`

### `model`
- `User`
- `Image`
- `Response`
- `JwtCustomClaims`
- `Role` with `String()`
- `req` models: `ReqSignIn`, `ReqSignUp`, `ReqUpdateUser`, `ReqImageUpdate`

### `repository`
- `UserRepo` interface
- `ImageRepo` interface
- `repo_impl`
  - `NewUserRepo(*db.Sql) UserRepo`
  - `NewImageRepo(*db.Sql) ImageRepo`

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
- Job queue: `Job`, `Worker`, `JobQueue` with `Start()`, `Stop()`, `Submit(Job)`

### `log`
- Logger setup and functions: `InitLogger`, `LoggerHandler`, `Info`, `Error`, etc.
