[WebAPI 設計のベストプラクティス](https://qiita.com/mserizawa/items/b833e407d89abd21ee72)

## Sign up
```
POST /signup
```
**Parameters**  

|Name|Type|Description|
|---|---|---|
|hashID|string|-|
|displayName|string|-|
|email|string|-|
|password|string|-|

**Response**  
```
Status: 200 OK

{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhZG1pbiI6dHJ1ZSwiZXhwIjoxNTY4NzI4NjQyLCJpYXQiOiIyMDE5LTA5LTE2VDIyOjU3OjIyLjE1NDMxOSswOTowMCIsIm5hbWUiOiJuYW1lIiwic3ViIjoiYmxzaHBpY2xsaGNsbGdxM2szYzAifQ.V3Yk1zPG_OMYu-8XTmKcml_wc-kIu0JPFVLn8OjhaLM"
}
```
## Log in
```
POST /login
```
**Parameters**  

|Name|Type|Description|
|---|---|---|
|hashID|string|-|
|displayName|string|-|
|email|string|-|
|password|string|-|

**Response**  
```
Status: 200 OK

{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhZG1pbiI6dHJ1ZSwiZXhwIjoxNTY4NzI4NjQyLCJpYXQiOiIyMDE5LTA5LTE2VDIyOjU3OjIyLjE1NDMxOSswOTowMCIsIm5hbWUiOiJuYW1lIiwic3ViIjoiYmxzaHBpY2xsaGNsbGdxM2szYzAifQ.V3Yk1zPG_OMYu-8XTmKcml_wc-kIu0JPFVLn8OjhaLM"
}
```
## Get a user
```
GET /users/:id
```
**Response**  
```
Status: 200 OK

{
    "displayName": "justin",
    "hashID": "testID",
    "tags": [
        {
            "ID": 1,
            "CreatedAt": "2019-09-23T22:51:20+09:00",
            "UpdatedAt": "2019-09-23T22:51:20+09:00",
            "DeletedAt": null,
            "name": "tag1",
            "Subtags": null
        },
        {
            "ID": 2,
            "CreatedAt": "2019-09-23T22:51:43+09:00",
            "UpdatedAt": "2019-09-23T22:51:43+09:00",
            "DeletedAt": null,
            "name": "tag1",
            "Subtags": null
        },
        {
            "ID": 3,
            "CreatedAt": "2019-09-23T23:37:55+09:00",
            "UpdatedAt": "2019-09-23T23:37:55+09:00",
            "DeletedAt": null,
            "name": "tag2",
            "Subtags": null
        }
    ]
}
```
## Add tag(s) to a user
```
POST /users/:id/tags
```
**Parameters**  

|Name|Type|Description|
|---|---|---|
|tags|string|将来的にタグの配列で追加出来るようにする|

**Response**  
```
Status: 200 OK

{
    "tags": [
        {
            "ID": 1,
            "CreatedAt": "2019-09-23T22:51:20+09:00",
            "UpdatedAt": "2019-09-23T22:51:20+09:00",
            "DeletedAt": null,
            "name": "tag1",
            "Subtags": null
        },
        {
            "ID": 2,
            "CreatedAt": "2019-09-23T22:51:43+09:00",
            "UpdatedAt": "2019-09-23T22:51:43+09:00",
            "DeletedAt": null,
            "name": "tag1",
            "Subtags": null
        }
    ]
}
```
## List user tags
```
GET /tags/:name/users
```

**Response**  
```
Status: 200 OK

{
    "users": [
        {
            "ID": 1,
            "CreatedAt": "2019-09-24T23:14:22+09:00",
            "UpdatedAt": "2019-09-24T23:14:22+09:00",
            "DeletedAt": null,
            "hashID": "testID",
            "displayName": "testName",
            "email": "me@",
            "password": "$2a$04$QjWL4TlwD0hQguz7HXDMA.FykpQ92i0RJ4hustk2iSVg53PUMxQeO",
            "Tags": [
                {
                    "ID": 1,
                    "CreatedAt": "2019-09-24T23:14:55+09:00",
                    "UpdatedAt": "2019-09-24T23:14:55+09:00",
                    "DeletedAt": null,
                    "name": "tag1",
                    "Users": null,
                    "Subtags": null
                },
                {
                    "ID": 2,
                    "CreatedAt": "2019-09-24T23:42:18+09:00",
                    "UpdatedAt": "2019-09-24T23:42:18+09:00",
                    "DeletedAt": null,
                    "name": "tag2",
                    "Users": null,
                    "Subtags": null
                }
            ]
        }
    ]
}
```