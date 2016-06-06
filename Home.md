|               User's birthday          ||
| ------------- |:-------------:|
| GET      |       http://localhost:8080/api/user_birthday?id={user-id}     |
| Response         |  <br>`{<br>"status" : "ok",  "birthday" : "mm/dd/yyyy"}`|
| Bad Response         |  `{"status" : "error"}`|
|                      |                        |

***

|               User's likes          ||
| ------------- |:-------------:|
| GET      |       http://localhost:8080/api/user_likes?id={user-id}     |
| Response         |  `{<br />"status" : "ok",<br />"birthday" : "mm/dd/yyyy"<br />}`|
| Bad Response         |  `{
			"status" : "response_status"
			"movies" : "obj_movies"
			"music"  : "obj_music"
			"games"  : "obj_games"
			"books"  : "obj_books"
	 }`|
