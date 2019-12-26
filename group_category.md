## 구독 서비스 상세 페이지
> Context-type : application/json

```http
GET /group/category
```

\
[]()
**Reqest**   
```json

```
\
[]()
**Response**
> Sucess
```json 
{
    "message": "그룹 카테고리 조회 성공",
    "data": {
        "category": [
            "IT",
            "통신",
            "AI"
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
