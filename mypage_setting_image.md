## 마이페이지 프로필설정 사진 변경
> Context-type : multipart/form-data

```http
PUT /mypage/setting/image
```

\
[]()
**Reqest**   

> header
```
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImVoZGduczE3NjZAZ21haWwuY29tIiwibmFtZSI6IuydtOuPme2biCIsImlhdCI6MTU3NzQwNzg1NiwiZXhwIjoxNTc5OTk5ODU2LCJpc3MiOiJGbG9vZFNlcnZlciJ9.Zf_LNfQIEdFl84r-tPQpT1nLaxdotkFutOxwNQy-w58
```
> body
```json
{
	"image": 1개만
}
	
```


\
[]()
**Response**
> Success
```json 
{
    "message": "프로필 사진 업데이트 완료",
    "data": {
        "user": {
            "_id": "5e05552cb0f4125efbc3ca64",
            "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577441691783.jpg"
        }
    }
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
  "message": "server error",
  "data": {

  }
}
```
