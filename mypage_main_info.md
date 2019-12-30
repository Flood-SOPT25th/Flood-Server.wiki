## 마이페이지 유저 정보
> Context-type : application/json

```http
GET /mypage/main
```

\
[]()
**Reqest**   

> header
```
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImVoZGduczE3NjZAZ21haWwuY29tIiwibmFtZSI6IuydtOuPme2biCIsImlhdCI6MTU3NzQwNzg1NiwiZXhwIjoxNTc5OTk5ODU2LCJpc3MiOiJGbG9vZFNlcnZlciJ9.Zf_LNfQIEdFl84r-tPQpT1nLaxdotkFutOxwNQy-w58
```

\
[]()
**Response**
> Success
```json 
{
    "message": "프로필 메인 조회 완료",
    "data": {
        "userInfo": {
            "name": "이동훈",
            "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577507225102.jpg",
            "rank": "사장",
            "groupName": "LG",
            "groupDepartment": "개발팀",
            "count": 3
        }
    }
}
```
> Fail : 401
```json
{
  "message": "invaild data",
  "data": {

  }
}
```
> Fail: 500
```json
{
  "message": "server error",
  "data": {

  }
}
```
