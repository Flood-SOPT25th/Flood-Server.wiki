## password 질문하기


```http
POST /auth/find/findPw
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
	"question":"기억에 남는 추억의 장소는?",
	"answer":"홍대"
}
```

\
[]()
**Response**
> Success :200 모든 정보 일치
```json 
{
    "message": "모든 정보 일치. 비밀번호 설정으로 이동.",
    "data": "testFind"
}
```

> Fail 400 : parameter 빈 정보 입력시
```
{
    "message":"모든 정보를 입력해주세요."
}
```

> Fail 403 : 존재하지 않는 아이디
```
{
    "message":"존재하지 않는 아이디."
}
```

> Fail 409 : 입력한 질문 불일치.
```
{
    "message":"입력한 질문 응답 불일치."
}
```

> Fail: 500 서버에러
```
{
    "message": "server error"
}
```
