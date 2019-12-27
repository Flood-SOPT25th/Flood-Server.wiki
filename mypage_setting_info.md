## 마이페이지 프로필설정 변경
> Context-type : application/json

```http
PUT /mypage/setting
```

\
[]()
**Reqest**   

> header
```
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImVoZGduczE3NjZAZ21haWwuY29tIiwibmFtZSI6IuydtOuPme2biCIsImlhdCI6MTU3NzQwNzg1NiwiZXhwIjoxNTc5OTk5ODU2LCJpc3MiOiJGbG9vZFNlcnZlciJ9.Zf_LNfQIEdFl84r-tPQpT1nLaxdotkFutOxwNQy-w58
```
> body
```
{
	"name": "이동훈",
	"phone": "01023897192",
	"rank": "사장"
}
	
```


\
[]()
**Response**
> Sucess
```json 
{
    "message": "사용자 정보 업데이트 완료",
    "data": {
        "user": {
            "_id": "5e05552cb0f4125efbc3ca64",
            "bookmark": [
                {
                    "post": [],
                    "_id": "5e05b94a6e715e62f32dfc59",
                    "categoryName": "it"
                },
                {
                    "post": [],
                    "_id": "5e05b9406e715e62f32dfc58",
                    "categoryName": "marketing"
                },
                {
                    "post": [],
                    "_id": "5e05b9116e715e62f32dfc56",
                    "categoryName": "ho2ho"
                }
            ],
            "email": "ehdgns1766@gmail.com",
            "salt": "O/TbD5PsQcgJ2b0SW47xS/3BJSP5vfKQgpE+jWoy1J9yW6/iRqimwI1kE3JrWp6BOUn/9rKjedN41JtVSgWs2w==",
            "password": "SBHGl5m9iMA4YZ87Yu1QZnsPUUrG67x58nL7baYrtO167QrVgLnzINjQyKOGgYKwuHEqUEIJrU/5gO5SUUmchg==",
            "name": "이동훈",
            "phone": "01023897192",
            "rank": "사장",
            "groupCode": "suk5b5e047712",
            "__v": 6
        }
    }
}
```
> Fail : 400
```json
{
    "message": "필요한 정보를 모두 입력하세요.",
    "data": "rank"
}
```
> Fail : 400
```json
{
    "message": "필요한 정보를 모두 입력하세요.",
    "data": "rank"
}
```
> Fail : 401
```json
{
    "message": "invalid data"
}
```
> Fail: 500
```
{
  "message": "server error",
  "data": {

  }
}
```
