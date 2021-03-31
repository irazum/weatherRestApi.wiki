# Register
### Send POST-request with json-data: 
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
#### Success Response:
    {"token": <your_token>}
#### Error Response:
* HTTP status code 400
* json data with details about problem

### Get token
if you have lost your token you can get the token. You should to send post request to `/get-token/` url with your username and password in body of json-format like this:
```
{
	"username": "<your_username>",
	"password": "<your_password"
}
```
#### Success Response:
    {"token": <your_token>}
#### Error Response:
* HTTP status code 400
* json data with details about problem
