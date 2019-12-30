## 조직설정 Admin 계정추가
> Context-type : application/json

```http
PUT /mypage/member/add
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
	"member_email": [
		"test",
		"ehdgns1766@gmail.com"
	]
}	
```
\
[]()
**Response**
> Sucess
```json 
{
    "message": "admin 계정 추가 완료",
    "data": {
        "user": [
            "test"
        ]
    }
}
```
> Fail: 401
```json
{
    "message": "추가할 계정이 없습니다."
}
```
> Fail: 500
```json
{
  "message": "server error",
  "data": {

  }
}
```
