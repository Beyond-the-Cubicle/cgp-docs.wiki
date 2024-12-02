# 목차

- [공공데이터 API 활용](#공공데이터-api-활용)
   - [서울시 버스노선 경로](#서울시-버스노선-경로)
      - [요청 예시](#요청-예시)
      - [응답 예시](#응답-예시)
   - [경기 버스노선 경로](#경기-버스노선-경로)
      - [요청 예시](#요청예시)
      - [응답 예시](#응답-예시-1)
- [API 스펙](#api-스펙)
   - [요청](#요청)
   - [응답](#응답)

---

# 공공데이터 API 활용

## 서울시 버스노선 경로

DOCS: https://www.data.go.kr/tcs/dss/selectApiDataDetailView.do?publicDataPk=15000193

API 호출 주소: http://ws.bus.go.kr/api/rest/busRouteInfo/getRoutePath

### 요청 예시

http://ws.bus.go.kr/api/rest/busRouteInfo/getRoutePath?serviceKey={serviceKey}&amp;busRouteId=100100264&amp;resultType=json

### 응답 예시

```json
{
   "comMsgHeader":{
      "responseTime":null,
      "requestMsgID":null,
      "responseMsgID":null,
      "returnCode":null,
      "errMsg":null,
      "successYN":null
   },
   "msgHeader":{
      "headerMsg":"정상적으로 처리되었습니다.",
      "headerCd":"0",
      "itemCount":0
   },
   "msgBody":{
      "itemList":[
         {
            "no":"1",
            "gpsX":"126.924894096",
            "gpsY":"37.331913063",
            "posX":"193344.72223539196",
            "posY":"425859.5044586938"
         },
         {
            "no":"2",
            "gpsX":"126.9249691979",
            "gpsY":"37.3319386556",
            "posX":"193351.37941483664",
            "posY":"425862.33923392836"
         }
         ...
      ]
   }
}
```

```xml
<ServiceResult>
	<comMsgHeader/>
	<msgHeader>
		<headerCd>0</headerCd>
		<headerMsg>정상적으로 처리되었습니다.</headerMsg>
		<itemCount>0</itemCount>
	</msgHeader>
	<msgBody>
		<itemList>
			<gpsX>126.924894096</gpsX>
			<gpsY>37.331913063</gpsY>
			<no>1</no>
			<posX>193344.72223539196</posX>
			<posY>425859.5044586938</posY>
		</itemList>
		<itemList>
			<gpsX>126.9249691979</gpsX>
			<gpsY>37.3319386556</gpsY>
			<no>2</no>
			<posX>193351.37941483664</posX>
			<posY>425862.33923392836</posY>
		</itemList>
		...
	</msgBody>
</ServiceResult>
```

<br><br>

# 경기 버스노선 경로

DOCS: https://www.data.go.kr/tcs/dss/selectApiDataDetailView.do?publicDataPk=15080662

API 호출주소: http://apis.data.go.kr/6410000/busrouteservice/getBusRouteLineList"


### 요청예시

https://apis.data.go.kr/6410000/busrouteservice/getBusRouteLineList?serviceKey={serviceKey}&amp;routeId=200000085&amp;resultType=json

### 응답 예시

```xml
<response>
	<comMsgHeader/>
	<msgHeader>
		<queryTime>2024-07-12 14:26:31.639</queryTime>
		<resultCode>0</resultCode>
		<resultMessage>정상적으로 처리되었습니다.</resultMessage>
	</msgHeader>
	<msgBody>
		<busRouteLineList>
			<lineSeq>1</lineSeq>
			<x>126.98899</x>
			<y>37.32155</y>
		</busRouteLineList>
		<busRouteLineList>
			<lineSeq>2</lineSeq>
			<x>126.98894</x>
			<y>37.32131</y>
		</busRouteLineList>
		...
	</msgBody>
</response>
```

<br><br>

# API 스펙

poi검색 후 버스노선 형상을 화면에 그릴 수 있도록 특정 노선의 경로 구성 좌표(WGS84) 리스트를 제공

GET /route/vertices

### 요청

| name | type | nullable | description |
| ---- | ---- | -------- | ----------- |
| routeId | integer | N | 노선 ID |
| region | string (enum) | Y | 해당 노선의 소속 지역 <br>- SEOUL or GYEONGGI<br>입력되지 않으면 서버 내에서 입력된 routeId 기준으로 DB 조회 |

### 응답

| name | type | nullable | description |
| ---- | ---- | -------- | ----------- |
| order | integer | N | 노선 경로 내 좌표 순서번호 |
| longitude | integer | N | 경도(WGS84 X) |
| latitude | integer | N | 위도(WGS84 Y) |


