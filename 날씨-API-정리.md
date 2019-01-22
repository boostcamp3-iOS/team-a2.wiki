# [A2] 날씨 API

## [https://darksky.net](https://darksky.net/)

---

- API Key

    cc803bd0a19148aac2e048eef92fb0cc

    ---

- Time Machine Request
    - https://api.darksky.net/forecast/[key]/[latitude],[longitude],[time]

    - 적용
        - **원하는 위치의 날씨를 가져온다(위도:lat, 경도:lon 필요)**
            - 사진이 있는 경우
                - EXIF에 담긴 정보로 위치 확인
                    - 사진이 여러 장일 경우 + 위치가 다를 경우 첫 사진 기준으로 하기
            - 사진이 없는 경우
                - 사진이 없는 경우에도 위치와 날씨를 포함 시켜야 함
                - 방법1. CoreLocation를 사용하여 현재 위치를 가져옴
                    - 어제 일기를 쓰는 경우에 현재 위치가 필요없음
                - 방법2. 수동으로 위치를 삽입함
                    - 검색창 필요
                    - MapKit 사용
                        - [https://stackoverflow.com/questions/43052172/can-i-do-a-location-search-in-swift-without-using-the-map](https://stackoverflow.com/questions/43052172/can-i-do-a-location-search-in-swift-without-using-the-map)

    ***사진과 현재 위치가 다른 경우 사용자에게 선택지를 주자!***

    - 주의사항
        - 1000회/일 API request 제한
        - JSON 첫 객체만 보면 됨 - 나머지는 파라미터에서 1시간씩 쉬프트 되는 데이터
        - 네트워크 데이터 통신은 기본적으로 비동기로 처리되기 때문에 데이터를 가져오는 시점과 사용되어지는 시점을 고민하여 UI를 업데이트할 시점을 고민 해야 한다고 함
        - 고위도에서 일몰/일출 시간 사용시 데이터가 없을 수 있음
        - 항상 시간 단위의 24시간 데이터가 제공되는게 아님(23~25시간)

- 날씨 icon

    clear-day, clear-night, rain, snow, sleet, wind, fog, cloudy, partly-cloudy-day, or partly-cloudy-night

- 샘플: https://api.darksky.net/forecast/cc803bd0a19148aac2e048eef92fb0cc/37.497072,127.02857770000003,1548118800

![ㄲ](https://www.notion.so/A2-API-d14820cb6a564616ac782ae35c9cdd43#afad65e78f1d4e7d83bd77abfeadc775)
- 참고
    - 오픈소스
        - [https://github.com/sxg/ForecastIO](https://github.com/sxg/ForecastIO)
        - [https://github.com/loopwxservices/WXKDarkSky](https://github.com/loopwxservices/WXKDarkSky)

- Swift. OpenWeather API 사용하기
[https://devmjun.github.io/archive/OpenWeather](https://devmjun.github.io/archive/OpenWeather)![](https://www.notion.so/A2-API-d14820cb6a564616ac782ae35c9cdd43#afad65e78f1d4e7d83bd77abfeadc775)