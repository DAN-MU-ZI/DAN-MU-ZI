# 이재훈 | Software Engineer

서비스의 요구사항과 데이터 흐름을 구조로 정리하고, 검증 가능한 코드와 인프라로 구현합니다.
백엔드 시스템 개발을 중심으로 AI 모델 통합과 운영 자동화까지 폭넓게 다룹니다.

## Experience

### 올포랜드 공간융합연구소 인턴 (2026.09 ~ 2026.12 · 사내 비공개)
- 사내 AI 도구의 백엔드 구조 리팩토링 및 Git 연동 자동화 업무를 수행했습니다.
- 음성·공간정보 기반 AI 프로토타입 개발과 모델 품질 검증을 담당했습니다.

### 정보보호병 (2020.04 ~ 2021.10)
- 내부 네트워크 구축·운영, 보안 장비 관제, 로그 기반 장비 점검 및 사내 헬프데스크 운영을 수행했습니다.

## Selected Projects

### URL Shortener
`Java` `Spring Boot` `Redis` `MongoDB` `AWS` · [Repository](https://github.com/DAN-MU-ZI/url-shortener)
- DB 시퀀스 발급을 Snowflake ID 생성기로 교체하고 Redis 캐시·MongoDB 저장 구조와 커넥션 풀, JVM 옵션을 조정했습니다.
- AWS EC2 2대와 ALB 환경에서 k6·Grafana로 부하를 계측해 최종 **10,902 req/s, p95 65ms, 실패율 0%**를 확인했습니다.

### On-Wear (가상 시착·유사 상품 검색)
`Spring Boot` `MongoDB` `PyTorch` `Jenkins` `Docker` · [Repository](https://github.com/DAN-MU-ZI/On-Wear-Main)
- 서비스 기능 기획과 API 상태·데이터 흐름을 설계하고, 백엔드·AI 모델·배포 환경을 통합했습니다.
- FashionCLIP 이미지 검색과 Prewitt 특징을 추가한 IDM-VTON 파인튜닝을 연동했으며, Git Subtree·Jenkins·Docker Compose로 파트별 검증과 통합 배포 파이프라인을 구성했습니다.

### Alpacar & Hecto AI Challenge
`Python` `PyTorch` `Unity` `MLflow` `RunPod` · [Alpacar OBB](https://github.com/DAN-MU-ZI/Unity-Based-Synthetic-Dataset-for-Vehicle-OBB-Detection) · [Hecto-Challenge](https://github.com/DAN-MU-ZI/Hecto-Challenge)
- Unity Perception 합성 데이터 6만 장 생성부터 YOLO11s-OBB 학습, Jetson Orin Nano 추론 검증, GitLab Runner 배포 환경까지 구축했습니다.
- 차량 391종 분류 대회에서는 노이즈 데이터 정제와 RunPod·MLflow 실험 관리 체계를 구성해 748팀 중 45위(Private LogLoss 0.12793)를 기록했습니다.

## Core Stack
- **Backend**: Java, Spring Boot, Python, FastAPI
- **Data & Infra**: MySQL, PostgreSQL, MongoDB, Redis, Docker, AWS EC2/ALB, Jenkins
- **AI & ML**: PyTorch, LangChain, MLflow

## Certifications
- 2026.04 AICE Associate
- 2025.07 빅데이터분석기사 (한국데이터산업진흥원)
- 2023.11 정보처리기사 (한국산업인력공단)
- 2019.03 컴퓨터활용능력 1급 (대한상공회의소)

## Competitions

| 기간 | 대회명 | 주관 | 성과 |
| --- | --- | --- | --- |
| 2025.05 ~ 2025.06 | 2025 상반기 헥토 채용 AI 경진대회 | 헥토(Hecto) | 45위 / 748팀 |
| 2025.04 ~ 2025.05 | 2025 SSAFY AI 챌린지 포트홀 탐지 경진대회 | SSAFY | 종합 2위 (Private 1위) / 247팀 |
| 2024.07 ~ 2024.08 | 제품 이상 여부 판별 프로젝트 해커톤 | LG Aimers | 9위 |
| 2023.01 ~ 2023.02 | 스마트 공장 제품 품질 상태 분류 해커톤 | LG Aimers | 4위 / 33팀 |
| 2022.11 ~ 2022.12 | 건설기계 오일 상태 분류 AI 경진대회 | 현대제뉴인 | 27위 / 517팀 |

---
학력, 어학 및 상세 트러블슈팅은 [Notion 포트폴리오](https://www.notion.so/1b302cfa10038074b873e21e77c249df)와 [Velog 기술블로그](https://velog.io/@com_fragment/posts)에 정리해 두었습니다.
