## 그룹에 대한 정보
> Context-type : application/json

```http
GET /group/search/:groupCode
```

\
[]()
**Reqest**   

> header
```
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImVoZGduczE3NjZAZ21haWwuY29tIiwibmFtZSI6IuydtOuPme2biCIsImlhdCI6MTU3NzQwNzg1NiwiZXhwIjoxNTc5OTk5ODU2LCJpc3MiOiJGbG9vZFNlcnZlciJ9.Zf_LNfQIEdFl84r-tPQpT1nLaxdotkFutOxwNQy-w58
```

>parmas
```json
groupCode : suk5b5e047712
```
\
[]()
**Response**
> Sucess
```json 
{
    "message": "그룹에 대한 정보",
    "data": {
        "groupInfo": {
            "category": [
                "Flood",
                "통신",
                "AI",
                "IT"
            ],
            "_id": "5e047712b472a21780bfe483",
            "name": "LG",
            "phone": "01011111111",
            "department": "개발팀",
            "groupIcon": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577350930478.jpg",
            "groupCode": "suk5b5e047712",
            "groupImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577350930478.jpg",
            "__v": 0
        }
    }
}
```
> Fail : 409
```json
{
  "message": "invaild data"
}
```
> Fail: 500
```
{
  "message": "server error"
}
```
