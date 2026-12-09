<div align="center">

# 🌿 YOOHYUN

**산업공학의 문제해결 역량을 소프트웨어 개발로 확장하는 개발자**

Industrial Engineering · Backend Development · Data & AI

[Email](mailto:yoohyun0830@gmail.com)

</div>

## About Me

안녕하세요! 업무 프로세스를 이해하고, 소프트웨어 개발과 데이터 분석을 통해 문제를 해결하는 개발자 허유현입니다.

산업공학에서 배운 문제해결 방법을 바탕으로 Java · Spring Boot 기반 백엔드 개발에 집중하고 있으며, MES · ERP 및 기업 업무 시스템 개발에 관심이 있습니다.

## Projects

<table>
  <tr>
    <td width="150" align="center" valign="middle">
      <img src="./assets/projects/fink.png" width="140" alt="Fink! 금융 업무 시스템 아이콘"/>
    </td>
    <td valign="top">
      <h3>Fink! · 은행 사내 통합 업무 시스템</h3>
      <sub>2026.11.24 ~ 진행 중 | 정규 프로젝트 2</sub>
      <p>금융기업의 사내 업무와 이상거래 탐지 및 대응을 통합하는 업무 시스템</p>
      <b>My Role</b> · UX/UI 설계, DB 설계, FDS 이상거래 탐지 모델 개발<br/>
      <b>Tech</b> · <code>Python</code> <code>LightGBM</code> <code>SQL</code> <code>Figma</code>
      <p><a href="https://github.com/hyeon9654/regular-project-2">Repository</a></p>
    </td>
  </tr>
  <tr>
    <td width="150" align="center" valign="middle">
      <img src="./assets/projects/q-flow.png" width="140" alt="Q-FLOW 제조공정 품질관리 아이콘"/>
    </td>
    <td valign="top">
      <h3>Q-FLOW · 제조공정 모니터링 및 품질관리 시스템</h3>
      <sub>2026.09.15 ~ 2026.10.15 | 정규 프로젝트 1 · 팀 4명</sub>
      <p>실시간 제조공정을 모니터링하고 LOT별 생산 이력과 품질을 관리하는 시스템</p>
      <b>My Role</b> · 공정관리 백엔드 개발, REST API 설계 및 구현, React 화면 통합<br/>
      <b>Tech</b> · <code>Java</code> <code>Spring Boot</code> <code>JPA</code> <code>MySQL</code> <code>React</code>
      <p><a href="https://github.com/yoohyun0830-ship-it/Q_FLOW">Repository</a> · <a href="https://github.com/ericj706/qflow_spring1">Backend</a></p>
    </td>
  </tr>
  <tr>
    <td width="150" align="center" valign="middle">
      <img src="./assets/projects/delivery-twin.png" width="140" alt="Delivery Twin 배달 운영 최적화 아이콘"/>
    </td>
    <td valign="top">
      <h3>Delivery Twin · 강화학습 기반 배달 운영 최적화</h3>
      <sub>2025.09.12 ~ 2026.09.30 | 졸업작품</sub>
      <p>주문·조리·배차·배송 과정을 디지털 트윈으로 모델링하고 강화학습을 활용해 배달 운영 효율을 분석하는 의사결정 지원 시스템</p>
      <b>Key Features</b> · 배달 운영 시뮬레이션, Q-Learning 기반 조리 전략 비교, 대기시간 분석 및 시각화<br/>
      <b>Tech</b> · <code>Python</code> <code>Q-Learning</code> <code>MDP</code> <code>Digital Twin</code>
      <p><a href="https://github.com/yoohyun0830-ship-it/digital_twin">Repository</a></p>
    </td>
  </tr>
</table>

## Tech Stack

| Area | Skills |
| :--- | :--- |
| **Backend** | ![Java](https://img.shields.io/badge/Java-527460?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-527460?style=flat-square&logo=springboot&logoColor=white) ![JPA](https://img.shields.io/badge/JPA-527460?style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-527460?style=flat-square&logo=fastapi&logoColor=white) |
| **Frontend** | `React` `JavaScript` `HTML` `CSS` |
| **Database** | `MySQL` `PostgreSQL` `SQL` |
| **AI & Data** | `Python` `LightGBM` `scikit-learn` `Pandas` |
| **Tools** | `Git` `GitHub` `Docker` `Figma` |

## Engineering Experience

프로젝트에서 경험한 기술적 문제와 해결 과정을 정리했습니다.

<details>
<summary><b>Fink! · 이상거래 탐지 모델 개발</b></summary>

<br/>

- **데이터 전처리:** 학습·검증 데이터 간 중복 및 데이터 누수 가능성 점검
- **파생변수 설계:** 신규 수신처 여부와 거래 이력을 활용한 이상거래 탐지 변수 설계
- **모델 개발:** LightGBM 기반 이진분류 모델 구현 및 성능 비교
- **성능 개선:** 신규 수신처 여부를 반영해 초기 비교 실험에서 이상거래 탐지 건수 485건 → 588건 개선

| Metric | 기존 모델 | 개선 모델 |
| :--- | ---: | ---: |
| 이상거래 탐지 | 485 | **588** |
| 미탐지 | 1,748 | **1,645** |
| 오경보 | 318 | 373 |
| Recall | 21.72% | **26.33%** |

초기 파생변수 비교 실험 결과이며, 탐지율 향상과 오경보 증가 간의 Trade-off를 고려해 추가 실험을 진행하고 있습니다.

</details>

<details>
<summary><b>Q-FLOW · 공정관리 백엔드 개발</b></summary>

<br/>

- **데이터 구조 설계:** 생산 배치, 공정 실행, 센서 기록을 구분해 공정별 이력 추적
- **업무 로직 구현:** 이상 알람 조치 상태와 품질검사 결과에 따른 공정 재개 조건 검증
- **API 설계:** Entity와 DTO를 분리해 데이터 관리 구조와 API 응답 구조 구분
- **화면 연동:** React 기반 공정관리 화면과 REST API 연동 및 프론트엔드 통합

**Core Code:** `Process_execution_Service.java`

</details>

<details>
<summary><b>Delivery Twin · 배달 운영 전략 분석</b></summary>

<br/>

- **문제 정의:** 조리 시작 시점에 따른 음식과 라이더 대기시간의 상충 관계 분석
- **모델링:** 주문부터 배송까지의 운영 과정을 시뮬레이션 환경으로 구현
- **강화학습:** Q-Learning 기반 즉시 조리, 부분 조리, 배차 후 조리 전략 비교
- **성과 분석:** 음식 대기시간, 라이더 대기시간, 주문 완료시간을 기반으로 운영 전략 평가

</details>

## Awards & Achievements

| Year | Award | Achievement |
| :---: | :--- | :--- |
| 2026 | **장려상** | ICT AWARD KOREA 2026 · 디지털 트윈 및 강화학습 기반 배달 운영 최적화 시스템 개발 |
| 2026 | **은상** | 교내 졸업작품 경진대회 · 강화학습 기반 배달 운영 전략 분석 및 의사결정 지원 시스템 |
| 2026 | **금상** | 교내 게시판 구성 경진대회 · 게시판 기획 및 정보 시각화 |

---

<div align="center">
  <sub>🌱 Small steps, steady growth.</sub>
</div>
