# 0. 설치

## MacOS

```bash
brew install idris
```

## UN*X

```shell
# 하스켈 환경 설치
curl -sSL https://get.haskellstack.org/ | sh
stack setup

# 이드리스 설치
stack install idris
```

## 에디터 설정

### vim

* 메서드는 패키지 메니져 뭐쓰냐에 따라 다릅니다.

```viml
Plug 'idris-hackers/idris-vim'
Plugin 'idris-hackers/idris-vim'
Bundle 'idris-hackers/idris-vim'
```

단축키:

- `<LocalLeader>r` 파일 갱신(reload file)
- `<LocalLeader>t` 타입 보기(show type)
- `<LocalLeader>d` 타입 선언을 위한 초기 절 만들기(Create an initial clause for a type declaration.)
- `<LocalLeader>b` 타입클래스 메서드 구현을 위한 초기 절 만들기(Same as \d but for an initial typeclass method impl.)
- `<LocalLeader>md` proof 절을 위한 초기 절 만들기(Same as \d but for a proof clause)
- `<LocalLeader>c` 케이스 분할(case split)
- `<LocalLeader>mc` 케이스 만들기(make case)
- `<LocalLeader>w` with절 추가(add with clause)
- `<LocalLeader>e` 식 평가(evaluate expression)
- `<LocalLeader>l` make lemma
- `<LocalLeader>m` 없는 절 추가(add missing clause)
- `<LocalLeader>f` refine item
- `<LocalLeader>o` obvious proof search
- `<LocalLeader>p` proof search
- `<LocalLeader>i` open idris response window
- `<LocalLeader>h` 문서 보기(show documentation)

더 자세한건 이쪽으로: <https://github.com/idris-hackers/idris-vim>

### atom

- Ctrl-Alt-A Adds a skeleton definition for the name under the cursor
- Ctrl-Alt-C Splits a definition into pattern-matching clauses for the name under the cursor
- Ctrl-Alt-D Displays documentation for the name under the cursor
- Ctrl-Alt-L Lifts a hole to the top level as a new function declaration
- Ctrl-Alt-M Replaces a hole with a case expression that matches on an intermediate result
- Ctrl-Alt-R Reloads and type-checks the current buffer
- Ctrl-Alt-S Searches for an expression that satisfies the type of the hole name under the cursor
- Ctrl-Alt-T Displays the type of the name under the cursor


## hello world

Hello.idr 파일을 만듭니다.
```idr
module Main

main : IO ()
main = putStrLn "Hello, Idris World!"
```

```bash
$ idris Hello.idr -o Hello
$ ./Hello
```

[[다음|idris-study-ch-1]]