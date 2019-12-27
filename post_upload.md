## 구독 서비스 상세 페이지
> Context-type : multipart/form-data

```http
POST /post
```

\
[]()
**Reqest**   

> header
```
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImVoZGduczE3NjZAZ21haWwuY29tIiwibmFtZSI6IuydtOuPme2biCIsImlhdCI6MTU3NzQwNzg1NiwiZXhwIjoxNTc5OTk5ODU2LCJpc3MiOiJGbG9vZFNlcnZlciJ9.Zf_LNfQIEdFl84r-tPQpT1nLaxdotkFutOxwNQy-w58
```

> body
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
