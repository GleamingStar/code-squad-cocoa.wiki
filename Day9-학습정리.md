# Day9

## 금일 학습 내용

- 그룹 피어 세션
    - Kyle : 
        - JSON.stringify(_,_,'\t') : 들여쓰기에 쓰일 공백 개수, string이나 number를 받는다. \t 는 탭을 의미
        - 재귀 함수 테스트할 때 node,head속성 넣고 breakpoint잡고 두 속성을 살펴보면 편하다
    - Young :
        - 변수 선언은 [L_B,R_B,COMMA,BLANK] = ['['.']',',',' '] 이렇게도 된다
        - template literal에서 .green, .blue등의 속성을 넣을 수도 있다
        - if else문을 ? : ? : ? : 식으로도 표현 가능하다
            - crong이 복잡할 땐 삼항연산자 쓰지 말라고 한다. 조건이 복잡할 때를 말한건가
- Design & Code를 해라
    - 디자인이 떠오르면 일단 빨리 코드 짜보자
    - 완벽한 디자인은 구현에 의해 완성된다
    - 너무 복잡하면 패턴을 찾거나 / 문제를 단순화하거나
    - 주말에 다시 짜보자;;
- Linting : 문법 검사 ??
- Parsing 과정 : tokenizer - lexer - parser
- 페어 프로그래밍 - 드라이버/네비게이터 , 타이퍼
     - 남의 사고를 훔친다
- 절차적 사고로 복잡도를 이해해서 프로그램을 잘게 나누자?
- Prototype & this
    - bind(), call(), apply()
    - 디버깅으로 this값을 확인해보자
    - ? constructor에 프로퍼티 있어도 이번엔 별말씀 없으신데



## 알아볼 것
- react? lit-html???
- VSC 단축키들
    - % - 닫는괄호알려줌?
- node 객체 다시 알아보기
- 정규표현식의 \d 익숙해지기
- try catch thorw??
- 하노이탑?
- eval() : 악마의 힘, 쓰지마
- 깃헙에서 마크다운 문서 작성할 때 tab누르면 들여쓰기 되던데 지금은 아래칸으로 넘어가네 어떤 조건에서 됐던거지