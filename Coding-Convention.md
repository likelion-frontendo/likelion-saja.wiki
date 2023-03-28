# 💻 Coding Convention
## 공통

- 변수를 선언할 때는 var을 사용하지 않고, const와 let을 사용한다.
- 기본 depth는 2이고, 4를 넘어가지 않도록 주의하자. depth가 4를 넘어서면 함수를 통해 나누도록 한다.
- 함수는 하나의 기능만을 수행한다.
- 반복되는 코드는 줄인다.
- 개발을 하다 오류가 발생했을 경우 대충 넘어가지 않고, 깃이슈를 남겨서 기록한다.
- 개발을 하다 모르는 게 있다면 15 - 20분 구글 검색 이후 깃이슈로 질문을 남긴다.
- 주석은 자유롭게 쓰지만 PR을 할 때는 지우고 한다.
- sign in과 sign up과 같이 단어의 묶음으로 이뤄진 단어는 카멜케이스를 활용해 signIn, signUp으로 작성한다.
- 세미콜론은 필수다.
- 함수를 생성할 때는 function 키워드로 작성이 기본이며 화살표 함수를 사용했을 경우 그 이유를 명시한다.
- 함수 이름을 작성할 때 접두사는 함수의 목적과 반환값을 고려해서 작성한다.
- 삼항 연산자는 필요한 경우에만 사용한다.
- export를 할 때는 export default가 아닌 export를 사용한다.
1. 카멜 케이스을 사용한다.

## Naming

- 컴포넌트는 PascalCase를 사용한다.
- 상수명은 SCREAM_SNAKE_CASE를 사용한다.
- 클래스나 생성자 함수명은 PascalCase를 사용한다.
- 이름은 직관적으로 작성한다.
- 이벤트 핸들러는 on + 함수명 +  Handler로 작성한다.

# HTML

- 들여쓰기는 공백(space) 2문자를 사용한다.
- 속성값에는 반드시 큰따옴표(`""`)를 사용한다.
- `selected`, `disabled`, `checked` 등의 Boolean 속성은 값을 따로 명시하지 않는다.
- 가능하다면 불필요한 태그 작성을 피한다.
- 목적에 맞는 HTML 태그를 사용한다. 예를 들어 제목을 나타낼 경우 `<h>` 태그, 문단을 나타낼 경우 `<p>` 태그, 링크를 나타낼 경우 `<a>` 태그 등을 사용한다.

# CSS

- 들여쓰기는 `공백 2문자`를 사용한다.
- 가독성을 위해 선언 블록을 여는 중괄호(`{`) 앞에는 `공백 1문자`를 공백으로 넣고 닫는 중괄호(`}`)는 새로운 행에 배치한다.
- 선언 시 `:` 이후 공백 1문자를 추가한다.
- 스타일은 정확한 디버깅을 위해 한 줄에 속성을 하나씩 표시한다.
- 다중 선택 시 한 줄에 선택자를 하나씩 표시한다.
- 모든 스타일 선언 뒤에는 세미콜론을 붙인다.
- 숫자 0 값 이후에는 불필요한 단위를 작성하지 않는다.
- border가 없을 경우 `none`대신 `0`을 사용한다.
- 선택자 길이를 짧게 유지하고 최대 3개 이상 넘지 않게 제한한다. 부모 선택자를 표시해야 한다면 `꼭 필요한 경우`에만 작성한다.
- `padding`, `margin`, `font`, `background`, `border`, `border-radius` 등 축약형 사용이 가능한 프라퍼티는 가능한 한 축약형을 사용한다. 하지만 불필요하게 축약형을 과용하는 것은 피한다.

# JS

- `카멜 케이스`을 사용한다.
- 상수는 영문 대문자 스네이크 표기법(Snake case)를 사용.
- 변수, 함수에는 카멜 케이스을 사용한다.
- 정규표현식은 `r`로 시작한다.
- 이벤트 핸들러는 `on`으로 시작한다.
- 반환 값이 불린인 함수는 `is`로 시작한다.
- 배열은 복수형 이름을 사용한다.
- 값이 변하지 않는 변수는 `const`를, 값이 변하는 변수는 `let`을 사용하여 선언한다. `var`는 절대로 사용하지 않도록 한다.
- const를 let 보다 위에 선언한다.
- 배열과 객체는 반드시 `리터럴`로 선언한다.
- 배열 복사 시 `전개구문연산자`를 사용한다.
- 배열의 요소중 하나라도 줄 바꿈이 있다면 배열 안의 요소는 일관되게 모두 줄 바꿈을 해주어야 한다.

## CSS

숫자 0 값 이후에는 불필요한 단위를 작성하지 않는다.

```css
margin: 1px 0 2px 0;
padding: 0;
```

padding, margin, font, background, border, border-radius 등 축약형 사용이 가능한 프러퍼티는 가능한 한 축약형을 기본으로 가져가지만, 남발할 필요는 없다.

## 선언과 할당

값이 변하지 않는 변수는 const를, 값이 변하는 변수는 let을 사용하여 선언한다. var는 절대로 사용하지 않도록 한다.

[[no-var - ESLint - Pluggable JavaScript Linter](https://eslint.org/docs/latest/rules/no-var)](https://eslint.org/docs/latest/rules/no-var)

const는 let보다 위에 선언한다.

```jsx
const len = this._array.length;
const len2 = this._array2.length;
let i = 0;
let j = 0;
let foo, bar;
```

const와 let은 사용 시점에 선언 및 할당을 한다. const와 let으로 선언한 변수는 블록 스코프이므로 호이스팅(hoisting)이 되지 않기 때문이다.

```jsx
function foo() {
  const len = this._array.length;
  //i는 사용되지 시점에서 선언 및 할당됐다
  for (let i = 0; i < len; i += 1) {
      ...
  }

  const len2 = this._array2.length;
  //j는 사용되지 시점에서 선언 및 할당됐다
  for (let j = 0; j < len2; j += 1) {
      const item = this._array2[j];
      ...
  }
}
```

상수는 영문 대문자 스네이크 표기법(Snake case)를 사용한다.

```jsx
SYMBOLIC_CONSTANTS;
```

배열은 복수형 이름을 사용한다.

```jsx
const dogs = [];
```

정규표현식은 ‘r’로 시작한다.

```jsx
const rDesc = /.*/;
```

이벤트 핸들러는 ‘on’으로 시작한다.

```jsx
const onClick = () => {};
const onKeyDown = () => {};
```

---

## 공백

키워드, 연산자와 다른 코드 사이에 공백이 있어야 한다.

```jsx
var value;
if (typeof str === 'string') {
  value = (a + b);
}
```

시작 괄호 바로 다음과 끝 괄호 바로 이전에 공백이 있으면 안 된다.

```jsx
if (typeof str === 'string') {
  ...
}
```

콤마 다음에 값이 올 경우 공백이 있어야 한다.

```jsx
var arr = [1, 2, 3, 4];
```

---

## 객체

객체의 프로퍼티가 1개인 경우에만 한 줄 정의를 허용하며, 2개 이상일 경우에는 개행을 강제한다.

```jsx
const obj = {foo: 'a'};

const obj = {
  foo: 'a'
};
```

---

## 배열

배열의 요소중 하나라도 줄 바꿈이 있다면 배열 안의 요소는 ‘**일관되게 모두 줄 바꿈’**을 해주어야 한다.

```jsx
const a = [1, 2, 3];
const b = [
  1, 
  2, 
  3
];
```

**배**열과 객체는 반드시 **‘리터럴’**로 선언한다.

```jsx
const emptyArr = [];
const emptyObj = {};
```

배열 복사 시 **'전개 연산자'**를 사용한다.

```jsx
const itemsCopy = [...items];
```

---

## 함수

기본적으로 함수는 function 선언을 사용한다. 하지만 함수 표현식 대신 화살표 함수를 사용한다. 

화살표 함수는 별도의 this 바인딩 없이 상위 컨텍스트에 바인딩되기 때문에 함수 표현식보다 혼란이 적으며 덜 장황하고 추론이 쉽다.

```jsx
[1, 2, 3].map(x => {
  const y = x + 1;
  return x * y;
});
```

함수는 사용 전에 선언해야 하며, 함수 선언문은 변수 선언문 다음에 오도록 한다. 

함수 표현식으로 생성된 함수는 호이스팅 시 값이 할당되지 않으므로 선언 이전에 사용하면 오류가 발생한다.

```jsx
const sum = function(param1, param2) {
  return param1 + param2;
};

const sumedValue = sum(1, 2);
```

---

## 조건 확인하기

조건 확인할 때는 삼중 등호 연산자인 `===`, `!==`만 사용한다.

```jsx
if (numberB === 777) {
  ...
}
```

---

# 비동기 통신

비동기 통신을 할 때는 async, await, fetch를 기본적으로 사용한다.