## 조직 생성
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
        "checked":"true"
}
```
\
[]()
**Response**
> Sucess 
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
> Fail: 500 존재하는 아이디
```
{
    "message": "회원가입 실패",
    "err": {
        "err": {
            "driver": true,
            "name": "MongoError",
            "index": 0,
            "code": 11000,
            "errmsg": "E11000 duplicate key error collection: flood.users index: email_1 dup key: { : \"JungJae@gmail.com\" }"
        }
    }
}
```
