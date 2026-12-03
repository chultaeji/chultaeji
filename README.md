# 안녕하세요, 이영호입니다 👋

경희대학교 컴퓨터공학과 4학년이고 2027년 8월 졸업 예정입니다.
로봇이 카메라와 LiDAR로 주변을 인식하는 **로봇 비전·Physical AI**에 관심이 있습니다. 영상에서 물체의 위치, 거리, 형태를 파악하는 문제를 공부하고 있습니다. 로봇이 실제 환경에서 움직이고 물체를 다루는 데 필요한 정보입니다.

📫 dldudgh329@khu.ac.kr

## 🔭 관심 분야

- **로봇 비전·Physical AI** (주) — 카메라·LiDAR 기반 인식으로 실제 환경에서 움직이는 로봇
- **2D/3D 영상 처리** — 3D 객체 검출과 자동 라벨링, Vision Transformer의 attention 분석
- **모델 경량화·추론 최적화** — 비전 파이프라인에서 중복되는 연산 줄이기

## 📄 논문

**DeiT의 Attention Sink 완화를 위한 게이트 기반 Self-Attention 구조**
KCC 2026 · 포스터 발표 · 제2저자 (3명 중)
- LLM에서 제안된 gated attention(SDPA 출력 뒤 sigmoid gate)을 DeiT-Small의 12개 레이어 전체에 적용하고 attention sink가 줄어드는지 분석했습니다.
- Tiny ImageNet 미세조정 정확도는 baseline과 비슷한 수준을 유지했습니다(0.807 vs. 0.821). 12번째 레이어 attention map에서는 배경 sink가 줄고 attention이 객체 쪽으로 모이는 경향이 나타났습니다.
- 게이트 모듈 구현(PyTorch), 학습·비교 실험(MLflow), 논문 작성을 맡았습니다.
- 코드: [gated-vit-attention](https://github.com/chultaeji/gated-vit-attention)

## 🚀 프로젝트

### [DriveScene2Label](https://github.com/chultaeji/DriveScene2Label) — nuScenes 주행 씬 3D 자동 라벨링 웹 서비스
`캡스톤디자인` · 조장 (4인 팀) · 2026.09–2026.12

공개 VESPA 파이프라인은 카메라 6대와 LiDAR 데이터에서 Grounding DINO → SAM → LiDAR 투영으로 3D 박스를 만듭니다. 이 파이프라인을 서빙하고 웹에서 결과를 검토·수정하는 서비스입니다. 조장으로서 역할을 나누고 팀원들의 모듈을 통합했습니다.
- **임베딩·검색** — CLIP ViT-L/14 이미지 임베딩(pgvector) 인덱싱과 자연어 씬 검색 API를 구현했습니다. 64장씩 배치로 묶어 2,424장을 인덱싱할 때 AI 서버 호출을 2,424회에서 38회로 줄였습니다. 결과는 한 장씩 처리할 때와 cosine 0.99999 이상 일치합니다.
- **VESPA 연구** — 2D 검출 → 분할 → LiDAR 투영 → 박스 맞춤 단계별로 오차가 어디서 생기는지 분석했습니다. 카메라 2대 구성, LiDAR 대신 UniDepth V2 깊이를 쓰는 구성으로 씬 단위 비교 실험도 했습니다.
- **VESPA 후처리** — barrier·traffic cone 클래스를 추가하고 박스를 맞추기 전에 가려진 점과 물체 뒤쪽 점을 걸러내는 가림 필터를 구현했습니다. mini 10개 씬에서 8클래스 박스가 7,740개에서 9,128개로 늘었습니다.
- **데이터 가공** — 사용자 센서 폴더(카메라·LiDAR·rig.json)를 nuScenes 형식으로 바꾸는 변환기를 만들었습니다. 2Hz 키프레임 선택, 시간 동기화, KISS-ICP/DROID-SLAM 기반 ego pose가 포함됩니다. scene-0061 왕복 변환으로 검증했습니다.

### 팀잇(teamit) — 팀 프로젝트 진행 관리 웹 서비스
`소프트웨어공학` · 조장, 전체 구현 전담 · 2026.09–2026.12

- 팀 설계(유즈케이스·UML·ERD)를 바탕으로 화면, 서버, DB, 테스트를 직접 구현했습니다. 커밋 49개 중 48개가 제 커밋입니다.
- 팀 생성·초대, 공용 업무 보드, 회의 일정 투표, 회의록과 업무 연결, 진행 위험 알림·업무 인계, 팀원별 기여 리포트, Claude API 기반 AI 초안 생성 기능이 있습니다.
- 화면·서비스·규칙·인프라 계층을 나누고 외부 AI와 저장소는 어댑터로 분리했습니다. Vitest로 단위 테스트를, Playwright로 E2E 테스트를 작성했습니다.
- Next.js · TypeScript · Supabase · Tailwind CSS

### [gated-vit-attention](https://github.com/chultaeji/gated-vit-attention) — Vision Transformer attention sink 분석
`독립심화학습` · 2026.03–2026.06

- 위 KCC 2026 논문의 실험 코드입니다. DINOv3로 초기 실험을 진행했습니다.
- 레이어·헤드별 CLS→patch attention map과 gate heatmap을 뽑아 시각화하는 도구를 작성했습니다.

### [Refine AI](https://github.com/chultaeji/Refine-AI) — 프롬프트 작성 보조 웹 서비스
`디자인적사고` · 기획·발표, 기록·통계 기능 · 2025.12

- 짧은 요청을 분야(코딩·이미지·데이터 분석 등)와 문체에 맞춰 GPT-4o로 다듬고 빠진 맥락과 출력 형식을 알려 주는 서비스입니다.
- 원문과 개선문을 나란히 보는 기록 화면과 분야별 사용 통계 API를 만들었습니다.

## 🛠 기술 스택

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**ML / Vision**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)

모델: DeiT/ViT · Grounding DINO · SAM · CLIP · UniDepth

**Backend / Infra**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Spring](https://img.shields.io/badge/Spring-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**Hardware**
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)# 안녕하세요, 이영호입니다 👋

경희대학교 컴퓨터공학과 4학년이고 2027년 8월 졸업 예정입니다.
로봇이 카메라와 LiDAR로 주변을 인식하는 **로봇 비전·Physical AI**에 관심이 있습니다. 영상에서 물체의 위치, 거리, 형태를 파악하는 문제를 공부하고 있습니다. 로봇이 실제 환경에서 움직이고 물체를 다루는 데 필요한 정보입니다.

📫 dldudgh329@khu.ac.kr

## 🔭 관심 분야

- **로봇 비전·Physical AI** (주) — 카메라·LiDAR 기반 인식으로 실제 환경에서 움직이는 로봇
- **2D/3D 영상 처리** — 3D 객체 검출과 자동 라벨링, Vision Transformer의 attention 분석
- **모델 경량화·추론 최적화** — 비전 파이프라인에서 중복되는 연산 줄이기

## 📄 논문

**DeiT의 Attention Sink 완화를 위한 게이트 기반 Self-Attention 구조**
KCC 2026 · 포스터 발표 · 제2저자 (3명 중)
- LLM에서 제안된 gated attention(SDPA 출력 뒤 sigmoid gate)을 DeiT-Small의 12개 레이어 전체에 적용하고 attention sink가 줄어드는지 분석했습니다.
- Tiny ImageNet 미세조정 정확도는 baseline과 비슷한 수준을 유지했습니다(0.807 vs. 0.821). 12번째 레이어 attention map에서는 배경 sink가 줄고 attention이 객체 쪽으로 모이는 경향이 나타났습니다.
- 게이트 모듈 구현(PyTorch), 학습·비교 실험(MLflow), 논문 작성을 맡았습니다.
- 코드: [gated-vit-attention](https://github.com/chultaeji/gated-vit-attention)

## 🚀 프로젝트

### [DriveScene2Label](https://github.com/chultaeji/DriveScene2Label) — nuScenes 주행 씬 3D 자동 라벨링 웹 서비스
`캡스톤디자인` · 조장 (4인 팀) · 2026.09–2026.12

공개 VESPA 파이프라인은 카메라 6대와 LiDAR 데이터에서 Grounding DINO → SAM → LiDAR 투영으로 3D 박스를 만듭니다. 이 파이프라인을 서빙하고 웹에서 결과를 검토·수정하는 서비스입니다. 조장으로서 역할을 나누고 팀원들의 모듈을 통합했습니다.
- **임베딩·검색** — CLIP ViT-L/14 이미지 임베딩(pgvector) 인덱싱과 자연어 씬 검색 API를 구현했습니다. 64장씩 배치로 묶어 2,424장을 인덱싱할 때 AI 서버 호출을 2,424회에서 38회로 줄였습니다. 결과는 한 장씩 처리할 때와 cosine 0.99999 이상 일치합니다.
- **VESPA 연구** — 2D 검출 → 분할 → LiDAR 투영 → 박스 맞춤 단계별로 오차가 어디서 생기는지 분석했습니다. 카메라 2대 구성, LiDAR 대신 UniDepth V2 깊이를 쓰는 구성으로 씬 단위 비교 실험도 했습니다.
- **VESPA 후처리** — barrier·traffic cone 클래스를 추가하고 박스를 맞추기 전에 가려진 점과 물체 뒤쪽 점을 걸러내는 가림 필터를 구현했습니다. mini 10개 씬에서 8클래스 박스가 7,740개에서 9,128개로 늘었습니다.
- **데이터 가공** — 사용자 센서 폴더(카메라·LiDAR·rig.json)를 nuScenes 형식으로 바꾸는 변환기를 만들었습니다. 2Hz 키프레임 선택, 시간 동기화, KISS-ICP/DROID-SLAM 기반 ego pose가 포함됩니다. scene-0061 왕복 변환으로 검증했습니다.

### 팀잇(teamit) — 팀 프로젝트 진행 관리 웹 서비스
`소프트웨어공학` · 조장, 전체 구현 전담 · 2026.09–2026.12

- 팀 설계(유즈케이스·UML·ERD)를 바탕으로 화면, 서버, DB, 테스트를 직접 구현했습니다. 커밋 49개 중 48개가 제 커밋입니다.
- 팀 생성·초대, 공용 업무 보드, 회의 일정 투표, 회의록과 업무 연결, 진행 위험 알림·업무 인계, 팀원별 기여 리포트, Claude API 기반 AI 초안 생성 기능이 있습니다.
- 화면·서비스·규칙·인프라 계층을 나누고 외부 AI와 저장소는 어댑터로 분리했습니다. Vitest로 단위 테스트를, Playwright로 E2E 테스트를 작성했습니다.
- Next.js · TypeScript · Supabase · Tailwind CSS

### [gated-vit-attention](https://github.com/chultaeji/gated-vit-attention) — Vision Transformer attention sink 분석
`독립심화학습` · 2026.03–2026.06

- 위 KCC 2026 논문의 실험 코드입니다. DINOv3로 초기 실험을 진행했습니다.
- 레이어·헤드별 CLS→patch attention map과 gate heatmap을 뽑아 시각화하는 도구를 작성했습니다.

### [Refine AI](https://github.com/chultaeji/Refine-AI) — 프롬프트 작성 보조 웹 서비스
`디자인적사고` · 기획·발표, 기록·통계 기능 · 2025.12

- 짧은 요청을 분야(코딩·이미지·데이터 분석 등)와 문체에 맞춰 GPT-4o로 다듬고 빠진 맥락과 출력 형식을 알려 주는 서비스입니다.
- 원문과 개선문을 나란히 보는 기록 화면과 분야별 사용 통계 API를 만들었습니다.

## 🛠 기술 스택

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**ML / Vision**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)

모델: DeiT/ViT · Grounding DINO · SAM · CLIP · UniDepth

**Backend / Infra**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Spring](https://img.shields.io/badge/Spring-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**Hardware**
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
