# CodeStory API documents

<br />

[CodeStory API documents link](https://satoshi25-kr.gitbook.io/codestory/)

<br />

## Post: Sign up

### Endpoint

```markdown
/api/user
```
<br />

### Request

Body parameter

```json
{ 
  "userId": "kimcoding",
  "password": "1234",		
}
```
<br />

### Response

status 200 OK 

```json
{  
  "message": "ok"  
}
```

status 400 Bad Request

```json
{  
  "message": "bad request"  
}
```

ststus 500 Server Error

```json
{  
  "message": "Sorry Can't process your request"  
}
```
<br />

---
<br />

## Post: Sign in

### Endpoint

```markdown
/api/signin
```
<br />

### Request

Body parameter

```json
{ 
  "userId": "kimcoding",
  "password": "1234",		
}
```
<br />

### Response

status 200 OK 

```json
{
   "headers": {
      "accessToken": "InvalidToken"
      "loginState": true
   },
   "data": {
      "message": "ok"
   }
}
```

status 400 Bad Request

```json
{  
  "message": "badrequest" 
}
```

status 500 Server Error

```json
{  
  "message": "Sorry Can't process your request"  
}
```
<br />

---
<br />


## Get: Signout

### Endpoint

```markdown
/api/signout
```
<br />

Headers

```json
{ 
  "accessToken": "asdfkjivkdj1213ljf"
}
```
<br />

### Response

status 200 OK 

```json
{
   "headers": {
      "accessToken": "InvalidToken"
      "loginState": false
   },
   "data": {
      "message": "ok"
   }
}
```

status 400 Bad Request

```json
{  
  "message": "InvalidToken" 
}
```

status 500 Server Error

```json
{  
  "message": "Sorry Can't process your request"  
}
```
<br />

---
<br />

## post: Image_upload 

### Endpoint

```markdown
/api/imageupload
```
<br />

### Request

Headers

```json
{ 
  "accessToken":  "asdfkjivkdj1213ljf"
}
```

Body

```json
{ 
  formData 
}
```
<br />

### Response

status 200 OK 
 
```
  pictureUrl (string)				

```

status 400 Bad Request

```json
{  
  "message": "InvalidToken" 
}
```

ststus 500 Server Error

```json
{  
  "message": "Sorry Can't process your request"  
}
```
<br />

## Get: Userinfo

### Endpoint

```markdown
/api/user
```
<br />

### Request

Headers

```json
{ 
  "accessToken":  "asdfkjivkdj1213ljf"
}
```
<br />

### Response

status 200 OK 

```json
{  
  "userId": "kimcoding",
  "photoUrl": "http://sajfks.com",
  "coin": 1000,
  "score": 1000,
  "intro": "잘 부탁드립니다.",
  "ranking": 1,
  "follower": 3,
  "following": 2
}
```

status 400 Bad Request

```json
{  
  "message": "InvalidToken" 
}
```

ststus 500 Server Error

```json
{  
  "message": "Sorry Can't process your request"  
}
```
<br />

---
<br />

## Patch: User Word

### Endpoint

```markdown
/api/user
```
<br />

### Request

Headers

```json
{ 
  "accessToken":  "asdfkjivkdj1213ljf"
}
```

body

```json
{ 
  "data": {
    "type": "word",
    "word": "안녕하세요 잘 부탁드립니다."
  }
}
```
<br />

### Response

status 200 OK 

```json
{  
  "message": "ok"  
}
```

status 400 Bad Request

```json
{  
  "message": "InvalidToken" 
}
```

ststus 500 Server Error

```json
{  
  "message": "Sorry Can't process your request"  
}
```
<br />

---
<br />

## Get: Ranking

### Endpoint

```markdown
/api/ranking
```
<br />

### Response

status 200 OK 

```json
{
   "data": [
      {
         "userId": "kimcoding",
         "photoUrl": "http://sajfks.com",
         "score": 1000,
         "following": true
      },
      {
         "userId": "parkhacker",
         "photoUrl": "http://sajdfdfks.com",
         "score": 900,
         "following": true
      },
      {
         "userId": "Leecoder",
         "photoUrl": "http://sajfkasdfs.com",
         "score": 600,
         "following": false
      },
      "..."
   ]
}
```

status 400 Bad Request

```json
{
  "message": "InvalidToken" 
}
```

ststus 500 Server Error

```json
{  
  "message": "Sorry Can't process your request"  
}
```
<br />

---
<br />

## Post: Following

### Endpoint

```markdown
/api/follower
```
<br />

### Request

Headers

```json
{ 
  "accessToken":  "asdfkjivkdj1213ljf"
}
```

Body

```json
{ 
  "userId":  "kimcoding"
}
```
<br />

### Response

status 200 OK 

```json
{ 
  "result": true
}						
```

status 400 Bad Request

```json
{  
  "message": "InvalidToken" 
}
```

ststus 500 Server Error

```json
{  
  "message": "Sorry Can't process your request"  
}
```
<br />

---
<br />

## Delete: Unfollowing

### Endpoint

```markdown
/api/follower
```
<br />

### Request

Headers

```json
{ 
  "accessToken":  "asdfkjivkdj1213ljf"
}
```

Body

```json
{ 
  "userId":  "kimcoding"
}
```
<br />

### Response

status 200 OK 

```json
{ 
  "result": "ok"
}						
```

status 400 Bad Request

```json
{  
  "message": "InvalidToken" 
}
```

ststus 500 Server Error

```json
{  
  "message": "Sorry Can't process your request"  
}
```
<br />

---
<br />

## Get: Following_list

### Endpoint

```markdown
/api/follower
```
<br />

### Request

Headers

```json
{ 
  "accessToken": "asdfkjivkdj1213ljf"
}
```
<br />

### Response

status 200 OK 

```json
{
   "data": [
      {
         "userId": "kimcoding",
         "photoUrl":"http://sajfks.com"
      },
      {
         "userId": "parkhacker",
         "photoUrl": "http://sajdfdfks.com"
      },
      {
         "userId": "Leecoder",
         "photoUrl": "http://sajfkasdfs.com"
      },
      "..."
   ]
}				
```

status 400 Bad Request

```json
{  
  "message": "InvalidToken" 
}
```

ststus 500 Server Error

```json
{  
  "message": "Sorry Can't process your request"  
}
```
<br />

---
<br />

## Patch: Score_update

### Endpoint

```markdown
/api/user
```
<br />

### Request

Headers

```json
{ 
  "accessToken":  "asdfkjivkdj1213ljf"
}
```

Body

```json
{ 
  "data": {
    "type": "score",
    "apiPassword": "dadkdf",
    "score": 120
  }
}
```
<br />

### Response

status 200 OK 

```json
{ 
  "message": "ok"
}						
```

status 400 Bad Request

```json
{  
  "message": "InvalidToken" 
}
```

ststus 500 Server Error

```json
{  
  "message": "Sorry Can't process your request"  
}
```
<br />

---
