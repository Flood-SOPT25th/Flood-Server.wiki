## 회원 가입
> Context-type :  multipart/form-data

```http
POST /auth/signup
```

\
[]()
**Reqest**   
```json
{
	"image": 1개만,
        "email":"JungJae@gmail.com",
        "password":"123123",
        "name":"김정재",
        "phone":"010-5737-6333",
        "rank":"PM",
        "groupCode":"R2M8l5e05906e",
        "checked":"true",
        "question":"가장 좋아하는 영화는?",
        "answer":"아가씨"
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
name 과 groupImage 정보가 입력이 안되었을때.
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
> Fail : 403 
유효하지 않는 그룹 코드
```json
{
    "message": "유효하지 않는 그룹 코드입니다."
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
