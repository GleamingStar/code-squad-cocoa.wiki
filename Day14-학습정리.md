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
    - 유틸리티 함수 : 나만의 라이브러리를 만들어보자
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
    - 클로저 변수 ([Dico의 코드, 113번째 줄](https://github.com/ha3158987/CodeSquad-Cocoa/blob/master/daily_mission/20.11.16/class.js)), 스코프 체이닝
- 브라우저 호환성 [can i use.com](https://caniuse.com/)
- 소스 코드를 참고할 땐 모바일(의 신규서비스)에서 보자

## 미흡 사항
- 위의 alert 띄워쓰면 왜 코드블럭 선언 되는지 알아낼 것
- IT 메일링 서비스
- <http://Wanted.co.kr/>
- JS 위임
- 이벤트 캡쳐링,버블링,델리게이션,전파
    - 출제율 100%!
- 깃헙 commit 본문도 -* feat : 이런 식으로 분리할 것
- study/숫자야구게임.js 리팩토링 - 들여쓰기 줄이기
- todo.js 
    - 유틸함수 _ 라이브러리화 시도하기
    - addTodo div태그대신 li태그 도입
    - #list -> ul? container?
    - CSS 선택자 html태그 대신 되도록 class, id
- git commit --amend & vim에디터 조작법



    