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
* API.txt에 있는 post /cafes
* API.txt에 있는 get /cafes
* API.txt에 있는 get /cafes/id
* post /cafes/id : 특정 id의 카페에 대한 '기본정보' update
* post /cafes/id/eval : 특정 id의 카페에 대한 하나의 평가를 post. 만약 이미 있는 평가라면 평가를 수정해서 update
* get /cafes/id/comment : 특정 id의 카페의 댓글 받아오기 (변수로 갯수 정해짐)
* post /cafes/id/comment : 특정 id의 카페에 댓글 하나 올리기
* del /cafes/id/comment : 댓글 삭제


# 서버
## 모델

## 컨트롤러

# 클라이언트
## 