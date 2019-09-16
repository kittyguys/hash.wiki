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
## ADD TAG
#### route  
*POST* `/tags/create`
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
{
  []Tag
}
```
## GET USER INFO BY UID
#### route  
*GET* `/users/{id}`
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