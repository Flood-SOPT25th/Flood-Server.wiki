## 조직 생성
> Context-type :  multipart/form-data

```http
POST /auth/signup/organization
```

\
[]()
**Reqest**   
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
> Fail: 500
```
{
    "message": "server error",
    "data": {}
}
```
