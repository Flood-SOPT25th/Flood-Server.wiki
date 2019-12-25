## 구독 서비스 상세 페이지
> Context-type : multipart/form-data

```http
POST /post
```

\
[]()
**Reqest**   
```json
{  
 "images" : 이미지 10개까지,
 "url" : "http://techneedle.com/archives/37982",
 "category" : "marketing",
 "content" : "오늘은 내가 짜파게티 요리사"
}
```
\
[]()
**Response**
> Sucess
```json 
{
  "message": "업로드 성공",
  "data": {
    
 }
}
```
> Fail : 409
```json
{
  "message": "invaild data",
  "data": {

  }
}
```
> Fail: 500
```
{
  "message": "server error",
  "data": {

  }
}
```
---
\
\
[]()
## 찜하기
> Context-type : application/json
```http
GET /detail/:title
```
\
[]()
**Reqest**   
> title값을 넘겨주면 db에서 like값이 true가 됨.
```json
{  
 "title" : "vibe"
}
```
\
[]()
**Response**
>> Sucess
```json 
{
  "message": "success",
  "data": {

  }
}
```
> Fail : 409
{
  "message": "invaild data",
  "data": {

  }
}
> Fail : 500
```json
{
  "message": "server error",
  "data": {

  }
}
```

