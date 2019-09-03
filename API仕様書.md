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
## ADD TAG
#### route  
*POST* `/tag/create`
#### body
```:json
{
  "uid": "string",
  "name": "string",
}
```
#### response
200
```
[
    {
        "ID": 1,
        "CreatedAt": "2019-09-02T01:03:40+09:00",
        "UpdatedAt": "2019-09-02T01:03:40+09:00",
        "DeletedAt": null,
        "name": "fat"
    }
]
```
## GET USER INFO BY UID
#### route  
*GET* `/users/{id}`
#### body
```:json
{
  "name": "string",
}
```
#### response
200
```
{
  "uid":  string,
  "name": string,
  "tags": []string
}
```
## GET UID BY TAG
#### route  
*GET* `/tags` **Will be changed**
#### body
```:json
{
  "name": "string",
}
```
#### response
200
```
{
    "uid": [
        "bln7afcllhcmf70q1d5g",
        "bln7aecllhcmf70q1d50"
    ]
}
```