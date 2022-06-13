Welcome to the wanted_pre_onboarding wiki!

URI: http://localhost:3000

# 요구사항
* 👉[Click 채용공고 등록](https://github.com/whoamixzerone/wanted_pre_onboarding/wiki/%EC%B1%84%EC%9A%A9%EA%B3%B5%EA%B3%A0-%EB%93%B1%EB%A1%9D)
* 👉[Click 채용공고 수정](https://github.com/whoamixzerone/wanted_pre_onboarding/wiki/%EC%B1%84%EC%9A%A9%EA%B3%B5%EA%B3%A0-%EC%88%98%EC%A0%95)
* 👉[Click 채용공고 삭제](https://github.com/whoamixzerone/wanted_pre_onboarding/wiki/%EC%B1%84%EC%9A%A9%EA%B3%B5%EA%B3%A0-%EC%82%AD%EC%A0%9C)
* 👉[Click 채용공고 목록 조회](https://github.com/whoamixzerone/wanted_pre_onboarding/wiki/%EC%B1%84%EC%9A%A9%EA%B3%B5%EA%B3%A0-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C)
* 👉[Click 채용공고 검색 조회](https://github.com/whoamixzerone/wanted_pre_onboarding/wiki/%EC%B1%84%EC%9A%A9%EA%B3%B5%EA%B3%A0-%EA%B2%80%EC%83%89-%EC%A1%B0%ED%9A%8C)
* 👉[Click 채용공고 상세 조회](https://github.com/whoamixzerone/wanted_pre_onboarding/wiki/%EC%B1%84%EC%9A%A9%EA%B3%B5%EA%B3%A0-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C)
* 👉[Click 채용공고 지원 등록](https://github.com/whoamixzerone/wanted_pre_onboarding/wiki/%EC%B1%84%EC%9A%A9%EA%B3%B5%EA%B3%A0-%EC%A7%80%EC%9B%90-%EB%93%B1%EB%A1%9D)

# API 설계
<table>
<tr>
    <th>Method</th><th>Endpoint</th><th>기능</th><th>Request</th><th>Response</th>
</tr>
<tr>
    <td>POST</td>
    <td>/posts</td>
    <td>채용공고 등록</td>
    <td>
    {
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "id": 1,
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "positions": "백엔드 주니어 개발자",
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "money": 1000000,
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "content": "원티드랩에서 백엔드 주니어 개발자를 채용합니다. 자격요건은..",
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "skill": "Python"
    <br/>
    }
    </td>
    <td>
    201(Created)
    <br/>
    {
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "id": 1,
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "positions": "백엔드 주니어 개발자",
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "money": 1000000,
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "content": "원티드랩에서 백엔드 주니어 개발자를 채용합니다. 자격요건은..",
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "skill": "Python"
    <br/>
    }
    </td>
</tr>
<tr>
    <td>PUT</td>
    <td>/posts/:id</td>
    <td>채용공고 수정</td>
    <td>
    {
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "positions": "백엔드 주니어 개발자",
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "money": 1500000,
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "content": "원티드랩에서 백엔드 주니어 개발자를 '적극' 채용합니다. 자격요건은..",
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "skill": "Python"
    <br/>
    }
    </td>
    <td>302(Found) Redirect</td>
</tr>
<tr>
    <td>DELETE</td>
    <td>/posts/:id</td>
    <td>채용공고 삭제</td>
    <td></td>
    <td>302(Found) Redirect</td>
</tr>
<tr>
    <td>GET</td>
    <td>/posts</td>
    <td>채용공고 목록</td>
    <td></td>
    <td>
    200(OK)
    <br/>
    {
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "id": 1,
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "positions": "백엔드 주니어 개발자",
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "money": 1000000,
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "skill": "Python"
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "Company": {
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
        "corp": "원티드랩",
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
         "country": "한국",
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
         "area": "서울"
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    }
    <br/>
    },    
    <br/>
    {
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    ...
    <br/>
    }
    </td>
</tr>
<tr>
    <td>GET</td>
    <td>/posts?search=Django</td>
    <td>채용공고 검색 조회</td>
    <td></td>
    <td>
    200(OK)
    <br/>
    {
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "id": 1,
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "positions": "백엔드 주니어 개발자",
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "money": 1000000,
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "skill": "Django"
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "Company": {
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
        "corp": "원티드랩",
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
         "country": "한국",
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
         "area": "서울"
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    }
    <br/>
    },    
    <br/>
    {
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    ...
    <br/>
    }
    </td>
</tr>
<tr>
    <td>GET</td>
    <td>/posts/:id</td>
    <td>채용공고 상세 조회</td>
    <td></td>
    <td>
    200(OK)
    <br/>
    {
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "id": 2,
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "positions": "백엔드 주니어 개발자",
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "money": 1000000,
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "skill": "Django"
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "Company": {
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
        "corp": "원티드랩",
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
         "country": "한국",
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
         "area": "서울"
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    },
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "corpPosts": [
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    1,
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    2
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    ]
    <br/>
    }
    </td>
</tr>
<tr>
    <td>POST</td>
    <td>/posts/:id/application</td>
    <td>채용공고 지원 등록</td>
    <td>
    {
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    Cookie: "userId=1"
    <br/>
    }
    </td>
    <td>
    201(Created)
    <br/>
    {
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "id": 1,
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "userId": 1,
    <br/>
    &nbsp;&nbsp;&nbsp;&nbsp;
    "postId": 1
    <br/>
    }
    </td>
</tr>
</table>