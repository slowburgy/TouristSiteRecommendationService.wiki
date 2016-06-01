클라이언트와 서버와 통신하기 위한 API 규약이다. 클라이언트가 서버 쪽에 데이터를 요청할 때는 GET 방식을 통해 요청을 한다. 서버에서는 그에 대한 응답을 JSON파일로 응답한다. 

### API 용어 설명
***
uid : 유저별 아이디. Oauth토큰, 및 기타 사용자 정보를 토대로 서버측에서 생성하는 아이디.

cid : 여행지 아이디

travStyle: 선호 여행 스타일 (나홀로여행("alone"), 가족여행("family"), 친구들과의 여행("friends"), 연인과의 여행("love"), 사내 여행("company"))

OAuth : OAuth 토큰.


### API 명세
***


**사용자 확인(/api/userinfo)**
- Function : uid를 주면 해당 사용자의 정보를 출력해주는 API
- Input  : ../?uid=12234
- Output : {"userprofile":{"age":35, "sex":"m", "travStyle":"alone"}}
           -1 : fail     -2 : insufficient data


**사용자 가입(/api/signup)**
- Function : 사용자가 가입시에 필요한 정보를 입력하고, 해당 정보를 서버로 보내는 API
- Input  : ../?OAuth=AFE1245A&age=27&sex=m&travStyle=alone
- Output : -1 : fail<br />
           -2 : insufficient data<br />
            1 : success
           


**사용자 수정(/api/usermodify)**
- Function : 사용자 정보를 수정하여, 서버로 보내는 API
- Input : ../?uid=1234&age=27&sex=m&travStyle=alone
- Output : -1 : fail<br />
           -2 : insufficient data<br />
            1 : success


**사용자 로그인(/api/login)**
- Function : OAuth 정보를 통해 로그인하는 기능
- Input  : ../?OAuth=oaQJFu123AD
- Output : uid  (if success), -1 : (fail) -2 : insufficient data


**로그아웃**
?

**선호도 확인(/api/prefinfo)**
- Function : 사용자가 매긴 선호도를 조회하는 기능
- Input  :  ../?uid=123
- Output :  -1    : Nodata <br />
           0 ~ 5 : preference(사용자가 매긴 평점)<br />
            -2    : insufficient data

**여행지 추천(/api/recommend)**
- Function : 사용자의 정보를 토대로 여행지 추천하는 API (로그인 여부 상관없음)
- Input : ../?age=25&sex=w&travStyle=family&area=seoul
- Output : {"exp":"20대 남성이 혼자 가기 좋은 곳", items:[{"cid":192312, "pref":1},{"cid":112312, "pref":4}, ....]}<br />
            -2    : insufficient data<br />
            -1    : failed

**선호도 추가 및 수정(/api/addpref)**
- Function : 선호여행지를 추가하거나 수정할 수 있는 기능
- Input : ../?uid=123&preference=4
- Output : 0    : error<br />
           1    : add<br />
           2    : edit<br />
          -2    : insufficient data<br />
          -1    : failed<br />


**선호도 조사할 때 random한 데이터 출력(/api/randomplace)**
- Function : 여행지 선호도를 조사하기 위해 필요한 여행지 정보 출력
- Input  : ../
- Output : random:[{"cid":12341},{"cid":18641},{"cid":12171},{"cid":12141} .....]  <br />
          -2    : insufficient data<br />
          -1    : failed<br />