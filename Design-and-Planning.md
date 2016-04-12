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
### post /cafes
카페들의 정보를 받아와서 새로 들어온 카페는 저장하고 이미 있는 카페들의 정보를 제공
#### parameter (json )
    cafes: [ 
      { 
        id: , name: , address: , latitude: , 
        longitude: , phone: , homepage: , imageUrl: , 
        // 이상 지도 API 제공 항목
      }, 
      {...}, 
    ]

#### return (json)
    cafes: [
      {
        id: , name:, address: , latitude: ,
        longitude: , phone: , homepage: , imageUrl: ,
        // 이상 지도 API 제공 항목
        americano: , concent: , has_room: , has_private: , 
        seat_type: , is_multi_stage: , has_smoking_room: ,
        // 기본 정보
      },
    ]

### get /cafes
카페들의 정보를 받아옴
#### parameter
latitude, longitude, radius
#### return (json)
위와 동일 (추가로 얼마나 떨어져있는지 정도)


### get /cafes/:id
해당하는 아이디의 카페의 정보를 얻어옴
#### parameter
(없음)
#### return (json)
    cafe: {
      id: , name:, address: , latitude: ,
      longitude: , phone: , homepage: , imageUrl: ,
      // 이상 지도 API 제공 항목
      americano: , concent: , has_room: , has_private: , 
      seat_type: , is_multi_stage: , has_smoking_room: ,
      // 기본 정보
    }

### patch /cafes/:id
이 카페의 기본 정보(위에서 언급된) 수정
#### parameter
americano, concent, has_room, has_private, seat_type, is_multi_stage, has_smoking_room
// 있을 수도 없을 수도 있다 (있는 경우만 패치함)
#### return
성공 여부 (뭘 해야할 지 모름 솔직히)
    true
    false

* post /cafes/id/eval : 특정 id의 카페에 대한 하나의 평가를 post. 만약 이미 있는 평가라면 평가를 수정해서 update
* get /cafes/id/comment : 특정 id의 카페의 댓글 받아오기 (변수로 갯수 정해짐)
* post /cafes/id/comment : 특정 id의 카페에 댓글 하나 올리기
* del /cafes/id/comment : 댓글 삭제

# 서버
## 모델
영어 이름 편하라고 적어두는데, 바꾼다면 바꾼 것을 반영해주세요
### 카페 (cafes)
* 지도가 제공하는 변수
  * 아이디(레코드 아이디가 아닌 api가 주는 아이디, 어차피 그 쪽이 주는 pk이니 우리도 이걸 pk로 하자) (integer, 커버 안 되면 string)
  * 이름 (string)
  * 주소 (string)
  * 위도 (float)
  * 경도 (float)
  * 전화번호 (string)
* 우리가 평가하는데 쓰일 것들
  * americano (아메리카노 가격, integer)
  * concent (콘센트 점수, integer, scale 1-5)
  * has_room (방이 있는지, boolean)
  * has_private (개인석 여부, boolean)
  * seat_type (좌식, 입식, 둘 다, int, choice type 같은 것 찾아보기)
  * is_multi_stage (복층 여부, boolean)
  * has_smoking_room (흡연실이 있는지, boolean)
  * asdf (식사 대용 음식 여부 ,boolean)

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