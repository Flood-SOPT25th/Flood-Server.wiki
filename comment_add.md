## 댓글 달기
> Context-type : application/json

```http
POST /comment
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
  "post_id":"5e009585beecc40d80a4c835",
  "commentContent":"댓글추가한당"
}
```


\
[]()
**Response**
> Sucess
```json 
{
    "message": "댓글 달기 성공",
    "data": {
        "groupCode": {
            "postImages": [
                "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577096580808.jpg",
                "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577096580808.jpg",
                "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577096580808.jpg",
                "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577096580808.jpg"
            ],
            "see": 182,
            "bookmark": 1,
            "score": 1,
            "comments_count": 15,
            "bookmark_list": [
                "ehdgns1766@gmail.com"
            ],
            "postDate": "2019-12-23T10:22:52.915Z",
            "comments": [
                {
                    "subComment": [
                        {
                            "subComment": [],
                            "comment_date": "2019-12-26T10:58:09.086Z",
                            "_id": "5e0492ca9777af39230d08f7",
                            "content": "나는 나는 이동훈",
                            "writer": "이동훈",
                            "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577162793500.jpg"
                        },
                        {
                            "subComment": [],
                            "comment_date": "2019-12-26T17:25:47.123Z",
                            "_id": "5e04efc2fa069c00129ddfe1",
                            "content": "나는 나는 이동훈",
                            "writer": "이동훈",
                            "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577162793500.jpg"
                        },
                        {
                            "subComment": [],
                            "comment_date": "2019-12-26T17:35:42.798Z",
                            "_id": "5e04efc814841a0012c697e4",
                            "content": "나는 나는 이동훈",
                            "writer": "이동훈",
                            "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577162793500.jpg"
                        }
                    ],
                    "comment_date": "2019-12-26T10:07:44.612Z",
                    "_id": "5e04867432c9dc382f481536",
                    "content": "나는 나는 이동훈",
                    "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577162793500.jpg",
                    "writer": "이동훈",
                    "__v": 7
                }
                {
                    "subComment": [],
                    "comment_date": "2020-01-02T11:03:19.520Z",
                    "_id": "5e0dce82eec76fcc00d8ceff",
                    "content": "댓글추가한당",
                    "writer": "이동훈",
                    "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577958119898.jpg",
                    "__v": 0
                }
            ],
            "_id": "5e009585beecc40d80a4c835",
            "category": "it",
            "image": "https://imgnews.pstatic.net/image/079/2019/12/23/0003304759_001_20191223163702507.jpg",
            "title": "\"국과수 감정 조작\" 檢, 이춘재 8차 재심 개시 의견 제출",
            "description": "[CBS노컷뉴스 고무성 기자] 검찰이 이춘재 연쇄살인 8차 사건에 대해 재심을 개시함이 상당하다는 의견서를 법원에 제출했다. 수원지검 이 사건 전담조사팀은 23일 오후 브리핑을 통해 \"재심청구인 윤모(52) 씨에 대",
            "writer": "ehdgns1766",
            "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577348264237.jpg",
            "postTitle": "요시요",
            "postContent": "요시요시",
            "url": "https://news.naver.com/main/read.nhn?mode=LSD&mid=shm&sid1=102&oid=079&aid=0003304759",
            "groupCode": "suk5b5e047712",
            "_somethingElse": 109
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

---
---

## 대댓글 달기
> Context-type : application/json

```http
POST /comment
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
  "post_id":"5e009585beecc40d80a4c835",
  "commentContent":"댓글추가한당",
  "comment_id":"5e0dce82eec76fcc00d8ceff"
}
```


\
[]()
**Response**
> Sucess
```json 
{
    "message": "댓글 달기 성공",
    "data": {
        "groupCode": {
            "postImages": [
                "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577096580808.jpg",
                "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577096580808.jpg",
                "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577096580808.jpg",
                "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577096580808.jpg"
            ],
            "see": 182,
            "bookmark": 1,
            "score": 1,
            "comments_count": 15,
            "bookmark_list": [
                "ehdgns1766@gmail.com"
            ],
            "postDate": "2019-12-23T10:22:52.915Z",
            "comments": [
                {
                    "subComment": [
                        {
                            "subComment": [],
                            "comment_date": "2019-12-26T10:58:09.086Z",
                            "_id": "5e0492ca9777af39230d08f7",
                            "content": "나는 나는 이동훈",
                            "writer": "이동훈",
                            "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577162793500.jpg"
                        },
                        {
                            "subComment": [],
                            "comment_date": "2019-12-26T17:25:47.123Z",
                            "_id": "5e04efc2fa069c00129ddfe1",
                            "content": "나는 나는 이동훈",
                            "writer": "이동훈",
                            "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577162793500.jpg"
                        },
                        {
                            "subComment": [],
                            "comment_date": "2019-12-26T17:35:42.798Z",
                            "_id": "5e04efc814841a0012c697e4",
                            "content": "나는 나는 이동훈",
                            "writer": "이동훈",
                            "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577162793500.jpg"
                        }
                    ],
                    "comment_date": "2019-12-26T10:07:44.612Z",
                    "_id": "5e04867432c9dc382f481536",
                    "content": "나는 나는 이동훈",
                    "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577162793500.jpg",
                    "writer": "이동훈",
                    "__v": 7
                }
                {
                    "subComment": [],
                    "comment_date": "2020-01-02T11:03:19.520Z",
                    "_id": "5e0dce82eec76fcc00d8ceff",
                    "content": "댓글추가한당",
                    "writer": "이동훈",
                    "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577958119898.jpg",
                    "__v": 0
                }
            ],
            "_id": "5e009585beecc40d80a4c835",
            "category": "it",
            "image": "https://imgnews.pstatic.net/image/079/2019/12/23/0003304759_001_20191223163702507.jpg",
            "title": "\"국과수 감정 조작\" 檢, 이춘재 8차 재심 개시 의견 제출",
            "description": "[CBS노컷뉴스 고무성 기자] 검찰이 이춘재 연쇄살인 8차 사건에 대해 재심을 개시함이 상당하다는 의견서를 법원에 제출했다. 수원지검 이 사건 전담조사팀은 23일 오후 브리핑을 통해 \"재심청구인 윤모(52) 씨에 대",
            "writer": "ehdgns1766",
            "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577348264237.jpg",
            "postTitle": "요시요",
            "postContent": "요시요시",
            "url": "https://news.naver.com/main/read.nhn?mode=LSD&mid=shm&sid1=102&oid=079&aid=0003304759",
            "groupCode": "suk5b5e047712",
            "_somethingElse": 109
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
