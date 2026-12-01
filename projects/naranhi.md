# 나란히 (NARANHI) | Minju Kang 개인 기술 포트폴리오

사용자의 이동 선호와 당일 상태를 반영하는 **개인 맞춤형 보행 경로 추천 웹 서비스**를 5명이 함께 개발했습니다.

저는 서비스 설계와 API 개발, 프론트엔드·백엔드 통합을 담당했습니다.

- **팀:** 경로당 · 기획·디자인 1명, 프론트엔드 2명, 백엔드 2명
- **기간:** 2026.10.28–2026.11.07 · 실제 서비스 개발 2026.11.02–2026.11.07
- **수상:** 덕성여자대학교 2026 디지털소프트웨어공학부 해커톤 (DEV:ON) 대상 · 2026.11.07
- **개인 역할:** Service Design, Backend Development & Integration — 서비스 설계 주도·백엔드 개발·서비스 통합
- **기여자:** Minju Kang · GitHub [miinjudy](https://github.com/miinjudy)
- **주요 실행 기술:** Python, FastAPI, Pydantic v2, NetworkX, JavaScript, Leaflet · Render 배포
- **작성·정리:** Minju Kang · 코드·Git 기록 분석과 문장 정리에 Codex(AI)의 도움을 받았습니다.
- **문서 정리일:** 2026.12.01

<p align="center">
  <a href="https://github.com/miinjudy/Hackathon-team8">공동 소스코드</a> · <a href="https://naranhi.onrender.com/profile.html">Live Demo</a><br>
  <sub><a href="#shared-resources--공동-프로젝트-자료">데모 접속 확인 범위</a></sub>
</p>

## Technical Outcomes | 주요 기술적 성과

- **API 및 데이터 계약:** FastAPI·Pydantic 기반 API 계층과 규칙 기반 이동 상태 분석을 개발하고, 사용자 확인을 거쳐 추천 조건을 적용하는 흐름을 구현했습니다.
- **서비스 통합:** 팀의 경로 탐색 엔진과 초기 프론트엔드를 API로 연결하고, Leaflet 경로선·쉼터 후보·GPS 현재 위치 표시·경사 비교 시각화를 하나의 웹 서비스에 통합했습니다.
- **검증 가능한 동작:** 계단 허용·차단 조건에 따라 API 경로가 71.6m·계단 1구간에서 109.8m·계단 0구간으로 바뀌는 사례를 확인했습니다. 정규 테스트와 별도 요청 검사를 구분해 실행 결과를 정리했습니다.
- **완성 및 전달:** 해커톤 발표 전 최종 서비스 통합을 완료한 팀 프로젝트에서 Render 배포, 기술 발표·시연·질의응답을 담당했으며 팀은 대상을 수상했습니다.

API 개발과 서비스 통합은 제 담당 영역이며, 경로 엔진·그래프·전처리와 초기 화면은 팀 작업입니다.

## Contents | 목차

- [주요 기술적 성과](#technical-outcomes--주요-기술적-성과)
- [서비스 실행 화면](#service-screens--서비스-실행-화면)
- [문제와 서비스 설계](#problem--service-design--문제와-서비스-설계)
- [공동 구현과 개인 담당 범위](#project--scope--공동-구현과-개인-담당-범위)
- [개인 기여](#my-contributions--개인-기여)
- [전체 서비스 구성](#system-architecture--전체-서비스-구성)
- [API 데이터 흐름](#api-data-flow--api-데이터-흐름)
- [API 계약과 상태 분석](#backend-engineering--api-계약과-상태-분석)
- [웹·지도·상태 통합](#service-integration--웹지도상태-통합)
- [문제 해결과 판단 근거](#troubleshooting--engineering-decisions--문제-해결과-판단-근거)
- [대표 구현 근거](#git-evidence--대표-구현-근거)
- [자동화 및 현장 검증](#testing--validation--자동화-및-현장-검증)
- [배포와 전달](#deployment--results--배포와-전달)
- [데이터와 한계](#data--limitations--데이터와-한계)
- [향후 개선안](#future-improvements--향후-개선안)
- [공동 프로젝트 자료](#shared-resources--공동-프로젝트-자료)

제가 수행한 설계·개발·통합·배포·발표·현장 보행 경험을 코드·Git 기록과 함께 정리했습니다. 당시 의도가 기록되지 않은 설명은 **현재 코드의 기술적 해석**, 미구현 항목은 **향후 개선안**으로 구분합니다.

## Service Screens | 서비스 실행 화면

**5인 팀이 함께 개발한 서비스의 실행 화면**입니다.

덕성여대 정문 → 기숙사 예시의 이용 흐름이며, 각 이미지를 클릭하면 원본 크기로 볼 수 있습니다.

<table align="center">
  <tr>
    <th width="220" align="center" valign="top" scope="col"><sub>01<br>프로필</sub></th>
    <th width="220" align="center" valign="top" scope="col"><sub>02<br>조건 입력</sub></th>
    <th width="220" align="center" valign="top" scope="col"><sub>03<br>상태 확인</sub></th>
  </tr>
  <tr>
    <td width="220" align="center" valign="top"><a href="../assets/naranhi/screenshots/gate-dorm-profile.png"><img src="../assets/naranhi/screenshots/gate-dorm-profile.png" alt="평소 계단·경사 회피 등 이동 선호를 설정하는 화면" width="200"></a></td>
    <td width="220" align="center" valign="top"><a href="../assets/naranhi/screenshots/gate-dorm-input.png"><img src="../assets/naranhi/screenshots/gate-dorm-input.png" alt="정문에서 기숙사까지 출발·도착과 오늘의 상태를 입력하는 화면" width="200"></a></td>
    <td width="220" align="center" valign="top"><a href="../assets/naranhi/screenshots/gate-dorm-confirmation.png"><img src="../assets/naranhi/screenshots/gate-dorm-confirmation.png" alt="규칙 기반 상태 분석 결과를 사용자가 확인하고 수정하는 화면" width="200"></a></td>
  </tr>
  <tr>
    <th width="220" align="center" valign="top" scope="col"><sub>04<br>경로 비교</sub></th>
    <th width="220" align="center" valign="top" scope="col"><sub>05<br>상세 지도</sub></th>
    <th width="220" align="center" valign="top" scope="col"><sub>06<br>경사 비교</sub></th>
  </tr>
  <tr>
    <td width="220" align="center" valign="top"><a href="../assets/naranhi/screenshots/gate-dorm-results.png"><img src="../assets/naranhi/screenshots/gate-dorm-results.png" alt="API가 반환한 경로의 거리·계단과 데이터 확인 범위를 비교하는 화면" width="200"></a></td>
    <td width="220" align="center" valign="top"><a href="../assets/naranhi/screenshots/gate-dorm-map-route-2.png"><img src="../assets/naranhi/screenshots/gate-dorm-map-route-2.png" alt="OSM 지도 위 선택 경로와 휴식 공간 후보 마커를 보여주는 화면" width="200"></a></td>
    <td width="220" align="center" valign="top"><a href="../assets/naranhi/screenshots/gate-dorm-slope-comparison.png"><img src="../assets/naranhi/screenshots/gate-dorm-slope-comparison.png" alt="확인된 구간의 최대 경사 추정값 2%와 1.8%를 비교하는 그림" width="200"></a></td>
  </tr>
</table>

1. **프로필 설정:** 평소 이동 선호 저장
2. **이동 조건 입력:** 출발·도착과 오늘 상태 입력
3. **분석 결과 확인:** 인식한 조건 확인·수정
4. **경로 비교:** 경로별 지표와 미확인 정보 비교
5. **상세 지도:** 선택 경로와 휴식 후보 표시
6. **경사 비교:** 확인된 구간의 최대 경사 추정값 비교

자연어 상태 입력은 선택 사항이며, 입력한 경우에만 분석 결과를 확인·수정합니다. 상세 지도는 현재 위치 추적을 시작하기 전 화면입니다.

**지도·경로·경사 데이터:** © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · OSM 기반 데이터베이스: [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)

경사 그림은 국토지리정보원 DEM의 파생 추정값입니다. 원본 지도 출처 표시는 유지했습니다.

[상세 출처·이용 조건](https://github.com/miinjudy/Hackathon-team8/blob/ea69c5fce48ed984969b0c1dd00ac7492928ccf3/docs/DATA_SOURCES.md) · [데이터 고지·전체 JSON 다운로드 안내](https://github.com/miinjudy/Hackathon-team8/blob/ea69c5fce48ed984969b0c1dd00ac7492928ccf3/backend/DATA_NOTICE.md)

시설 관찰값의 권리 확인 상태는 [데이터와 한계](#data--limitations--데이터와-한계)에 정리했습니다.

## Problem & Service Design | 문제와 서비스 설계

캐리어·유모차 사용, 다리 불편, 피로에 따라 같은 거리의 보행 부담도 달라집니다. 나란히는 거리만 비교하는 대신 사용자의 이동 조건과 계단·경사 정보를 함께 보여주도록 설계한 해커톤 MVP입니다. 제한된 데이터로 이동 편의성을 설명하되, 경로의 안전이나 무장애를 보장하지 않습니다.

저는 **평소 이동 선호인 `profile`과 오늘의 일시적 상태인 `today`를 분리하고, 자연어 해석을 사용자가 확인한 뒤 적용하는 흐름**을 주도했습니다. 프로필에는 계단·급경사·횡단 회피와 편안함 우선 선호를, 오늘 상태에는 캐리어·유모차·부상·피로·계단 회피·우회 허용을 담습니다. 오늘 상태를 바꿔도 저장한 평소 선호를 덮어쓰지 않는 구조입니다.

규칙 파서는 한국어 전체 문맥을 이해하지 못하므로 분석 결과를 곧바로 경로 조건으로 확정하지 않습니다. 인식한 항목, 명시적 부정, 미인식을 구분해 보여주고 사용자가 수정·승인하도록 연결했습니다. 또한 미확인 경사를 평지, 미확인 벤치 수를 0으로 표현하지 않고, 수치와 데이터 확인 범위·경고를 함께 전달했습니다.

**현재 코드의 기술적 해석:** 사용자 확인은 오해석을 수정할 기회를 주는 UI 흐름입니다. 서버는 `requiresConfirmation: true`를 반환하지만 경로 API가 별도 승인 증명을 검증하지는 않으므로, 서버 차원의 승인 강제 장치로 설명하지 않습니다.

## Project & Scope | 공동 구현과 개인 담당 범위

팀은 이동 프로필 설정, 규칙 기반 상태 분석과 사용자 확인, 맞춤 경로 추천·비교, Leaflet 지도, 휴식 공간 후보, GPS 현재 위치 표시, 보행자 그림을 활용한 경사 비교 화면을 구현했습니다. 서울 도봉구 쌍문동 일부 지역과 고정된 시연 장소를 대상으로 만든 해커톤 MVP이며, 발표 전 최종 서비스 통합을 완료했습니다. Git의 `P11`은 이 최종 통합 개발 단계를 가리킵니다.

저는 원래 API·상태 분석을 맡은 백엔드 담당자였고, 전체 서비스 설계와 개발 방향을 주도하며 API 계층 개발부터 프론트엔드 연결, 최종 UI와 서비스 통합까지 참여했습니다. 개발 기록의 `백엔드 B`가 제 역할이며, `백엔드 A`는 경로 엔진·보행 데이터를 담당한 팀원 역할입니다. 경로 탐색 엔진·그래프 구축, 초기 프론트엔드와 데이터 전처리는 팀 작업입니다. 아래에는 직접 개발한 부분과 팀원 코드를 피드백·수정·통합한 부분을 구분했습니다.

## My Contributions | 개인 기여

### 서비스 설계 및 직접 개발

- **서비스 설계:** 사용자의 평소 이동 선호와 당일 상태를 구분하고, 자연어 해석 결과를 사용자가 확인한 뒤 경로 추천에 반영하는 흐름을 설계했습니다. 거리뿐 아니라 계단·경사 정보와 미확인 정보를 함께 보여주는 방향을 주도했습니다.
- **FastAPI API 계층:** `POST /api/routes`, `POST /api/conditions/parse` 등 요청·응답 흐름을 개발하고 팀의 경로 탐색 엔진을 API에 연결했습니다. 이후 `GET /api/rest-spots`를 추가해 휴식 공간 후보를 제공했습니다.
- **요청·응답 검증과 오류 처리:** Pydantic v2 모델을 통해 자료형, 좌표, 필수 필드 등을 검증하고 잘못된 요청과 처리 오류를 일관된 응답으로 전달했습니다.
- **규칙 기반 이동 상태 분석:** 캐리어·유모차·다리 불편·피로·계단 회피·우회 허용 표현을 해석하는 기능을 개발했습니다. 부정 표현과 모호한 상태를 고려하고 사용자 확인 절차에 연결했습니다. LLM 기반 분석은 아닙니다.
- **경로 비교 설명 및 후보 데이터 검증:** API 지표를 바탕으로 거리·계단·경사 비교 설명을 제공하고, 미확인값을 0으로 단정하지 않도록 처리했습니다. 팀에서 제공한 휴식 공간 후보 자료를 검증해 API로 제공했습니다.

### 팀 코드에 대한 피드백·공동 수정 및 서비스 통합

- **경로 엔진 협업:** 경로 엔진 담당 팀원의 코드에 피드백하고 일부를 공동 수정했습니다. 전체 경로 탐색 알고리즘이나 그래프 데이터를 단독 개발한 것은 아닙니다.
- **프론트엔드·백엔드 API 연동:** 프론트엔드의 API 호출, 승인 상태·경로 결과 전달, 동일 출처 HTML·정적 리소스 제공을 연결하고 통합 테스트를 작성했습니다.
- **지도와 경로 표시:** 프론트엔드 팀의 Leaflet 코드를 선별·수정해 API 좌표를 경로선과 SVG 미리보기에 연결했습니다. API의 `[lng, lat]`를 Leaflet의 `[lat, lng]`로 순서 변환하고 지도 자원 실패 시의 화면 흐름도 다뤘습니다.
- **쉼터·GPS 통합:** 휴식 공간 후보 API를 지도 마커·팝업에 연결하고 GPS 현재 위치 표시 기능을 구현·통합했습니다. GPS는 실시간 턴바이턴 내비게이션이 아닙니다.
- **경사 비교와 최종 UI:** 보행자 그림과 삼각형을 활용한 경사 비교 시각화, 경로 비교 설명, 최종 UI를 통합하고 시연 장소 좌표를 조정했습니다.
- **배포 및 발표:** Render 배포를 담당하고 기술 발표, 서비스 시연, 심사위원의 기술 질의응답을 진행했습니다.

## System Architecture | 전체 서비스 구성

구성 요소와 담당 영역을 중심으로 정리했습니다. 요청 처리 순서는 다음 API 데이터 흐름에서 설명합니다.

```mermaid
flowchart TD
  subgraph Integration["개인 수정·통합<br/>팀 화면·지도 기반"]
    BROWSER["Browser<br/>HTML / JavaScript<br/>Leaflet · SVG · GPS"]
    STORAGE["localStorage: 평소 프로필<br/>sessionStorage:<br/>승인 조건·경로"]
    BROWSER --- STORAGE
  end
  subgraph Direct["개인 직접 개발"]
    API["FastAPI · Pydantic<br/>경로·휴식 API<br/>HTML·static"]
    PARSER["규칙 기반<br/>상태 분석기"]
    API --- PARSER
  end
  subgraph Team["팀 개발<br/>엔진·그래프·전처리"]
    ENGINE["NetworkX<br/>경로 탐색 엔진"]
    GRAPH["JSON 보행 그래프<br/>nodes.json / edges.json"]
    ENGINE --- GRAPH
  end
  Integration <-->|동일 출처 HTTP| Direct
  Direct -->|경로 계산 연동| Team
```

요청·응답 검증은 FastAPI의 모델 처리 단계이며, 별도 서버를 뜻하지 않습니다.

API 계층·파서·휴식 후보 API·동일 출처 웹 제공은 제 직접 개발 영역입니다. 브라우저 코드는 팀 초기 화면·지도 코드를 수정·통합한 영역이고, NetworkX 경로 계산·그래프 구축·전처리는 팀 작업입니다. 엔진의 동작을 설명하는 것은 API 통합 범위를 설명하기 위한 것으로, 알고리즘 전체의 개인 단독 구현을 뜻하지 않습니다.

보행 그래프 JSON은 NetworkX 엔진이, 팀이 제공한 휴식 후보 JSON은 휴식 API가 읽습니다. 화면용 경사 인덱스 JSON은 브라우저의 비교 시각화에 사용합니다. GPS는 Geolocation API 기반 브라우저 표시 기능이며 경로 계산 입력이나 저장 항목이 아닙니다.

## API Data Flow | API 데이터 흐름

자연어 분석은 선택 단계입니다. 아래는 정상 요청의 흐름이며, 오류 응답과 검증 범위는 이어지는 기술 설명에 정리했습니다.

```mermaid
flowchart TD
  INPUT["이동 조건 입력<br/>평소 프로필·출발·도착"]
  TEXT{"자연어 상태<br/>입력?"}
  PARSE["POST<br/>/api/conditions/parse<br/>규칙 기반 파서"]
  CONFIRM["사용자 확인·수정<br/>브라우저 UI"]
  OMIT["today 생략"]
  ROUTE["POST /api/routes"]
  VALIDATE["Pydantic<br/>요청 검증"]
  ENGINE["NetworkX<br/>경로 탐색"]
  RESPONSE["Pydantic<br/>응답 검증<br/>JSON 경로·지표·경고"]
  VIEW["경로 비교·지도<br/>시각화 · Leaflet / SVG"]
  INPUT --> TEXT
  TEXT -->|있음| PARSE
  PARSE --> CONFIRM
  TEXT -->|없음| OMIT
  CONFIRM -->|확인한 today 포함| ROUTE
  OMIT --> ROUTE
  ROUTE --> VALIDATE
  VALIDATE --> ENGINE
  ENGINE --> RESPONSE
  RESPONSE --> VIEW
```

오늘 상태 문장이 없으면 분석 API와 확인 단계를 건너뛰고 `today`를 생략해 경로를 요청합니다. 문장이 있으면 파서 결과를 사용자가 확인·수정한 후 조건에 반영합니다. **사용자 확인은 프론트엔드 흐름이며, 경로 API가 별도 승인 증명을 검증하거나 승인을 강제하지는 않습니다.**

## Backend Engineering | API 계약과 상태 분석

### API 계층과 요청·응답 계약

`main.py`는 HTTP 요청을 받아 검증된 모델을 일반 딕셔너리로 변환해 팀 엔진에 전달하고, 반환값을 응답 모델로 검증합니다. 계산 로직을 엔드포인트에 다시 구현하지 않고 엔진의 `recommend_routes()`를 연결했습니다.

```python
# backend/main.py 발췌 · 문서용으로 데코레이터의 오류 명세는 생략
@app.post(
    "/api/routes",
    response_model=RouteResponse,
    response_model_exclude_none=False,
)
def routes(request: RouteRequest):
    return recommend_routes(request.model_dump())
```

`RouteRequest`는 `start`, `end`, `profile`을 필수로 받고 `today`, `clientId`는 생략·null을 허용합니다.

응답은 `requestId`, 경로 1~3개, `sameRoute`, 전체 경고를 포함합니다. 각 경로는 ID·거리·확인된 계단 구간 수·좌표·이유·경고·nullable 지표를 갖습니다.

`sameRoute`는 엔진이 계산한 맞춤 경로와 거리 기준 경로의 **간선 ID 열이 같은지**를 뜻하며, 대안 경로가 없다는 뜻은 아닙니다.

**현재 코드의 기술적 해석:** HTTP 계약과 계산 함수를 분리해 잘못된 입력·오류 응답·계산 결과를 각각 검사할 수 있습니다. FastAPI와 다른 프레임워크를 당시 비교·선택한 기록까지 확인된 것은 아닙니다.

근거: `main.py`, `schemas.py`.

### strict 자료형과 좌표 검증

```python
# backend/schemas.py 발췌
class ContractModel(BaseModel):
    model_config = ConfigDict(extra="forbid", strict=True, allow_inf_nan=False)

class Location(ContractModel):
    lat: float = Field(ge=-90, le=90, description="WGS84 위도")
    lng: float = Field(ge=-180, le=180, description="WGS84 경도")
```

알 수 없는 필드를 거부하고 문자열·숫자를 Boolean 조건으로 자동 변환하지 않습니다. 입력 좌표에는 위·경도 범위와 유한한 숫자 조건을 적용합니다.

예를 들어 `start.lat`을 숫자 대신 문자열로 보내거나 Boolean 조건에 `"false"`, `0`, `null`을 넣으면 422 오류입니다. 거리·개수의 음수, 확인율의 0~100 범위, 경로 수의 범위도 응답 계약에 반영했습니다.

검증 범위는 구분해야 합니다. 입력 `Location`은 위·경도 범위를 검증하지만, 응답의 `Route.coordinates` 모델은 float 두 개로 이루어진 좌표쌍을 검증합니다. 브라우저의 `validRoute()`가 응답 좌표 범위와 최소 좌표 수를 추가 검사하며, 서버 응답 모델이 모든 지리적 유효성을 검증하는 것은 아닙니다.

### NetworkX 엔진 연결과 경로 조건

팀 엔진은 `nodes.json`, `edges.json`을 읽어 `MultiDiGraph`를 만들고, 노드 참조·양수 간선 길이·빈 그래프 여부를 확인합니다. 성공한 로딩 결과는 캐시합니다.

입력 위치를 Haversine 거리 기준 최근접 노드에 연결하되 250m를 넘으면 지원 범위 밖 오류를 반환합니다. 이 연결은 입력 지점에서 보행 노드까지의 실제 접근 동선을 탐색한 결과는 아닙니다.

엔진은 같은 제약을 적용한 거리 기준·맞춤 비용 기준 `DiGraph`를 구성하고 `nx.shortest_path()`로 각각 계산합니다. `stairs: "avoid"`는 확인된 계단에 비용을 가산하지만, `"blocked"` 또는 오늘 유모차 조건은 확인된 계단 간선을 제외합니다. 경사·이동 상태·미확인 정보도 비용에 반영합니다.

이후 중복 경로를 제거하고 `shortest_simple_paths()`로 대안을 찾아 최대 세 경로를 제공합니다. 우회 비율과 가중치는 MVP의 시험용 규칙이며 검증된 사용자 부담 모델이나 최적화 성과로 주장하지 않습니다.

제 역할은 이 엔진의 입력·출력과 API 모델을 맞추고 예외·nullable 값을 웹 계약으로 전달하는 것이며, 엔진 피드백·일부 공동 수정 경험과 단독 API 개발을 구분합니다.

근거: `route_service_v02.py`.

### 규칙 기반 파서와 사용자 확인

`today_parser.py`는 공백 제외 1~500자 입력을 검증한 뒤 여섯 상태의 키워드와 주변 문맥을 정규식으로 분류합니다. 부정 표현을 제거한 뒤 긍정 표현이 남는지 확인하며, 질문·가정·추측·과거·이중 부정과 같은 조건의 true/false 충돌은 확정하지 않습니다. 앞 조건의 부정이 다음 조건으로 퍼지지 않도록 문맥을 나누고, 캐리어·유모차의 공유 부정은 함께 처리합니다. “목발을 안 쓴다”만으로 부상 여부를 확정하지 않습니다.

아래는 `test_conditions_api.py`에서 확인하는 요청·응답 예시입니다.

```http
POST /api/conditions/parse
Content-Type: application/json
```

```json
{"text":"캐리어는 없고 유모차는 있어요"}
```

```json
{
  "today": {"suitcase": false, "stroller": true},
  "recognizedTerms": ["캐리어", "유모차"],
  "warnings": [],
  "requiresConfirmation": true,
  "parserMethod": "rules"
}
```

“캐리어 있을 수도 있어요”, “캐리어는 없지만 캐리어가 있어요”는 잘못된 요청이 아니라 확정하기 어려운 입력입니다. HTTP 200으로 `today: {}`와 경고를 반환하며 확인을 요구합니다. 미인식 조건을 자동으로 false로 채우지 않습니다.

브라우저는 생략된 항목을 미인식 상태로 표시하고 사용자의 변경값만 합쳐 `approvedToday`를 만듭니다. 분석 후 원문이 달라지면 승인을 무효화해 다시 확인하도록 합니다.

원문은 파서 API에 전송되지만 브라우저 저장 객체에는 넣지 않으며, 파서 코드도 저장·로깅하지 않습니다. 이 사실을 호스팅·서버 인프라 전체의 비저장 보장으로 확대하지 않습니다.

근거: `today_parser.py`, `conditions_api.py`, `상태 API 테스트`.

### nullable 데이터와 오류 응답

| 데이터 | 실제 계약과 의미 |
|---|---|
| 파서의 미확정 조건 | 응답에서 키 생략. 명시적 false와 구분 |
| 경로 요청의 미지정 today 조건 | 엔진에 전달될 때 false 기본값으로 정규화. 해당 조건을 적용하지 않는다는 의미 |
| `ascentM`, `maxSlopePercent`, `crosswalkCount` | 필수 응답 키이며 null 허용. 미확인값을 0으로 바꾸지 않음 |
| `gradeCoveragePercent` | 경사 추정값이 있는 구간 거리 / 전체 거리. 0%는 평지를 뜻하지 않음 |
| `stairsCount: 0` | 확인된 계단 구간이 0개라는 의미. 미확인 계단·턱이 없다는 보장이 아님 |
| `benchCount: null`, `accessibilityVerified: false` | 벤치 수 미확인, 접근성 미검증. 벤치 부재나 접근 불가를 뜻하지 않음 |

경로 응답은 `response_model_exclude_none=False`로 null 키를 유지하지만, 파서 응답은 `exclude_none=True`로 미확정 조건을 생략합니다. 엔진은 각 지표에 필요한 정보가 모든 경로 구간에 있는지 확인하고, 일부가 미확인이면 해당 전체 지표를 null로 반환합니다. 프론트엔드는 이를 “정보 미확인”으로 표시하고 양쪽 경로에 유효한 값이 있을 때만 수치를 비교합니다.

예를 들어 저장된 경로 예제는 `profile.stairs: "avoid"`, `today.stroller: true` 요청에 다음 지표를 반환합니다. **경로 한 개의 지표만 발췌한 것이며 전체 응답은 아닙니다.**

```json
{
  "distanceM": 109.8,
  "ascentM": null,
  "maxSlopePercent": null,
  "gradeCoveragePercent": 0.0,
  "crosswalkCount": null,
  "stairsCount": 0
}
```

API 오류는 `{"error":{"code":"...","message":"..."}}` 형태로 맞췄습니다. 경로 입력 오류는 422 `VALIDATION_ERROR`, 경로 부재는 404 `NO_ROUTE`, 데이터 사용 불가는 503 `DATA_UNAVAILABLE`, 예상하지 못한 오류는 500 `INTERNAL_ERROR`입니다. 미등록 API와 잘못된 메서드는 각각 404 `NOT_FOUND`, 405 `METHOD_NOT_ALLOWED`입니다.

상태 분석은 전용 라우트 처리로 422 `INVALID_TEXT`, 500 `PARSER_FAILED`를 반환하며 경로 API의 오류 계약과 분리했습니다. 공개 오류 응답에는 내부 예외 상세를 싣지 않습니다.

휴식 후보 API는 팀이 제공한 JSON 네 곳을 strict 검증하고 거리뷰 좌표 쌍·중복 ID를 확인합니다. 이름 기반 UUID5로 안정적인 ID를 만들며, 매 요청 파일을 읽어 누락·손상 시 빈 성공 목록 대신 503을 반환합니다. 경로 그래프의 캐시와 후보 파일의 매 요청 검증은 현재 코드에서 확인되는 차이이며, 당시 대안 검토 이유까지 확인된 것은 아닙니다.

근거: `경로 예제`, `rest_spots_api.py`, `API 계약 테스트`.

## Service Integration | 웹·지도·상태 통합

### 동일 출처 웹 제공과 화면 상태

`web.py`에서 `/static`을 마운트하고 허용한 다섯 HTML 화면만 `FileResponse`로 제공합니다. `/`는 `/home.html`로 이동하고 HTML에는 `Cache-Control: no-store`를 지정합니다. 브라우저는 상대 경로로 API를 호출합니다. **현재 코드의 기술적 해석:** HTML·정적 리소스·API를 하나의 출처로 묶어 화면과 API를 함께 실행하는 구조입니다. 실제 CORS 장애를 겪었다거나 별도 대안을 비교했다는 기록은 확인하지 못했습니다.

| 저장 위치 | 키·저장 내용 | 화면에서의 역할 |
|---|---|---|
| localStorage | `naranhi.profile.v1` · 평소 이동 선호 | 프로필 입력·복원, 다음 검색에 사용 |
| sessionStorage | `naranhi.trip.v1` · 출발·도착, 프로필, 실제 API 응답, 선택 경로 ID, 선택적으로 승인된 상태 | 결과·상세·미확인 정보 화면의 동일 경로 유지 |

프로필 → 상태 입력·확인 → 결과 → `routeId`가 붙은 상세·확인 화면으로 이어집니다. 저장 상태는 `readTrip()`이 구조를 검증하고, 응답이 없거나 경로 ID가 잘못되면 가짜 결과 대신 빈 상태를 표시합니다. 프로필 화면의 계단 UI는 allowed/avoid를 제공하며, API의 blocked까지 모두 노출하는 것은 아닙니다. `postJson()`은 20초 요청 제한, 연결 실패·JSON 해석 실패·HTTP 오류를 처리하고 오류 발생 시 성공 화면으로 넘어가지 않습니다.

근거: `web.py`, `script.js`.

### Leaflet 좌표와 SVG 경로

팀 지도 코드에서 필요한 경로선·끝점 마커 등을 선별·수정해 API 경로를 연결했습니다. API의 `[lng, lat]`를 `coordinates.map(([lng, lat]) => [lat, lng])`로 바꿔 Leaflet polyline에 넣고 선택 경로를 강조합니다. 이는 좌표 **순서 변경**이며 투영 좌표계 변환은 아닙니다.

결과·확인 화면에는 API 좌표 기반 SVG를 사용합니다. 평균 위도의 cosine으로 경도 폭을 보정하고, 좌표 범위를 viewBox에 축척·중앙 정렬하며 Y축을 뒤집는 개략 경로도입니다. 상세 화면에서 Leaflet JS·CSS가 없으면 지도만 숨기고 경로 정보는 유지하며, 경로 비교 화면의 SVG 미리보기를 이용하도록 안내합니다. 타일 실패 시에는 경고하되 경로선은 유지합니다.

### 경로 비교와 경사 시각화

직접 개발한 `route-explanations.js`는 API 응답을 변경하지 않는 화면용 설명 모듈입니다. 같은 ID·같은 표시 geometry를 제외하고 반환된 다른 경로 중 거리 최소 대상을 골라 경로 번호를 명시합니다. 이 비교 대상을 임의로 “최단 경로”라고 부르지 않습니다. 유효한 수치만 비교하고 거리 차이는 m, 경사 차이는 %p로 표현하며, 미확인값과 반올림 후 0이 되는 차이는 이점으로 제시하지 않습니다. 검색 조건은 실제 프로필과 승인된 true 상태에서 가져오고, 확인율·DEM 추정 한계는 별도 안내합니다.

최종 경사 시각화는 `known-slope-segments.json`과 API 경로의 연속 좌표쌍을 연결합니다. 좌표를 소수점 7자리로 정규화하고 양 끝점을 정렬해 방향과 무관한 키를 만든 뒤, 확인된 최대 경사 추정값만 모읍니다. 급경사 회피를 선택했고 선택 경로가 반환 경로 중 거리 최소 경로와 다르며 양쪽에 확인값이 있을 때 비교 그림을 표시합니다. 선택 경로는 실선, 거리 최소 경로는 점선이며 공통 상대 척도를 사용합니다.

보행자 그림과 삼각형은 **확인된 구간의 최대 경사 추정값 비교**입니다. 전체 경로의 종단면도나 실제 경사각을 그대로 그린 그림이 아닙니다. 인덱스 로딩 실패 시 이 그림만 생략합니다. 293개 좌표 구간과 원본 간선 값의 일치는 테스트 대상이며, 293은 그래프 간선 수가 아닙니다.

근거: `route-explanations.js`, `경사 비교 테스트`.

### 휴식 후보와 GPS

팀의 정적 후보 자료를 API로 제공하고 지도 마커·팝업에 연결했습니다. 브라우저는 `/api/rest-spots`를 경로 계산과 별도로 조회하며 후보 요청에 10초 제한을 둡니다. 팝업에 확인 방법·벤치 수 또는 미확인·접근성 한계를 표시하고, 후보 조회 실패가 경로 지도를 막지 않게 했습니다. 현재 경로와 가까운 순으로 필터링하거나 실제 접근 가능한 쉼터를 보장하는 기능은 아닙니다.

GPS는 제가 구현·통합한 현재 위치 표시 기능입니다. 사용자가 시작 버튼을 누르면 secure context·지원 여부를 확인하고 `watchPosition()`을 호출합니다. 위치 점·정확도 원과 유효한 heading이 있을 때만 방향 화살표를 표시하며, 권한 거부·위치 불가·시간 초과를 구분합니다. 재중심·중지 버튼, `pagehide`의 `clearWatch()` 정리가 코드에 있습니다.

현재 위치로 경로를 재계산하거나 GPS 좌표를 API·브라우저 저장소로 보내는 코드는 없습니다.

다만 이 부분은 **코드 분석 결과**이며, 모의 GPS 갱신 실패 이후 재중심·중지·비저장·추가 전송 부재의 동적 검사까지 완료한 것은 아닙니다. 실시간 턴바이턴 내비게이션이나 완전한 GPS 검증으로 표현하지 않습니다.

## Troubleshooting & Engineering Decisions | 문제 해결과 판단 근거

### 1. 고정 시연 화면을 실제 API 결과로 전환 · 해커톤 개발

| 항목 | 확인 내용 |
|---|---|
| 발생한 문제 | 초기 결과 HTML에 고정 거리·시간·계단 수와 “가장 빠른 길”이 들어 있어 실제 계산 결과를 표현하지 못함 |
| 원인 | 초기 화면이 시연값 중심으로 작성되어 API 응답을 렌더링하는 구조와 분리됨. Git 변경 전후로 확인 |
| 검토한 해결 방식 | 대안 비교·당시 고민 기록은 확인하지 못함. 적용된 통합 방식을 기준으로 설명 |
| 실제 적용 | API 호출·응답 검증, 실제 결과 카드, null 표시, 선택 ID·응답의 세션 전달과 동일 출처 웹 제공 연결 |
| 검증 결과 | 저장 응답과 동일 입력의 실제 API 응답 비교, null 안내·SVG 좌표·선택 경로 유지, 임의 시간·“가장 빠른 길” 미표시 검사 |
| 관련 근거 | `a338762` 전후의 result.html·script.js·web.py, backend/tests/test_web.py, tests/browser_p5.cjs |

### 2. 외부 지도 자원 실패를 경로 정보와 분리 · 해커톤 구현, 사후 실패 주입 검증

| 항목 | 확인 내용 |
|---|---|
| 발생한 문제 | Leaflet 자원·지도 타일이 실패할 수 있는 외부 의존성. 해커톤 당시 실제 운영 장애가 있었다는 기록은 없음 |
| 원인 | 상세 지도는 외부 JS·CSS·배경 타일을 사용함 |
| 검토한 해결 방식 | 비교 검토 기록은 확인하지 못함. 코드에 구현된 실패 격리 정책만 기술 |
| 실제 적용 | SVG 미리보기와 상세 지도를 분리. 라이브러리 실패 시 경로 지표·선택·복귀를 유지하고 비교 화면의 SVG로 안내하며, 타일 실패 시에는 경로선을 유지 |
| 검증 결과 | Playwright에서 JS·타일 요청을 강제 차단해 안내·실제 경로 geometry·복귀 흐름을 검사 |
| 관련 근거 | `f167999`, script.js의 Leaflet 렌더링, tests/browser_p5.cjs의 지도 자원 실패 검사 |

### 3. 최종 UI와 달라진 브라우저 테스트 기대값 정리 · 포트폴리오 사후 검증

| 항목 | 확인 내용 |
|---|---|
| 발생한 문제 | 이전 브라우저 검사가 제거된 `.slope-caution` 요소를 기다리며 timeout |
| 원인 | 해커톤의 `dfb174a`에서 해당 렌더링이 제거됐으나 검사 기대값이 이전 UI를 가리킴 |
| 검토한 해결 방식 | 당시 대안 검토 기록은 없음. 서비스 코드·Git diff·실제 안내 요소를 대조해 불일치를 확인 |
| 실제 적용 | 기존 tests/browser_p5.cjs의 기대값을 실제 데이터 안내·경사 확인율·DEM·미확인 지표와 가독성 검사로 갱신 |
| 검증 결과 | 보존된 초기 보고서는 실패, 최종 보고서는 18/18 통과. 서비스 동작을 바꿔 통과시킨 결과가 아님 |
| 관련 근거 | `dfb174a`, tests/browser_p5.cjs 변경, runtime-verification·final-verification의 browser-report.json |

모바일 쉼터 마커 클릭 차단과 모의 GPS 갱신 timeout은 사후 검증에서 확인한 **미해결 항목**입니다. 해커톤 당시 해결한 문제와 구분합니다.

## Git Evidence | 대표 구현 근거

제 구현 커밋은 Git 작성자명 `Kang Minju`로 남아 있습니다. 최초 백엔드 반입 커밋에는 팀의 경로 엔진과 자료도 함께 포함되어 있으므로, 포함된 파일 전체가 제 단독 구현은 아닙니다. 공동 수정·배포·발표는 커밋으로 확인하기 어려운 범위도 있어 제가 담당한 경험을 함께 설명했습니다.

| 구분 | 확인할 변경 | 대표 커밋 |
|---|---|---|
| 직접 개발 | FastAPI API 계층, Pydantic 검증·예외 처리, 규칙 기반 상태 분석, 백엔드 테스트 | [`6a68633`](https://github.com/miinjudy/Hackathon-team8/commit/6a68633dc5038646144e2ca940a57cdaf690f6fb) |
| 직접 개발 | API 응답 기반 경로 비교 설명과 UI 개선 | [`996a29c`](https://github.com/miinjudy/Hackathon-team8/commit/996a29ced73bcfbf5e0a44e95ef4d00794c36093) |
| 직접 개발 | 휴식 공간 후보 API와 데이터 검증 | [`d34b714`](https://github.com/miinjudy/Hackathon-team8/commit/d34b714cf01f5806d7b9135b8da893971e526537) |
| API·서비스 통합 | 프론트 API 호출, 동일 출처 웹 제공, 상태·결과 연결, 통합 테스트 | [`a338762`](https://github.com/miinjudy/Hackathon-team8/commit/a3387628154ede09bc82fb6bd13aa900c5b3cd20) |
| 팀 코드 수정·통합 | 프론트 팀 지도 코드 선별·수정, Leaflet 좌표 연동, SVG 경로 미리보기 | [`f167999`](https://github.com/miinjudy/Hackathon-team8/commit/f1679995db4b082340b80e11f6d570c323fc7a13) |
| 기능 구현·연동 | 쉼터 마커·팝업 | [`f9012c2`](https://github.com/miinjudy/Hackathon-team8/commit/f9012c2bcb6f8d57eba3e7cf6e0bc6b1d64cebc4) |
| 기능 구현·연동 | GPS 현재 위치 표시 | [`96987e9`](https://github.com/miinjudy/Hackathon-team8/commit/96987e97b0118855323e52597b38835931f636af) |
| 팀 코드 수정·통합 | 최종 단계(P11) 경사 시각화·UI 통합과 시연 장소 좌표 수정 | [`3937bab`](https://github.com/miinjudy/Hackathon-team8/commit/3937bab2ff91c4ad1fe05c0c18ea825cd2017a5f) |

## Testing & Validation | 자동화 및 현장 검증

서비스 검증 기준 커밋은 `main` 브랜치의 `7d934a6`입니다.

아래는 팀 프로젝트 전체의 기존 검증 결과입니다. Playwright는 최종 UI에 맞게 기대값을 갱신한 뒤 재검증했으며, 서비스 동작은 바꾸지 않았습니다. 소스·보존 기록과 대조한 결과로, 제가 단독 작성한 테스트 수를 뜻하지는 않습니다.

| 검증 | 실제 결과 |
|---|---|
| Python unittest | 65/65 통과 |
| JavaScript 테스트 | 59/59 통과 · 경로 비교 설명 54/54 + 경사 비교 5/5 |
| Playwright 기존 검사 | 최종 UI 기대값 갱신 후 18/18 통과 |
| 별도 API·HTML·정적 리소스 검사 | 이전 단계 42/42 통과 · 정규 테스트 수와 합산하지 않음 |

Python·브라우저·별도 API 검사의 보존 기록은 공동 저장소의 `.p5-artifacts` 아래에 있습니다.

- Python: `final-verification/python/summary.json`
- Playwright: `final-verification/browser/browser-report.json`
- 별도 42개 검사: `runtime-verification/api/api-report.json`

JavaScript 59/59는 기존 백엔드 문서의 실행 기록이며 코드에서도 54+5개 구성을 확인했습니다.

지정 검증 폴더에는 별도 Node 실행 로그가 없고 JSON 보고서에도 실행일이 없어, 정확한 검사 날짜는 기재하지 않았습니다.

| 검증 대상 | 실제로 검사한 동작 |
|---|---|
| 정상 입력·실제 응답 | 저장 예제와 엔진 결과 비교, 고정 시연 장소 네 곳의 방향·상태 조합, nullable 키 보존 |
| 잘못된 입력 | 추가 필드, 잘못된 enum·Boolean·좌표·JSON, 누락 필드, 문자열 길이 경계, 동일 노드·지원 범위 밖 |
| API 계약·오류 | OpenAPI의 strict·필수·nullable·개수 범위, 404·405·422·503·500과 내부 오류 비노출 |
| 파서 | 긍정·명시적 부정·부정 범위·공유 부정·모호·충돌·과거·미인식, 원문 비노출, 호출 간 상태 격리 |
| 후보 데이터 | 네 후보의 필드·ID·null 보존, 누락·손상·중복·잘못된 자료형, 데이터 오류와 복구 |
| 사용자 흐름 | 승인 전 경로 미호출, 수정한 부분 조건 전송, 실제 응답의 저장·표시 일치, 선택 ID 유지, 빈 상태·오류 화면 |
| 지도·비교 | API 좌표와 SVG·Leaflet 경로 일치, 외부 자원 실패 주입, 비교 객체 불변성, null/0 구분, 293개 경사 좌표 구간 일치 |

테스트 수에는 내부 반복·subTest·36개 장소/상태 조합을 별도로 합산하지 않았습니다. 정상 흐름·오류·실패 주입을 확인한 범위이며, 전체 서비스 정확도를 나타내지는 않습니다.

API 검증에서는 동일한 계단 테스트 구간에서 **계단 허용 시 71.6m·확인된 계단 1구간**, **계단 차단 시 109.8m·확인된 계단 0구간**을 확인했습니다. 이는 그래프와 API의 계산 결과이며 실제 거리 실측값은 아닙니다.

이 비교는 같은 출발·도착을 두고 `profile.stairs`를 allowed에서 blocked로 바꾼 사례입니다. 두 응답 모두 경사 확인율은 0%이며, 앞의 유모차 요청 예제와는 입력 조건이 다릅니다. 계단 조건 변화가 탐색 결과에 반영됨을 확인한 것으로 무장애나 경사 정확도 검증은 아닙니다.

팀원들과 같은 출발지·목적지에서 이동 조건을 바꾸어 추천 경로를 비교하고, 추천된 길을 직접 걸으며 실제 지형과 경사 특성을 확인했습니다.

최종 발표에서는 **덕성여대 정문 → 기숙사** 경로와 보행자 그림을 활용한 경사 비교 시각화를 시연했습니다.

현장 확인 구간이 발표 시연 구간과 동일하다고 단정하지 않으며, 정밀 경사 실측이나 정량적 정확도 평가는 수행하지 않았습니다.

추가 검증에서는 **모바일 쉼터 마커 중첩과 모의 GPS 갱신 timeout**이 남았습니다. `final-verification/browser-extra/report.json`은 네 마커의 API 좌표 일치까지 확인했지만, 겹친 마커의 포인터 가로채기로 일부 클릭과 전체 팝업 확인이 막혔습니다.

`gps-only/report.json`은 자동 추적이 시작되지 않고 시작 버튼을 누른 뒤 최초 모의 위치·정확도가 표시되는 것까지 확인했으나, 두 번째 위치 갱신 대기에서 실패했습니다. 서비스 처리와 브라우저 모의 센서 전달 중 원인은 미확정이며, 위치 갱신·재중심·중지 등 후속 동적 검증은 남아 있습니다.

Playwright 18/18 통과는 이 추가 검사의 실패까지 해결됐다는 뜻은 아닙니다.

## Deployment & Results | 배포와 전달

저는 Render 배포와 기술 발표·서비스 시연·심사위원 기술 질의응답을 담당했습니다.

팀은 2026.11.07 덕성여자대학교 디지털소프트웨어공학부 해커톤(DEV:ON) 대상을 수상했습니다. 이는 5인 팀의 공동 성과입니다.

### Official Award Certificate | 공식 대상 상장

<p align="center">
  <a href="../assets/naranhi/award.png">
    <img src="../assets/naranhi/award.png" alt="덕성여자대학교 2026 디지털소프트웨어공학부 해커톤(DEV:ON) 대상 상장 — 학번 비식별 처리 공개용 사본" width="400">
  </a>
</p>

- **수상 행사일:** 2026.11.07
- **상장 기재일:** 2026.11.25
- **발급 주체:** 디지털소프트웨어공학부장
- **수상 구분:** 나란히 5인 팀 공동 프로젝트 대상

학번을 비식별 처리한 공개용 사본입니다. 상장 기재일과 실제 수상 행사일은 구분합니다.

실제 Render 설정·배포 로그는 현재 참고 자료에서 확인하지 못했습니다. build/start 명령, 인스턴스 사양, 환경변수·자동 배포 구성과 배포 장애 대응은 추정하지 않고, 코드의 실행 의존성·동일 출처 제공 구조와 구분합니다.

## Data & Limitations | 데이터와 한계

팀은 OSMnx 2.1.1로 2026.11.04 서울 도봉구 쌍문동 보행 그래프를 생성했습니다. 현재 그래프는 노드 1,030개와 방향별 간선 2,956개입니다.

국토지리정보원 `37705.img` DEM(HFA, EPSG:5179, 90m × 90m, 252 × 315픽셀)을 사용하고, 180m 이상 구간에서 약 90m 간격으로 고도를 샘플링했습니다. 경사 추정값이 있는 간선은 80개입니다.

OSMnx·Rasterio·PyProj·Shapely·NumPy는 팀 데이터 전처리 기술이며 개인 단독 개발이나 현재 애플리케이션 실행 의존성으로 제시하지 않습니다.

DEM 규격과 처리 방식은 공동 데이터 출처 문서와 보존된 전처리 자료를 바탕으로 정리했습니다. 원본 DEM과 전체 재생성 스크립트는 공동 저장소에 포함되어 있지 않아, 저장소만으로 전처리 전체를 재현할 수는 없습니다.

담당자는 [국토정보플랫폼](https://map.ngii.go.kr/ms/map/NlipMap.do)의 공개 DEM 중 **2025년 성동 37705** 항목에서 `37705.img`를 다운로드했다고 확인했습니다.

공동 출처 문서의 2026.12.01 확인에 따르면 공식 상품 [국토교통부 국토지리정보원_DEM](https://www.data.go.kr/data/15059920/fileData.do)은 IMG·무료·이용허락범위 제한 없음으로 안내합니다.

당시 선택 항목에 대한 담당자 확인과 공식 일반 이용 조건은 구분하며, 실제 취득일·당시 고지 기록은 보완 대상입니다.

시연 지역과 장소가 제한되어 있으며 계단·경사·턱 등의 미확인 정보가 있습니다. 거친 DEM 추정값으로 무장애나 보행 안전을 보장할 수 없고, 휴식 공간은 이용 가능성·접근성이 미검증인 후보입니다. 모바일 마커 중첩과 모의 GPS 갱신 검증도 남아 있습니다.

팀 코드 공개 동의와 SVG·아이콘 자체 제작을 확인했습니다.

OSM 기반 보행 데이터베이스(`nodes.json`, `edges.json`)와 파생 경사 인덱스(`known-slope-segments.json`)는 **ODbL 1.0**에 따라 제공하며, 기준 버전의 기계 판독 가능한 전체 JSON 무료 다운로드는 [공동 데이터 고지](https://github.com/miinjudy/Hackathon-team8/blob/ea69c5fce48ed984969b0c1dd00ac7492928ccf3/backend/DATA_NOTICE.md)에 안내되어 있습니다.

Leaflet 1.9.4는 BSD 2-Clause 조건을 따르며, 데이터베이스와 서비스 소스코드의 라이선스 적용 범위는 구분합니다.

꽃동네어린이공원 대표 좌표는 담당자 확인에 따르면 OSM GeoJSON에서 Shapely `representative_point()`로 추출한 **놀이터 전체의 대표점**이며 개별 벤치 위치가 아닙니다.

벤치 2개·그네 2개는 **네이버지도 거리뷰를 육안 확인해 수동 기록한 시설물 정보**로, 거리뷰 원본 이미지의 서비스 삽입이나 자동·대량 수집과 구분합니다.

관찰값의 **명시적 재이용 허락은 확인하지 못했으며**, 별도 `streetview_lat/lng`의 취득 경위·실제 관찰일도 추가 기록 대상입니다. 대표 좌표의 출처와 시설 관찰 정보의 권리 범위를 구분하며, 모든 외부 자료의 공개·재배포 권한이 확보되었다고 판단하지 않습니다.

상세 확인 범위는 [공동 데이터 출처 문서](https://github.com/miinjudy/Hackathon-team8/blob/ea69c5fce48ed984969b0c1dd00ac7492928ccf3/docs/DATA_SOURCES.md)에 정리되어 있습니다.

개인 기여를 정리한 이 기술 설명과 팀 공동 코드·데이터·외부 리소스의 권리 범위를 구분합니다. 이 문서는 저장소 전체에 MIT 등 단일 라이선스를 부여하지 않습니다.

## Future Improvements | 향후 개선안

다음은 현재 구현·검증 완료를 주장하는 항목이 아닌 **향후 개선안**입니다.

| 한계 | 개선 방향 |
|---|---|
| 제한된 보행 지역·낮은 경사 확인 범위 | 권한을 확인한 데이터로 범위를 확장하고 현장 대조·정량 평가 절차 마련 |
| 규칙 파서의 제한된 문맥 이해 | 부정·충돌 실패 사례를 회귀 데이터로 축적하고 사용자 수정 흐름 검증 강화 |
| UI에 의존하는 확인 절차·검증 범위 차이 | 승인된 조건의 서버 검증 필요성을 검토하고 응답 좌표 범위 검증을 보강 |
| 모바일 마커 중첩 | 확대·후보 목록·마커 선택 방식 개선 후 모바일 포인터·키보드 접근 검사 |
| GPS 갱신·재중심·중지의 동적 검증 미완료 | 실제 기기와 모의 위치 전달을 분리해 재현하고 권한·오류·정리·비저장 검사 완료 |
| 후보의 접근성·현재 상태 미확인 | 확인 시점·근거를 기록하고 실제 보행 접근성과 우회거리 검증 |
| 시험용 경로 비용·외부 지도 의존성 | 비용 규칙을 대표 경로 사례로 평가하고 외부 자원 실패 회귀 검사 유지 |
| 배포 재현 자료 부족 | 인증정보를 제외한 실제 설정·배포·장애 대응 기록 정리 |

## Shared Resources | 공동 프로젝트 자료

- [공동 프로젝트 소스코드](https://github.com/miinjudy/Hackathon-team8)
- 실행·API: [공동 README·실행 화면](https://github.com/miinjudy/Hackathon-team8/blob/b88ae3c3c5390a59e2ec1c7f23c3463f0d412cf5/README.md) · [백엔드 실행·API 문서](https://github.com/miinjudy/Hackathon-team8/blob/b88ae3c3c5390a59e2ec1c7f23c3463f0d412cf5/backend/README.md)
- [데이터 출처·이용 조건](https://github.com/miinjudy/Hackathon-team8/blob/ea69c5fce48ed984969b0c1dd00ac7492928ccf3/docs/DATA_SOURCES.md) · [데이터 고지·전체 JSON 다운로드](https://github.com/miinjudy/Hackathon-team8/blob/ea69c5fce48ed984969b0c1dd00ac7492928ccf3/backend/DATA_NOTICE.md)
- [Live Demo · Render](https://naranhi.onrender.com/profile.html) · [이 문서의 서비스 실행 화면](#service-screens--서비스-실행-화면)

공동 README·백엔드 README는 문구를 다듬은 `b88ae3c`, 데이터 문서·이미지는 `ea69c5f`를 참조합니다. 두 커밋 사이의 변경은 README 두 파일뿐이며 데이터·이미지·서비스·테스트 코드는 동일합니다.

해커톤 서비스 검증 기준은 `7d934a6`입니다.

**데모 확인 범위 (2026.12.01):** 프로필 페이지의 HTTP 200·HTML 응답을 확인했습니다.

프로필 저장 → 상태 분석·확인 → 경로 비교 → 상세 지도의 브라우저 이용 흐름과 GPS는 검증하지 못했습니다. 기존 자동화 결과는 현재 배포 버전의 전체 기능 검증과 구분합니다.
