## 조직 가입


```http
POST /auth/signin/organization
```

\
[]()
**Reqest**   

> header
```
Context-type :  application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InRlc3QzIiwibmFtZSI6Iu2FjOyKpO2KuCIsImlhdCI6MTU3NzczNTQwNSwiZXhwIjoxNTgwMzI3NDA1LCJpc3MiOiJGbG9vZFNlcnZlciJ9.8TQ-n_tXkfRMFhef3K-N_I5viaPb1dZIqOtSCHcAn2g
```

> body
```json
{
	"groupCode":"mYtlY5e0a421a"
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
