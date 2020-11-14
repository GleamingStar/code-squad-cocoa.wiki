# Day7

## 금일 강의
- 마스터즈 코스

- Hash
    - iteration을 안 돌리고도 값 탐색이 가능
    - 다른 자료구조(정렬 따위의)의 시간복잡도는 어떨까
    - JS의 object는 배열처럼 처리되는데 map은 다르다. 그러면서도 별 차이가 없다고하신다??
        - map vs object performance test [참고](https://medium.com/@wdjty326/javascript-es6-map-vs-object-performance-%EB%B9%84%EA%B5%90-7f98e30bf6c8)
    - Hashmap 의외의 곳에서 충돌방지 알고리즘을 쓸 곳은 어디가 있을까?

- OOP / ES Classes
    - 변경을 했을 때 서로 영향을 덜 주게
    - 디자인 패턴
        - 강한 결합 대신 느슨하게 할 방법!
        - MVC, MVVM, MVP 등
    - 메서드를 잘게 쪼갤 때 기준점 - 테스트하기 용이한가?
    - ES6 Class에서 constructor 강제 아니더라? 인자값 안 넣을 거면 다 뻬자
    - 숫자를 최대한 변수 선언해서 빼자
        - 매직넘버 - 이게 무슨 숫자인지 보는 사람이 몰라


## 미흡점? 모르던 점? 개선 사항

- linked list!!!!!!!!!!!!!!!
    - 2차원 배열? arraylist? nextnode? chaining?
    - [egoing 생활코딩 강의](https://www.opentutorials.org/module/1335/8821)
- VScode addon prettier - 써도 되나? 쓰다가 버릇나빠지나?
- 해시맵 resize 구현할 방법
- 비동기 / [async? await?](https://github.com/GleamingStar/Study/issues/11)
- 해시 외의 자료구조
     - 책 - 누구나 자료구조와 알고리즘 살까말까
- delete 써도 되나? 더 알아볼 것
- binary search
- 다른 언어에서의 해시맵 구현방식
- constructor 내부에 인자로받은 값 말고 다른 프로퍼티 넣는 게 낫나?
- github저장소 내부에서 파일이름 소문자 <-> 대문자 변경 방법!!!
    - 깃은 대소문자를 구분 못해서 새파일로 밀어 줘야 반영된다
        - git mv --force 대체할_옛날파일 새파일 이런식으로 커밋 후 푸시