# Day14

## 학습 내용
- 선택자 : DOM구조에 의존하는 선택자 문법을 쓰면 깨질 위험이 높다
- HTML 태그
    - Id: 이름을 더 구체적으로!, 클래스로 완전 대체하는 경우도 있다
        - camel표기법 대신 -, _ 를 더 많이 쓴다
    - 가급적이면 의미가 있는 태그를 쓰자 (접근성)
    - wrap, container 같은 class명을 많이 쓴다
- CSS
    - rem / em 둘 다 써보며 차이점을 체득할 것
    - 배치
        - positon, float, Boxmodel, clear....
    - 
- JavaScript
    - 디자인패턴
        - 모델 따위에 주석으로 역할을 명시
        - 그 후 호출관계를 그려서 흐름을 보자
    - 메서드 명 : 동사 명사 조심!
        - 변수는 명사, 함수는 무엇인지 동사로
        - add/delete, remove : 데이터 조작, render...
    - event 변수명 -> eventHandler / eventListener
    - 대부분의 리팩토링은 중복에서부터 시작한다
    - 인자
        - default parameter : (foo, bar = baz)
        - destructuring : {prop}
        - rest parameter : ...arr (spread operator 조심!)
    - 유틸리티 함수
<pre>
<code>
const _ = {
  $(selector, base = document) {
    return base.querySelector(selector)
  }
}
const input = _.$("#input");
</code>
</pre>
    - alert = 낡음
    - 클로저변수[Dico의코드,113번째줄](https://github.com/ha3158987/CodeSquad-Cocoa/blob/master/daily_mission/20.11.16/class.js)
- 스코프 체이닝
- 브라우저 호환성 [can i use.com](https://caniuse.com/)


    