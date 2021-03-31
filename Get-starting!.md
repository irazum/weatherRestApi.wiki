# Register
## Send POST-request with json-data: 
* username
* email
* password

example of required json data:
```
{
	"username": "<your_username>",
	"email": "<your_email>",
	"password": "<your_password"
}
```
### Success Response:
    {"token": <your_token>}
### Error Response:
* HTTP status code 400
* json data with details about problem

