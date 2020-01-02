## 내가 쓴 글 조회
> Context-type : application/json

```http
GET /post/me
```

\
[]()
**Reqest**   

> header
```json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImVoZGduczE3NjZAZ21haWwuY29tIiwibmFtZSI6IuydtOuPme2biCIsImlhdCI6MTU3NzQwNzg1NiwiZXhwIjoxNTc5OTk5ODU2LCJpc3MiOiJGbG9vZFNlcnZlciJ9.Zf_LNfQIEdFl84r-tPQpT1nLaxdotkFutOxwNQy-w58
```

> query
```
page : 0    # 시작페이지
limit : 10  # 다음페이지
```

\
[]()
**Response**
> Sucess
```json 
{
    "message": "내가 쓴 글 피드 조회",
    "data": {
        "pidArr": [
            {
                "postImages": [
                    "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577710274836"
                ],
                "see": 0,
                "bookmark": 0,
                "score": 0,
                "comments_count": 0,
                "bookmark_list": [],
                "postDate": "2019-12-30T12:39:22.143Z",
                "comments": [],
                "_id": "5e09f2c3fa4053001fbb3ed5",
                "image": "https://ssl.pstatic.net/static/weather/m/og_weather.png",
                "title": "네이버-을지로1가 날씨",
                "description": "생활에 꼭 필요한 날씨와 대기환경정보",
                "groupCode": "suk5b5e047712",
                "category": "dgkdkh",
                "writer": "이동훈",
                "writer_email": "ehdgns1766@gmail.com",
                "postContent": "마케팅",
                "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577507225102.jpg",
                "url": "https://m.weather.naver.com/m/main.nhn?regionCode=09140104",
                "_somethingElse": 0
            },
            {
                "postImages": [],
                "see": 0,
                "bookmark": 0,
                "score": 0,
                "comments_count": 0,
                "bookmark_list": [],
                "postDate": "2019-12-30T12:51:16.954Z",
                "comments": [],
                "_id": "5e0a0f11292fb4001ff0f231",
                "image": "http://timesnews.kr/wp-content/uploads/2019/12/hqdefault-11.jpg",
                "title": "기분 좋아서 점프하는 블랙핑크 제니 - Times News",
                "description": "1분 14초부터 나옵니다 ㅎㅎ (아이돌짤) 더 많은 영상 보러 오세요 ⇩ http://timesnews.kr/category/timesvideo/",
                "groupCode": "suk5b5e047712",
                "category": "rurutjj",
                "writer": "이동훈",
                "writer_email": "ehdgns1766@gmail.com",
                "postContent": "마케팅",
                "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577507225102.jpg",
                "url": "http://timesnews.kr/%EA%B8%B0%EB%B6%84-%EC%A2%8B%EC%95%84%EC%84%9C-%EC%A0%90%ED%94%84%ED%95%98%EB%8A%94-%EB%B8%94%EB%9E%99%ED%95%91%ED%81%AC-%EC%A0%9C%EB%8B%88/",
                "_somethingElse": 0
            },
            {
                "postImages": [],
                "see": 0,
                "bookmark": 0,
                "score": 0,
                "comments_count": 0,
                "bookmark_list": [],
                "postDate": "2019-12-30T12:51:16.954Z",
                "comments": [],
                "_id": "5e0a106b292fb4001ff0f232",
                "image": "http://timesnews.kr/wp-content/uploads/2019/12/hqdefault-11.jpg",
                "title": "기분 좋아서 점프하는 블랙핑크 제니 - Times News",
                "description": "1분 14초부터 나옵니다 ㅎㅎ (아이돌짤) 더 많은 영상 보러 오세요 ⇩ http://timesnews.kr/category/timesvideo/",
                "groupCode": "suk5b5e047712",
                "category": "dyhrruu",
                "writer": "이동훈",
                "writer_email": "ehdgns1766@gmail.com",
                "postContent": "마케팅",
                "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577507225102.jpg",
                "url": "http://timesnews.kr/%EA%B8%B0%EB%B6%84-%EC%A2%8B%EC%95%84%EC%84%9C-%EC%A0%90%ED%94%84%ED%95%98%EB%8A%94-%EB%B8%94%EB%9E%99%ED%95%91%ED%81%AC-%EC%A0%9C%EB%8B%88/",
                "_somethingElse": 0
            },
            {
                "postImages": [],
                "see": 0,
                "bookmark": 0,
                "score": 0,
                "comments_count": 0,
                "bookmark_list": [],
                "postDate": "2019-12-30T12:51:16.954Z",
                "comments": [],
                "_id": "5e0a10af292fb4001ff0f233",
                "image": "http://timesnews.kr/wp-content/uploads/2019/12/hqdefault-11.jpg",
                "title": "기분 좋아서 점프하는 블랙핑크 제니 - Times News",
                "description": "1분 14초부터 나옵니다 ㅎㅎ (아이돌짤) 더 많은 영상 보러 오세요 ⇩ http://timesnews.kr/category/timesvideo/",
                "groupCode": "suk5b5e047712",
                "category": "",
                "writer": "이동훈",
                "writer_email": "ehdgns1766@gmail.com",
                "postContent": "마케팅",
                "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577507225102.jpg",
                "url": "http://timesnews.kr/%EA%B8%B0%EB%B6%84-%EC%A2%8B%EC%95%84%EC%84%9C-%EC%A0%90%ED%94%84%ED%95%98%EB%8A%94-%EB%B8%94%EB%9E%99%ED%95%91%ED%81%AC-%EC%A0%9C%EB%8B%88/",
                "_somethingElse": 0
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
                "comments": [],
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
            },
            {
                "postImages": [
                    "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577729225388.jpg"
                ],
                "see": 0,
                "bookmark": 0,
                "score": 0,
                "comments_count": 0,
                "bookmark_list": [],
                "postDate": "2019-12-30T18:06:57.477Z",
                "comments": [],
                "_id": "5e0a3cc92228548ed2e3c3c8",
                "groupCode": "suk5b5e047712",
                "category": "it",
                "writer": "이동훈",
                "writer_email": "ehdgns1766@gmail.com",
                "postContent": "요",
                "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577507225102.jpg",
                "_somethingElse": 0
            },
            {
                "postImages": [],
                "see": 0,
                "bookmark": 0,
                "score": 0,
                "comments_count": 0,
                "bookmark_list": [],
                "postDate": "2019-12-30T18:11:42.475Z",
                "comments": [],
                "_id": "5e0a3e02e48502001fb98b3c",
                "groupCode": "suk5b5e047712",
                "category": "dtudiydiy",
                "writer": "이동훈",
                "writer_email": "ehdgns1766@gmail.com",
                "postContent": "마케팅",
                "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577507225102.jpg",
                "_somethingElse": 0
            },
            {
                "postImages": [],
                "see": 0,
                "bookmark": 0,
                "score": 0,
                "comments_count": 0,
                "bookmark_list": [],
                "postDate": "2019-12-30T18:11:42.475Z",
                "comments": [],
                "_id": "5e0a3e08e48502001fb98b3d",
                "groupCode": "suk5b5e047712",
                "category": "dtudiydiy",
                "writer": "이동훈",
                "writer_email": "ehdgns1766@gmail.com",
                "postContent": "마케팅",
                "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577507225102.jpg",
                "_somethingElse": 0
            },
            {
                "postImages": [
                    "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577730272668.jpeg",
                    "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577730272674.jpeg"
                ],
                "see": 0,
                "bookmark": 0,
                "score": 0,
                "comments_count": 0,
                "bookmark_list": [],
                "postDate": "2019-12-30T18:11:42.475Z",
                "comments": [],
                "_id": "5e0a40e0e48502001fb98b40",
                "image": "https://i0.wp.com/techneedle.com/wp-content/uploads/2019/11/다운로드-1.jpg?fit=1200%2C768",
                "title": "페이스북은 당신의 금융, 재무 상태를 페이스북 친구와 비교할 생각이다",
                "description": "페이스북이 2013년 출원하고 최근 승인받은 금융 특허는 개인 금융 관리 툴에 가깝다. 재밌는 사실은 이 특허가 개인 페이스북 사용자의 금융, 재무 내역을 다른 페이스북 사용자, 혹은 그룹과 비교한다는 사실이다. 페이스북은 암호화폐 프로젝트인 리브라(Libra)를 만들기 전부터 암호화폐 관련해 여러 특허를 확보했고, 금융 관련 카테고리에서는 124개가…",
                "groupCode": "suk5b5e047712",
                "category": "Marketing",
                "writer": "이동훈",
                "writer_email": "ehdgns1766@gmail.com",
                "postContent": "짜라짜",
                "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577507225102.jpg",
                "url": "http://techneedle.com/archives/37982",
                "_somethingElse": 0
            },
            {
                "postImages": [],
                "see": 0,
                "bookmark": 0,
                "score": 0,
                "comments_count": 0,
                "bookmark_list": [],
                "postDate": "2019-12-30T18:11:42.475Z",
                "comments": [],
                "_id": "5e0a4348e48502001fb98b41",
                "groupCode": "suk5b5e047712",
                "category": "hihojl",
                "writer": "이동훈",
                "writer_email": "ehdgns1766@gmail.com",
                "postContent": "IOS",
                "profileImage": "https://flood-master.s3.ap-northeast-2.amazonaws.com/1577507225102.jpg",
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
