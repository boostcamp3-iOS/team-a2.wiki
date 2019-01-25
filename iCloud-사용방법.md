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

## iCloud에 저장해도 되는 것들과 저장하지 말아야 할 것들
* iCloud에 저장해도 되는 것들:
    * 사용자 문서
    * 사용자가 생성한 데이터를 담고있는 앱에 한정된 파일
    * 환경설정과 앱 상태(key-value 스토리지사용- 사용자의 iCloud 스토리지 할당량에 불리하게 여겨지지 않는것들)
    * SQLite 데이터베이스변경사항로그파일 ( SQLite 데이터베이스의 저장파일은 iCloud에저장하면 안된다)
*  iCloud에 저장하지 말아야 할 것들:
    * 캐시파일
    * 임시파일
    * 앱이 생성하고 재생성 할 수 있는 App support 파일
    * 용량이 큰 다운로드된 데이터파일

## CloudKit 활성화하기
1. CloudKit을 사용하기 전에 Xcode 프로젝트에서 앱의 타겟이 iCloud와 Cloudkit을 사용하도록 활성화 해야한다.(Apple developer program에 가입되어 있어야 iCloud를 사용 할 수 있다.)
2. Xcode를 사용해서 클라우드킷을 설정하면 Xcode는 entitlements(자격) 파일을 앱에 추가하고 앱의 번들ID를 기반으로한 디폴트 컨테이너를 사용하도록 설정한다.
3. 추가적인 컨테이너를 생성할 수 있고 그 컨테이너를 다른앱과 공유할 수도 있다.
4. Xcode가 해당 컨테이너를 생성하자마자 CloudKit Dashboard 웹 툴(웹페이지)로 그것에 접근할 수 잇게된다.
> [Enabling CloudKit in Your App](https://developer.apple.com/library/archive/documentation/DataManagement/Conceptual/CloudKitQuickStart/EnablingiCloudandConfiguringCloudKit/EnablingiCloudandConfiguringCloudKit.html#//apple_ref/doc/uid/TP40014987-CH2)
