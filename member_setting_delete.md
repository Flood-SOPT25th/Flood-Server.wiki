## 조직설정 계정삭제
> Context-type : application/json

```http
PUT /mypage/member/delete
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
    "message": "계정 삭제 완료",
    "data": {
        "user": [
            "test"
        ]
    }
}
```
> Fail: 400
```json
{
    "message": "삭제할 계정이 없습니다."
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