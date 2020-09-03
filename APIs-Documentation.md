#  Auth endpoints

- `/user/createuser`
> METHOD TYPE **[POST]** <br>
> body:
 ``` 
type CreateAccountModel struct {
	Username     string
	FullName     string
	MobileNumber string
	Email        string
	Password     string
}
```
> Response **200**:
 ``` 
type UserAccount struct {
	UserID       int64
	FullName     string
	Username     string
	MobileNumber string
	Email        string
	Token        string
}
```
> Response **400**:
```
{
 "error" : "error message"
}
```

***
- `/user/login`
> METHOD TYPE **[POST]** <br>
> body:
 ``` 
type UserLogin struct {
	Identifier string
	Password   string
}
```
> Response **200**:
 ``` 
type UserAccount struct {
	UserID       int64
	FullName     string
	Username     string
	MobileNumber string
	Email        string
	Token        string
}
```
> Response **400**:
```
{
 "error" : "error message"
}
```

***
# User Endpoints
- `/api/v1/user/updateuser`  required auth **`bearer token`** header    
> METHOD TYPE **[POST]** <br>
> body:
```
type UpdateAccountModel struct {
	ID           int64
	Fullname     string
	YearOfBirth  int
	MonthOfBirth int
	DayOfBirth   int
}
```
> Response **200**:
 ``` 
type UserAccount struct {
	UserID       int64
	FullName     string
	Username     string
	MobileNumber string
	Email        string
	Token        string
}
```
> Response **400**:
```
{
 "error" : "error message"
}
```
***
# Game Endpoints
- `/api/v1/game/new`  required auth **`bearer token`** header
> METHOD TYPE **[POST]** <br>
> body:
```
type CreateGameModel struct {
	IsPublic bool
	UserID   uint64
}
```
> Response **200**:
 ``` 
type Game struct {
	ID         int64
	IsPublic   bool
	User       UserModel
	TimeLine   []string
	IsActive   bool
	JoinedUser []UserModel
}

type UserModel struct {
	ID       int64
	Fullname string
}
```
> Response **400**:
```
{
 "error" : "error message"
}
```
***
- `/api/v1/game/join/{id}`  required auth **`bearer token`** header
  - {id} accept only number, 0 will create a new game
> METHOD TYPE **[POST]** <br>
> Response **200**:
 ``` 
type Game struct {
	ID         int64
	IsPublic   bool
	User       UserModel
	TimeLine   []string
	IsActive   bool
	JoinedUser []UserModel
}

type UserModel struct {
	ID       int64
	Fullname string
}
```
> Response **400**:
```
{
 "error" : "error message"
}
```
> Response **404**:
```
{
 "error" : "error message"
}
```
***
- `/api/v1/game/join/{id}/{mod}`  required auth **`bearer token`** header
  - {mod} accept string "any" or "spc"
  - {id} accept only number, 0 will create a new game
> METHOD TYPE **[POST]** <br>
> Response **200**:
 ``` 
type Game struct {
	ID         int64
	IsPublic   bool
	User       UserModel
	TimeLine   []string
	IsActive   bool
	JoinedUser []UserModel
}

type UserModel struct {
	ID       int64
	Fullname string
}
```
> Response **400**:
```
{
 "error" : "error message"
}
```
> Response **404**:
```
{
 "error" : "error message"
}
```
***
- `/api/v1/game/exit/{id}`  required auth **`bearer token`** header
  - {id} accept only number, 0 will create a new game
> METHOD TYPE **[POST]** <br>
> Response **200**:
 ``` 
type Game struct {
	ID         int64
	IsPublic   bool
	User       UserModel
	TimeLine   []string
	IsActive   bool
	JoinedUser []UserModel
}

type UserModel struct {
	ID       int64
	Fullname string
}
```
> Response **400**:
```
{
 "error" : "error message"
}
```
> Response **404**:
```
{
 "error" : "error message"
}
```
***
- `/game/publicbattles`  required auth **`bearer token`** header
> METHOD TYPE **[GET]** <br>
> Response **200**:  `Game[]`
 ``` 
type Game struct {
	ID         int64
	IsPublic   bool
	User       UserModel
	TimeLine   []string
	IsActive   bool
	JoinedUser []UserModel
}

type UserModel struct {
	ID       int64
	Fullname string
}
```
> Response **400**:
```
{
 "error" : "error message"
}
```
***
- `/game/mybattles`  required auth **`bearer token`** header
> METHOD TYPE **[GET]** <br>
> Response **200**:  `Game[]`
 ``` 
type Game struct {
	ID         int64
	IsPublic   bool
	User       UserModel
	TimeLine   []string
	IsActive   bool
	JoinedUser []UserModel
}

type UserModel struct {
	ID       int64
	Fullname string
}
```
> Response **400**:
```
{
 "error" : "error message"
}
```
***