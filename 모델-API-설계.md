## 1. 엔드포인트 목록과 각 엔드포인트의 기능 설명

Request Method | URL | 기능 설명
-- | -- | --
POST | /guidebook/generate | 가이드북 생성 요청
GET | /guidebook/{id} | 가이드북 상태 조회
POST | /guidebook/{id}/retry | 가이드북 생성 실패시 재시도
POST | /guidebook/{id}/regenerate | 가이드북 재생성
POST | /region/recommend | 가이드북 지역 추천
GET | /health | 서버 상태 확인


<!-- notionvc: 596e4696-6c2a-4580-9256-e9fbd9715200 -->


## 2. API의 입력과 출력 형식에 대한 명세서

### 1) `POST` `/guidebook/generate`

- 입력된 정보(지역,기간,동행,인원수,취향)를 바탕으로 가이드북을 생성한다.
요청

헤더 

- Content-Type: application/json
- X-Internal-Api-Key: {내부 인증키}
Body

필드 | 타입 | 필수 | 설명
-- | -- | -- | --
region.province | string | o | 특별시/도
region.city | string | o | 시/군/구
start_date | string | o | 여행 시작일 (YY.MM.DD)
end_date | string | o | 여행 종료일 (YY.MM.DD), 최대 7일 이내
companion | string | o | 동행 유형 (alone/friend/couple/family/group)
people_count | integer | o | 인원수
preferences.large_category | string[] | o | 취향 대분류, 최소 1개
preferences.mid_category | object | o | 취향 중분류, 대분류명을 키로, 값은 string[]
preferences.travel_style | string[] | x | 취향 여행스타일

```
{
  "region": {
    "province": "경상북도",
    "city": "경주시"
  },
  "start_date": "26.08.24",
  "end_date": "26.08.25",
  "companion": "couple",
  "people_count": 2,
  "preferences": {
    "large_category": ["힐링"],
    "mid_category": {
      "힐링": ["조용한 곳", "카페에서 쉬기"]
    },
    "travel_style": ["사람 많은 곳 피하기", "여유롭게"]
  }
}
```
응답 202 Accepted 

요청 받았지만 아직 처리가 완료되지 않음 (비동기)
```
{
  "message": "guidebook_accepted",
  "data": {
    "generating_job_id": "job_12345",
    "status": "pending",
    "estimated_seconds": 30,
    "remaining_quota": 4
  }
}
```
400 기간 오류
```
{
  "message": "invalid_date_range",
  "data": null
}
```
400 필수값 누락
```
{
  "message": "missing_required_field",
  "data": null
}
```
401 인증되지 않음. 내부 API 키 누락/불일치
```
{
  "message": "unauthorized",
  "data": null
}
```
422 생성횟수 초과

요청 형식은 맞지만 내용이 유효성 검사에 실패함
```
{
  "message": "quota_exceeded",
  "data": {
    "remaining_quota": 0
  }
}
```
409 Conflict 이미 실행중인 작업

요청은 유효하지만 그 리소스의 현재 상태와 충돌해서 처리할 수 없음
```
{
  "message": "job_already_running",
  "data": {
    "generating_job_id": "job_12345"
  }
}
```
500 Internal Server Error
```
{
  "message": "internal_server_error",
  "data": null
}
```









## 3. 해당 API가 서비스 전체 구조에서 차지하는 역할과 연동 관계에 대한 설명

## 4. API 호출 예시와 예시 응답 