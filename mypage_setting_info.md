## 마이페이지 프로필설정 변경
> Context-type : multipart/form-data

```http
PUT /mypage/setting
```

\
[]()
**Reqest**   

> header
```
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InRlc3QiLCJuYW1lIjoi7J2064-Z7ZuIIiwiaWF0IjoxNTc4MDc5MjI3LCJleHAiOjE1ODA2NzEyMjcsImlzcyI6IkZsb29kU2VydmVyIn0.MZazSn68OyQkm8T4U6Pb4w8oajvQkFHIa9kHoJlghJY
```
> body
```json
{
	"name": "이동훈",
	"phone": "01023897192",
	"rank": "사장",
        "image": 1개만

}
	
```

\
[]()
**Response**
> Success
```json 
{
    "message": "사용자 정보 업데이트 완료",
    "data": {
        "user": {
            "profileName": null,
            "groupCode": "mYtlY5e0a421a",
            "admin": true,
            "refreshToken": "Ja7UKtV0N54R1SZcYtqyxlqVbEaMpYTeMubtzIW0iIJp16KAnUBZovg9o0InSv2bqNQg5t4agwDDL5mBJnUfjU5XhLYVV2sHjU4Gz3UFrL7IOvwEAZNFAOKUAGaz70Dh2W5uPNkwSVOnBxmafDCC3xR3K0dFtH60WCJ1BPezgeLG6lwnjZ0YOnbeyMPdvfTbHNqboml7gAr12FuRRQW0zKmvF50cKYBMqZi8mLODiyprhKwAFkmPn2cvJcrU7hXF",
            "_id": "5e0a3ec0a1f4af3a980cb290",
            "bookmark": [
                {
                    "post": [],
                    "_id": "5e0f840ac9eaf200129bd17a",
                    "categoryName": "하잇",
                    "thumb": "https://flood-master.s3.ap-northeast-2.amazonaws.com/7.jpg"
                },
                {
                    "post": [
                        "5e0cbf0880fa2e0012f84d48",
                        "5e0620025c70db673b5756cd",
                        "5e0620075c70db673b5756cf",
                        "5e0620025c70db673b5756cd",
                        "5e0620025c70db673b5756cd",
                        "5e06207e696ca90012e71092"
                    ],
                    "_id": "5e0db9b78206b5001260a594",
                    "categoryName": "test"
                },
                {
                    "post": [
                        "5e009585beecc40d80a4c835",
                        "5e0cc00b80fa2e0012f84d4b",
                        "5e0620055c70db673b5756ce",
                        "5e0620025c70db673b5756cd",
                        "5e0620025c70db673b5756cd",
                        "5e0620025c70db673b5756cd",
                        "5e0620025c70db673b5756cd"
                    ],
                    "_id": "5e0db7578206b5001260a593",
                    "categoryName": "ghkdlxld"
                },
                {
                    "post": [
                        "5e0cbf8e80fa2e0012f84d49",
                        "5e0cbfc780fa2e0012f84d4a",
                        "5e0dde9fd1faf600122df2e7",
                        "5e0620055c70db673b5756ce",
                        "5e0620025c70db673b5756cd",
                        "5e0620025c70db673b5756cd"
                    ],
                    "_id": "5e0db7578206b5001260a592",
                    "categoryName": "안드로이드"
                }
            ],
            "email": "test",
            "salt": "0XQAIVVTao/RP9GWUE6tJ11CH2lbVR4UJSM7Eh/JkToRQcSFHwbbWIcpGCDG9ilkqkkNi+AsGUAkDtYarZM4ww==",
            "password": "32JrbDxwI9VSuDfK+DwsV1qtUPKngHOK4zwqhFwd9dtYC0tYLOjhagzsS6vrwr0dbhGRodzybIbda1sEpYIQKQ==",
            "name": "주연",
            "phone": "010-9408-8238",
            "rank": "사장",
            "question": "가장 감명깊게 본 영화는?",
            "answer": "아가씨",
            "__v": 32,
            "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1578079519982.jpg"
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
> Fail : 401
```json
{
    "message": "invalid data"
}
```
> Fail: 500
```json
{
  "message": "server error"
}
```
