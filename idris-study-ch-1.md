# 챕터 1

## 1. 이드리스 언어 특성 소개

### first-class type

* 타입 자체를 인자로 받거나 결과물로 낼 수 있음
```idris
the : (a : Type) -> a -> a
the Int 5
5 : Int
```
Int라는 타입 자체를 첫 번째 인자로 받고, 첫 번째 인자로 받은 타입을 가진 값을 두 번째 인자로 받은 뒤, 두 번째 인자를 그대로 반환하는 함수

### 타입 주도 개발

타입을 사용해서 프로그램의 전체 윤곽을 그리고, 세부적으로 사용되는 함수와 타입을 점차 구체화시켜 나가면서 프로그램을 작성하는 방법론 

#### 과정

1. Type - 구현할 프로그램의 인풋 아웃풋으로 사용될 데이터 타입을 정의
2. Define - 앞서 정의한 인풋 아웃풋 타입 사이의 변환 과정을 다루는 함수를 정의
3. Refine - 작성한 함수와 타입을 계속 개선

#### 예시
행렬 전치

1. Type - 인풋 타입: Matrix x y, 아웃풋 타입: Matrix y x
2. Define - 해당 타입 변환을 만족시키는 함수 작성
3. Refine - 여러가지 상황을 만족시키도록 함수 개선

#### dependent type
이드리스 만의 특징. 다른 값에 따라서 계산되는 타입, 즉 다른 값에 의존하는 타입

- 개념 비교
  - AnyList: 리스트를 표현하는 가장 범용적이고 단순한 타입
  - List String: 스트링 타입만 요소로 받는 제네릭 타입
  - Vect 3 String: 스트링 타입만 요소로 받으며, 요소의 수가 3개여야 하는 디펜던트 타입

## 2. 순수함수
함수에 동일한 입력값이 주어지면 동일한 결과값이 나온다는 의미로 함수형 프로그래밍 언어의 공통적인 특징.

사이드이펙트가 있는 함수는 입력값과 결과값의 타입 이름에서 이를 알 수 있으며, 자세한 내용은 5장에서 다룰 예정.

### Partial, Total 함수
* Partial 함수: 입력값에 따라서 결과값을 반환하지 않을 수도 있는 함수. 다른 프로그래밍 언어에서 사용하는 함수는 모두 이 종류의 함수임.
* Total 함수: 결과값을 확실히 반환한다고 보장된 함수. 구체적으로 표현하면 모든 올바른 입력값에 대해서 유한한 시간 내에 결과값을 반환하며 오류가 없을 것이 보장됨. Partial 함수에 비해서 더 강한 수준의 안전성을 보장함.

## 3. 데모
```idris
Idris> :t 2 + 2
2 + 2 : Integer
Idris> :t "Hello!"
"Hello!" : String
Idris> :t Integer
Integer : Type
Idris> :t String
String : Type
Idris> :t Type
Type : Type 1
```
Type의 타입은 Type 1로 표시되며, 이는 이드리스 내부에서 추론해서 사용하는 내부적 개념으로 우리가 직접 다룰 수는 없음.

```idris
-- Hello.idr
module Main
main : IO ()
main = putStrLn "Hello, Idris World!"
```

```shell
# REPL에서 실행
$ idris Hello.idr
*Hello> :exec
Hello, Idris World

# 실행 파일 생성 및 실행
$ idris Hello.idr -o Hello
$ ./Hello
Hello, Idris World
```

### Hole 개념
```idris
module Main
main : IO ()
main = putStrLn (?convert 'x')
```
`?convert`에서 `?`이 hole을 표시하는 표기법으로, 프로그램의 빈 구멍(hole)을 임시로 채워넣는 기법임. 컴파일러가 해당 hole의 타입을 추론 가능하며, 컴파일러의 도움을 받아서 점차 프로그램의 구멍을 메꿔나가면 됨.

```idris
*Hello> :t convert
--------------------------------------
convert : Char -> String
```   

# 질문

- repl에서 Type 1을 뽑을수는 없는가?
<http://docs.idris-lang.org/en/latest/faq/faq.html#does-idris-have-universe-polymorphism-what-is-the-type-of-type>

[[이전|idris-study]] [[다음|idris-study-ch-2]]