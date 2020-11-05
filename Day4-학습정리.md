# Day 4

## 금일 강의 내용 및 한 것?

- 생성자 함수 / 생성자 패턴
    - 생성자 패턴의 단점 : 메모리 점유 -> prototype으로 극복 -> 이를 다시 ES2015 Class로 극복
- module, component?
    - module
        - 독립적, 객체 단위의 것들이 많다. 커피숍의 바리스타/캐셔/서빙?
    - component
        - 결합? 재사용? UI에서도 쓰임
- XSS(Cross Side Script)
    - ????????????????????????????????????????????????????
- 디버그
    - conditional breakpoint : 특정 조건 하에서만 멈추는 브레이크포인트
---
### 설계
 - 남들처럼 코드를 끄적거리는 게 아니라 종이에 패턴같은 걸 써보며, 디자인을 하며 내가 생각해내는 훈련을 하자
 - 순차적 프로그래밍을 하자! 마구잡이로 적다보면 거기서 패턴을 발견할 수 있다.
 - 가설 - 검증 - 디버그 - 가설 - 검증....  ~Code and Fix~ _**Design and Code**_
      - 키보드 소리가 안나는 코딩! 화이트보드, 공책 따위를 쓰자
### 프로그래밍 연습 
 - 시간 정하기
     - 왜? 면접이 그래!
 - 다시 풀기
     - 시간 단축 체크
     - 다른 코드로 짜게 될텐데 그 코드를 확인하자
 - 정리하기
---
- Scope
    - function scope....  block scope가 새로 생겼다
- forEach
    - reduce 만들다 터졌으면 forEach 먼저 구현해보자
    - 표현력의 향상!(함수를 따로 구현하며 짧게?) -> 자바스크립트의 많은 특성이 담겨있다.
    - 일급 객체도 같이 공부할 것
- UI
    - HTML? CSS?
- Concat & Push - mutable & immutable
    - mutable -
    - immutable - map,filter
        - [1,2,3].map(foo).filter(bar).forEach(baz);
        - method chaining
- 함수합성?
    - debug하기 용이한 코드는 아니다
- 복잡도 계산 - big O notation
    - [lisa su가 찾아준 페이지](https://feel5ny.github.io/2017/12/09/CS_01/)
- reduce
    - 끝까지 만들어!!
    - 일단 사용하며 익숙해진 다음에 만들어보자
    - 새로운 타입의 무언가가 나온다
- False
    - 빈문자열, null, undefined, NaN

## 미흡점? 알아야할 것?
- Array.from()
- 생성자 안에 인자로 객체 넣기(Beemo)
- 사용안하는 인자는 _로 (컨벤션?)
- for문 안에서 i++대신 i+= people 처럼 해보기(goody)
- Alt + shift + F !!!! (lisa su)
- sort()
- for in VS for of
    - iteration?????????????
- 변수 넣을 때 arr처럼 넣지말자
    - 변수에서 의도를 파악할 수 있게!!
- arrow function return없는 함수도 짜보는 연습
- fetch()
- JinsooApp.js toString() 안쓰고 변환하기!!
- 람다표현식??????