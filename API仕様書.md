## SIGNUP
#### route  
*POST* `/signup`
#### body
```:json
{
  "name": "string",
  "email": "string",
  "password": "string"
}
```
#### response
200
```
{
  "token": "string"
}
```
## LOGIN
#### route  
*POST* `/login`
#### body
```:json
{
  "name": "string",
  "email": "string",
  "password": "string"
}
```
#### response
200
```
{
  "token": "string"
}
```
401
```
{
  "token": "string"
}
```