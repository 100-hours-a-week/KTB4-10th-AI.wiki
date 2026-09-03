## 목차
> - [1. 엔드포인트 목록](#1-엔드포인트-목록)
> - [2. API 명세서](#2-API-명세서)
> - [3. 서비스 구조](#3-서비스-구조)
> - [4. API 호출 예시 ](#4-API-호출-예시)

## 1. 엔드포인트 목록

Request Method | URL | 기능 설명
-- | -- | --
POST | /guidebook/generate | 가이드북 생성 요청
GET | /guidebook/{job_id} | 가이드북 상태 조회
POST | /guidebook/{job_id}/retry | 가이드북 생성 실패시 재시도
POST | /guidebook/{guidebook_id}/regenerate | 가이드북 재생성
POST | /region/recommend | 가이드북 지역 추천
GET | /health | 서버 상태 확인

## 2. API 명세서

### 1) `POST` `/guidebook/generate`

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
400 선택한 대분류에 해당하는 중분류가 없습니다.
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
### 2) `GET` `/guidebook/{id}`
- 가이드북 생성 상태 조회 (생성중, 완료, 실패)
#### 요청

헤더

- `X-Internal-Api-Key: {내부 인증키}`

**Body**: 없음

Path Parameter : generating_job_id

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
  "content_html": "<article class=\"guidebook\">…</article>",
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
### 3) `POST` `/guidebook/{job_id}/retry`
- 가이드북 생성 실패시 재시도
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
### 4) `POST` `/guidebook/{guidebook_id}/regenerate`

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
### 5) `POST` `/region/recommend`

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
400 선택한 대분류에 해당하는 중분류가 없습니다.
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
### AI 서버

AI서버는 서비스 전체에서 조건을 입력받아 가이드북을 생성하는 역할을 한다.

백엔드 서버와 분리하여 AI 추론이 필요한 부분만 넘겨받아 처리한 후 결과를 돌려주는 독립된 역할이다.

### 클라이언트, 백엔드, AI 서버 간 통신 구조

AI 서버는 클라이언트와 직접 통신하지 않고 모든 요청은 백엔드를 거쳐서 AI 서버에 도달한다.

상태 확인 또한 “클라이언트→백엔드”, “백엔드→AI서버” 두 겹의 폴링으로 이뤄진다.

<img width="1440" height="298" alt="diagram1" src="https://github.com/user-attachments/assets/156592a7-091e-4011-87fd-247da8e13619" />


### AI 서버 내부 구조

실제 장소 또는 행사 데이터는 외부 공공 API에서 가져온다.

<img width="1520" height="1120" alt="image" src="https://github.com/user-attachments/assets/1e4af38f-3f81-40ee-8e1f-e6fe5b02fb35" />



## 4. API 호출 예시 
