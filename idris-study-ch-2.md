# 챕터 2

## 2.1 기본 타입

### 2.1.1 숫자

- Int는 길이고정
- Integer는 무한
- Nat는 무한 양수
- Double 은 부동

```idr
Idris> 1
1 : Integer
Idris> 1.0
1.0 : Double
Idris> the Nat (1)
1 : Nat
Idris> the Int (1)
1 : Int
```

### 2.1.2 형변환

```idr
Idris> :doc Cast
Interface Cast
    Interface for transforming an instance of a data type to another type.

Parameters:
    from, to

Methods:
    cast : Cast from to => (orig : from) -> to
        Perform a (potentially lossy!) cast operation.

        The function is Total
Implementations:
    Cast String Int
    Cast String Double
    Cast String Integer
    Cast Int String
    Cast Int Double
    Cast Int Integer
    Cast Double String
    Cast Double Int
    Cast Double Integer
    Cast Integer String
    Cast Integer Double
    Cast Char Int
    Monoid a => Eq a => Cast a (Maybe a)
    Monoid a => Cast (Maybe a) a
    Cast Nat Integer
    Cast Integer Nat
        Casts negative Integers to 0.
    Cast String Nat
    Cast Int Nat
        Casts negative Ints to 0.
    Cast Nat Int
    Cast Nat Double
    Cast Int Char
    Cast String (List Char)
    Cast (List Char) String
    Cast Char String
```
위에 리스트에 있는 형으로는 자동변환가능
챕터 7 에서 커스텀 형을 추가하는 법도 알랴쥼

```idr
Idris> :let i = 1
Idris> :let d = 0.1
Idris> i + d
(input):1:3-4:When checking an application of function Prelude.Interfaces.+:
        Type mismatch between
                Double (Type of d)
        and
                Integer (Expected type)
Idris> cast (i + d)
(input):1:9-10:When checking an application of function Prelude.Interfaces.+:
        Type mismatch between
                Double (Type of d)
        and
                Integer (Expected type)
Idris> (cast i) + d
1.1 : Double
```

the로 타입 수동 지정 가능

```idr
Idris> :doc the
Prelude.Basics.the : (a : Type) -> (value : a) -> a
    Manually assign a type to an expression.
    Arguments:
        a : Type  -- the type to assign

        value : a  -- the element to get the type

    The function is Total
Idris> the Int (cast (1.9 + 0.1))
2 : Int
```

### 2.1.3 문자와 문자열

```idr
Idris> :t "ab"
"ab" : String
Idris> :t "a"
"a" : String
Idris> :t 'a'
'a' : Char
Idris> :t 'ab'
'ab' : Type
```

- 스트링 인터폴레이션은 없는듯함
- 더하기연산은 `++`

있을법한 메서드가 있음.
```idr
Idris> :doc length
Prelude.List.length : List a -> Nat
    Compute the length of a list.

    Runs in linear time

    The function is Total
Prelude.Strings.length : String -> Nat
    Returns the length of the string.

        > length ""
        0

        > length "ABC"
        3

    The function is Total
Idris> :doc reverse
Prelude.List.reverse : List a -> List a
    Return the elements of a list in reverse order.

    The function is Total
Prelude.Strings.reverse : String -> String
    Reverses the elements within a String.

        > reverse "ABC"
        "CBA"

        > reverse ""
        ""

    The function is Total
Idris> :doc substr
Prelude.Strings.substr : (index : Nat) -> (len : Nat) -> (subject : String) -> String
    Returns a substring of a given string
    Arguments:
        index : Nat  -- The (zero based) index of the string to extract. If this is beyond the end of the string, the
        function returns the empty string.

        len : Nat  -- The desired length of the substring. Truncated if this exceeds the length of the input.

        subject : String  -- The string to return a portion of

    The function is Total
```

### 2.1.4 불린

`!=`가 아니라 하스켈 스타일의 `/=` 쓰는 것만 기억하면 될듯

## 함수

### 2.2.1 펑션 타입과 선언

```idr
Idris> :let double : Integer -> Integer;double x = x + x
Idris> double 2
4 : Integer
```

선언부와 구현부가 있음.

## 2.2.2 파셜 어플리케이션
하스켈에서 보던거랑 다르지 않음
```idr
Idris> :let add = (\x, y => x + y)
Idris> add 1 2
3 : Integer
Idris> :let add2 = (add 2)
Idris> add2 3
5 : Integer
```


## 2.2.3 제네릭 펑션

```idr
:let double : ty -> ty; double x = x + x
```

## 2.2.4 타입 제약이 있는 제네릭 펑션

특정 인터페이스로 형을 제약할수 있음.
```idr
Idris> :doc Num
Interface Num
    The Num interface defines basic numerical arithmetic.

Parameters:
    ty

Methods:
    (+) : Num ty => ty -> ty -> ty

        infixl 8

        The function is Total
    (*) : Num ty => ty -> ty -> ty

        infixl 9

        The function is Total
    fromInteger : Num ty => Integer -> ty
        Conversion from Integer.

        The function is Total
Implementations:
    Num Integer
    Num Int
    Num Double
    Num Bits8
    Num Bits16
    Num Bits32
    Num Bits64
    Num Nat

Child interfaces:
    Integral ty
    Fractional ty
    Neg ty
```

```idr
Idris> :let double : Num ty => ty -> ty;double x = x + x
Idris> double 3
6 : Integer
Idris> double 'a'
Char is not a numeric type
```

## 2.2.5 고계 함수

함수를 인자로 받는 함수
> A higher-order function is technically any function that takes another function as an argument. 


```idr
Idris>  :let double: (Int -> Int) -> Int -> Int; double f x = f (f x)
Idris> double (+ 5) 10
20 : Int
```

## 2.2.6 익명 함수


```idr
Idris>  :let twice: (Int -> Int) -> Int -> Int; twice f x = f (f x)
Idris> twice (\x => x * x) 2
16 : Int
```


## 2.2.7 let, where

let은 in절에서 사용할 로컬 스코프라 생각하면 될듯
```idr
Idris> let x = 50 in x + x
100 : Integer
Idris> x
No such variable x
```

where는 let과 같지만 값이 아닌 함수가 들어감

```idr
pythagoras : Double -> Double -> Double
pythagoras x y = sqrt (square x + square y)
 where
  square : Double -> Double
  square x = x * x
```

## 2.3 조합 형

### 2.3.1 튜플

```
Idris> :let pair = ("Maro", 4)
Idris> pair
("Maro", 4) : (String, Integer)
Idris> fst pair
"Maro" : String
Idris> snd pair
4 : Integer
```

### 2.3.2 리스트

head, tail만 알면대지 않냐능
```idr
Idris> head [1,2,3]
1 : Integer
Idris> tail [1,2,3]
[2, 3] : List Integer
Idris>
Idris> :doc head
Prelude.List.head : (l : List a) -> {auto ok : NonEmpty l} -> a
    Get the first element of a non-empty list
    Arguments:
        (auto implicit) ok : NonEmpty l  -- proof that the list is non-empty

    The function is Total
Prelude.Stream.head : Stream a -> a
    The first element of an infinite stream

    The function is Total
Idris> :doc tail
Prelude.List.tail : (l : List a) -> {auto ok : NonEmpty l} -> List a
    Get the tail of a non-empty list.
    Arguments:
        (auto implicit) ok : NonEmpty l  -- proof that the list is non-empty

    The function is Total
Prelude.Stream.tail : Stream a -> Stream a
    All but the first element

    The function is Total
```

### 2.3.2 리스트와 함수

...

## 2.4 이드리스 프로그램 완성하기

### 2.4.1 들여쓰기

인덴트 잘못하면 앞의 함수의 일부라 생각댐

### 2.4.2 주석

`|||`로 시작

### 2.4.3 반응형 프로그램

```idr
Idris> :doc repl
Prelude.Interactive.repl : (prompt : String) -> (onInput : String -> String) -> IO ()
    A basic read-eval-print loop
    Arguments:
        prompt : String  -- the prompt to show

        onInput : String -> String  -- the function to run on reading input, returning a String to output

    The function is possibly not total due to: Prelude.Interactive.replWith
```

## 2.5 요약

[[이전|idris-study-ch-1]] [[다음|idris-study-ch-3]]