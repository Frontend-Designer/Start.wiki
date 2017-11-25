# ES6

2015년 6월에 ECMAScript의 6번째 명세인 ECMAScript 2015(이하 ES6)가 발표됐고, 7번째 명세인 ECMAScript 2016(이하 ES7)이 2016년 6월에 발표됐다.   
그러나 아직까지도 많은 브라우저가 ES6을 온전하게 지원하지 않는 상태라 Babel이나 Traceur와 같은 트랜스파일러를 사용해 하위 버전인 ECMAScript 5(이하 ES5)로 변환하는 과정을 거쳐야 ES6을 사용할 수 있다.

## let/const

> 기존의 `var`에 더해 `let`과 `const`라는 값을 저장하기 위한 두 개의 새로운 식별자가 추가 되었다. `var`와는 다르게, `let`과 `const` 상태는 스코프 내 최상단으로 호이스팅 되지 않는다.

`var` 를 활용한 예제

```javascript
var snack = "새우깡";

function getFood(food) {
  if (food) {
    var snack = "고래밥";
    return snack;
  }
  return snack;
}

console.log(getFood(false)); // undefined
```

`var` 대신 `let `을 사용 했을때

```javascript
let snack = "새우깡";

function getFood(food) {
  if (food) {
    let snack = "고래밥";
    return snack;
  }
  return snack;
}

console.log(getFood(false)); // 새우깡
```

> `let` 으로 선언된 변수는 Block scope를 갖는 지역 변수이다.  
자바스크립트에는 Function scope와 Global scope만 사용되고 Block scope는 사용되지 않았다.   
그래서 `var`를 사용한 위의 경우 Block scope가 사용되지 않으므로 호이스팅이 일어났다.

```javascript
var foo = 123;
var foo = 456;  // OK

let bar = 123;
let bar = 456;  // Uncaught SyntaxError: Identifier 'bar' has already been declared
```

`var` 는 중복 선언이 가능하였으나 `let` 은 중복 선언 시 syntaxError가 발생한다.

```javascript
(function() {
  var a = 1;
  a = 10;
  a = 100;

  const c =1;
  c = 10; // TypeError: Assignment to constant variable.

  console.log(c); // 1
})();
console.log(c); // ReferenceError: FOO is not defined
```

`const` 는 상수(변하지 않는 값)를 위해 사용한다.  
`const` 역시 `let` 과 마찬가지로 재할당이 금지되고 Block scope를 갖는다.

```javascript
const user = {
  name: 'Lee',
  address: 'Seoul'
};
// const 변수는 재할당이 금지된다.
// 프로퍼티 값의 재할당은 허용된다.
user.name = 'Kim';

console.log(user); // {name: "Kim", address: "Seoul"}
```

## Arrow function

> Arrow function(화살표 함수)은 function 키워드 대신 화살표(=>)를 사용하여 간략한 방법으로 함수를 선언할 수 있다.  
`=>` 의 좌측엔 매개변수, 우측엔 return될 내용을 기입한다.  
항상 익명함수이다. 그리고 생성자를 사용할 수 없다.  

문법

```JavaScript
// 매개변수 지정 방법

() => {...} // 매개변수가 없을 경우
x => {...} // 매개변수가 한개인 경우, 소괄호를 생략할 수 있다.
(x,y) => {...} // 매개변수가 여러개인 경우 소괄호 사용

// 함수 몸체 지정 방법

x => { return x * x }
x => x * x // 함수 몸체가 한줄의 표현식이라면 중괄호를 생략할 수 있으며 자동으로 return된다.

() => { return { a: 1 }; }
() => ({ a: 1 }) // 객체 반환시 소괄호를 사용한다.

() => {           // 한줄 이상일 때 중괄호 사용, 이 경우엔 명시적으로 return을 기술하지 않으면 undefined가 반환 된다.
  const x = 10;
  return x * x;
}
```

Arrow functin은 익명 함수로만 사용할 수 있다.

```JavaScript
var pow = function (x) {
  return x * 2;
};
console.log(pow(10)); // 20
```

```JavaScript
// ES6
const powArrow = x => x * 2;
console.log(powArrow(10)); // 20
```

또는 콜백함수로 사용할 수 있다.

```JavaScript
var arr = [ 1, 2, 3 ];
var pow = arr.map( function (x) {
  return x *2;
});

console.log(pow); // [ 2, 4, 6 ]
```

```JavaScript
// ES6
const arr = [ 1, 2, 3 ];
const pow = arr.map(x => x * 2);

console.log(pow); // [ 2, 4, 6 ]
```

기존의 `this`는 주로 `self`, `that` 나 `.bind()`를 사용하여 `this`를 속박하고 있었다.  
Arrow function의 `this`값은 해당 스코프의 `this`값과 같다.

별도의 변수를 사용하여 `this`의 문맥을 저장한다.

```javascript
function Person (name) {
  this.name = name;
}

Person.prototype.prefixName = function (arr) {
  var that = this; // this의 문맥을 저장
  return arr.map(function (character) {
    return that.name + ' ' + character;
  });
};

var person = new Person("mini");
console.log(person.prefixName(["Choi", "Park", "Lee"])); // ["mini Choi", "mini Park", "mini Lee"]
```

또 다른 방법으로는

```JavaScript
function Person(name) {
    this.name = name;
}

Person.prototype.prefixName = function (arr) {
    return arr.map(function (character) {
        return this.name + ' ' + character;
    }, this);
    // }.bind(this));
};

var person = new Person("mini");
console.log(person.prefixName(["Choi", "Park", "Lee"])); // ["mini Choi", "mini Park", "mini Lee"]
```

Arrow function을 사용하면, `this` 의 문맥 값이 사라지지 않기 때문에 위의 코드는 다음과 같이 다시 쓸 수 있다.

```javascript
function Person (name) {
  this.name = name;
}

Person.prototype.prefixName = function (arr) {
  return arr.map(character => `${this.name} ${character}`);
};

var person = new Person("mini");
console.log(person.prefixName(["Choi", "Park", "Lee"])); // ["mini Choi", "mini Park", "mini Lee"]
```
