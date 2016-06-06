|               User's birthday          ||
| ------------- |:-------------|
| GET      |       http://localhost:8080/api/user_birthday?id={user-id}     |
```
Response:
{
	"status" : "ok",
	"birthday" : "mm/dd/yyyy"
}

Bad Response:
{
	"status" : "error"
}
```

***

|               User's likes          ||
| ------------- |:-------------|
| GET      |       http://localhost:8080/api/user_likes?id={user-id}     |
```
Response:
{
	"status" : "ok",
	"movies" : [Object],
	"music"  : [Object],
	"games"  : [Object],
	"books"  : [Object]
}

Bad Response:
{
	"status" : "error"
}
```
***
