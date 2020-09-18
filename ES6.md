# Overview
## ECMAScript
Javascript와 같은 스크립트 언어의 표준
## Javascript 특징
### 1. 느슨한 타입 언어 -> 동적 타입 검사
- runtime시에 자료형이 결정
- 암시적 형변환   
ex) ``` 1 + "2" // "12" ```
### 2. 객체 기반의 언어
- 프로토타입 기반 프로그래밍
- es6 부터 class로 구현 가능
### 3. 일급 함수 지원
- 변수, 데이터 구조안에 담을 수 있음   
```
var two=function(){
  return 2;
}
```
- 파라미터로 전달 가능   
```
var caller= function(f){
  return f();
}
caller(two);
```
- 반환값으로 사용 가능   
var f= function(){
  return two;
}
### 4. 고차함수 가능   
함수를 인자로 받거나 반환함으로써 작동하는 함수
```
const arr1=[1,2,3];
const arr2=[];
for(let i=0;i<arr1.length;i++){
    arr2.push(arr[i]*2);
}
console.log(arr2);
const arr1=[1,2,3];
const arr2=arr.map(function(item){
  return item*2;
});
console.log(arr2);
```
# Default parameter, Rest parameter, Spread Operator
## 1. Default Parameter(기본 매개변수)
: 함수 호출 시 함수의 매개변수 값이 없거나 undefined가 전달 될 경우 매개변수를 기본값으로 초기화
```
function multiply(a,b){
    var b=typeof b!=='undefined' ? b:1;
    return a*b;
}
function multiply(a,b=1){   //es6
    return a*b;
}

multiply(5);
```
## 2. Rest parameter(나머지 매개변수)
: 정해지지 않은 인자들을 배열로 나타냄
```
function f(x,y) { 
  var a=Array.prototype.slice.call(arguments,2) 

  return (x+y) * a.length;
}
f(1,2,"hello",true,7); // 9
```   
- ES6
```
ES6
function f(x,y,...a) {

  return (x+y) * a.length;
}
f(1,2,"hello",true,7); // 9
```
> 차이점
  >- arguments: 함수에 전달되는 모든 인자 포함   
실제 배열이 아닌 객체이기 때문에 배열 메소드 사용 불가
  >- 나머지 매개변수: 개별 이름이 주어지지 않은 인자 포함   
배열이기 때문에 배열 메소드 적용 가능

## 3. Spread Operator (전개 연산자)
반복 가능한 문자를 여러개의 인자, 요소로 확장시킬 수 있음
- 함수 호출용   
```
function sum(x,y,z){
  return x+y+z;
}
var numbers=[1,2,3];

sum.apply(null,numbers); //ES5

sum(...numbers);  //ES6
```
- 배열 literal용 (push, slice, concat X)   
```
var parts=['shoulders','knees'];
var lyrics=['head',...parts,'and','toes'];
lyrics; //['head','shoulders','knees','and','toes']
```
- 비구조화 할당용   
``` [a,b,...iterableObj]=[1,2,3,4,5]; ```


