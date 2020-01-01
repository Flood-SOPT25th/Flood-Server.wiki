## 회원 가입
> Context-type: application/json 

```http
POST /auth/signup
```

\
[]()
**Reqest**   
```json
{
	"email":"test123@gmail.com",
	"password":"123123",
	"name":"김테스트",
	"phone":"010-2342-5212",
	"question":"내가 나온 초등학교는?",
	"answer":"석우초등학교"
}
```
\
[]()
**Response**
> Success :200
```json 
{
    "message": "회원가입 완료"
}
```
> Fail : 200 정보들을 입력하지 않았을때
```json
{
    "message": "필수 정보를 입력하세요."
}
```
> Fail : 200 duplication email
이메일이 중복일때
```json
{
    "message": "이미 존재하는 이메일 입니다."
}
```

> Fail : 200 duplication phone number
연락처가 중복일때
```json
{
    "message": "이미 존재하는 연락처."
}
```

> Fail: 500 
```json
{
    "message": "server error",
    "err": {
    }
}
```
