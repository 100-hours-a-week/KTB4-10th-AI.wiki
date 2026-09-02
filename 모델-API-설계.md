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

## 3. 해당 API가 서비스 전체 구조에서 차지하는 역할과 연동 관계에 대한 설명

## 4. API 호출 예시와 예시 응답 