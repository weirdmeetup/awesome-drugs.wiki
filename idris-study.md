# 0. 설치

## MacOS

```bash
brew install idris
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

- `<LocalLeader>r` reload file
- `<LocalLeader>t` show type
- `<LocalLeader>d` Create an initial clause for a type declaration.
- `<LocalLeader>b` Same as \d but for an initial typeclass method impl.
- `<LocalLeader>md` Same as \d but for a proof clause
- `<LocalLeader>c` case split
- `<LocalLeader>mc` make case
- `<LocalLeader>w` add with clause
- `<LocalLeader>e` evaluate expression
- `<LocalLeader>l` make lemma
- `<LocalLeader>m` add missing clause
- `<LocalLeader>f` refine item
- `<LocalLeader>o` obvious proof search

<LocalLeader>p proof search

<LocalLeader>i open idris response window

<LocalLeader>h show documentation

### atom

