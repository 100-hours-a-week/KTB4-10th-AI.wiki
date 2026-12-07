# KGB AI Wiki
## 서비스 소개
[KGB](https://kguidebook.site)(Korean-culture Guide Book)

[AI Repository](https://github.com/100-hours-a-week/KTB4-10th-AI)



<br />

## 목차
> - [설계 문서](#설계-문서)
> - [승인 여부](#승인-여부)
> - [개발 일정](#개발-일정)
> - [AI 팀](#ai-팀)
> - [기술 스택](#기술-스택)

## 설계 문서
> - [모델 API 설계](https://github.com/100-hours-a-week/KTB4-10th-AI/wiki/%EB%AA%A8%EB%8D%B8-API-%EC%84%A4%EA%B3%84)
> - [모델 추론 성능 최적화](https://github.com/100-hours-a-week/KTB4-10th-AI/wiki/%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)
> - [서비스 아키텍처 모듈화](https://github.com/100-hours-a-week/KTB4-10th-AI/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)
> - [멀티스텝 AI/파이프라인 구현 검토](https://github.com/100-hours-a-week/KTB4-10th-AI/wiki/%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8)
> - [데이터/컨텍스트 보강 설계](https://github.com/100-hours-a-week/KTB4-10th-AI/wiki/%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8-%EB%B3%B4%EA%B0%95-%EC%84%A4%EA%B3%84)
> - [표준화된 도구 통합 및 외부 API 활용](https://github.com/100-hours-a-week/KTB4-10th-AI/wiki/%ED%91%9C%EC%A4%80%ED%99%94%EB%90%9C-%EB%8F%84%EA%B5%AC-%ED%86%B5%ED%95%A9-%EB%B0%8F-%EC%99%B8%EB%B6%80-API-%ED%99%9C%EC%9A%A9)
> - [서비스 인프라 확장성과 모니터링 설계](https://github.com/100-hours-a-week/KTB4-10th-AI/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%95%EC%9E%A5%EC%84%B1%EA%B3%BC-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EA%B3%84)
> - [통합 설계 및 회고](https://github.com/100-hours-a-week/KTB4-10th-AI/wiki/%ED%86%B5%ED%95%A9-%EC%84%A4%EA%B3%84-%EB%B0%8F-%ED%9A%8C%EA%B3%A0)

<br />

## 승인 여부
| 단계 | 승인 여부 |
|:---:|:---:|
| [1단계](https://github.com/100-hours-a-week/KTB4-10th-AI/wiki/%EB%AA%A8%EB%8D%B8-API-%EC%84%A4%EA%B3%84) | O | 
| [2단계](https://github.com/100-hours-a-week/KTB4-10th-AI/wiki/%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94) | O |
| [3단계](https://github.com/100-hours-a-week/KTB4-10th-AI/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94) | O |
| [4단계](https://github.com/100-hours-a-week/KTB4-10th-AI/wiki/%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8) | O |
| [5단계](https://github.com/100-hours-a-week/KTB4-10th-AI/wiki/%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8-%EB%B3%B4%EA%B0%95-%EC%84%A4%EA%B3%84) | O | 
| [6단계](https://github.com/100-hours-a-week/KTB4-10th-AI/wiki/%ED%91%9C%EC%A4%80%ED%99%94%EB%90%9C-%EB%8F%84%EA%B5%AC-%ED%86%B5%ED%95%A9-%EB%B0%8F-%EC%99%B8%EB%B6%80-API-%ED%99%9C%EC%9A%A9) | O |
| [7단계](https://github.com/100-hours-a-week/KTB4-10th-AI/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%95%EC%9E%A5%EC%84%B1%EA%B3%BC-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EA%B3%84) | O |
| [8단계](https://github.com/100-hours-a-week/KTB4-10th-AI/wiki/%ED%86%B5%ED%95%A9-%EC%84%A4%EA%B3%84-%EB%B0%8F-%ED%9A%8C%EA%B3%A0) | O |

<br />

## 개발 일정
| 기간 | 주요 작업 | 기간 |
|---|---|---|
| 26/08/24 ~ 26/08/30 | 기획 | 1주 |
| 26/08/31 ~ 26/09/13 | 설계 | 2주 |
| 26/09/14 ~ 26/09/27 | MVP 개발 | 2주 |
| 26/09/28 ~ 26/10/04 | 1차 배포 및 출시 | 1주 |
| 26/10/05 ~ 26/10/18 | v2 개발 | 2주 |
| 26/10/19 ~ 26/10/25 | 2차 배포 | 1주 |
| 26/10/26 ~ 26/11/08 | v3 개발 | 2주 |
| 26/11/09 ~ 26/11/15 | 3차 배포 | 1주 |
| 26/11/16 ~ 26/11/17 | 문서 총 정리 및 최종 점검 | |

<br />

## AI 팀
| 이름 | 역할 | 주요 업무 |
|:---:|:---:|---|
|Sian|팀장|AI 파이프라인 설계 및 구현 & 평가|
|Orbit|팀원|자체 모델 엔진 학습 & 평가|

## 기술 스택
`Python` · `FastAPI` · `LangGraph` · `LangFuse` · `LLM API` · `vLLM` · `RunPod`