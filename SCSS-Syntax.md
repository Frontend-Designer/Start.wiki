# SCSS

CSS의 반복적인 부분을 재활용하고 구조적으로 CSS를 사용하기 위해 쓰인다.

> SCSS는 기존 CSS문법에 SASS문법을 섞은것이며, SASS 컴파일러로 그대로 컴파일 될 수 있다.

## 기본문법

### Variables

반복적으로 많이 사용되는 부분을 변수로 지정해 놓고 변수값만 변경하여 사용

```
$변수명 : 속성값;
```

```css
$font-default: dotum;
$color-point: #333;

body {
  font: 20px bold $font-default;
  color: $color-point;
}
```

Compiled to:

```css
body {
  font: 20px bold dotum;
  color: #333;
}
```

자바스크립트 변수에서 처럼 SCSS에서도 변수 범위(유효범위)가 있다.

```css
$box-color: #000;

body {
  $box-color: #eee;
  background-color: $box-color;
}

p {
  color: $box-color;
}
```

Compiled to:

```css
body {
  background-color: #eee;
}

p {
  color: #000;
}
```  

### !global  

`!global` flag를 써주면 어디서나 접근가능하게 할 수 있다.

```css
$box-color: #000;

body {
  $box-color: #eee !global;
  background-color: $box-color;
}

p {
  color: $box-color;
}
```

Compiled to:

```css
body {
  background-color: #eee;
}

p {
  color: #eee;
}
```

### !default

이미 값이 할당되어 있는 변수에 `!default` flag를 사용하면 적용되지 않는다.

```css
$box-color: red;
$box-color: #000 !default;

body {
  $box-color: pink;
  background-color: $box-color;
}

p {
  color: $box-color;
}
```

Compiled to:

```css
body {
  background-color: pink;
}

p {
  color: red;
}
```

`!default` flag는 할당되지 않은 변수의 초기값을 설정한다.

```css
$box-color: null;
$box-color: #000 !default;

body {
  $box-color: pink;
  background-color: $box-color;
}

p {
  color: $box-color;
}
```

Compiled to:

```css
body {
  background-color: pink;
}

p {
  color: #000;
}
```

## Nesting

중괄호 안에 하위 요소에 대한 스타일을 지정하는 형태로 CSS선택자를 중첩 할 수 있다.

```css
.box {
  ul {
    margin: 0;
    padding: 0;
    list-style: none;

    li {
      font: {
        family: serif;
        weight: bold;
        size: 12px;
      }
    }
  }
}
```

Compiled to:

```css
.box ul {
  margin: 0;
  padding: 0;
  list-style: none;
}
.box ul li {
  font-family: serif;
  font-weight: bold;
  font-size: 12px;
}
```

### &의 사용

```css
a {
  text-decoration: none;

  &:hover {
    text-decoration: underline;
  }
}
```

Compiled to:

```css
a {
  text-decoration: none;
}
a:hover {
  text-decoration: underline;
}
```

> 이 `&`은 현재 셀렉터로 치환되기 때문에 다음과 같이 복합어로 이루어진 클래스들을 하나의 블럭으로 네스팅하여 묶을 때도 유용하게 쓰일 수 있다.

```css
.widget {
  font-weight: 400;

  &-area { font-weight: 600; }
  &-area2 { font-weight: 1000; }
}
```

Compiled to:

```css
.widget { font-weight: 400; }
.widget-area { font-weight: 600; }
.widget-area2 { font-weight: 1000; }
```

### @at-root의 사용

만약 중첩에서 벗어나고 싶으면 `@at-root`을 사용하면 된다.

```css
.box {
	.txt {
		float: left;
		color: #333;
		font-size: 22px;
	}
	@at-root .date {
		float: left;
		color: green;
		font-size: 12px;
	}
}
```

Compiled to:

```css
.box .txt {
	float: left;
	color: #333;
	font-size: 22px;
}
.date {
	float: left;
	color: green;
	font-size: 12px;
}
```

## Partials

부분화 기능으로 다른 SCSS 파일에 포함 할 수 있는 SCSS 파일

- CSS를 모듈화하고 유지 관리를 쉽게하는 데 용이하다.
- 언더바 `_`로 구분<br>ex)`_partial.scss`(파일로 인식하여 빌드됨을 방지한다.)<br>partial된 SCSS 파일명 선두에 붙인 `_`의 의미는 import는 수행하되 CSS로의 컴파일은 수행하지 말라는 의미를 갖는다.
- 부분화된 파일을 추가하려면 추가할 SCSS파일 상단에 `@import '경로/SCSS파일명'` 을 쓴다.<br>ex) `@import 'folder/partial';` (.scss 확장자는 생략하여 쓴다.)

## Import

부분화 된 다른 SCSS 파일을 불러온다.

```
@import 'SCSS파일명';
```

```css
/* _reset.scss */

html,
body,
ul,
ol {
  margin: 0;
  padding: 0;
}
```

```css
/* main.scss */

@import 'reset';
body {
  font: 100% Helvetica, sans-serif;
  background-color: #efefef;
}
```

Compiled to:

```css
html, body, ul, ol {
  margin: 0;
  padding: 0;
}

body {
  font: 100% Helvetica, sans-serif;
  background-color: #efefef;
}
```

## Mixin

### 재사용

재사용 할 CSS 선언 그룹을 만들어 사용 할 수 있다.

> 반드시 `@mixin`이 먼저 선언된 후 `@include`로 호출해야 가능하다.

```
@mixin mixin명 {}  /* 선언 */
@include mixin명 {}  /* 호출 */
```

```css
@mixin a {
  border: 1px solid black;
  padding: 10px;
}

.box1 {
  @include a;
  background-color: red;
}
.box2 {
  @include a;
  background-color: green;
}
```

Compiled to:

```css
.box1 {
  border: 1px solid black;
  padding: 10px;
  background-color: red;
}
.box2 {
  border: 1px solid black;
  padding: 10px;
  background-color: green;
}
```

### 매개변수

특정 속성값을 변수로 지정하여 여러가지의 스타일을 만들 수 있다.

```
@mixin mixin명(변수명) {}  /* 선언 */
@include mixin명(변수명) {}  /* 호출 */
```

```css
@mixin variable($size, $color) {
  font-size: $size;
  color: $color;
}
.m_variable {
  margin-top: 50px;
  li {
    display: inline-block;
  }
  a {
    @include variable(30px, #000)
  }
}
```

Compiled to:

```css
.m_variable {
  margin-top: 50px;
}
.m_variable li {
  display: inline-block;
}
.m_variable a {
  font-size: 30px;
  color: #000;
}
```

### 리스트

인자명에 `...`을 붙이면 단일 값이 아닌 리스트로 인자를 받는 다는 의미이다.
이는 일련의 연속값을 속성으로 사용하는 경우에 활용할 수 있다.

```css
@mixin colors($text, $background, $border) {
  color: $text;
  background-color: $background;
  border-color: $border;
}

$values: #ff0000, #00ff00, #000ff;
.box {
  @include colors($values...);
}
```

자바스크립트 변수에 범위가 존재하듯이 `@mixin`에도 범위가 있다.
특정 선택자 안에서 선언하면 해당 선택자에서만 접근이 가능하다.

```css
@mixin m_top {
  margin-top: 3px;
}

.lst_type1 {
  margin: 10px 0 10px 12px;

  li {
    @include m_top;
  }
}

.lst_type2 {
  margin: 13px 0 12px 13px;

  @mixin m_top {
    margin-top: 20px;
  }

  li {
    @include m_top;

    &:first-child {
      margin-top: 0;
    }
  }
}
```

Compiled to:

```css
.lst_type1 { margin: 10px 0 10px 12px; }
.lst_type1 li { margin-top: 3px; }

.lst_type2 { margin: 13px 0 12px 13px; }
.lst_type2 li { margin-top: 20px; }
.lst_type2 li:first-child { margin-top: 0; }
```

## Extend

사이트 전체에서 재사용 할 CSS 선언 그룹을 만들어 사용할 수 있다.
`@mixin`과의 차이점은 `@extend`가 들어간 클래스들을 CSS에서 하나로 묶어서 보여준다.

```
@extend .클래스명;
```

```css
.message {
  border: 1px solid #ccc;
  padding: 10px;
  color: #333;
}

.success {
  @extend .message;
  border-color: green;
}
.error {
  @extend .message;
  border-color: red;
}
```

Compiled to:

```css
.message,
.success,
.error {
  border: 1px solid #ccc;
  padding: 10px;
  color: #333;
}

.success {
  border-color: green;
}
.error {
  border-color: red;
}
```  

### Placeholder  

Placeholder 선택자 `%`를 사용하면 상속은 할 수 있지만 해당 선택자는 컴파일되지 않습니다.

```css
%message {
  border: 1px solid #ccc;
  padding: 10px;
  color: #333;
}

.success {
  @extend %message;
  border-color: green;
}
.error {
  @extend %message;
  border-color: red;
}
```

Compiled to:

```css
.success,
.error {
  border: 1px solid #ccc;
  padding: 10px;
  color: #333;
}

.success {
  border-color: green;
}
.error {
  border-color: red;
}
```

## Operators

연산기능으로 `+`, `-`, `*`, `/`, `%`와 같은 소수의 수학 연산자를 사용할 수 있다.
CSS를 사용하여 레이아웃을 작업할 때 사용할 수 있고 색을 섞는 기능도 가능하다.

```css
#content {
  width: 100%;
}

article[role="main"] {
  float: left;
  width: 600px / 960px * 100%;
  background-color: red;
}

aside[role="complementary"] {
  float: right;
  width: 300px / 960px * 100%;
  background-color: yellow;
}

footer {
   clear: both;
}
```

Compiled to:

```css
#content {
  width: 100%;
}

article[role="main"] {
  float: left;
  width: 62.5%;
  background-color: red;
}

aside[role="complementary"] {
  float: right;
  width: 31.25%;
  background-color: yellow;
}

footer {
  clear: both;
}
```

## Interpolation

`#{}`를 사용해서 변수로 속성이나 선택자의 이름을 동적으로 치환할 수 있다.

```css
$side: top;
$radius: 10px;

.rounded-top {
  border-#{$side}-radius: $radius;
}
```

Compiled to:

```css
.rounded-top {
  border-top-radius: 10px;
}
```

## Comments

SCSS의 주석은 두가지다.

```
// 컴파일되지 않는 주석
/* 컴파일되는 주석 */
```

```css
/* 여러줄
 * 주석으로
 * 앞에 *를 붙여야 합니다. */
body { color: black; }

// 컴파일되지 않는 주석
a { color: green; }
```

Compiled to:

```css
/* 여러줄
 * 주석으로
 * 앞에 *를 붙여야 합니다. */
body { color: black; }

a { color: green; }
```

변수를 주석에도 사용할 수 있다.

```css
$version: "1.2.3";
/* This CSS is generated by My Snazzy Framework version #{$version}. */
```

Compiled to:

```css
/* This CSS is generated by My Snazzy Framework version 1.2.3. */
```

## 조건과 반복

### if ()

`if ()`함수는 주어진 조건을 판단하여 결과를 리턴한다. 자바스크립트의 삼항 연산자와 비슷하다.

```
if (조건, 참일때, 거짓일때)
```

```css
$type: ocean;

p {
  color: if ($type == ocean, blue, black);  // color: blue;
}
```

### @if

`@if`와 `@else`를 사용하면 조건 분기가 가능하다. SCSS에서는 자바스크립트에서 사용하는 조건 부분의 괄호를 사용하지 않으니 주의해야한다.

```css
$type: C;

p {
  @if $type == A {
    color: blue;
  } @else if $type == B {
    color: red;
  } @else if $type == C {
    color: green;
  } @else {
    color: black;
  }
}
```

Compiled to:

```css
p {
  color: green;
}
```

### @for

`@for` 으로 반복문을 사용할 수 있다.

#### through 키워드를 사용한 코드

```css
@for $i from 1 through 3 {
  .box-#{$i} {
    width : 20px * $i
  }
}
```

Compiled to:

```css
.box-1 {
  width: 20px;
}
.box-2 {
  width: 40px;
}
.box-3 {
  width: 60px;
}
```

#### to 키워드를 사용한 코드

```css
@for $i from 1 to 3 {
  .box-#{$i} {
    width : 20px * $i
  }
}
```

Compiled to:

```css
.box-1 {
  width: 20px;
}
.box-2 {
  width: 40px;
}

```

> `to` 키워드는 전(미만)까지를 반복하며, `through` 키워드는 끝(이하)까지 반복한다.

### @each

`@each`는 list 또는 map의 요소에 대해 반복을 실시한다.

#### list 반복

```css
@each $type in box1, box2, box3 {
  .#{$type}-icon {
    background-image: url('/img/#{$type}.png');
  }
}
```

Compiled to:

```css
.box1-icon {
  background-image: url("/img/box1.png");
}
.box2-icon {
  background-image: url("/img/box2.png");
}
.box3-icon {
  background-image: url("/img/box3.png");
}
```

#### map 반복

```css
@each $head, $size in (h1: 2em, h2: 1.5em, h3: 1.2em) {
  .#{$head} {
    font-size: $size;
  }
}
```

Compiled to:

```css
.h1 {
  font-size: 2em;
}
.h2 {
  font-size: 1.5em;
}
.h3 {
  font-size: 1.2em;
}
```

### @while

`@while`으로 반복문을 사용할 수 있다.

```css
$i: 6;

@while $i > 0 {
  .box-#{$i} {
    width: 2em * $i;
  }
  $i: $i - 2;
}
```

Compiled to:

```css
.box-6 {
  width: 12em;
}
.box-4 {
  width: 8em;
}
.box-2 {
  width: 4em;
}
```

## 함수

### function

SCSS에서 함수는 내장함수와 직접 만들어서 사용하는 임의함수가 있다.
임의함수 `@function`은 `@mixin`과 비슷하지만, `@mixin`은 스타일 코드를 반환하고 `@function`은 `@return` 지시자를 통하여 값을 반환한다.

```css
$wrap-width: 1000px;

@function set-width($n) {
  @return $wrap-width / $n;
}

.box1 {
  width: set-width(2);
}
.box2 {
  width: set-width(4);
}
```

Compiled to:

```css
.box1 {
  width: 500px;
}
.box2 {
  width: 250px;
}
```

## 내장함수

활용 빈도가 높은 함수들.
더 많은 내장 함수들을 보려면 [이곳](http://sass-lang.com/documentation/Sass/Script/Functions.html)을 클릭하세요.

### Number Functions

#### 숫자값을 %로 변환

```css
percentage(0.5)  // 50%
percentage(50px / 100px)  // 50%
```

#### 소수점 이하 반올림

```css
round(4.1px)  // 4px
round(16.8px)  // 17px
```

#### 소수점 이하 올림

```css
ceil(10.4px)  // 11px
ceil(10.7px)  // 11px
```

#### 소수점 이하 절사

```css
floor(3.4px)  // 3px
floor(14.9px)  // 14px
```

#### 절대값 구하기

```css
abs(5px)  // 5px
abs(-5px)  // 5px
```

### Introspection Functions

#### Data type 구하기

```css
type-of(60px)  // number
type-of(abcd)  // string
type-of("abcd")  // string
type-of(true)  // boolean
type-of(#000)  // color
type-of(red)  // color
```

#### Data unit 구하기

단위를 반환 한다.

```css
unit(20)  // ""
unit(50px)  // "px"
unit(2em)  // "em"
unit(10px * 5em)  // "em * px"
unit(10px * 5em / 30cm / 1rem)  // "em * px / cm * rem"
```

#### 값에 단위가 있는지 확인

단위가 없다면 `true`, 있다면 `false`를 반환한다.

```css
unitless(50)  // true
unitless(50px)  // false
```

### String Functions

#### 따옴표 붙이기

```css
quote("foo")  // "foo"
quote(foo)  // "foo"
```

#### 따옴표 제거하기

```css
unquote("foo")  // foo
unquote(foo)  // foo
```

### List Functions

#### 리스트 요소 수 구하기

해당 리스트의 요소 수를 반환한다.

```css
length(3px)  // 1
length(3px 4px 5px)  // 3
length((width:3px, height:10px))  // 2
```

#### 리스트의 n번째 요소 구하기

`nth`함수의 두 번째 인자 값이 `n`이고 해당 리스트의 `n`번째 인덱스 요소의 값을 반환한다. 인덱스 번호는 '1'부터 시작한다.

```css
nth(10px 20px 30px, 1)  // 10px
nth((Helvetica, Arial, sans-serif), 3)  // sans-serif
nth((width: 10px, length: 20px), 2)  // length, 20px
```

#### 요소의 index 구하기

두 번째 인자로 전달된 값이 리스트의 몇 번째 요소에 있는지 확인한다.

```css
index(1px solid red, solid)  // 2
index(1px solid red, dashed)  // null
index((width: 10px, height: 20px), (height 20px))  // 2
```

#### 리스트의 마지막에 요소 추가하기

```css
append(10px 20px, 30px)  // 10px 20px 30px
append((blue, red), green)  // blue, red, green
append(10px 20px, 30px 40px)  // 10px 20px (30px 40px)
append(10px, 20px, comma)  // 10px, 20px
append((blue, red), green, space)  // blue red green
```

#### 리스트와 리스트의 결합

```css
join(10px 20px, 30px 40px)  // 10px 20px 30px 40px
join((blue, red), (#abc, #def))  // blue, red, #abc, #def
join(10px, 20px)  // 10px 20px
join(10px, 20px, comma)  // 10px, 20px
join((blue, red), (#abc, #def), space)  // blue red #abc #def
```

#### 복수의 리스트를 각자의 순서에 맞추어 재결합

```css
zip(1px 1px 3px, solid dashed solid, red green blue)
// 1px solid red, 1px dashed green, 3px solid blue
```

### Map Functions

#### key로 value 구하기

```css
map-get(("foo": 1, "bar": 2), "foo")  // 1
map-get(("foo": 1, "bar": 2), "bar")  // 2
map-get(("foo": 1, "bar": 2), "baz")  // null
```

### Color Functions

#### 색상 변경(hue)

```css
$base-color: #ad141e;

.adjust-hue {
  color: adjust-hue($base-color, 20%);  // #ad3d14
}
```

#### 채도 변경(saturation)

```css
$base-color: #ad141e;

p {
  .saturate {
    color: saturate($base-color, 20%);  // 채도를 20% 높임
  }

  .desaturate {
    color: desaturate($base-color, 20%);  // 채도를 20% 낮춤
  }
}
```

#### 휘도 변경(lightness)

```css
$base-color: #ad141e;

p {
  .darken {
    color: darken($base-color, 10%);
  }

  .lighten {
    color: lighten($base-color, 10%);
  }
}
```

#### 투명도 변경(opacity)

```css
$base-color: #ad141e;

.rgba {
  color: rgba($base-color, .7);
}

/*
.rgba {
  color: rgba(173, 20, 30, 0.7);
}
*/
```

#### Tint & Shade

색상은 흰색(tint)과 검정색(shade)의 값으로 혼합되며 `darken`, `lighten`과 유사하다.

```css
$base-color: #ad141e;

.tint {
  color: tint($base-color, 10%);  // 10% 정도 흰색이 섞은듯 밝아짐
}

.shade {
  color: shade($base-color, 10%);  // 10% 정도 검은색을 섞은듯 어두워짐
}
```