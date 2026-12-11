### 임소연 | AI Developer

모델을 학습하고 성능을 검증해, 백엔드 서비스에 연동하는 AI 개발자입니다.
현재 퓨리오사 RNGD NPU 기반 LLM 서빙과, 쇼핑몰 1:1 문의 에이전트의 골든셋 기반 응답 품질 평가를 맡고 있습니다.

<br>

## Tech Stack

**LLM, Agent**<br>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/> <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white"/> <img src="https://img.shields.io/badge/LangSmith-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/> <img src="https://img.shields.io/badge/Furiosa_RNGD_NPU-333333?style=flat-square"/> <img src="https://img.shields.io/badge/Chroma-333333?style=flat-square"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>

**AI Modeling**<br>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/> <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/> <img src="https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white"/> <img src="https://img.shields.io/badge/Ultralytics_YOLO-111F68?style=flat-square&logo=ultralytics&logoColor=white"/>

**Backend, Data**<br>
<img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white"/> <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white"/> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/> <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white"/>

<br>

## Projects

### 쇼핑몰 운영 에이전트 (2026.11 ~ 진행 중)
B2B 몰 1:1 문의를 분류하고 FAQ 근거로 답변 초안을 만들어 Slack으로 보내는 에이전트. 로그베이스, 한컴이노스트림 PoC, 5인 팀 팀장
- LangGraph로 접수, 가명처리, 유형과 긴급도 판정, 하이브리드 검색(Chroma + BM25), 초안 생성, Slack 알림 흐름 구성
- 퓨리오사 RNGD NPU 2장에 LLM 서빙, NPU 오류 시 같은 입력으로 상용 API에서 초안 생성
- 골든셋(시험 문의 18건, 예외 문의, 말투 변형)으로 모델 8개를 채점. NPU는 gpt-oss 20B, API는 Claude Haiku 4.5가 1위
- 퓨리오사AI 에이전트 과정 최종성과공유회 장려상
- 평가 코드: [cs-agent-eval](https://github.com/lxxsxynnn/cs-agent-eval)

### RoadPush, 보도 장애물 탐지 모델 (2026.10)
사진으로 보도 통행 가능 여부를 판정하는 지자체용 관제 서비스에서 장애물 탐지 모델 담당. 2026 AI 라이프 솔루션 챌린지 본선 진출
- AI Hub 「인도보행 영상」 45,872장으로 YOLO11s 파인튜닝, 라벨 29종을 처리 유형 기준 4종(차량, 공사, 적치물, PM)으로 재정의
- 데이터를 늘렸는데 mAP50이 떨어진 원인을 클래스별 지표로 확인, 공사 클래스 4배 오버샘플링으로 mAP50 0.753 → 0.774
- 혼동 행렬에서 PM → 차량(0.21), 공사 → 적치물(0.17) 오분류를 찾아 다음 실험 조건에 반영
- [RoadPush_AI](https://github.com/KingHaKyung/RoadPush_AI)

### 논문 리뷰와 구현 실습
- Mask R-CNN: 팀원 식별 인스턴스 분할
- YOLO: PPE 미착용 경고 (mAP50 0.752)
- T5: 로또 번호 생성 실험
- CoT, ReAct, Reflexion: KTX 예매 예시로 LLM 추론 방식 비교

### Unicorn, AI 광고 생성 / 메타버스 좌담회 플랫폼 (2024.10 ~ 12)
백엔드 단독 개발. 메타버스아카데미 최우수상 (과학기술정보통신부)
- OpenFeign으로 광고 영상 생성 서버, 좌담회 분석 서버(API 8종) 연동
- 분 단위로 걸리는 영상 생성을 @Async로 분리해 광고 등록은 바로 응답, 실패 시 기본값으로 복구
- [be-repository](https://github.com/MTVS3-FINAL-Unicorn/be-repository)

### Trak, 타이어 상태 모니터링 앱 (2026.06 ~ 07)
주행 세션 도메인 백엔드. 신한 스퀘어브릿지 청년해커톤 개발 혁신상
- 클라이언트 UUID와 (차량, 시작 시각) 기준 멱등 처리로 재전송 시 중복 저장 방지
- Haversine 거리로 반경 200m 충격 이벤트를 묶어 반복 충격 구간 표시
- [데모](https://web-demo-trak.vercel.app)

<br>

## Certificates

정보처리기사, 리눅스마스터 2급, SQLD, SnowPro Associate
