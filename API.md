# API
임시 주소: http://dev.wafflestudio.com:11177 (메인은 테스트용 페이지)
## get /cafes
카페 id 리스트
### parameter
    None

### return (json) - success
    {
    cafes: [ { _id: "cafe1 id" }, { _id: "cafe2 id" }, ... ],
    success: 1
    }

### return (json) - fail
    {
    err: { error detail },
    success: 0
    }

## get /cafes/:id
:id에 해당하는 카페 목록
### parameter
    None

### return (json) - success
    {
    cafes: [
      {
        _id: "cafe id",
        latitude: latitude,
        longitude: longitude,
        detail: { cafe detail }
      }
    ],
    success: 1
    }

### return (json) - fail
    {
    err: { error detail },
    _id: "cafe id"
    success: 0
    }

## post /cafes
새로운 카페 정보를 등록
### parameter
    latitude: latitude
    longitude: longitude
    ... (name, score 등의 additional detail을 나열)

### return (json) - success
    {
    _id: "cafe id"
    success: 1
    }

### return (json) - fail
    {
    data: { additional detail },
    err: { error detail },
    success: 0
    }

## patch /cafes/:id
:id에 해당하는 카페를 수정 (테스트 이전)
### parameter
    id: cafe id
    ... (수정할 detail)

### return (json) - success
    {
    cafes: [
      {
        _id: "cafe id",
        latitude: latitude,
        longitude: longitude,
        detail: { cafe detail }
      }
    ],
    detail: { additional detail },
    success: 1
    }

### return (json) - not found
    {
    err: "not_found",
    _id: "cafe id"
    success: 0
    }

### return (json) - fail
    {
    err: { error detail },
    _id: "cafe id"
    success: 0
    }

## 구현 예정
* post /cafes/id/eval : 특정 id의 카페에 대한 하나의 평가를 post. 만약 이미 있는 평가라면 평가를 수정해서 update
* get /cafes/id/comment : 특정 id의 카페의 댓글 받아오기 (변수로 갯수 정해짐)
* post /cafes/id/comment : 특정 id의 카페에 댓글 하나 올리기
* del /cafes/id/comment : 댓글 삭제

