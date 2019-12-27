## 북마크 리스트 조회
> Context-type : application/json

```http
GET /post/bookmark
```

\
[]()
**Reqest**   

> header
```json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImVoZGduczE3NjZAZ21haWwuY29tIiwibmFtZSI6IuydtOuPme2biCIsImlhdCI6MTU3NzQwNzg1NiwiZXhwIjoxNTc5OTk5ODU2LCJpc3MiOiJGbG9vZFNlcnZlciJ9.Zf_LNfQIEdFl84r-tPQpT1nLaxdotkFutOxwNQy-w58
```
\
[]()
**Response**
> Sucess
```json 
{
    "message": "북마크 조회 완료",
    "data": {
        "categorys": [
            {
                "categoryName": "all",
                "thumb": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577096580808.jpg",
                "count": 6
            },
            {
                "category_id": "5e05b94a6e715e62f32dfc59",
                "categoryName": "it",
                "thumb": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577096580808.jpg",
                "count": 2
            },
            {
                "category_id": "5e05b9406e715e62f32dfc58",
                "categoryName": "marketing",
                "thumb": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577096580808.jpg",
                "count": 1
            },
            {
                "category_id": "5e05b9116e715e62f32dfc56",
                "categoryName": "ho2ho",
                "thumb": "",
                "count": 3
            }
        ]
    }
}
```
> Fail : 409
```json
{
  "message": "invaild data",
  "data": {

  }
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
