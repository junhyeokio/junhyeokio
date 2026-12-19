# 이준혁 · Junhyeok Lee

**군집제어와 네트워크**에 관심이 있습니다. 여러 로봇이 위치와 속도를 주고받을 때, 통신 지연이 대형 유지에 어떤 영향을 주는지 알아보고 싶습니다.

## [RoadSight](https://github.com/RDD-Team/RDD/tree/main/demo) · 후방 차량 경고 시스템

앞차가 주행 차로 안에서 낙하물을 발견하면 뒤차에 경고를 보내는 시스템입니다. 팀에서 **차로 판정, UDP 통신, MuJoCo 제동 시뮬레이션과 지연 측정**을 맡았습니다.

PC 두 대로 앞차와 뒤차를 구성했습니다. 뒤차는 경고를 받으면 시뮬레이션에서 제동을 시작하고, 화면을 갱신한 뒤 앞차에 확인 응답(ACK)을 보냅니다.

- 블랙박스 영상 4개를 각각 5회 재생했습니다. **20회 모두** 뒤차 화면에 경고가 표시됐고, 경고 71건에 대한 ACK를 모두 받았습니다.
- 경고를 발생시킨 프레임부터 화면 표시까지 추정 지연은 **중앙값 140.6 ms**, 최댓값 293.0 ms였습니다. 앞차의 처리 시간에 ACK 왕복 시간의 절반을 더해 추정했습니다.

[시연 영상](https://www.youtube.com/watch?v=eIPUehSyBl4) · [구현 PR](https://github.com/RDD-Team/RDD/pull/2) · [송신 코드](https://github.com/RDD-Team/RDD/blob/main/demo/rdd_live_demo_winfix.py) · [수신 코드](https://github.com/RDD-Team/RDD/blob/main/demo/rdd_mujoco_receiver.py) · [측정 데이터](https://github.com/RDD-Team/RDD/blob/main/demo/latency_2pc_ufld_20_trials.csv)

## 머신러닝 프로젝트

### [KuaiRand · 숏폼 영상 추천](https://github.com/junhyeokio/kuairand-recsys)

시청 이력에 영상 태그를 더하면 추천 순위가 좋아지는지 비교했습니다. 이웃 수를 750으로 고정해 7,737명을 평가했을 때 평균 NDCG@10은 **0.3334에서 0.3365로** 올랐습니다. 개인별로는 35.2%에서 순위 점수가 올랐고 34.7%에서는 낮아졌습니다.

[사용자별 변화와 신뢰구간](https://github.com/junhyeokio/kuairand-recsys/blob/main/results/analysis_k750/paired_bootstrap_results.csv)

### [NSL-KDD · 네트워크 침입 탐지](https://github.com/junhyeokio/nsl-kdd-intrusion-detection)

네트워크 트래픽을 정상과 공격으로 분류하는 팀 프로젝트입니다. 의사결정나무의 분할 기준과 깊이를 바꿔 12개 설정을 비교했습니다. 테스트 데이터에서 분할 기준이 엔트로피이고 최대 깊이가 3일 때 F1 점수가 **0.8485**로 가장 높았습니다. 이 데이터는 설정 선택에도 사용했습니다.

[설정별 실험 결과](https://github.com/junhyeokio/nsl-kdd-intrusion-detection/blob/main/outputs/decision_tree_experiment_results.csv) · [5겹 교차 검증](https://github.com/junhyeokio/nsl-kdd-intrusion-detection/blob/main/outputs/cross_validation_results.csv)
