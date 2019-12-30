## 조직 생성


```http
POST /auth/signup/organization
```

\
[]()
**Reqest**   

> header
```
Context-type :  multipart/form-data
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InRlc3QyIiwibmFtZSI6Iu2FjOyKpO2KuCIsImlhdCI6MTU3NzczMzM3NiwiZXhwIjoxNTgwMzI1Mzc2LCJpc3MiOiJGbG9vZFNlcnZlciJ9.G_ReoJaq3gFw5CTLDAWWo_P4tD2gG3ce0_sgCnzLtzU
```

> body
```json
{
	"image": 1개만,
        "name":"Flood",
        "phone":"010-5737-6333",
        "department":"기획팀",
        "category":["IT", "디자인", "마케팅"]
}
```

\
[]()
**Response**
> Success :200
```json 
{
    "message": "조직 생성 완료",
    "code": "R2M8l5e05906e"
}
```
> Fail : 400 missParameter
name 과 groupImage 정보가 입력이 안되었을때.
```json
{
    "message": "모든 정보를 입력해 주세요",
    "data": "name,groupImage"
}
```
> 409 : 조직에 가입되어있는 유저가 생성할때
```
{
    "message": "이미 조직이 존재합니다."
}
```

> Fail: 500
```
{
    "message": "server error",
    "data": {}
}
```
