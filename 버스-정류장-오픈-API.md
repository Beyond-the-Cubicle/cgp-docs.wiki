



---

# 경기도 버스

참고: https://data.gg.go.kr/portal/data/service/selectServicePage.do?page=1&rows=10&sortColumn=&sortDirection=&infId=GDKWAGWYRKJYIRVX110226832213&infSeq=3&order=&loc=

<br>

## 요청 예시

`https://openapi.gg.go.kr/BusStation?Key={Key}&Type=json&pIndex=1&pSize=10`


<br>

## 응답 예시

```json
{
   "BusStation":[
      {
         "head":[
            {
               "list_total_count":34585
            },
            {
               "RESULT":{
                  "CODE":"INFO-000",
                  "MESSAGE":"정상 처리되었습니다."
               }
            },
            {
               "api_version":"1.0"
            }
         ]
      },
      {
         "row":[
            {
               "SIGUN_NM":"광주시",
               "SIGUN_CD":"41610",
               "STATION_NM_INFO":"검복리마운틴앞",
               "STATION_ID":"234000706",
               "STATION_MANAGE_NO":"38702",
               "STATION_DIV_NM":"노변정류장",
               "JURISD_INST_NM":"경기도 광주시",
               "LOCPLC_LOC":null,
               "ENG_STATION_NM_INFO":"Geombok-ri Mountain",
               "WGS84_LOGT":"127.2114833",
               "WGS84_LAT":"37.4617833"
            },
            {
               "SIGUN_NM":"광주시",
               "SIGUN_CD":"41610",
               "STATION_NM_INFO":"남한산성마을회관",
               "STATION_ID":"234000705",
               "STATION_MANAGE_NO":"38703",
               "STATION_DIV_NM":"노변정류장",
               "JURISD_INST_NM":"경기도 광주시",
               "LOCPLC_LOC":null,
               "ENG_STATION_NM_INFO":"Namhansanseong Community Center",
               "WGS84_LOGT":"127.1874333",
               "WGS84_LAT":"37.4774667"
            },
            {
               "SIGUN_NM":"광주시",
               "SIGUN_CD":"41610",
               "STATION_NM_INFO":"망월사.장경사",
               "STATION_ID":"234000703",
               "STATION_MANAGE_NO":"38704",
               "STATION_DIV_NM":"노변정류장",
               "JURISD_INST_NM":"경기도 광주시",
               "LOCPLC_LOC":null,
               "ENG_STATION_NM_INFO":"Mangwolsa, Janggyeongsa",
               "WGS84_LOGT":"127.1937833",
               "WGS84_LAT":"37.4741"
            }
         ]
      }
   ]
}
```

<br><br>

# 서울 버스

참고: https://data.seoul.go.kr/dataList/OA-21231/S/1/datasetView.do

<br>

## 요청 예시

`http://openapi.seoul.go.kr:8088/{API_KEY}/json/tbisMasterStation/1/2`

<br>

## 응답 예시

```json
{
   "tbisMasterStation":{
      "list_total_count":12806,
      "RESULT":{
         "CODE":"INFO-000",
         "MESSAGE":"정상 처리되었습니다"
      },
      "row":[
         {
            "STTN_ID":"100000001",
            "STTN_NM":"종로2가사거리",
            "STTN_TYPE":"중앙차로",
            "STTN_NO":"01001",
            "CRDNT_Y":37.569806,
            "CRDNT_X":126.987752,
            "BUSINFO_FCLT_INSTL_YN":"설치   "
         },
         {
            "STTN_ID":"100000002",
            "STTN_NM":"창경궁.서울대학교병원",
            "STTN_TYPE":"중앙차로",
            "STTN_NO":"01002",
            "CRDNT_Y":37.579433,
            "CRDNT_X":126.996521,
            "BUSINFO_FCLT_INSTL_YN":"설치   "
         }
      ]
   }
}
```

# TAGO (전국 버스)

참고: https://www.data.go.kr/tcs/dss/selectFileDataDetailView.do?publicDataPk=15067528

<br>

## 요청 예시

`https://api.odcloud.kr/api/15067528/v1/uddi:eb02ec03-6edd-4cb0-88b8-eda22ca55e80?page=1&perPage=2&serviceKey={serviceKey}`

<br>

## 응답 예시

```json
{
  "currentCount": 2,
  "data": [
    {
      "경도": "128.83092600",
      "관리도시명": "안동",
      "도시명": "경상북도 안동시",
      "도시코드": 37040,
      "모바일단축번호": 540076,
      "위도": "36.52432500",
      "정류장명": "신덕1리",
      "정류장번호": "ADB354000076",
      "정보수집일": "2023-10-16"
    },
    {
      "경도": "128.87639000",
      "관리도시명": "안동",
      "도시명": "경상북도 안동시",
      "도시코드": 37040,
      "모바일단축번호": 540077,
      "위도": "36.48444400",
      "정류장명": "나천",
      "정류장번호": "ADB354000077",
      "정보수집일": "2023-10-16"
    }
  ],
  "matchCount": 204209,
  "page": 1,
  "perPage": 2,
  "totalCount": 204209
}
```