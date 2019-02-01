### ## 이 페이지는 https://kangax.github.io/compat-table/es6/#ie11 의 내용을 참고로 ES6 기능들 중 IE11에서 지원하지 않는 것들을 별도로 정리한다.

### ## 물론 위 링크에서 하나하나 확인이 가능하지만, sample code를 기반으로 정리하는 것이 필요해 보여서 시작함.

- [const와 관련한 IE의 미지원 기능들](#const)
- [for in의 cursor를 const로 선언 불가능](#const_for_in)
- [for of의 cursor를 const로 선언 불가능](#const_for_of)

***
## [const]()
const는 let과 동일한 block scope를 가지며, 상수를 선언과 할당이 하나의 코드에서 함께 처리되어야 한다.
const로 선언하는 상수는 다른 프로그래밍 언어에서와 마찬가지로 모두 대문자를 이용한다.

    const KOREA; // error  
    const REPUBLIC_OF_KOREA = 1; // pass
IE11도 const와 관련한 대부분의 기능들은 지원하지만 아래의 몇 가지는 지원하지 않는다.  


### [const_for_of]()

**for of Loop내부에서 cursor를 const로 선언하는 방식**

    let num = [10,20,30,40];
    for(const value of num) {
      console.log(value);
    }

### [const_for_in]()

**for in Loop내부에서 cursor를 const로 선언하는 방식**  

    let num = [10,20,30,40];
    for (const value in num) {
      console.log(value);
    }

**for in Loop기능에 대한 일반적인 설명**

for in 구문은 배열의 경우에는 index, 객체의 경우에는 key값을 하나씩 순회한다.
즉, 위 예제와 같이 배열을 for in으로 접근하면 배열 내부의 값들이 아닌 cursor값인 0, 1, 2, 3이 사용된다.
  
    let obj = {
      a : 1,
      b : 2,
      c : 3
    }
    for(const value in obj) {
      console.log(value);
    }

이를 실행시키면 a, b, c가 출력된다.