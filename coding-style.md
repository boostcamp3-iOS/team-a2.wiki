1. [swift lint 사용](https://github.com/realm/SwiftLint)
2. [swift api 가이드1](https://gist.github.com/godrm/d07ae33973bf71c5324058406dfe42dd)과 [swift api 가이드2](https://github.com/raywenderlich/swift-style-guide)를 기본으로 한다.
3. guard let : return 동작이 없을 경우 한줄로 작성
4. 함수 첫번째줄 중괄호 한칸 띄워서 작성
5. 함수 사이에만 한줄 띄우기, 함수 내부에는 빈 줄을 작성하지 않는다.
6. delegate 프로토콜은 extention으로 작성하고 함수명은 해당 클래스명으로 작성
7. 주석 한글로 작성하기
8. 커밋 한글로 작성하기
9. 기능 단위로 스토리보드를 나눠서 사용


Example
``` swift
class ViewController: UIViewController {
   //MARK: - Properties
   //MARK: IBOutlets

   //MARK: Private Properties

   //MARK: - Methods
   //MARK: Override Methods
   //MARK: Private Methods

   //MARK: IBActions
}

//MARK: - Extensions
//MARK: UIScrollViewDelegate
//MARK: UITableViewDelegate
```


