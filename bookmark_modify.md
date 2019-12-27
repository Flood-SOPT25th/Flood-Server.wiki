## 북마크 카테고리 추가 수정 삭제
> Context-type : application/json

```http
POST /post/bookmark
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
  "categoryObejct" :{
    "add" : ["it","marketing"],
    "update" :[["5e05b9116e715e62f32dfc56","music"]],
    "delete" : ["5e05b9406e715e62f32dfc57"]
  }
}
```


\
[]()
**Response**
> Sucess
```json 
{
    "message": "북마크 추가 생성 삭제 완료"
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
