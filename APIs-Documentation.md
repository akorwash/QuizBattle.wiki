#  Auth endpoints

- `/user/createuser`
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