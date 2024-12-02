
Http Method: GET

Path: /link/between-origin-and-destination

<br>

# Request Params

| 이름 | 타입 | 필수여부 | 설명 |
| --- | --- | ----- | --- |
| region | string | O | 해당 노선 소속 지역<br>SEOUL or GYEONGGI |
| routeId | number | O | 노선 ID |
| originStationId | number | O | 출발 정류장 ID |
| destinationStationId | number | O | 도착 정류장 ID |

<br><br>

# Response Body

| 이름 | 타입 | nullable | 설명 |
| --- | --- | -------- | --- |
| originStationId | number | X | 출발 정류장 ID |
| destinationStationId | number | X | 도착 정류장 ID |
| route | GetRouteResponseDto | X | 노선 정보 |
| verticesOnRoutePath | List<RouteVertex> | X | 출발-도착 정류장 사이 운행구간 좌표 정보 |
| routePathStations | List<RoutePathStation> | X | 출발-도착 정류장 사이 정류장 정보 |
| viaStationCount | number | X | 출발-도착 정류장 사이 정류장 개수 |

<br>

## GetRouteResponseDto

| 이름 | 타입 | nullable | 설명 |
| --- | --- | -------- | --- |
| routeId | number | X | 노선 ID |
| name | string | X | 노선 이름 |
| minInterval | string | O | 최소배차간격 |
| maxInterval | string | O | 최대배차간격 |
| firstTime | string | O | 첫차 시간 |
| lastTime | string | O | 막차 시간 |
| startStationName | string | O | 기점 정류장 이름 |
| endStationName | string | O | 종점 정류장 이름 |

<br>

## RouteVertex

| 이름 | 타입 | nullable | 설명 |
| --- | --- | -------- | --- |
| order | number | X | 구간 내 순서번호 |
| longitude | number | X | 경도 |
| latitude | number | X | 위도 |

<br>

## RoutePathStation

| 이름 | 타입 | nullable | 설명 |
| --- | --- | -------- | --- |
| stationId | number | X | 정류장 ID |
| stationName | string | X | 정류장 이름 |
| longitude | number | X | 경도 |
| latitude | number | X | 위도 |


# 요청 예시

```
curl --location 'http://localhost:3000/link/between-origin-and-destination?region=SEOUL&routeId=100000017&originStationId=101000310&destinationStationId=100000403'
```


# 응답 예시

```json
{
    "test": "야호",
    "code": 200,
    "success": true,
    "data": {
        "originStationId": "101000310",
        "destinationStationId": "100000403",
        "route": {
            "routeId": "100000017",
            "name": "TOUR11",
            "minInterval": "40",
            "maxInterval": "40",
            "firstTime": "0930",
            "lastTime": "1710",
            "startStationName": "동대문디자인프라자",
            "endStationName": "동대문디자인프라자"
        },
        "routePathStations": [
            {
                "stationId": "100000400",
                "stationName": "청와대",
                "longitude": 126.97376,
                "latitude": 37.582685
            },
            {
                "stationId": "100000401",
                "stationName": "통인시장",
                "longitude": 126.971332,
                "latitude": 37.579119
            },
            {
                "stationId": "100000402",
                "stationName": "세종문화회관",
                "longitude": 126.977035,
                "latitude": 37.573212
            },
            ...
        ],
        "verticesOnRoutePath": [
            {
                "order": [
                    "89"
                ],
                "longitude": [
                    "126.992561"
                ],
                "latitude": [
                    "37.566427"
                ]
            },
            {
                "order": [
                    "90"
                ],
                "longitude": [
                    "126.992051"
                ],
                "latitude": [
                    "37.5664"
                ]
            },
            ...
        ],
        "viaStationCount": 10
    }
}
```
