## 이메일 찾기


```http
POST /auth/find/findEmail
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
	"name":"찾기테스트",
	"phone":"010-5555-5555"
}
```

\
[]()
**Response**
> Success :200 아이디 찾기 성공
```json 
{
    "message": "아이디 찾기 성공.",
    "data": {
        "email": "testFind"
    }
}
```

> Fail 409 : 유효하지 않는 그룹 코드일때
```
{
    "message": "입력한 정보 불일치!"
}
```

> Fail: 500 서버에러
```
{
    "message": "server error"
}
```
