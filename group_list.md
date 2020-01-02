## 그룹 리스트 조회
> Context-type : application/json

```http
GET /group/search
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
    "message": "그룹 리스트",
    "data": {
        "groupArr": [
            {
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
            },
            {
                "category": [
                    "flood",
                    "IT",
                    "marketing"
                ],
                "_id": "5e09f05afa4053001fbb3ed0",
                "name": "네이버",
                "phone": "010-2389-7192",
                "department": "마케팅",
                "groupCode": "oLAP45e09f05a",
                "groupIcon": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577350930478.jpg",
                "groupImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577709657962.jpeg",
                "__v": 0
            },
            {
                "category": [
                    "flood",
                    "IT",
                    "UI/UX",
                    "디자인\n"
                ],
                "_id": "5e0a421a1b53453e64b7849e",
                "name": "Flood",
                "phone": "010-5858-5858",
                "department": "정재팀",
                "groupCode": "mYtlY5e0a421a",
                "groupIcon": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577350930478.jpg",
                "groupImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577730585412.png",
                "__v": 0
            },
            {
                "category": [
                    "flood",
                    "UI/UX",
                    "디자인\n"
                ],
                "_id": "5e0a449cab2d79817ca117c0",
                "name": "Flood",
                "phone": "010-5858-5858",
                "department": "성곤디자인팀",
                "groupCode": "sT9745e0a449c",
                "groupIcon": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577350930478.jpg",
                "groupImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577731227964.png",
                "__v": 0
            },
            {
                "category": [
                    "flood",
                    "IT",
                    "marketing"
                ],
                "_id": "5e0ab73335942400200d68c7",
                "name": "Daum",
                "phone": "010-2389-7111",
                "department": "IT",
                "groupCode": "xzWPJ5e0ab733",
                "groupIcon": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577350930478.jpg",
                "groupImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577760563523.jpeg",
                "__v": 0
            }
        ]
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
