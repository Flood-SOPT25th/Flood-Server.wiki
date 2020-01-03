## 조직 가입 후 개인 프로필 설정


```http
POST /auth/profile
```

\
[]()
**Reqest**   

> header
```
Context-type :  application/x-www-form-urlencoded
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InRlc3QzIiwibmFtZSI6Iu2FjOyKpO2KuCIsImlhdCI6MTU3NzczNTQwNSwiZXhwIjoxNTgwMzI3NDA1LCJpc3MiOiJGbG9vZFNlcnZlciJ9.8TQ-n_tXkfRMFhef3K-N_I5viaPb1dZIqOtSCHcAn2g
```

> body
```json
{
	"image":1개만 or 안보내면 기본이미지,
	"profileName":"김정재",
	"rank":"PM" 
}
```

\
[]()
**Response**
> Success :200
```json 
{
    "message": "그룹 가입 성공."
}
```

> 403 : 유효하지 않는 그룹 코드일때
```
{
    "message": "유효하지 않는 그룹 코드입니다."
}
```

> Fail: 500
```
{
    "message": "server error"
}
```
