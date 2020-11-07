# Day 5

## 금일 내용
- 백준 알고리즘 문제
- reduce()
- [iterator와 iterable](https://jeong-pro.tistory.com/121), [MDN](https://developer.mozilla.org/ko/docs/Web/JavaScript/Guide/Iterators_and_Generators)
    - for in이 속성의 이름을 통해 돈다면(return index), for of는 속성의 값을 통해 돈다(return value)
    -> 배열에서 for in문을 지양하자
    - 반복 가능한 객체 : 배열, map, set, 인수 객체 등
- [rest parameter](answerArray.length === number * person)
    - arguments 객체
        - 유사배열객체 : iterable, length값을 알 수 있음, 배열의 메서드 사용 불가, arrow function 불가
    - rest 객체? 배열
        - 배열, Spread 연산자(...)조심!, 항상 마지막 파라미터로 받아야 함

## 미흡점? 알아야할 것?
- require('fs') [fs](https://opentutorials.org/module/938/7373) + readline
- process.stdin/stdout
- sort()
- 람다표현식?
- fetch?
- Object.values() / keys()
- 반복문에서의 continue
- Beemo님의 2-4 2-5 분석
- 1031스터디 todoapp setTimeout쓸 때 왜 바인드 안하면 에러났을까? 내부함수인가? 메소드인데도 함수 실행안의 함수니까 내부함수로치나? 내부함수에서 호출하면 this가 윈도우에 걸리니까? 커링? curry()??
    - arrow function의 lexical scope를 이용해서 바인딩 없이 쓰는 방법이 없을까? 메소드선언을 할 때 arrow function으로 하더라도 지금도 메소드로 선언했으니 별 차이 없지않을까? 불러오면 한 쪽은 아무튼 함수지만 한쪽은 arrowfunction함수니까 바인딩이 되나?그래도 상위객체가 settimeout의 window객체 아냐? settimeout-TodoApp-showstatus니까 todoapp으로 걸리나?
    - https://kim-solshar.tistory.com/57 4번 메소드선언시에 arrow function을 쓰면 안된다고 할 때 왜 상위객체가 const person이 아니라 window지?