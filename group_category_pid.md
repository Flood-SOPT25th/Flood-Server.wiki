## 그룹 카테고리 클릭시 피드
> Context-type : application/json

```http
GET /group/search/:groupCode/:category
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
category : it
```
\
[]()
**Response**
> Sucess
```json 
{
    "message": "그룹 카테고리에 대한 게시물",
    "data": {
        "groupArr": [
            {
                "postImages": [
                    "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577096580808.jpg",
                    "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577096580808.jpg",
                    "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577096580808.jpg",
                    "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577096580808.jpg"
                ],
                "see": 131,
                "bookmark": 2,
                "score": 37.9,
                "comments_count": 11,
                "bookmark_list": [],
                "postDate": "2019-12-23T10:22:52.915Z",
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
                "_somethingElse": 80
            },
            {
                "postImages": [
                    "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577096580808.jpg"
                ],
                "see": 22,
                "bookmark": 4,
                "score": 9.399999999999999,
                "comments_count": 2,
                "bookmark_list": [],
                "postDate": "2019-12-23T10:22:52.915Z",
                "_id": "5e0620025c70db673b5756cd",
                "category": "it",
                "image": "https://imgnews.pstatic.net/image/079/2019/12/23/0003304759_001_20191223163702507.jpg",
                "title": "\"국과수 감정 조작\" 檢, 이춘재 8차 재심 개시 의견 제출",
                "description": "[CBS노컷뉴스 고무성 기자] 검찰이 이춘재 연쇄살인 8차 사건에 대해 재심을 개시함이 상당하다는 의견서를 법원에 제출했다. 수원지검 이 사건 전담조사팀은 23일 오후 브리핑을 통해 \"재심청구인 윤모(52) 씨에 대",
                "writer": "ehdgns1766",
                "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577348264237.jpg",
                "postTitle": "요시요",
                "postContent": "요",
                "url": "https://news.naver.com/main/read.nhn?mode=LSD&mid=shm&sid1=102&oid=079&aid=0003304759",
                "groupCode": "suk5b5e047712",
                "_somethingElse": 14
            },
            {
                "postImages": [
                    "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577096580808.jpg"
                ],
                "see": 21,
                "bookmark": 4,
                "score": 9.1,
                "comments_count": 2,
                "bookmark_list": [],
                "postDate": "2019-12-23T10:22:52.915Z",
                "_id": "5e0620055c70db673b5756ce",
                "category": "it",
                "image": "https://imgnews.pstatic.net/image/079/2019/12/23/0003304759_001_20191223163702507.jpg",
                "title": "\"국과수 감정 조작\" 檢, 이춘재 8차 재심 개시 의견 제출",
                "description": "[CBS노컷뉴스 고무성 기자] 검찰이 이춘재 연쇄살인 8차 사건에 대해 재심을 개시함이 상당하다는 의견서를 법원에 제출했다. 수원지검 이 사건 전담조사팀은 23일 오후 브리핑을 통해 \"재심청구인 윤모(52) 씨에 대",
                "writer": "ehdgns1766",
                "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577348264237.jpg",
                "postTitle": "요시요",
                "postContent": "요",
                "url": "https://news.naver.com/main/read.nhn?mode=LSD&mid=shm&sid1=102&oid=079&aid=0003304759",
                "groupCode": "suk5b5e047712",
                "_somethingElse": 14
            },
            {
                "postImages": [
                    "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577096580808.jpg"
                ],
                "see": 14,
                "bookmark": 4,
                "score": 7,
                "comments_count": 2,
                "bookmark_list": [],
                "postDate": "2019-12-23T10:22:52.915Z",
                "_id": "5e0620075c70db673b5756cf",
                "category": "it",
                "image": "https://imgnews.pstatic.net/image/079/2019/12/23/0003304759_001_20191223163702507.jpg",
                "title": "\"국과수 감정 조작\" 檢, 이춘재 8차 재심 개시 의견 제출",
                "description": "[CBS노컷뉴스 고무성 기자] 검찰이 이춘재 연쇄살인 8차 사건에 대해 재심을 개시함이 상당하다는 의견서를 법원에 제출했다. 수원지검 이 사건 전담조사팀은 23일 오후 브리핑을 통해 \"재심청구인 윤모(52) 씨에 대",
                "writer": "ehdgns1766",
                "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577348264237.jpg",
                "postTitle": "요시요",
                "postContent": "요",
                "url": "https://news.naver.com/main/read.nhn?mode=LSD&mid=shm&sid1=102&oid=079&aid=0003304759",
                "groupCode": "suk5b5e047712",
                "_somethingElse": 14
            },
            {
                "postImages": [
                    "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577729003449.jpg"
                ],
                "see": 0,
                "bookmark": 0,
                "score": 0,
                "comments_count": 0,
                "bookmark_list": [],
                "postDate": "2019-12-30T18:02:30.569Z",
                "_id": "5e0a3beb9c142b8ea4cef7ad",
                "image": "https://i0.wp.com/techneedle.com/wp-content/uploads/2019/11/다운로드-1.jpg?fit=1200%2C768",
                "title": "페이스북은 당신의 금융, 재무 상태를 페이스북 친구와 비교할 생각이다",
                "description": "페이스북이 2013년 출원하고 최근 승인받은 금융 특허는 개인 금융 관리 툴에 가깝다. 재밌는 사실은 이 특허가 개인 페이스북 사용자의 금융, 재무 내역을 다른 페이스북 사용자, 혹은 그룹과 비교한다는 사실이다. 페이스북은 암호화폐 프로젝트인 리브라(Libra)를 만들기 전부터 암호화폐 관련해 여러 특허를 확보했고, 금융 관련 카테고리에서는 124개가…",
                "groupCode": "suk5b5e047712",
                "category": "it",
                "writer": "이동훈",
                "writer_email": "ehdgns1766@gmail.com",
                "postContent": "요",
                "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577507225102.jpg",
                "url": "http://techneedle.com/archives/37982",
                "_somethingElse": 0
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
