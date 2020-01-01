## new password 


```http
POST /auth/find/findPw/modifyPw
```

\
[]()
**Reqest**   

> header
```
Context-type :  application/json
```

> body
```json
{
	"email":"testFind",
	"password":"123456"
}
```

\
[]()
**Response**
> Success :200 패스워드 변경 완료
```json 
{
    "message": "패스워드 변경 완료."
}
```

> Fail 409 : 존재하지 않는 이메일 입력시
```
{
    "message":"이메일 정보 일치하지 않음."
}
```

> Fail 400 : parameter check
```
{
    "message":"필수 정보를 입력하세요."
}
```

> Fail: 500 서버에러
```
{
    "message": "server error"
}
```
