<!-- Forest & Growth | YOOHYUN -->
<div align="center">
  <img src="./assets/forest-banner.png" width="100%" alt="YOOHYUN — Growing through code"/>
  <h3>산업공학의 문제해결 역량을 소프트웨어 개발로 확장하는 개발자</h3>
  <p><sub>Industrial Engineering · Python · Data &amp; AI · Software Development</sub></p>
  <a href="mailto:yoohyun0830@gmail.com"><img src="https://img.shields.io/badge/Email-365746?style=flat-square&amp;logo=gmail&amp;logoColor=white" alt="Email"/></a>
</div>

## About Me

안녕하세요, 데이터와 소프트웨어를 활용해 현실의 문제를 해결하는 개발자 **허유현**입니다.

산업공학을 통해 시스템과 업무 프로세스를 이해하고, Python 기반 데이터 분석과 머신러닝을 활용한 문제 해결에 관심을 가지고 있습니다. 백엔드 개발 경험을 바탕으로 분석 결과를 실제 서비스와 업무 시스템으로 연결하는 역량을 키워가고 있습니다.

**Interests** · 데이터 분석 · 머신러닝 · 운영 최적화 · 소프트웨어 개발

## Tech Stack

| Category | Skills |
| :--- | :--- |
| **Data & AI** | <img src="./assets/skills/ai-data.svg" height="28" alt="Python, LightGBM, XGBoost, scikit-learn, Pandas"/> |
| **Backend** | <img src="./assets/skills/backend.svg" height="28" alt="Java, Spring Boot, FastAPI, JPA"/> |
| **Database** | <img src="./assets/skills/database.svg" height="28" alt="MySQL, PostgreSQL, SQL"/> |
| **Frontend** | <img src="./assets/skills/frontend.svg" height="28" alt="React, JavaScript, HTML, CSS"/> |
| **Infra & Tools** | <img src="./assets/skills/infra.svg" height="28" alt="Docker, Git, GitHub, Figma"/> |

## Projects

<table width="100%">
<tr>
<td width="20%" align="center" valign="middle"><img src="./assets/projects/fink.png" width="135" alt="Fink!"/></td>
<td valign="top">
<h3>Fink!</h3>
<b>은행 사내 통합 업무 시스템</b><br/>
<sub>2026.11.24 ~ 진행 중 · 정규 프로젝트 2</sub>
<p>금융기업의 사내 업무와 이상거래 탐지 및 대응을 연결하는 통합 업무 시스템</p>
<b>Role</b> · FDS 모델 개발 · DB 설계 · UX/UI 설계<br/>
<b>Tech</b> · <code>Python</code> <code>LightGBM</code> <code>XGBoost</code> <code>SQL</code> <code>Figma</code><br/>
<a href="https://github.com/hyeon9654/regular-project-2">Repository ↗</a>
</td>
</tr>
</table>

- **데이터 전처리:** 학습·검증 데이터의 중복과 데이터 누수 가능성을 점검하고 시간 기준으로 분리한 학습 데이터를 구성했습니다.
- **파생변수 설계:** 신규 수신처 여부 및 거래 이력 기반 변수를 설계해 거래 패턴을 분석했습니다.
- **모델 개발:** LightGBM 기반 이진분류 모델을 구현하고 XGBoost 등과 성능을 비교하는 실험을 진행하고 있습니다.
- **초기 개선 결과:** 신규 수신처 변수를 추가한 비교 실험에서 이상거래 탐지 건수를 **485건 → 588건**으로 개선했습니다.

<details>
<summary>초기 파생변수 비교 실험 결과</summary>

| Metric | 기존 | 개선 |
| :--- | ---: | ---: |
| 이상거래 탐지 | 485 | **588** |
| 미탐지 | 1,748 | **1,645** |
| 오경보 | 318 | 373 |
| Recall | 21.72% | **26.33%** |

동일한 초기 검증 비교 실험에 해당하며, 최종 모델의 성능은 아닙니다. 탐지율과 오경보 사이의 균형을 고려하여 추가 실험을 진행하고 있습니다.

</details>

---

<table width="100%">
<tr>
<td width="20%" align="center" valign="middle"><img src="./assets/projects/q-flow.png" width="135" alt="Q-FLOW"/></td>
<td valign="top">
<h3>Q-FLOW</h3>
<b>제조공정 모니터링 및 품질관리 시스템</b><br/>
<sub>2026.09.15 ~ 2026.10.15 · 정규 프로젝트 1 · 팀 4명</sub>
<p>실시간 제조공정 모니터링과 LOT별 생산 이력 및 품질관리를 지원하는 시스템</p>
<b>Role</b> · 공정관리 백엔드 · REST API · React 화면 통합<br/>
<b>Tech</b> · <code>Java</code> <code>Spring Boot</code> <code>JPA</code> <code>MySQL</code> <code>React</code><br/>
<a href="https://github.com/yoohyun0830-ship-it/Q_FLOW">Repository ↗</a> · <a href="https://github.com/ericj706/qflow_spring1">Backend ↗</a>
</td>
</tr>
</table>

- **공정 이력 관리:** 생산 배치, 공정 실행, 센서 기록을 구분해 LOT 단위로 생산 이력을 추적하도록 구현했습니다.
- **공정 재개 로직:** 이상 알람 조치 여부와 품질검사 결과를 서버에서 확인해 다음 공정으로 진행할 수 있는 조건을 검증했습니다.
- **API 및 화면 통합:** Entity와 DTO를 분리하고 React 공정관리 화면과 REST API를 연동했습니다.

**Core Code** · `Process_execution_Service.java`

---

<table width="100%">
<tr>
<td width="20%" align="center" valign="middle"><img src="./assets/projects/delivery-twin.png" width="135" alt="Delivery Twin"/></td>
<td valign="top">
<h3>Delivery Twin</h3>
<b>강화학습 기반 배달 운영 최적화 시스템</b><br/>
<sub>2025.09.12 ~ 2026.09.30 · 졸업작품</sub>
<p>주문·조리·배차·배송을 디지털 트윈으로 모델링하고 강화학습으로 운영 전략을 비교하는 의사결정 지원 시스템</p>
<b>Focus</b> · 시뮬레이션 · 강화학습 · 운영 전략 분석<br/>
<b>Tech</b> · <code>Python</code> <code>Q-Learning</code> <code>MDP</code> <code>Digital Twin</code><br/>
<a href="https://github.com/yoohyun0830-ship-it/digital_twin">Repository ↗</a>
</td>
</tr>
</table>

- **문제 정의:** 조리 완료 시점과 라이더 도착 시점의 불일치에서 발생하는 음식 및 라이더 대기시간의 상충 관계를 분석했습니다.
- **디지털 트윈:** 주문부터 배송까지의 운영 흐름을 시뮬레이션 환경으로 구현했습니다.
- **강화학습:** Q-Learning 기반으로 즉시 조리, 부분 조리, 배차 후 조리 전략을 비교하고 음식 대기시간, 라이더 대기시간, 주문 완료시간을 기준으로 성과를 평가했습니다.
- **수상:** ICT AWARD KOREA 2026 장려상 · 교내 졸업작품 경진대회 은상

## Awards & Achievements

| Year | Award | Result |
| :---: | :--- | :---: |
| 2026 | **ICT AWARD KOREA 2026**<br/><sub>디지털 트윈 및 강화학습 기반 배달 운영 최적화 시스템</sub> | <img src="./assets/awards/encouragement.svg" height="25" alt="장려상"/><br/><b>장려상</b> |
| 2026 | **교내 졸업작품 경진대회**<br/><sub>강화학습 기반 배달 운영 전략 분석 및 의사결정 지원 시스템</sub> | <img src="./assets/awards/silver.svg" height="25" alt="은상"/><br/><b>은상</b> |
| 2026 | **교내 게시판 구성 경진대회**<br/><sub>교육과정·진로·주요 성과를 전달하는 게시판 기획 및 정보 시각화</sub> | <img src="./assets/awards/gold.svg" height="25" alt="금상"/><br/><b>금상</b> |

## Learning & Growth

| Period | Activity |
| :--- | :--- |
| 2026.07 ~ 진행 중 | K-Digital Training · 웹 개발 및 AI·데이터 활용 실습 |
| 2026.11 | 정보처리기사 **필기 합격** |

**Currently Exploring** · Python 기반 머신러닝 모델링, 이상거래 탐지, 데이터 기반 의사결정 및 최적화

<br/>
<div align="center">
  <p><em>Small steps, steady growth.</em></p>
  <img src="./assets/forest-footer.png" width="100%" alt="Forest & Growth footer"/>
</div>
