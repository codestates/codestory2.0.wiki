# CodeStory API documents

<br />

[CodeStory API documents link](https://satoshi25-kr.gitbook.io/codestory/)

<br />

## Post : Sign up

### Endpoint

```markdown
https://api.codestory.academy/user
```
<br />

### Request

Body parameter

```json
{ 
  "username": "kimcoding",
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


## Post : Sign in

### Endpoint

```markdown
https://api.codestory.academy/signin
```
<br />

### Request

Body parameter

```json
{ 
  "username": "kimcoding",
  "password": "1234",		
}
```
<br />

### Response

status 200 OK 

```json
{
   "headers": {
      "AccessToken": "adfoekjaodfj1213"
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


## Get : Signout

### Endpoint

```markdown
https://api.codestory.academy/signout
```
<br />

Headers

```json
{ 
  "AccessToken": "asdfkjivkdj1213ljf"
}
```
<br />

### Response

status 200 OK 

```json
{
   "headers": {
      "AccessToken": "InvalidToken"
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

## Delete : Unregister

### Endpoint

```markdown
https://api.codestory.academy/user
```
<br />

### Request

Headers

```json
{ 
  "AccessToken": "asdfkjivkdj1213ljf"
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

<br />

## post : Image_upload 

### Endpoint

```markdown
https://api.codestory.academy/user/image
```
<br />

### Request

Headers

```json
{ 
  "AccessToken" :  "asdfkjivkdj1213ljf"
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
  pictureurl (string)				

```

status 400 Bad Request

```json
{  
  "message" : "InvalidToken" 
}
```

ststus 500 Server Error

```json
{  
  "message" : "Sorry Can't process your request"  
}
```
<br />

## Get : Userinfo

### Endpoint

```markdown
https://api.codestory.academy/user
```
<br />

### Request

Headers

```json
{ 
  "AccessToken" :  "asdfkjivkdj1213ljf"
}
```
<br />

### Response

status 200 OK 

```json
{  
  "username" : "kimcoding",
    "photourl" : "http://sajfks.com",
    "coin" : 1000,
    "intro" : "잘 부탁드립니다.",
    "ranking" : 1,
    "follower" : 3,
    "following" : 2
}
```

status 400 Bad Request

```json
{  
  "message" : "InvalidToken" 
}
```

ststus 500 Server Error

```json
{  
  "message" : "Sorry Can't process your request"  
}
```
<br />

---
<br />

## Patch : User Word

### Endpoint

```markdown
https://api.codestory.academy/user
```
<br />

### Request

Headers

```json
{ 
  "AccessToken" :  "asdfkjivkdj1213ljf"
}
```

body

```json
{ 
  "word" :  "안녕하세요 잘 부탁드립니다."
}
```
<br />

### Response

status 200 OK 

```json
{  
  "message" : "ok"  
}
```

status 400 Bad Request

```json
{  
  "message" : "InvalidToken" 
}
```

ststus 500 Server Error

```json
{  
  "message" : "Sorry Can't process your request"  
}
```
<br />

---
<br />

## Get : Ranking

### Endpoint

```markdown
https://api.codestory.academy/ranking
```
<br />

### Request

Headers

```json
{ 
  "AccessToken" :  "asdfkjivkdj1213ljf"
}
```
<br />

### Response

status 200 OK 

```json
{
   "data":[
      {
         "username":"kimcoding",
         "photourl":"http://sajfks.com",
         "coin":1000,
         "following":true
      },
      {
         "username":"parkhacker",
         "photourl":"http://sajdfdfks.com",
         "coin":900,
         "following":true
      },
      {
         "username":"Leecoder",
         "photourl":"http://sajfkasdfs.com",
         "coin":600,
         "following":false
      },
      "..."
   ]
}
```

status 400 Bad Request

```json
{
  "message" : "InvalidToken" 
}
```

ststus 500 Server Error

```json
{  
  "message" : "Sorry Can't process your request"  
}
```
<br />

---
<br />

## Post : Following

### Endpoint

```markdown
https://api.codestory.academy/follower
```
<br />

### Request

Headers

```json
{ 
  "AccessToken" :  "asdfkjivkdj1213ljf"
}
```

Body

```json
{ 
  "username" :  "kimcoding"
}
```
<br />

### Response

status 200 OK 

```json
{ 
  "result" : true
}						
```

status 400 Bad Request

```json
{  
  "message" : "InvalidToken" 
}
```

ststus 500 Server Error

```json
{  
  "message" : "Sorry Can't process your request"  
}
```
<br />

---
<br />

## Delete : Unfollowing

### Endpoint

```markdown
https://api.codestory.academy/follower
```
<br />

### Request

Headers

```json
{ 
  "AccessToken" :  "asdfkjivkdj1213ljf"
}
```

Body

```json
{ 
  "username" :  "kimcoding"
}
```
<br />

### Response

status 200 OK 

```json
{ 
  "result" : "ok"
}						
```

status 400 Bad Request

```json
{  
  "message" : "InvalidToken" 
}
```

ststus 500 Server Error

```json
{  
  "message" : "Sorry Can't process your request"  
}
```
<br />

---
<br />

## Get : Following_list

### Endpoint

```markdown
https://api.codestory.academy/follower
```
<br />

### Request

Headers

```json
{ 
  "AccessToken" :  "asdfkjivkdj1213ljf"
}
```
<br />

### Response

status 200 OK 

```json
{
   "data":[
      {
         "username":"kimcoding",
         "photourl":"http://sajfks.com"
      },
      {
         "username":"parkhacker",
         "photourl":"http://sajdfdfks.com"
      },
      {
         "username":"Leecoder",
         "photourl":"http://sajfkasdfs.com"
      },
      "..."
   ]
}				
```

status 400 Bad Request

```json
{  
  "message" : "InvalidToken" 
}
```

ststus 500 Server Error

```json
{  
  "message" : "Sorry Can't process your request"  
}
```
<br />

---
<br />

## Post : Answer

### Endpoint

```markdown
https://api.codestory.academy/game/answer
```
<br />

### Request

Headers

```json
{ 
  "AccessToken" :  "asdfkjivkdj1213ljf"
}
```

Body

```json
{ 
  "stage" :  "1",
  "command" : "mkdir 바보",
}
```
<br />

### Response

status 200 OK 

```json
{ 
  "result" : true,
  "script" : "제법이군, 다음에 또 다시오겠다"
}						
```

```json
{ 
  "result" : false
}						
```

status 400 Bad Request

```json
{  
  "message" : "InvalidToken" 
}
```

status 500 Server Error

```json
{  
  "message" : "Sorry Can't process your request"  
}
```
<br />

---
<br />

## Patch : Coin_update

### Endpoint

```markdown
https://api.codestory.academy/game/coin
```
<br />

### Request

Headers

```json
{ 
  "AccessToken" :  "asdfkjivkdj1213ljf"
}
```

Body

```json
{ 
  "newCoin" :  1060 // 클라이언트에서 계산한 값을 update & state 갱신
}
```
<br />

### Response

status 200 OK 

```json
{ 
  "message" : "ok"
}						
```

status 400 Bad Request

```json
{  
  "message" : "InvalidToken" 
}
```

ststus 500 Server Error

```json
{  
  "message" : "Sorry Can't process your request"  
}
```
<br />

---
