|               User's birthday          ||
| ------------- |:-------------|
|	GET	|	http://localhost:8080/api/user_birthday?id={user-id}	|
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
|	GET	|	http://localhost:8080/api/user_likes?id={user-id}	|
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

|               User's movies          ||
| ------------- |:-------------|
|	GET	|	http://localhost:8080/api/user_movies?id={user-id}	|
```
Response:
{
	"status" : "ok",
	"movies" : {
					[movie id] : {
									"Name" : "movie title"
								 }
			   }
}

Bad Response:
{
	"status" : "error"
}
```

***

|               User's music          ||
| ------------- |:-------------|
|	GET	|	http://localhost:8080/api/user_music?id={user-id}	|
```
Response:
{
	"status" : "ok",
	"music" : {
					[music id] : {
									"Name" : "Album's/Band's name"
								 }
			   }
}

Bad Response:
{
	"status" : "error"
}
```

***

