|               User's birthday          ||
| ------------- |:-------------|
| GET      |       http://localhost:8080/api/user_birthday?id={user-id}     |
| Response         | ```Response:
{
	"status" : "ok",
	"birthday" : "mm/dd/yyyy"
} ```|
| Bad Response         |  {<br>"status" : "error"<br>}|


***

```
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
```


***


| Status | Response  |
| ------ | --------- |
| 200    | `json`                          |
|        | `   {`                          |
|        | ` "id": 10,`                    |
|        | ` "username": "alanpartridge",` |
|        | ` more code...`                 |
|        | `}`                             |
| 400    |   