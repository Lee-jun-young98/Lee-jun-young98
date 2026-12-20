## 이준영 · AI Engineer

실시간 영상 인식 서비스를 개발하고 AI 모델의 학습·배포를 자동화하는 플랫폼을 운영해 왔습니다.  
지금은 사용자 요청을 단계별로 나누고 실행 결과를 검증하는 LLM 에이전트를 만들고 있습니다.

[![포트폴리오](https://img.shields.io/badge/Portfolio-2055A5?style=for-the-badge)](https://lee-jun-young98.github.io/portfolio/) [![기술 블로그](https://img.shields.io/badge/Tech%20Blog-17675F?style=for-the-badge)](https://lee-jun-young98.github.io/)

### 핵심 역량

#### LLM · RAG · AI Agent

- LLM 기반 RAG 솔루션 2개 사용자 사이트 운영 및 문서 파싱·임베딩·검색·응답 파이프라인 개발
- 실사용자 로그 기반 프롬프트 개선 및 검색·리랭킹 최적화로 동시 사용자 15명 기준 **평균 TTFT 3초 달성**
- LangGraph·ReAct 기반 사용자 의도 분석, 작업 계획 수립, 도구 실행 및 근거 검증을 포함한 AI Agent 설계·구현

#### AI Platform · MLOps

- Kubernetes 기반 H200·L40S GPU 클러스터 운영 및 멀티 클라우드 AI 학습·서빙 인프라 구축
- Kubernetes 기반 LoRA 학습·평가·배포 자동화 및 vLLM 동적 어댑터 서빙 파이프라인 개발
- AI 서버 코드베이스 통합 및 배치 임베딩 최적화를 통한 **문서 적재 시간 56% 단축**

#### Computer Vision · Perception

- YOLO·OpenCV·FFmpeg 기반 실시간 객체 탐지 및 이벤트 판단 시스템 개발, **KISA 지능형 CCTV 본 시험 통과**
- 하수관로 결함 탐지 모델 개발·배포 및 1년간 실서비스 유지보수, 대표 6종 중 5종 F1 0.90 이상(범위 0.83~1.00)
- DINOv2·Milvus 기반 이미지 검색 및 TRELLIS·GLIP·SAM 기반 3D 복원·파트 분할 PoC 구현

#### Medical AI

- CNN·Vision Transformer 기반 욕창 6단계 분류 모델 개발 및 45가지 비교 실험, **적용 프로젝트 식약처 임상시험 통과**
- Med-SAM-Adapter 기반 전립선 초음파 영상 분할 모델 개발, 약 2%의 파라미터 튜닝으로 **mIoU 0.876 달성**
- 의료영상 데이터 정제·검수, 클래스 불균형 대응 및 Grad-CAM·Grad-CAM++ 기반 모델 판단 근거와 오분류 원인 분석

### 주요 기술

![Python](https://img.shields.io/badge/Python-37465B?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-37465B?style=flat-square&logo=pytorch&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-37465B?style=flat-square&logo=langgraph&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-37465B?style=flat-square&logo=fastapi&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-37465B?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-37465B?style=flat-square&logo=kubernetes&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-37465B?style=flat-square&logo=opencv&logoColor=white)

---

### 공부하고 있는 주제 · Physical AI & VLA

로봇이 여러 단계의 작업을 수행하다 실패했을 때, 어디서부터 다시 시작할지 판단하는 방법을 공부합니다.  
LIBERO와 BridgeData의 행동 표현을 변환하고, SmolVLA로 소규모 학습 실험을 진행하고 있습니다.

[VLA 논문 노트 읽기 →](https://lee-jun-young98.github.io/papers/vla/)
