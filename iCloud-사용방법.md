## CloudKit 사용방법
## Reference
- [iCloud Design Guide](https://developer.apple.com/library/archive/documentation/General/Conceptual/iCloudDesignGuide/Chapters/Introduction.html#//apple_ref/doc/uid/TP40012094-CH1-SW1)
- [CloudKit Quick Start](https://developer.apple.com/library/archive/documentation/DataManagement/Conceptual/CloudKitQuickStart/Introduction/Introduction.html)

## 여러가지 종류의 iCloud 스토리지
1. Key-value storage : 환경설정, 세팅, 간단한 앱 상태같은 개별적인 값을 저장하기 위함.
2. iCloud document storage: 워드프로세싱 문서, 그림 같은 사용자가 볼 수 있는 파일기반의 정보와 그리고 복합적인 앱상태를 저장하기 위함.
3. CloudKit storage: iCloud에 당신 자신의 구조화된 데이터를 관리하고 당신의 사용자간에 데이터를 공유하기 위함.
4. ~~Core Data storage: shoebox 스타일 앱과 서버기반, 구조화된 콘텐트를 위한 멀티디바이스 데이터베이스 솔루션을 위한 코어 데이터 스토리지. 
 iCloud Core Data 스토리지는 iCloud document 스토리지에 기반해 설계되고 같은 iCloud APIs를 채용한다.~~ (The use of iCloud with Core Data has been deprecated)
