## 마이페이지 프로필설정 기본화면
> Context-type : application/json

```http
GET /mypage/setting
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
    "message": "사용자 정보 읽기 성공",
    "data": {
        "user": {
            "admin": true,
            "email": "ehdgns1766@gmail.com",
            "name": "이동훈",
            "phone": "01023897192",
            "rank": "사장",
            "groupCode": "suk5b5e047712",
            "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577507225102.jpg"
        },
        "group": {
            "name": "LG"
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
