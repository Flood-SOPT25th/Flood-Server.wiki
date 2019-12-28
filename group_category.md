## 그룹 카테고리 조회
> Context-type : application/json

```http
GET /group/category
```

\
[]()
**Reqest**   

> header
```json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImVoZGduczE3NjZAZ21haWwuY29tIiwibmFtZSI6IuydtOuPme2biCIsImlhdCI6MTU3NzQwNzg1NiwiZXhwIjoxNTc5OTk5ODU2LCJpc3MiOiJGbG9vZFNlcnZlciJ9.Zf_LNfQIEdFl84r-tPQpT1nLaxdotkFutOxwNQy-w58
```
\
[]()
**Response**
> Sucess
```json 
{
    "message": "그룹 카테고리 조회 성공",
    "data": {
        "category": [
            "flood",
            "IT",
            "통신",
            "AI"
        ]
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
