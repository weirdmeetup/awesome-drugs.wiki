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

### 2.1.2 숫자