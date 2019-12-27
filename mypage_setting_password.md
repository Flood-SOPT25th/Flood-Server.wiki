## 마이페이지 프로필설정 비밀번호 변경
> Context-type : application/json

```http
PUT /mypage/setting/password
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
	"originalPW": "ehdgns2797",
	"newPW": "ehdgns2797",
	"confirmPW":"ehdgns2797"
	
}
	
```


\
[]()
**Response**
> Success
```json 
{
    "message": "비밀번호 업데이트 성공",
    "data": {
        "user": {
            "_id": "5e05552cb0f4125efbc3ca64",
            "salt": "O/TbD5PsQcgJ2b0SW47xS/3BJSP5vfKQgpE+jWoy1J9yW6/iRqimwI1kE3JrWp6BOUn/9rKjedN41JtVSgWs2w==",
            "password": "SBHGl5m9iMA4YZ87Yu1QZnsPUUrG67x58nL7baYrtO167QrVgLnzINjQyKOGgYKwuHEqUEIJrU/5gO5SUUmchg=="
        }
    }
}
```
> Fail : 401
```json
{
    "message": "invalid data"
}
```
> Fail : 400
```json
{
    "message": "필요한 정보를 모두 입력하세요.",
    "data": "confirmPW"
}
```
> Fail : 402
```json
{
    "message": "기존 비밀번호를 올바르게 입력하세요."
}
```
> Fail : 403
```json
{
    "message": "비밀번호 확인을 올바르게 입력하세요."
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
