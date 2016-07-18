# 전체적인 기획
## 기능
### 원하는 카페 찾기
#### UI
* 목록
* 지도

##### 목록
* 검색되지 않았을 때
  * 후보 1 : hot한 거
* 검색되었을 때
  * 검색된거 띄우기

##### 지도
* 검색되지 않았을 때
  * 모든 카페 핀으로 표시
    * gps를 켰을땐 자기 주변 위치 지도
    * gps 껐을 땐 최근 보던 지도
* 검색되었을 때
  * 검색된 카페 핀으로 표시
    * 위치정보도 검색 란에 있음

### 최근 검색한 기록

## API
[[API]]

# 서버
## 모델
### 카페 (cafes)
MongoDB를 사용해 저장하므로 MongoDB의 데이터 타입을 따름
* 기본 정보
  * _id (각각 unique id가 자동으로 부여됨, 공개되는 url에도 _id를 사용, String)
  * latitude (Double)
  * longitude (Double)
* 추가 정보 (앱에서 자유롭게 선택하며 detail 객체로 저장, dict형태)
  * name (String)
  * address (String)
  * americano (아메리카노 가격, Integer)
  * concent (콘센트 점수, Integer, scale 1-5)
  * has_room (방이 있는지, Boolean)
  * has_private (개인석 여부, Boolean)
  * seat_type (좌식, 입식, 둘 다, Integer, choice type 같은 것 찾아보기)
  * is_multi_stage (복층 여부, Boolean)
  * has_smoking_room (흡연실이 있는지, Boolean)
  * asdf (식사 대용 음식 여부, Boolean)

### 평가 (evaluations)
* 평가 정보
  * cafe_id (카페 고유 아이디, api가 주는 아이디) (integer, foreign key (cafes))
  * 언제 했는지 (datetime)
  * device_id (누가 했는지 기기 아이디를 보낼 예정, 또 하면 차단 등)
  * kind (분야, (가격, 맛, 종류, 와이파이, 책상크기, 소음, 카페 내부 크기, 인테리어, 서비스, 조명밝기), integer, choice type 찾아보기)
  * score (1-5)

### 댓글 (comments)
* 댓글 정보
  * cafe_id (integer, foreign key (cafes))
  * 언제 했는지 (datetime)
  * device_id
  * content (내용, text)

## 컨트롤러

# 클라이언트
## 