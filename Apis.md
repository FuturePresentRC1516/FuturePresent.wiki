|               User's birthday          ||
| ------------- |:-------------|
| GET      |       http://localhost:8080/api/user_birthday?id={user-id}     |
| Response         |  {<br>"status" : "ok",<br> "birthday" : "mm/dd/yyyy"<br>}|
| Bad Response         |  {<br>"status" : "error"<br>}|


***

|               User's likes          ||
| ------------- |:-------------|
| GET      |       http://localhost:8080/api/user_likes?id={user-id}     |
| Response         |  {<br>"status" : "ok",<br>"movies" : [Object],<br>"music"  : [Object],<br>"games"  : [Object],<br>"books"  : [Object]<br>}|
| Bad Response         |  {<br>"status" : "error",<br>}|

***

|               User's movies         ||
| ------------- |:-------------|
| GET      |       http://localhost:8080/api/user_movies?id={user-id}     |
| Response         |  {<br>"status" : "ok",<br>"movies" : {<br>[movie_id]: {<br>"Name" : [movie title]<br>}<br>} {<br>}|
| Bad Response         |  {<br>"status" : "error",<br>}|