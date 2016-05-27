**사용자 확인**
- Input  : ../?uid=12234
- Output : {"userprofile":{"age":35, "sex":"m", "prefTravStyle":"alone"}}

**사용자 가입**
- Input  : ../?OAuthToken=AFE1245A&age=27&sex=m&prefTravStyle=alone
- Output : 0 - fail
           1 - success

**사용자 수정**
- Input : ../?uid=1234&age=27&sex=m&prefTravStyle=alone
- Output : 0 - fail
           1 - success


**사용자 로그인**
- Input  : ../?OAuthToken=oaQJFu123AD
- Output : uid - (if success), 0 - (fail)

**로그아웃**
?

**선호도 확인**
- Input  :  ../?uid=123
- Output :  -1    : Nodata 
           0 ~ 5 : score (사용자가 매긴 평점)

**추천 **
- Input : ../?age=25&sex=w&object=family&area=seoul
- Output : {"exp":"20대 남성이 혼자 가기 좋은 곳", items:[{"cid":192312, "pref":1},{"cid":112312, "pref":4}, ....]}

**선호도 추가 및 수정 **
- Input : ../?uid=123&preference=4
- Output : 0 - error
           1 - add
           2 - edit


**선호도 조사할 때 random한 데이터 출력**
- Input  : ../
- Output : random:[{"cid":12341},{"cid":18641},{"cid":12171},{"cid":12141} .....]  

   
  