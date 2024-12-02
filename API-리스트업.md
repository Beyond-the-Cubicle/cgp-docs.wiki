# 목차

1. [대략 시나리오](#1-대략-시나리오)
   - [리스트영역](#리스트영역)
   - [화면에서 위경도 입력 → POI 검색으로 변경](#화면에서-위경도-입력--poi-검색으로-변경)
   - [(백엔드 내) 거리 기반 주변 정류장 리스트 조회](#백엔드-내-거리-기반-주변-정류장-리스트-조회)
   - [주변 정류장들까지 일정시간 이내 도착할 수 있는 노선 및 소속 정류장 조회](#주변-정류장들까지-일정시간-이내-도착할-수-있는-노선-및-소속-정류장-조회)
   - [지도에 정류장들 핀 추가](#지도에-정류장들-핀-추가)

2. [대략 시스템 구성](#2-대략-시스템-구성)

3. [대략 API 명세](#3-대략-api-명세)
   - [1. 출근길 후보 노선 및 노선 하위 정류장 리스트 조회](#1-출근길-후보-노선-및-노선-하위-정류장-리스트-조회-리스트)
     - [request model](#request-model)
     - [response model](#response-model)
     - [CandidateRoute - 후보 노선](#candidateroute---후보-노선)
     - [CandidateStation - 후보 정류장](#candidatestation---후보-정류장)
   - [2. 특정 노선의 특정 정류장에서 특정 정류장으로의 운행정보](#2-특정-노선의-특정-정류장에서-특정-정류장으로의-운행정보-상세)
     - [request model](#request-model-1)
     - [response model](#response-model-1)

---

# 1. 대략 시나리오

<img width="936" alt="cgp_main_layout" src="https://github.com/user-attachments/assets/df471c38-09aa-463b-a60a-1b9bb66c6523">

<br>

이건 웹 브라우저입니다.

리스트영역
- 후보 노선 리스트
  - 특정 노선 찍으면 → 해당 노선에 소속된 후보 정류장들</li>
- 특정 정류장 상세에서 어떤 버튼 클릭하면 네이버지도에서 해당 정류장 검색으로 이동</p>
  - <a href="https://map.naver.com/p/search/%EB%8F%99%EC%95%88%EC%96%91%EC%84%B8%EB%AC%B4%EC%84%9C">https://map.naver.com/p/search/동안양세무서</a>


1. 화면에서 위경도 입력 → poi 검색으로 변경 (지도 내부에서 위경도 가지고 있음)
2. (백엔드 내) 거리기반 주변 정류장 리스트 조회
  - 디폴트 거리: 500m 이내
3. 주변 정류장들까지 일정시간 이내 도착할 수 있는 노선과 소속 정류장들 조회
  - 디폴트 시간상한: 30분 이내
  - 환승은 고려하지 않음
4. 지도에 정류장들 핀 추가
  - 노선별로 색깔 다르게
  - 추천의 기준을 만들어서 정렬하고 1,2,3 순위 정도를 핀포인트로 보여주기 (노선)
  - 추천의 기준으로는 노선을 비교할 수 있어야함!
    - 기준: 거리, 경유하는 정류장 수, 소요시간, 배차간격, 막차시간 → 가중치 → 점수</li>
  - 추천 요소들의 우선순위를 정할 수 있게

<br><br>

# 2. 대략 시스템 구성

<img width="1064" alt="cgp_architecture" src="https://github.com/user-attachments/assets/0c1bf17f-9fe6-4a50-b4ea-cfe31351a683">

<br><br>

# 3. 대략 API 명세

## 1. 출근길 후보 노선 및 노선 하위 정류장 리스트 조회 (리스트)

(TODO)
- 추천 대상 리스트만 응답에 포함하게 변경
  - score 기준으로 sort + pagination만 진행
- 페이징용 파라미터, 응답**
  - req: page(default=0), size(default = 10)
  - res: 수정 필요, 일단 CandidateRoutesResDto 참고
- 추천용 스코어도 응답에 포함
  - Score가 response에 필요한지..? 일단은 response 추가
- 추천 기준 요소들
  - 어떻게 request 받을지 고민이 더 필요함
  - 어떤 요소를 사용할지
  - 사용하는 요소들의 우선순위

### request model

| name | type | mandatory | description |
| ---- | ---- | --------- | ----------- |
| longitude | float | Y | 경도 |
| latitude | float | Y | 위도 |
| tripTimeUpperLimit | integer | N | 상한소요시간(분 단위)
default: 30분 |
| page | number | N | 페이지 번호 |
| size | number | N | 페이지 사이즈 |

### response model

| name | type | nullable | description |
| ---- | ---- | -------- | ----------- |
| totalRouteCount | integer | N | 선정된 노선 개수 |
| totalStartStationCount | integer | N | 선정된 출발 정류장 개수 |
| content | List<CandidateRoute> | N | 선정된 노선 정보 리스트 |
| totalPages | integer | N | 총 페이지 번호 |
| totalElements | integer | N | 총 컨텐츠 수 |
| empty | boolean | N | 데이터 존재 여부 |
| first | boolean | N | 시작 페이지 여부 |
| last | boolean | N | 마지막 페이지 여부 |
| number | integer | N | 페이지 번호 |
| size | integer | N | 페이지 사이즈 |

### CandidateRoute - 후보 노선

| name | type | nullable | description |
| ---- | ---- | -------- | ----------- |
| routeId | number | N | 노선 ID |
| routeName | string | N | 노선 이름 |
| minInterval | number | N | 최소 배차 간격 |
| maxInterval | number | N | 최대 배차 간격 |
| operationCount | number | Y | 운행 회수 |
| opertaionFirstTime | Date | Y | 첫차 시간 (기점기준) |
| operationLastTime | Date | Y | 막차 시간 (기점기준) |
| score | float | N | 추천 점수 |
| endStation | CandidateStation | N | 선정된 목적지 근처 도착 정류장 |
| startStations | List<CandidateStation> | N | 선정된 정류장 정보 리스트 |


### CandidateStation - 후보 정류장

| name | type | nullable | description |
| ---- | ---- | -------- | ----------- |
| stationId | integer | N | 정류장 ID |
| stationName | string | N | 정류장 이름 |
| longitude | float | N | 정류장 경도 |
| latitude | float | N | 정류장 위도 |

<br><br>

## 2. 특정 노선의 특정 정류장에서 특정 정류장으로의 운행정보 (상세)

GET /link?routeId=?&originStationId=?&destinationStationId=?

### request model

| name | type | nullable | description |
| --- | --- | --- | --- |
| routeId | integer | N | 노선 ID |
| originStationId | integer | N | 출발 정류장 ID |
| destinationStationId | integer | N | 목적지 정류장 ID |
|  |  |  |  |

### response model

| name | type | nullable | description |
| --- | --- | --- | --- |
| originStationId | integer | N | 출발 정류장 ID |
| originStationName | string | N | 출발 정류장 이름 |
| destinationStationId | integer | N | 도착 정류장 ID |
| destinationStationName | string | N | 도착 정류장 이름 |
| tripTime | integer | N | 운행 소요시간(분) |
| viaStationCount | integer | N | 경유 정류장 수 |

