## 목차
> - [1. 엔드포인트 목록](#1-엔드포인트-목록)
> - [2. API 명세서](#2-API-명세서)
> - [3. 서비스 구조](#3-서비스-구조)
> - [4. API 호출 예시 ](#4-API-호출-예시)

## 1. 엔드포인트 목록

Request Method | URL | 기능 설명
-- | -- | --
POST | /guidebooks-generations| 가이드북 생성 요청 접수
GET | /guidebooks-generations/{job_id} | 가이드북 생성 상태 조회
POST | /guidebooks-generations/{job_id}/retry | 가이드북 생성 실패시 재시도
POST | /guidebooks-generations/{guidebook_id}/regenerate | 가이드북 재생성
POST | /guidebooks-generations/regions-recommendations | 가이드북 지역 추천
GET | /health | 서버 상태 확인

## 2. API 명세서

### 1) `POST` `/guidebooks`

- 입력된 정보(지역,기간,동행,인원수,취향)를 바탕으로 가이드북을 생성한다.

#### 요청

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
#### 응답 

202 Accepted 

요청 받았지만 아직 처리가 완료되지 않음 (비동기)
```
{
  "message": "guidebook_accepted",
  "data": {
    "job_id": "job_12345",
    "status": "pending",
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
400 대분류-중분류 매칭 오류
```
{
  "message": "invalid_preference_mapping",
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
    "job_id": "job_12345"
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
### 2) `GET` `/guidebooks/{job_id}`
- 가이드북 생성 상태 조회 (생성중, 완료, 실패)
#### 요청

헤더

- `X-Internal-Api-Key: {내부 인증키}`

**Body**: 없음

Path Parameter :job_id

#### 응답

200 processing
```
{
  "message": "guidebook_processing",
  "data": {
	"job_id": "job_12345",
	"status": "processing",
	"progress": {
		"current_step": "building_itinerary",
		"steps": [
			{ "key": "finding_places", "label": "취향에 맞는 장소 찾는 중", "state": "done" },
			{ "key": "checking_events", "label": "기간 중 행사 확인하는 중", "state": "done" },
			{ "key": "building_itinerary", "label": "3일 일정 짜는 중", "state": "running" },
			{ "key": "writing_reasons", "label": "추천 이유 쓰는 중", "state": "pending" }
		]
	}
  }
}
```
200 completed
```
{
  "message": "guidebook_completed",
  "data": {
	 {
  "guidebook_id": "gb_12345",
  "job_id": "job_12345",
  "status": "completed",
  "summary": {
    "region": "경주",
    "period": "26.10.12 - 26.10.14",
    "duration_label": "2박 3일 · 2명",
  },
  "days": [
    { "day": 1, "representative": "첨성대",   "place_count": 4 },
    { "day": 2, "representative": "감은사지", "place_count": 4 },
    { "day": 3, "representative": "교촌마을", "place_count": 3 }
  ],
  "itinerary": [
    {
      "day": 1,
      "date": "2026-10-12",
      "places": [
        {
          "order": 1,
          "time": "09:00",
          "place_id": "pl_8823",
          "content_id": "126508",
          "name": "첨성대",
          "category": "문화",
          "description": "동양에서 가장 오래된 천문대",
          "reason": "조용한 곳을 선호하셔서 이른 아침으로 배치했어요",
          "tip": "오전 9시 이전이면 한산해요",
          "duration_minutes": 60,
          "address": "경상북도 경주시 인왕동",
          "coordinates": { "lat": 35.8347, "lng": 129.2190 },
          "image_url": "https://…/126508.jpg",
          "source": "tourapi"
        }
      ]
    }
  ],
  "events": [
    { "event_id": "ev_221", "name": "신라문화제", "period": "26.10.12 - 26.10.14", "venue": "경주엑스포대공원" }
  ],
 
}
  }
}
```
200 failed
```
{
  "message": "guidebook_failed",
  "data": {
	  {
	  "job_id": "job_12345",
	  "status": "failed",
	  "steps": [
	    { "key": "finding_places",     "label": "장소 찾는 중",       "state": "done" },
	    { "key": "checking_events",    "label": "행사 확인하는 중",   "state": "done" },
	    { "key": "building_itinerary", "label": "일정 짜는 중",       "state": "failed" },
	    { "key": "writing_reasons",    "label": "추천 이유 쓰는 중",  "state": "pending" }
	  ],
	  "error": {
	    "type": "timeout",
	    "message": "일정 생성 중 시간이 초과되었습니다."
	  },
	  "retry_count": 0
	}
  }
}
```
401 Unauthorized
```
{
"message": "unauthorized",
"data": null
}
```
404 Not Found
```
{
"message": "guidebook_not_found",
"data": null
}
```
500 Internal Server Error
```
{
"message": "internal_server_error",
"data": null
}
```
### 3) `POST` `/guidebooks/{job_id}/retry`
- 가이드북 생성 실패시 재시도
- 재시도 요청 시도는 생성횟수를 차감하지 않기 때문에 가이드북 생성과 다른 엔드포인트로 둠
- 횟수 제한: 실패 후 최대 3회 재시도

#### 요청

**헤더**

- `X-Internal-Api-Key: {내부 인증키}`

**Body**: 없음

**Path Parameter :** generating_job_id

#### 응답

202 Accepted
```
{
  "message": "retry_accepted",
  "data": {
	  "job_id": "job_12345",
	  "status": "pending",
	  "retry_count": 1,
  }
}
```
404 존재하지 않는 가이드북
```
{
  "message": "guidebook_not_found",
  "data": null
}
```
409 실패한 가이드북만 재시도할 수 있음
```
{
  "message": "invalid_state",
  "data": null
}
```
409 재시도는 최대 3회까지 가능
```
{
  "message": "retry_limit_exceeded",
  "data": null
}
```
### 4) `POST` `/guidebooks/{guidebook_id}/regenerate`

- 가이드북 생성 후 수정 요청사항 반영하여 재생성

#### 요청

**헤더**

- `Content-Type: application/json`
- `X-Internal-Api-Key: {내부 인증키}`

**Path Parameter**


필드 | 타입 | 필수 | 설명
-- | -- | -- | --
id | string | o | 수정할 가이드북 ID (completed 상태여야 함)

Body

필드 | 타입 | 필수 | 설명
-- | -- | -- | --
title | string | x | 수정할 제목, 최대 15자
feedback | string | o | 수정 요청 내용, 최대 200자
```
{
  "title": "경주",
  "feedback": "취향과 안 맞아요 내 취향하고 맞지 않는 것 같아"
}
```
#### 응답

202 Accepted
```
{
  "message": "regenerate_accepted",
  "data": {
	  "job_id": "job_12345",
	  "status": "pending"
  }
}
```
400 feedback은 필수로 입력해야 합니다.
```
{
  "message": "missing_required_field",
  "data": null
}
```
404 존재하지 않는 가이드북입니다.
```
{
  "message": "guidebook_not_found",
  "data": null
}
```
409 완료된 가이드북만 수정할 수 있습니다.
```
{
  "message": "invalid_state",
  "data": null
}
```
422 생성 횟수를 모두 사용했습니다.
```
{
  "message": "quota_exceeded",
  "data": null
}
```
### 5) `POST` `/guidebooks/regions-recommendations`

- 가이드북 지역 추천

#### 요청

**헤더**

- `Content-Type: application/json`
- `X-Internal-Api-Key: {내부 인증키}`

**Body**

필드 | 타입 | 필수 | 설명
-- | -- | -- | --
preferences.large_category | string[] | o | 취향 대분류, 최소 1개
preferences.mid_category | object | o | 취향 중분류. 대분류명을 key로 하는 객체
preferences.travel_style | string[] | x | 여행 스타일
duration_days | integer | o | 여행 일수

```
{
  "preferences": {
    "large_category": ["String"],
    "mid_category": {"대분류명": ["String"]},
    "travel_style": ["String"]
  },
  "duration_days": Integer
}
```
#### 응답

200
```
{
  "message": "region_recommended",
  "data": {
	  "regions": [
	    {"name": "경주", "province": "경상북도", "city": "경주시", "recommend_reason": "..."},
		    ...],
	}
}
```
400 필수 항목이 누락되었습니다.
```
{
  "message": "missing_required_field",
  "data": null
}
```
400 대분류-중분류 매칭 오류
```
{
  "message": "invalid_preference_mapping",
  "data": null
}
```
### 6) `GET` `/health`
- 서버 상태 확인. 지금 이 서버가 정상 동작하는가?

#### 요청

없음

#### 응답

200
```
{
  "message" : "health_ok",
  "data" : null
}
```
503 Service Unavailable
(서버 과부하, 의존하는 외부 서비스(LLM,DB) 다운, 배포/재시작 중)
```
{
  "message" : "service_unavailable",
  "data" : null
}
```

## 3. 서비스 구조
### 3.1 AI 서버

AI서버는 서비스 전체에서 조건을 입력받아 가이드북을 생성하는 역할을 한다.

백엔드 서버와 분리하여 AI 추론이 필요한 부분만 넘겨받아 처리한 후 결과를 돌려주는 독립된 역할이다.

### 3.2 클라이언트, 백엔드, AI 서버 간 통신 구조

AI 서버는 클라이언트와 직접 통신하지 않고 모든 요청은 백엔드를 거쳐서 AI 서버에 도달한다.  
백엔드가 AI 서버 상태를 반복 조회(폴링)해 앱에 전달한다.

<img alt="image" src="https://github.com/user-attachments/assets/d633236a-1355-48bf-947b-c8d22352fc34" />

### 3.3 AI 서버 내부 구조

실제 장소 또는 행사 데이터는 외부 공공 API에서 가져온다.

<img alt="image" src="https://github.com/user-attachments/assets/1e4af38f-3f81-40ee-8e1f-e6fe5b02fb35" />



## 4. API 호출 예시 
### 1. `POST /guidebooks`

#### 성공 - 정상 생성

**요청**
```
curl -X POST http://127.0.0.1:8000/guidebooks \
  -H "Content-Type: application/json" \
  -d '{
    "region": {"province":"경상북도","city":"경주시"},
    "start_date":"26.10.10","end_date":"26.10.12",
    "companion":"couple","people_count":2,
    "preferences":{"large_category":["힐링"],"mid_category":{"힐링":["조용한 곳"]}}
  }'
```
**실제 응답 : HTTP 202**
```
{"message":"guidebook_accepted","data":{"job_id":"job_2cc2c9f9","status":"pending","remaining_quota":4}}
```
#### 실패 1 - 과거 날짜

**요청**: 위와 동일하되 `"start_date":"26.01.01","end_date":"26.01.02"`

**실제 응답 : HTTP 400**
```
{"message":"invalid_date_range","data":null}
```
#### 실패 2 - 이번 달 생성 횟수 소진

**요청**: 위와 동일한 형식(quota가 0인 상태에서 호출)

**실제 응답 : HTTP 422**
```
{"message":"quota_exceeded","data":null}
```
### 2. `GET /guidebooks/{job_id}`

#### 성공 - 완료 조회

**요청**
```
curl http://127.0.0.1:8000/guidebooks/job_2cc2c9f9
```
**실제 응답 : HTTP 200**
```
{
  "message": "guidebook_completed",
  "data": {
    "status": "completed",
    "summary": {"region": "경주시", "period": "26.10.10 - 26.10.12", "duration_label": "2명"},
    "days": [{"day": 1, "representative": "첨성대", "place_count": 1}],
    "itinerary": [{
      "day": 1, "date": "2026-10-12",
      "places": [{
        "order": 1, "time": "09:00", "content_id": "126508", "name": "첨성대", "category": "문화",
        "description": "동양에서 가장 오래된 천문대",
        "recommend_reason": "조용한 곳을 선호하셔서 이른 아침으로 배치했어요",
        "tip": "오전 9시 이전이면 한산해요", "duration_minutes": 60,
        "address": "경상북도 경주시 인왕동",
        "coordinates": {"lat": 35.8347, "lng": 129.219},
        "image_url": "https://example.com/126508.jpg",
        "source": "tourapi", "event_end_date": null
      }]
    }],
    "events": [{"event_id": "ev_221", "name": "신라문화제", "period": "26.10.12 - 26.10.14", "venue": "경주엑스포대공원"}],
    "guidebook_id": "gb_50ed1941",
    "job_id": "job_2cc2c9f9"
  }
}
```
#### 실패 1 - 존재하지 않는 job_id

**요청**
```
curl http://127.0.0.1:8000/guidebooks/job_존재안함
```
**실제 응답 : HTTP 404**
```
{"message":"guidebook_not_found","data":null}
```
#### 실패 2 - 파이프라인 실패 상태 조회 (참고: HTTP 자체는 200)

**요청**
```
curl http://127.0.0.1:8000/guidebooks/job_750ea871
```
**실제 응답 : HTTP 200**
```
{
  "message": "guidebook_failed",
  "data": {
    "job_id": "job_750ea871", "status": "failed",
    "steps": [
      {"key": "finding_places", "label": "취향에 맞는 장소 찾는 중", "state": "done"},
      {"key": "checking_events", "label": "기간 중 행사 확인하는 중", "state": "done"},
      {"key": "building_itinerary", "label": "일정 짜는 중", "state": "running"},
      {"key": "writing_reasons", "label": "추천 이유 쓰는 중", "state": "pending"}
    ],
    "error": {"type": "timeout", "message": "일정 생성 중 시간이 초과되었습니다."},
    "retry_count": 0
  }
}
```
### 3. `POST /guidebooks/{job_id}/retry`

#### 성공 - 정상 재시도

**요청**
```
curl -X POST http://127.0.0.1:8000/guidebooks/job_750ea871/retry
```
**실제 응답 : HTTP 202**
```
{"message":"retry_accepted","data":{"job_id":"job_750ea871","status":"pending","retry_count":1}}
```
#### 실패 1 - 재시도 한도(3회) 초과

**요청**: 같은 job_id로 4번째 재시도 호출

**실제 응답 : HTTP 409**
```
{"message":"retry_limit_exceeded","data":null}
```
#### 실패 2 - 완료된 job에 재시도 시도

**요청**: `completed` 상태인 job_id로 재시도 호출

**실제 응답 : HTTP 409**
```
{"message":"invalid_state","data":null}
```
### 4. `POST /guidebooks/{guidebook_id}/regenerate`

#### 성공 - 정상 재생성

**요청**
```
curl -X POST http://127.0.0.1:8000/guidebooks/gb_50ed1941/regenerate \
  -H "Content-Type: application/json" \
  -d '{"feedback":"취향과 안 맞아요"}'
```
**실제 응답 : HTTP 202**
```
{"message":"regenerate_accepted","data":{"job_id":"job_4eec2914","status":"pending"}}
```
#### 실패 1 - feedback 누락

**요청**
```
curl -X POST http://127.0.0.1:8000/guidebooks/gb_50ed1941/regenerate \
  -H "Content-Type: application/json" -d '{}'
```
**실제 응답 : HTTP 400**
```
{"message":"missing_required_field","data":null}
```
#### 실패 2 - 생성 횟수 소진 상태에서 재생성 시도

**실제 응답 : HTTP 422**
```
{"message":"quota_exceeded","data":null}
```
### 5. `POST /guidebooks/regions-recommendations`

#### 성공 - 정상 추천

**요청**
```
curl -X POST http://127.0.0.1:8000/guidebooks/regions-recommendations \
  -H "Content-Type: application/json" \
  -d '{
    "preferences":{"large_category":["힐링"],"mid_category":{"힐링":["조용한 곳"]}},
    "duration_days":3
  }'
```
**실제 응답 : HTTP 200**
```
{
  "message": "region_recommended",
  "data": {
    "regions": [
      {"name": "경주", "province": "경상북도", "city": "경주시", "recommend_reason": "힐링 취향에 잘 맞는 역사·문화 도시예요."},
      {"name": "안동", "province": "경상북도", "city": "안동시", "recommend_reason": "전통 마을이 잘 보존되어 있어요."},
      {"name": "강진", "province": "전라남도", "city": "강진군", "recommend_reason": "유적과 바다가 가까이 있어요."}
    ]
  }
}
```
#### 실패 1 - 필수값(preferences) 누락

**실제 응답 : HTTP 400**
```
{"message":"missing_required_field","data":null}
```
#### 실패 2 - 대분류-중분류 매핑 오류

**요청**: `large_category`에 "문화"가 있지만 `mid_category`엔 "힐링"만 존재

**실제 응답 : HTTP 400**
```
{"message":"invalid_preference_mapping","data":null}
```
### 6. `GET /health`

#### 성공 - 서버 정상

**요청**
```
curl http://127.0.0.1:8000/health
```
**실제 응답 : HTTP 200**
```
{"message":"health_ok","data":null}
```