# Backend & AI

Java·Spring 기반 백엔드와 Python 기반 AI 모델을 학습하고 구현합니다.

백엔드에서는 부하 테스트와 데이터 정합성을, AI에서는 학습 데이터 구축과 객체 탐지를 주로 다룹니다.

## 주요 활동

### Backend Engineering Lab

[Repository](https://github.com/DAN-MU-ZI/study)

- [URL Shortener](https://github.com/DAN-MU-ZI/study/tree/main/03_system/01_url_shortener): Spring Boot, MongoDB, Redis 기반 서비스의 병목을 k6와 Grafana로 추적했습니다. ID 생성, DB 호출, 커넥션 풀과 실행 환경을 점검했으며 EC2 환경의 10분 부하 테스트에서 `10,902 req/s`, 실패율 `0%`를 측정했습니다.
- [Inventory Reservation](https://github.com/DAN-MU-ZI/study/tree/main/03_system/03_inventory_reservation): Redis와 MySQL 사이의 트랜잭션 경계에서 발생하는 오버셀·언더셀 조건을 분석하고 있습니다. 재고 단위 행 모델과 MySQL `FOR UPDATE SKIP LOCKED`로 락 대기와 동시 예약 처리 방식을 비교합니다.

### On-Wear · AI Service & Infrastructure

[Repository](https://github.com/DAN-MU-ZI/On-Wear-Main)

- Stable Diffusion 기반 가상 시착과 유사도 검색 서비스를 개발한 팀 프로젝트에서 AI와 인프라를 담당했습니다.
- 프런트엔드·백엔드·데이터 저장소를 Git Subtree로 통합하고, 서비스별 Jenkins 파이프라인과 Docker Compose 배포 환경을 구성했습니다.
- 빌드·테스트 결과를 Mattermost로 전달하고 환경 파일을 Jenkins Credentials로 주입해 협업 배포 흐름을 정리했습니다.

### Unity Vehicle OBB · Synthetic Data

[Repository](https://github.com/DAN-MU-ZI/Unity-Based-Synthetic-Dataset-for-Vehicle-OBB-Detection)

- 희소한 차량 OBB 데이터를 보완하기 위해 Unity 환경과 Perception 패키지로 각각 3만 장씩, 총 6만 장을 생성했습니다.
- 조도 랜덤화와 실제 차량 에셋을 적용해 시연 환경에서 발견한 오탐·미탐을 보완했습니다.
- YOLO11s-OBB 모델을 학습하고 실시간 차량 추적을 확인했습니다.

### Hecto AI Challenge · Experiment Management

[Repository](https://github.com/DAN-MU-ZI/Hecto-Challenge)

- 391개 차량 클래스를 분류하는 대회에서 팀장을 맡아 실험 전략과 학습 환경을 구성했습니다.
- 중복·노이즈 이미지 약 2,000장을 정제하고, MLflow와 RunPod로 실험 및 GPU 환경을 관리했습니다.
- Private LogLoss `0.12793`, 748팀 중 45위를 기록했습니다.

## 기술

- **Backend**: Java, Spring, FastAPI
- **Database**: MySQL, PostgreSQL, Redis
- **AI**: Python, PyTorch, ML/DL
- **Infrastructure**: Docker, Jenkins, AWS EC2, RunPod
- **Collaboration & Tools**: Git, Jira, Notion

## 교육

- 2025.01.07 ~ 진행중 : 삼성청년SW·AI아카데미
- 2018.03.02 ~ 2025.02.28 : 부산대학교
  - IT 응용공학과 학사 졸업
  - 학점 3.42 / 4.5
- 2023.04.10 ~ 2023.11.17 : 카카오 테크 캠퍼스 백엔드 트랙 이수

## 수상

- 2025.05.14 2025 SSAFY AI 챌린지 2등상 / 247팀
- 2023.08.27 카카오 테크 캠퍼스 아이디어톤 최우수상
- 2023.08.04 카카오 테크 캠퍼스 2단계 교육과정 최우수상

## 자격증 및 어학

- 2026.04.25 AICE Associate
- 2025.07.11 빅데이터분석기사 (한국데이터산업진흥원)
- 2024.03.17 TOEIC Speaking IM2 (120)
- 2023.11.15 정보처리기사 (한국산업인력공단)
- 2019.03.01 컴퓨터활용능력 1급 (대한상공회의소)

## 대회 및 공모전

| 기간 | 제목 | 주관 | 성과 |
| --- | --- | --- | --- |
| 2025.05 ~ 2025.06 | 2025 상반기 헥토 채용 AI 경진대회 | 헥토(Hecto) | 45위 / 748팀 |
| 2025.04 ~ 2025.05 | 2025 SSAFY AI 챌린지 포트홀 탐지 경진대회 | 삼성청년SW·AI아카데미(SSAFY) | 종합 2위, Private 1위 / 247팀 |
| 2024.07 ~ 2024.08 | 제품 이상 여부 판별 프로젝트 해커톤 | LG Aimers | 9위 |
| 2023.01 ~ 2023.02 | 스마트 공장 제품 품질 상태 분류 해커톤 | LG Aimers | 4위 / 33팀 |
| 2022.11 ~ 2022.12 | 건설기계 오일 상태 분류 AI 경진대회 | 현대제뉴인 | 27위 / 517팀 |

## 기타 활동

| 기간 | 제목 | 주요 내용 및 성과 |
| --- | --- | --- |
| 2022.09 ~ 2023.01 | FastSpeech2 TTS 연구 | 화자 음성 특징 분석, 다중 화자 합성, 파이프라인 구축 및 모델 벤치마크 |
| 2022.09 ~ 2023.01 | VOCA 연구 | TTS 생성 멜 스펙트로그램 변환 및 캐릭터 애니메이션 적용 |
| 2020.04 ~ 2021.10 | 정보보호병 복무 | 보안 관제 및 대응, L2 ~ L4 기반 네트워크 구축 및 관리 |
