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

2.1.3 문자와 문자열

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