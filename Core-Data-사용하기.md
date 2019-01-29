# Core Data
* Core Data는 영구저장을 위해 SQLite 를 사용합니다.
* Core Data는 데이터베이스 역할을 할 수 있으나 데이터베이스는 아닙니다.
* SQLite에서 지원하는 검색, 정렬 등을 지원하지만 일부 기능은 지원하지 않습니다.

## 프로젝트 생성 및 모델 구조 생성
* Project 생성 시에 Use CoreData를 체크하여 사용하면 **xcdatamodeld** 파일이 생성되며, 이 파일에서 사용할 Entity들을 정의할 수 있습니다.
* xcdatamodeld는 여러 파일로 나누어 사용할 수 있습니다.

## 작성한 파일에 대한 설명
* **CoreDataStack** : 영속성 유지와 관련된 데이터를 다룹니다. 데이터 저장에 사용되는 context나 저장할 URL등을 다룹니다.
* **EntityService** : 각 엔티티 별 필요한 API 를 정의한 클래스입니다.
* **SampleCoreDataViewController** : Journal Entity를 추가하고 삭제하고 보여주는 ViewController입니다.
    * NSFetchedViewController 를 사용하여 데이터가 업데이트 될 때마다 tableView에 동작을 수행하도록 합니다.
    * 계속 추가하다 보면 두번째 줄에 계속 더해지는 오류가 있습니다. ㅜㅜ

기본적으로 TableView와 함께 사용할 거라면 NSFetchedViewControllerDelegate 를 사용하는 것이 간편합니다.

그 외의 경우가 있을지 몰라서 Service class를 남겨두었습니다.
사용방식은 Service Test File을 참고해주세요.

## 참고링크
[CoreData vs DBMS](https://www.letmecompile.com/%EC%BD%94%EC%96%B4%EB%8D%B0%EC%9D%B4%ED%84%B0core-data%EC%99%80-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4%EC%9D%98-%EC%B0%A8%EC%9D%B4/)
[Apple CoreData Programing Guide](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/CoreData/index.html#//apple_ref/doc/uid/TP40001075-CH2-SW1)