|               User's birthday          ||
| ------------- |:-------------|
| GET      |       http://localhost:8080/api/user_birthday?id={user-id}     |
| Response         |  {<br>"status" : "ok",<br> "birthday" : "mm/dd/yyyy"<br>}|
| Bad Response         |  {<br>"status" : "error"<br>}|


***
`ciaone`
`
GET			http://localhost:8080/api/user_birthday?id={user-id}

Response:
{
	"status" : "ok",
	"birthday" : "mm/dd/yyyy"
}

Bad Response:
{
	"status" : "error"
}
`