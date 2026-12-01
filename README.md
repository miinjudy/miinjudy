# Minju Kang

## Introduction | 소개

덕성여자대학교 디지털소프트웨어공학부에서 **소프트웨어공학을 전공하고 수학을 복수전공**하고 있습니다. 서비스 설계와 API 개발, 팀 코드 통합 경험을 바탕으로 소프트웨어 개발 역량을 쌓고 있습니다.

관심 분야는 **Cloud Security, Backend Development, Software Engineering**입니다.

## Technical Skills | 기술 경험

나란히에서 다음 기술을 사용해 API를 개발하고 팀의 서비스 코드를 통합했습니다.

| 분야 | 기술 | 사용 경험 |
|---|---|---|
| Backend | Python, FastAPI,<br>Pydantic v2 | API·규칙 기반 상태 분석,<br>요청·응답 검증과 테스트 |
| Integration | JavaScript, Leaflet | API 응답 기반 화면, 팀 지도 코드 수정·통합 |
| Collaboration & Deployment | Git, GitHub, Render | 변경 이력 관리, 서비스 통합·배포 |

## Selected Projects | 주요 프로젝트

### 나란히 (NARANHI)

사용자의 이동 선호와 당일 상태를 반영하는 **개인 맞춤형 보행 경로 추천 웹 서비스**입니다.

5인 팀으로 개발했으며, **2026 디지털소프트웨어공학부 해커톤(DEV:ON) 대상**을 수상했습니다.

- **프로젝트 기간:** 2026.10.28–2026.11.07
- **실제 서비스 개발:** 2026.11.02–2026.11.07
- **개인 역할:** Service Design, Backend Development & Integration
- **주요 기술:** Python, FastAPI, Pydantic v2, JavaScript, Leaflet · NetworkX(팀 경로 엔진), Render

**핵심 성과 (Key Outcomes)**

<table align="center">
  <tr>
    <td width="340" align="center" valign="top">
      <sub>AWARD</sub>
      <h2>🏆 대상</h2>
      <sub>2026 DEV:ON · 팀 수상</sub>
    </td>
    <td width="340" align="center" valign="top">
      <sub>BACKEND</sub>
      <h2>3 APIs</h2>
      <sub>경로 추천 · 상태 분석 · 휴식 후보</sub>
    </td>
  </tr>
  <tr>
    <td width="340" align="center" valign="top">
      <sub>CONTRIBUTIONS</sub>
      <h2>8 Commits</h2>
      <sub><a href="projects/naranhi.md#git-evidence--대표-구현-근거">개인 기여 관련 대표 커밋</a></sub>
    </td>
    <td width="340" align="center" valign="top">
      <sub>TEAM TESTS</sub>
      <h2>65 · 59 · 18</h2>
      <sub>Python · JS · Playwright 통과 기록</sub>
    </td>
  </tr>
</table>

<p align="center">
  <a href="projects/naranhi.md">상세 기술서</a> · <a href="https://github.com/miinjudy/Hackathon-team8">공동 소스코드</a> · <a href="https://naranhi.onrender.com/profile.html">Live Demo</a><br>
  <sub><a href="projects/naranhi.md#technical-outcomes--주요-기술적-성과">핵심 성과</a> · <a href="projects/naranhi.md#contents--목차">목차</a> · <a href="projects/naranhi.md#shared-resources--공동-프로젝트-자료">데모 접속 확인 범위</a></sub>
</p>

<p align="center">
  <sub>커밋은 상세 기술서에서 선별한 개인 기여 근거이며, 테스트는 팀 전체 기록입니다.<br>
  Playwright 18건은 최종 UI 기대값 갱신 후 기존 검사 통과 결과입니다.<br>
  전체 기능 검증이나 개인 단독 테스트 작성 수를 뜻하지 않습니다. <a href="projects/naranhi.md#testing--validation--자동화-및-현장-검증">검증 범위·미해결 사항</a></sub>
</p>

**개인 기여 (My Contributions)**

- 평소 선호와 당일 상태를 분리하고, 규칙 기반 자연어 분석과 사용자 확인 흐름을 설계·개발했습니다.
- FastAPI·Pydantic API 계층, 검증·오류 처리와 경로 비교 설명을 개발하고 팀 경로 엔진을 연결했습니다.
- 프론트엔드·백엔드와 팀 지도 코드를 수정·통합해 경로선·쉼터 후보·GPS 현재 위치 표시를 연결했습니다.
- Render 배포, 기술 발표·시연·질의응답을 담당했습니다.

경로 엔진·그래프·전처리와 초기 프론트엔드는 팀 작업입니다. 담당 범위와 검증 결과는 상세 기술서에 정리했습니다.

<table align="center">
  <tr>
    <td width="220" align="center" valign="top"><p><sub>프로필 설정</sub></p><a href="assets/naranhi/screenshots/gate-dorm-profile.png"><img src="assets/naranhi/screenshots/gate-dorm-profile.png" alt="평소 이동 선호를 선택하는 나란히 프로필 설정 화면" width="180"></a></td>
    <td width="220" align="center" valign="top"><p><sub>경로 비교</sub></p><a href="assets/naranhi/screenshots/gate-dorm-results.png"><img src="assets/naranhi/screenshots/gate-dorm-results.png" alt="정문에서 기숙사까지의 추천 경로와 거리·계단 정보를 비교하는 화면" width="180"></a></td>
    <td width="220" align="center" valign="top"><p><sub>상세 지도</sub></p><a href="assets/naranhi/screenshots/gate-dorm-map-route-2.png"><img src="assets/naranhi/screenshots/gate-dorm-map-route-2.png" alt="OSM 지도에 선택 경로와 휴식 공간 후보를 표시한 화면" width="180"></a></td>
  </tr>
</table>

화면은 **5인 팀 공동 서비스의 결과물**이며 클릭하면 원본을 볼 수 있습니다.

**지도·경로 데이터:** © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)

[데이터 출처·이용 조건 및 전체 JSON 안내](https://github.com/miinjudy/Hackathon-team8/blob/ea69c5fce48ed984969b0c1dd00ac7492928ccf3/backend/DATA_NOTICE.md)

## Awards | 수상

- **덕성여자대학교 2026 디지털소프트웨어공학부 해커톤(DEV:ON) 대상**<br>
  수상 행사일 2026.11.07 · 나란히 5인 팀 프로젝트 수상 · [공식 상장 확인](assets/naranhi/award.png)
