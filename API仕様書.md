## ユーザー登録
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
