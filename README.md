# ML4T MBA Lectures

**트레이딩을 위한 머신러닝 — 금융권 재직자(MBA) 15주 강의자료**

[Stefan Jansen, *Machine Learning for Trading*, 3rd Edition](https://github.com/stefan-jansen/machine-learning-for-trading) 을 **실무에 적용하는 데 도움이 되도록** 공개하는 강의 슬라이드입니다. 원저 27개 장을 15주 실습 중심 과정으로 재구성했습니다 — 본 강의 11주, 실전 케이스 스터디 3주, 종합·팀 프로젝트 발표 1주.

같은 책을 이론 중심으로 다루는 자매 저장소가 있습니다. 두 과정은 같은 워크플로와 용어를 공유하므로 서로 오가며 읽을 수 있습니다 — [과정 간 이동 가이드](#자매-과정--금융공학-대학원-16주)를 참고하세요.

- 📘 원저 저장소 — [stefan-jansen/machine-learning-for-trading](https://github.com/stefan-jansen/machine-learning-for-trading)
- 🌐 공식 보조자료 — [ml4trading.io](https://ml4trading.io)
- 🎓 자매 저장소 (이론 심화) — [ml4t-grad-lectures](https://github.com/keerhee/ml4t-grad-lectures) · 금융공학 대학원 16주
- 📄 이 저장소 — 슬라이드 17개 · 731쪽 · PDF

---

## 이 과정의 관점

> 비교우위(edge)는 모델이 아니라 프로세스에서 나온다.
> 재현 가능하고 감사 가능한 연구 절차가 성과의 지속성을 결정한다.

1주차에 세운 이 명제를 15주에 걸쳐 증거로 채웁니다. 워크플로 전체(데이터 → 연구 설계 → 모델 → 전략 → 프로덕션)를 순서대로 밟고, 마지막 4주는 아홉 개 시장에 같은 파이프라인을 적용하는 케이스 스터디와 팀 프로젝트로 마무리합니다.

대상은 금융권 재직자이고, 주 1회 이론 90분 + 실습 90분에 팀 프로젝트를 병행하는 구성입니다. 도구 설치와 라이브러리 사용법은 별도의 조교 세션 트랙(부록 참조)에서 다룹니다.

---

## 강의 슬라이드

### Part I · 기초 — 데이터에서 검증 규율까지 (W1–W4)

| | 주제 | 내용 | 원저 | 쪽 |
|---|---|---|---|---|
| [W01](slides/W01_process_is_edge.pdf) | 프로세스가 곧 비교우위 | 워크플로 지도 · 탐색-확증 경계 · 레짐 탐지 실습 | 1장 | 22 |
| [W02](slides/W02_financial_data.pdf) | 금융 데이터 | 데이터 분류 · 시점 정합 · 바 샘플링 · 합성 데이터(VAE·GAN·확산 모델) | 2–5장 | 49 |
| [W03](slides/W03_research_design.pdf) | 연구 설계와 학습 과제 | 전략 명세 · 워크포워드 검증 · 라벨 설계 · 신호 심사 | 6–7장 | 48 |
| [W04](slides/W04_features.pdf) | 피처 엔지니어링 | 가격 파생 피처 · 모델 산출 피처 · 텍스트 피처 · 누출 차단 | 8–10장 | 49 |

### Part II · 모델 개발 (W5–W6)

| | 주제 | 내용 | 원저 | 쪽 |
|---|---|---|---|---|
| [W05](slides/W05_models_1.pdf) | 모델 개발 I | 정규화 선형 베이스라인 · GBM · 튜닝·해석·불확실성 | 11–12장 | 63 |
| [W06](slides/W06_models_2.pdf) | 모델 개발 II | 딥러닝 시계열 · 잠재팩터 · Double ML — 복잡성을 기각하는 기준 | 13–15장 | 50 |

### Part III · 전략과 운영 (W7–W10)

| | 주제 | 내용 | 원저 | 쪽 |
|---|---|---|---|---|
| [W07](slides/W07_strategy_1.pdf) | 전략 구현 I | 백테스트 프로토콜 · 포트폴리오 구성 · 거래비용 | 16–18장 | 20 |
| [W08](slides/W08_strategy_2.pdf) | 전략 구현 II | 리스크 오버레이 · 킬 스위치 · 전략 종합 | 19–20장 | 19 |
| [W09](slides/W09_advanced_ai.pdf) | 고급 AI | 강화학습 · RAG · 지식 그래프 · 에이전트 | 21–24장 | 49 |
| [W10](slides/W10_production.pdf) | 프로덕션 | 백테스트-실거래 통합 · 드리프트 탐지 · 서킷 브레이커 | 25–26장 | 50 |

### Part IV · 종합과 케이스 (W11–W15)

| | 주제 | 내용 | 원저 | 쪽 |
|---|---|---|---|---|
| [W11](slides/W11_systematic_edge.pdf) | 시스템의 비교우위 | 10주치 증거 종합 · 퀀트 커리어 · 팀 프로젝트 킥오프 | 27장 | 29 |
| [W12](slides/W12_case_studies_1.pdf) | 케이스 I — 크로스에셋과 고빈도 | ETF · 크립토 펀딩 · NASDAQ-100 미시구조 | 케이스 | 49 |
| [W13](slides/W13_case_studies_2.pdf) | 케이스 II — 주식 횡단면과 통화 | 주식+옵션 · 기업 특성 · FX 페어 | 케이스 | 42 |
| [W14](slides/W14_case_studies_3.pdf) | 케이스 III — 선물·옵션·광역 패널 | CME 선물 · S&P500 옵션 · 미국 주식 패널 | 케이스 | 58 |
| [W15](slides/W15_synthesis.pdf) | 종합 — 프로세스가 곧 비교우위 | 아홉 실험의 교훈 · 조직 정착 · 팀 발표 | 종합 | 49 |

### 부록

| | 주제 | 내용 | 쪽 |
|---|---|---|---|
| [A1](slides/appendix/DATA_catalog.pdf) | 실습 데이터셋 종합 | 31개 데이터셋 카탈로그 · 접근 등급 · 케이스 매핑 · 시점 정합 | 29 |
| [A2](slides/appendix/TA_sessions.pdf) | 조교 세션 — 환경과 여섯 라이브러리 | TA0 환경 설정 + TA1–TA5 ml4t 라이브러리 실습 트랙 | 56 |

---

## 자매 과정 — 금융공학 대학원 16주

같은 원저를 **이론 중심**으로 다루는 [ml4t-grad-lectures](https://github.com/keerhee/ml4t-grad-lectures) 가 있습니다. 두 과정의 관계는 다음과 같습니다.

| | 이 저장소 (재직자·MBA) | [대학원](https://github.com/keerhee/ml4t-grad-lectures) (MFE/MSFE) |
|---|---|---|
| 초점 | 실무 적용 — 워크플로를 직접 돌린다 | 이론적 근거 — 왜 이 절차여야 하는가 |
| 구성 | 15주 · 케이스 스터디 3주 + 팀 프로젝트 | 16주 · 재현 프로젝트 + 세미나 |
| 수업 | 이론 90분 + 실습 90분 | 강의 180분 + 랩·세미나 90분 |

**이렇게 오가면 됩니다**: 이 저장소의 슬라이드를 읽다가 "이 절차의 통계적 근거가 궁금하다"면 아래 표의 대학원 주차로 건너가고, 대학원 자료를 읽다가 "이걸 실제 시장에 적용하면 어떻게 되나"가 궁금하면 이쪽 케이스 스터디(W12–W14)로 돌아오세요.

| 재직자(MBA) 주차 | 대응하는 대학원 주차 |
|---|---|
| W01 프로세스·탐색-확증 경계 | [W00](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W00_Course_Introduction.pdf) 소개 · [W01](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W01_Process_and_Data_Snooping.pdf) 데이터 스누핑 |
| W02 금융 데이터 | [W02](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W02_Probabilistic_Structure.pdf) 확률 구조·분수차분 |
| W03 연구 설계·라벨·신호 심사 | [W03](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W03_Defining_the_Learning_Task.pdf) 라벨 설계 · [W04](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W04_Walk_Forward_CV_Theory.pdf) 워크포워드 CV · [W05](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W05_Multiple_Testing_Theory.pdf) 다중검정 |
| W04 피처 엔지니어링 | [W02](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W02_Probabilistic_Structure.pdf)·[W03](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W03_Defining_the_Learning_Task.pdf) (부분 대응) |
| W05 선형·GBM | [W06](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W06_Linear_Models_and_Robust_Inference.pdf) 강건 추론 · [W07](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W07_Theory_of_Boosting.pdf) 부스팅 이론 |
| W06 딥러닝·잠재팩터·인과 | [W08](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W08_Inductive_Bias_in_DL_TimeSeries.pdf) 귀납편향 · [W09](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W09_Latent_Factors_and_SDF.pdf) 잠재요인·SDF · [W10](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W10_Causal_Inference.pdf) 인과추론 |
| W07 백테스트·포트폴리오·비용 | [W11](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W11_From_Prediction_to_Position.pdf) 예측→포지션 · [W12](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W12_Transaction_Costs_and_Execution.pdf) 거래비용·실행 |
| W08 리스크·전략 종합 | [W13](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W13_Risk_and_Stopping_Rules.pdf) 리스크·정지 규칙 |
| W09 고급 AI | [W14](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W14_Execution_RL_and_Hedging.pdf) RL 실행·헤징 (RAG·KG·에이전트는 이 과정 고유) |
| W10 프로덕션 | 대응 주차 없음 (이 과정 고유) |
| W11 시스템의 비교우위 | [W01](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W01_Process_and_Data_Snooping.pdf) · [W15–16](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W15_W16_Seminar_Operations.pdf) |
| W12–W14 케이스 스터디 | 대응 주차 없음 — 대학원은 재현 프로젝트로 대체 |
| W15 종합·팀 발표 | [W15–16](https://github.com/keerhee/ml4t-grad-lectures/blob/main/slides/W15_W16_Seminar_Operations.pdf) 재현 세미나 |

두 과정은 용어를 공유합니다 — 미래정보 누출(look-ahead bias), 퍼징 CV, 수용규모(capacity), 기본법칙(IR ≈ IC·√BR) 등 같은 표기를 쓰므로 어느 쪽에서 읽기 시작해도 이어집니다.

---

## 원저와 함께 읽기

모든 실습은 원저 저장소의 데이터와 코드 위에서 돌아갑니다.

```bash
git clone https://github.com/stefan-jansen/machine-learning-for-trading
cd machine-learning-for-trading
cp .env.example .env
docker compose pull ml4t          # 또는  uv sync
uv run python data/download_all.py --free-only
```

무엇이 무료이고 어느 케이스에 무엇이 필요한지는 [실습 데이터셋 종합](slides/appendix/DATA_catalog.pdf) 에, 환경 설정과 여섯 라이브러리는 [조교 세션 자료](slides/appendix/TA_sessions.pdf) 에 정리되어 있습니다.

---

## 저작권

강의 슬라이드는 이 저장소 작성자가 만든 것으로, **교육·학습 목적의 열람과 인용**을 위해 공개합니다. 강의·상업적 이용을 원하시면 먼저 문의해 주세요.

원저 *Machine Learning for Trading, 3rd Edition* 의 본문 내용은 © 2026 Stefan Jansen 이며, 원저 저장소의 코드는 MIT 라이선스입니다. 이 자료는 원저를 대체하지 않으며, 책과 함께 읽을 때를 전제로 만들었습니다.

---

<sub>슬라이드에 오류나 개선점을 발견하시면 Issue로 알려 주세요.</sub>
