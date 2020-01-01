## 회원 가입
> Context-type: application/x-www-form-urlencoded  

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
> Success 
```json 
{
    "message": "회원가입 완료",
    "data": {
        "userEmail": "JungJae@gmail.com"
    }
}
```
> Fail : 400 missParameter
email 과 password 정보가 입력이 안되었을때.
```json
{
    "message": "필수 정보를 입력하세요.",
    "data": "email,password"
}
```
> Fail : 409 duplication email
이메일이 중복일때
```json
{
    "message": "이미 존재하는 이메일 입니다."
}
```

> Fail : 409 duplication email
연락처이 중복일때
```json
{
    "message": "이미 존재하는 이메일 입니다."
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
