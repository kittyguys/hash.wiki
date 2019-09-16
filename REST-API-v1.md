[WebAPI 設計のベストプラクティス](https://qiita.com/mserizawa/items/b833e407d89abd21ee72)を参考

## SIGN UP
```
POST /signup
```
**Parameters**  

|Name|Type|Description|
|---|---|---|
|name|string|-|
|email|string|-|
|password|string|-|

**Response**  
```
Status: 200 OK

{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhZG1pbiI6dHJ1ZSwiZXhwIjoxNTY4NzI4NjQyLCJpYXQiOiIyMDE5LTA5LTE2VDIyOjU3OjIyLjE1NDMxOSswOTowMCIsIm5hbWUiOiJuYW1lIiwic3ViIjoiYmxzaHBpY2xsaGNsbGdxM2szYzAifQ.V3Yk1zPG_OMYu-8XTmKcml_wc-kIu0JPFVLn8OjhaLM"
}
```
## SIGN IN
```
POST /signin
```
**Parameters**  

|Name|Type|Description|
|---|---|---|
|name|string|-|
|email|string|-|
|password|string|-|

**Response**  
```
Status: 200 OK

{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhZG1pbiI6dHJ1ZSwiZXhwIjoxNTY4NzI4NjQyLCJpYXQiOiIyMDE5LTA5LTE2VDIyOjU3OjIyLjE1NDMxOSswOTowMCIsIm5hbWUiOiJuYW1lIiwic3ViIjoiYmxzaHBpY2xsaGNsbGdxM2szYzAifQ.V3Yk1zPG_OMYu-8XTmKcml_wc-kIu0JPFVLn8OjhaLM"
}
```
## Create a tag
```
POST /tags
```
**Parameters**  

|Name|Type|Description|
|---|---|---|
|uid|string|-|
|tag|string|-|

**Response**  
```
Status: 200 OK

[
    {
        "ID": 20,
        "CreatedAt": "2019-09-16T23:54:16+09:00",
        "UpdatedAt": "2019-09-16T23:54:16+09:00",
        "DeletedAt": null,
        "name": "BBB",
        "Users": null
    },
    {
        "ID": 21,
        "CreatedAt": "2019-09-16T23:54:21+09:00",
        "UpdatedAt": "2019-09-16T23:54:21+09:00",
        "DeletedAt": null,
        "name": "BBB",
        "Users": null
    },
    {
        "ID": 22,
        "CreatedAt": "2019-09-16T23:54:29+09:00",
        "UpdatedAt": "2019-09-16T23:54:29+09:00",
        "DeletedAt": null,
        "name": "CCC",
        "Users": null
    }
]
```
## Get a user
```
GET /users/:id
```
**Response**  
```
Status: 200 OK

{
    "name": "admin",
    "tags": [
        {
            "ID": 6,
            "CreatedAt": "2019-09-03T23:55:36+09:00",
            "UpdatedAt": "2019-09-03T23:55:36+09:00",
            "DeletedAt": null,
            "name": "Tag",
            "Users": null
        },
        {
            "ID": 7,
            "CreatedAt": "2019-09-03T23:55:37+09:00",
            "UpdatedAt": "2019-09-03T23:55:37+09:00",
            "DeletedAt": null,
            "name": "Tag",
            "Users": null
        },
        {
            "ID": 8,
            "CreatedAt": "2019-09-04T00:27:37+09:00",
            "UpdatedAt": "2019-09-04T00:27:37+09:00",
            "DeletedAt": null,
            "name": "HA",
            "Users": null
        },
        {
            "ID": 9,
            "CreatedAt": "2019-09-04T00:29:10+09:00",
            "UpdatedAt": "2019-09-04T00:29:10+09:00",
            "DeletedAt": null,
            "name": "HA",
            "Users": null
        },
        {
            "ID": 10,
            "CreatedAt": "2019-09-04T02:40:56+09:00",
            "UpdatedAt": "2019-09-04T02:40:56+09:00",
            "DeletedAt": null,
            "name": "HA",
            "Users": null
        }
    ],
    "uid": "bln7aecllhcmf70q1d50"
}
```
## List user tags
```
GET /tags/:name/users
```
**Parameters**  

|Name|Type|Description|
|---|---|---|
|name|string|-|

**Response**  
```
Status: 200 OK

{
    "uid": [
        "bln7afcllhcmf70q1d5g",
        "bln7aecllhcmf70q1d50"
    ]
}
```