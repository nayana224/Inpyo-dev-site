---
source_url: "http://arxiv.org/abs/2611.37948v1"
pdf_url: "https://arxiv.org/pdf/2611.37948.pdf"
image: "/images/research-feed/2026-12-01-2611_37948-fig1.png"
layout: feed_note
title: "2.4B 소형 VLA로 8B급 모델 능가: 카메라 공간 정렬과 정지 이미지 행동 학습(ImageAct)을 결합한 CogACT2"
date: 2026-12-01 07:00:55 +0900
channel: research-papers
channel_label: "Research Papers"
tags: ["Manipulation", "VLA / VLM"]
summary: "2026년 11월 27일 공개된 CogACT2는 복잡한 모듈을 덜어낸 2.4B 파라미터의 단순한 VLA 구조에, 이기종 로봇 데이터를 카메라 좌표계로 통일하고 정지 이미지에서 기하학 기반 행동 타깃을 추출하는 ImageAct 사전학습을 결합해 성능과 일반화 능력을 크게 끌어올렸습니다. 다만 제공된 도입부 자료 기준 정밀한 제어 주기(Hz)나 캘리브레이션 오차 민감도 등 세부 분석은 후속 본문 확인이 필요하며, 미학습(Unseen) 객체나 고난도 환경(RoboDojo 26.5%)에서는 여전히 개선 여지가 남아 있습니다."
---

요리를 배울 때 어떤 레시피는 '한 스푼', 어떤 레시피는 '30g', 또 다른 레시피는 '손대중'처럼 단위가 제각각이라면 요리 실력이 좀처럼 늘기 어렵습니다. 게다가 요리 동영상만 보려니 영상 수가 턱없이 부족할 수도 있죠. 최근 로봇 매니퓰레이션 분야의 VLA(Vision-Language-Action) 모델들도 이 문제를 해결하기 위해 온갖 보조 모듈과 복잡한 구조를 덧붙이며 몸집을 키워 왔습니다. 하지만 Microsoft Research Asia(MSRA)와 공동 연구진이 2026년 11월 27일 공개한 논문 **[CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation](http://arxiv.org/abs/2611.37948v1)**은 정반대의 질문을 던집니다. *"복잡한 장치를 다 빼고 아주 단순한 소형 모델에, 단위(좌표계)가 통일된 양질의 데이터와 정지 사진까지 활용한 대규모 학습을 시키면 어디까지 갈 수 있을까?"*

![CogACT2의 전체 구조와 2.4B 소형 모델 기반 벤치마크·실세계 로봇 성능 요약](/images/research-feed/2026-12-01-2611_37948-fig1.png)

위 전체 그림(Figure 1)은 CogACT2의 전략을 한눈에 보여줍니다. 상단 배너의 세 가지 키워드(**Simple VLA**, **2.4B Total Parameters**, **Open-Source Data Pretraining**)처럼, 연구진은 특정 벤치마크나 실제 평가 작업에 맞추지 않은 공개 데이터만으로 사전학습한 2.4B(24억) 파라미터의 가벼운 모델로 훨씬 거대한 4B~8B+ 모델들을 앞서는 결과를 보여줍니다.

## 블록 ① 핵심 컨셉

기존 VLA 연구의 병목은 크게 두 가지였습니다. 첫째, 서로 다른 로봇 팔과 그리퍼에서 모은 시연 데이터는 좌표계와 형태가 제각각이라 한데 섞어 학습하기 까다롭습니다. 둘째, 로봇이 직접 움직이며 녹화한 영상 데이터는 양이 한정적이라, 모델이 세상의 다양한 물체와 공간을 두루 익히기 어렵습니다. CogACT2는 구조 자체를 복잡하게 고치는 대신 **'데이터의 단위를 통일하고, 정지 사진마저 로봇 행동 교본으로 바꾼 뒤, 단순한 모델에 끝까지 학습시킨다'**는 직관적인 해법을 택했습니다.

![CogACT2의 데이터 통합 파이프라인(Curated robot demonstrations + ImageAct)과 단순 VLA 아키텍처 흐름](/images/research-feed/2026-12-01-2611_37948-fig1-block1.png)

위 확대 블록의 위에서 아래로 이어지는 화살표를 따라가 보면 핵심 메커니즘이 명확히 드러납니다.

- **입력 데이터 ① — 정렬된 로봇 시연 (`Curated robot demonstrations`)**: 먼저 250만 개(2.5M) 에피소드, 총 9,800시간(9.8K hours) 분량의 다양한 로봇 시연 데이터를 정제합니다. 이때 로봇 팔마다 다른 고유 좌표계 대신, 견고한 캘리브레이션(calibration)을 거쳐 모든 궤적을 **카메라 시점 공간(camera space)** 기준으로 정렬(`Curation + calibration → aligned trajectories`)합니다. 마치 여러 요리사의 손대중을 '카메라 화면 앞 몇 cm 이동'이라는 공통 자로 환산하는 셈입니다.
- **입력 데이터 ② — 정지 이미지에서 행동 뽑기 (`ImageAct: images → actions`)**: 로봇 영상만으로는 부족하므로, 2,400만 장(24M)의 정지 이미지와 7,800만 개(78M)의 객체 주석(annotation)을 활용합니다. **ImageAct**는 사진 속 장면의 3D 기하 정보(geometry)를 이용해 '이 물체를 집으려면(pick up), 표면을 누르려면(touch surface point), 밀려면(push), 회전하려면(rotate) 어디로 어떻게 움직여야 하는지' 가상의 **행동 타깃과 바운딩 박스 지도신호(action + box supervision)**를 만들어냅니다.
- **공통 타깃으로 합류 (`Shared camera-space action targets`)**: 그림 오른쪽의 두 화살표가 하나로 모이는 지점입니다. 실제 로봇 시연 데이터와 정지 이미지에서 만든 ImageAct 데이터가 모두 동일한 **카메라 공간 행동 타깃**으로 통합되어 모델의 학습 재료가 됩니다.
- **핵심 모델 및 출력 (`VLM + Action Transformer → Action chunk`)**: 모델 구조는 의도적으로 매우 단순합니다. `Images + text`가 **2.1B VLM**(Vision-Language Model)에 들어가면, VLM이 추출한 모든 시각-언어 토큰(`All VL tokens`)과 로봇의 현재 상태 및 노이즈가 섞인 행동(`State + noisy actions`)이 **300M Action Transformer**로 전달됩니다. Action Transformer는 플로우 매칭(flow matching) 방식으로 노이즈를 걷어내며 연속된 동작 묶음인 **액션 청크(Action chunk)**를 출력하고, 전체 모델은 처음부터 끝까지 하나로 묶어 종단간(End-to-end) 학습됩니다.

## 블록 ② 세부 구조 및 실험 결과

아무리 구조가 깔끔하고 학습 아이디어가 좋아도, 실제로 덩치 큰 최신 모델들과 붙었을 때 성능이 나와야 의미가 있습니다. 아래 확대 블록의 6개 차트와 하단 실세계 로봇 사진들은 2.4B 소형 모델이 시뮬레이션과 실제 하드웨어에서 거둔 성적을 보여줍니다.

![CogACT2의 5개 시뮬레이션 벤치마크 및 Real-World Bench 정량 비교와 3종 실세계 로봇 테스트](/images/research-feed/2026-12-01-2611_37948-fig1-block2.png)

먼저 5개의 산점도 그래프는 가로축이 모델 크기(Model size, B), 세로축이 성공률(Success rate, %)을 뜻합니다. CogACT2(주황색 점, `Ours`)는 가장 왼쪽(2.4B)에 위치하면서도 모든 그래프에서 최상단을 차지했습니다.

- **LIBERO-Plus (LIBERO direct transfer)**: **94.6%** 성공률로, 8B 후반대 크기인 `InternW0-Δ`를 포함한 모든 비교군(VLA 및 비디오 기반 WAM 모델)을 앞섰습니다.
- **RoboTwin 2.0 Clean→Rand (OOD)**: 깔끔한 환경에서 무작위 환경으로 넘어가는 분포 외(OOD) 일반화 평가에서 **74.0%**를 기록하며, `Qwen-RobotManip`이나 `InternW0-Δ`보다 높은 성능을 냈습니다.
- **RoboTwin 2.0 Clean+Rand**: **95.3%** 성공률로 최상위권을 기록했습니다.
- **RoboTwin-Instr (지시 추종)**: 언어 지시 이해가 중요한 과제에서도 **61.2%**를 달성해 `VLAct`, `LingBot-VA` 등을 앞질렀습니다.
- **RoboDojo**: 고난도 벤치마크인 RoboDojo에서도 **26.5%**로 비교 모델 중 가장 높은 수치를 기록했습니다.

오른쪽 아래 막대그래프(`Real-World Bench`)와 최하단 사진은 시뮬레이션을 넘어 **서로 다른 3종의 실제 로봇**에서 검증한 결과입니다.
- **양팔 매니퓰레이션(AGIBOT G1 / G2)**: 어지러운 책상 위 물건 집어 옮기기(Cluttered pick-pass-place, 본 물체/미학습 물체), 차 따르기(Pouring tea), 세탁기에서 빨래 꺼내기(Laundry unloading), 작업물 적재(Workpiece loading) 등 5개 실세계 과제 모두에서 CogACT2는 비교군인 `π0.5`와 `InternW0-Δ`를 큰 폭으로 앞섰습니다(특히 세탁물 꺼내기는 100%에 근접).
- **다지 로봇 손(WUJI-1 dexterous hand)**: 병뚜껑 돌려서 열기(Bottle-cap unscrewing)와 얇은 카드 집기(Playing-card pickup) 같은 섬세한 손 조작 과제까지 수행하며 크로스 임바디먼트(Cross-Embodiment) 범용성을 입증했습니다.

**검증 범위 및 한계(Caveat)**:
- **어려운 조건에서의 절대 성능 여지**: SOTA를 달성했음에도 `RoboDojo`는 **26.5%**, `RoboTwin-Instr`은 **61.2%** 수준이며, 실제 환경 막대그래프에서도 '어지러운 환경에서 처음 보는 물체 집어 옮기기(Unseen obj)'는 본 물체(Seen obj) 대비 성공률이 약 절반 수준으로 떨어집니다.
- **캘리브레이션 의존성과 미확인 세부 지표**: 본 방법론은 이기종 로봇의 행동을 카메라 공간으로 통일할 때 정밀한 캘리브레이션에 크게 의존합니다. 또한 본 포스트가 참고한 논문 초록 및 도입부 Figure 범위에서는 실제 로봇 구동 시 추론 지연 시간(latency)이나 제어 주파수(Hz), ImageAct 구성 요소별 세부 절제 실험(ablation) 수치까지는 확인되지 않았으므로 후속 본문 검증이 필요합니다.

## 내 로봇 시스템에 적용할 포인트

- **로봇 고유 좌표계 대신 '카메라 공간'으로 행동 타깃 통일하기**: 여러 기종의 로봇 팔이나 다양한 시연 데이터를 함께 학습시키려 한다면, 모델 아키텍처를 복잡하게 쪼개기 전에 카메라 캘리브레이션을 다듬어 액션을 공통 카메라 좌표계로 정렬하는 데이터 파이프라인부터 구축하는 것이 효과적입니다.
- **값비싼 로봇 궤적 외에 정지 이미지의 3D 기하 정보 활용하기**: 실세계 로봇 텔레오퍼레이션 데이터 수집에 병목이 걸려 있다면, `ImageAct`처럼 기존 정지 이미지와 객체 바운딩 박스/기하 정보를 활용해 '접촉·파지·이동'의 의사(pseudo) 행동 타깃을 생성하고 사전학습에 섞어 일반화 성능을 보강하는 전략을 검토할 만합니다.
- **경량 VLM + 플로우 매칭 Action Transformer 조합으로 효율 확보하기**: 온디바이스 제어와 학습 비용이 부담되는 환경에서는 무작정 7B~8B 이상 거대 모델로 키우기보다, 2B급 VLM의 전체 토큰을 300M급 플로우 매칭 Action Transformer에 직접 연결하는 단순한 End-to-End 구조에 양질의 사전학습 데이터를 투입하는 방향이 가성비가 높습니다.
