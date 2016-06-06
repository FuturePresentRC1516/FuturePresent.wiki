|               User's birthday          ||
| ------------- |:-------------|
|	GET	|	http://localhost:8080/api/user_birthday?id={user-id}	|
Response:
```
{
	"status" : "ok",
	"birthday" : "mm/dd/yyyy"
}
```
Bad Response:
```
{
	"status" : "error"
}
```

***

|               User's movies          ||
| ------------- |:-------------|
|	GET	|	http://localhost:8080/api/user_movies?id={user-id}	|

Response:
```
{
	"status" : "ok",
	"movies" : {
					[movie id] : {
									"Name" : "movie title"
								 },
					...
			   }
}
```
Bad Response:
```
{
	"status" : "error"
}
```

***

|               User's music          ||
| ------------- |:-------------|
|	GET	|	http://localhost:8080/api/user_music?id={user-id}	|

Response:
```
{
	"status" : "ok",
	"music" : {
					[music id] : {
									"Name" : "Album's/Band's name"
								 },
					...
			   }
}
```
Bad Response:
```
{
	"status" : "error"
}
```

***

|               User's games          ||
| ------------- |:-------------|
|	GET	|	http://localhost:8080/api/user_games?id={user-id}	|

Response:
```
{
	"status" : "ok",
	"games" : {
					[game id] : {
									"Name" : "Game's name"
								 },
					...
			   }
}
```
Bad Response:
```
{
	"status" : "error"
}
```

***

|               User's books          ||
| ------------- |:-------------|
|	GET	|	http://localhost:8080/api/user_books?id={user-id}	|

Response:
```
{
	"status" : "ok",
	"books" : {
					[book id] : {
									"Name" : "Book's name"
								 },
					...
			   }
}
```
Bad Response:
```
{
	"status" : "error"
}
```
***

|               User's likes          ||
| ------------- |:-------------|
|	GET	|	http://localhost:8080/api/user_likes?id={user-id}	|

Response:
```
{
	"status" : "ok",
	"movies" : [Object],
	"music"  : [Object],
	"games"  : [Object],
	"books"  : [Object]
}
```
Bad Response:
```
{
	"status" : "error"
}
```

***********************************************************************************************************
|               Friend's birthday          ||
| ------------- |:-------------|
|	GET	|	http://localhost:8080/api/friend_birthday?id={user-id}&friend={friend-id} 	|

Response:
```
{
	"status" : "ok",
	"birthday" : "mm/dd/yyyy"
}
```
Bad Response:
```
{
	"status" : "error"
}
```

***

|               Friend's movies          ||
| ------------- |:-------------|
|	GET	|	http://localhost:8080/api/friend_movies?id={user-id}&friend={friend-id}	|

Response:
```
{
	"status" : "ok",
	"movies" : {
					[movie id] : {
									"Name" : "movie title"
								 },
					...
			   }
}
```
Bad Response:
```
{
	"status" : "error"
}
```

***

|               Friend's music          ||
| ------------- |:-------------|
|	GET	|	http://localhost:8080/api/friend_music?id={user-id}&friend={friend-id}	|

Response:
```
{
	"status" : "ok",
	"music" : {
					[music id] : {
									"Name" : "Album's/Band's name"
								 },
					...
			   }
}
```
Bad Response:
```
{
	"status" : "error"
}
```

***

|               Friend's games          ||
| ------------- |:-------------|
|	GET	|	http://localhost:8080/api/friend_games?id={user-id}&friend={friend-id}	|

Response:
```
{
	"status" : "ok",
	"games" : {
					[game id] : {
									"Name" : "Game's name"
								 },
					...
			   }
}
```
Bad Response:
```
{
	"status" : "error"
}
```

***

|               Friend's books          ||
| ------------- |:-------------|
|	GET	|	http://localhost:8080/api/friend_books?id={user-id}&friend={friend-id}	|

Response:
```
{
	"status" : "ok",
	"books" : {
					[book id] : {
									"Name" : "Book's name"
								 },
					...
			   }
}
```
Bad Response:
```
{
	"status" : "error"
}
```

***

|               Friend's likes          ||
| ------------- |:-------------|
|	GET	|	http://localhost:8080/api/friend_likes?id={user-id}&friend={friend-id} 	|

Response:
```
{
	"status" : "ok",
	"movies" : [Object],
	"music"  : [Object],
	"games"  : [Object],
	"books"  : [Object]
}
```
Bad Response:
```
{
	"status" : "error"
}
```

***
