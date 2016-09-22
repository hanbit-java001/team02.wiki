## **종합 교통 예약**

### **기능 정의**

1. 예약

 * 추천 경로에서 예약이 필요한 모든 교통편을 예약(결제X)

 * 기차와 시외버스에 한해 자유석/지정석 선택 : 지정석 선택 시 좌석선택 기능.

2. 알람

 *  출발 준비 알람 : 예매한 교통편들의 출발 예정 시간들을 표시

3. 검색

 * 출발지/목적지 검색

 * 교통편 추천 : 지하철, 고속버스/지선버스, 기차

4. 공유

### **필요 기술**
1. 예약/조회/변경/취소
 * 기차 관련
 * class: trailController, trailService, trailDAO, trailVO

 - addtrail, updatetrail, removetrail, gettrails, gettrail

 * sql: trail.xml

2. 회원가입/로그인
3. 알람
4. 검색
5. 공유

SQL, Java(Spring), HTML5



 - 참고 링크
[출처] 공공데이터포털 오픈 API 사용|작성자 tmtsw
http://blog.naver.com/PostView.nhn?blogId=tmtsw&logNo=120191897875