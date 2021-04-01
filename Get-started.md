# Registration
## Send POST request with json-data
#### API call
---
```
hostname/register/
```
#### POST data
---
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

## Get token
if you have lost your token you can get the token. You should to send post request to `/get-token/` url with your username and password in body of json-format.
#### API call
---
```
hostname/get-token/
```
#### POST data
* username
* password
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


# Requests to API
## Include token in each request

For clients to authenticate, the token key should be included in the `Authorization` HTTP header. The key should be prefixed by the string literal `Token`, with whitespace separating the two strings. For example: 

    Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6das2

If token doesn't include in request or not valid you will get 401 status cod.

## Request example
```
GET /api/weather/?city=Vancouver HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Token 48d14a6ca5c22344fbad787cf294e496ec5723rj
```