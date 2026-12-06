---
title: "깃허브 로컬과 원격 저장소가 다를 때 해결사항"
date: 2026-12-06 17:00:00 +0900
categories: [github]
tags: [git, push, pull, merge, rebase, troubleshooting]
---

## 개요

로컬에서는 잘못 올린 post를 삭제하고 원격에 push를 하고, GitHub 웹에서는 로컬에 없는 servo 포스트/이미지를 업로드해 둔 상태.

그 결과 push 거부 문제가 발생했다.

---

## 1. 문제 발생1 : push 거부 (원격에 로컬에 없는 커밋 존재)

### 상황

```powershell
git add .
git commit
git push
```

```
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/Jmscoot/Jmscoot.github.io.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally.
```

### 추정되는 원인

rejected : 원격 main의 끝 커밋이 내 브랜치의 조상이 아님

(fetch first) : 원격 끝 커밋을 내 로컬이 아예 본 적 없다는 의미

로컬/원격 브랜치가 갈라진(diverged) 상태일 가능성 존재

```
        A (로컬: bt_speaker.md 삭제 커밋)
       /
  ── O
       \
        B1 ─ … ─ B6 (원격: GitHub 웹에서 servo 포스트·이미지 업로드)
```

### 확인 방법

```powershell
git fetch origin #원격의 최신 커밋을 받아 origin/main에 기록
git log --oneline HEAD..origin/main # 원격에만 있고 로컬에 없는 커밋 목록
git diff --stat HEAD...origin/main # 원격이 diverged 이후 그 커밋들이 바꾼 파일 목록과 변경량 
```

---

## 2. 문제 발생2 : pull 거부 (unstaged changes)

### 상황

```powershell
git pull --rebase origin main # origin원격 저장소의 main 브랜치에서 작업 폴더를 원격 커밋 상태로 교체한 후 내 커밋을 이어 붙힌다.(merge말고 rebase)
```

```
error: cannot pull with rebase: You have unstaged changes. # rebase방식으로 pull 할 수 없다
error: Please commit or stash them. # 로컬 작업 폴더에 수정했지만 아직 git add가 안된 파일이 있다.
```

```
Changes not staged for commit:
        modified:   ../assets/img/ti_clock/pipeline_Examp.png
```

### merge vs rebase 차이

```
갈라진 상태
        A1 ─ A2          (로컬)
       /
  ── O
       \
        B1 ─ B2          (원격)

merge                             rebase
  O ─ A1 ─ A2 ─ M                   O ─ B1 ─ B2 ─ A1' ─ A2'
   \           /
    B1 ─ B2
```

|  | merge | rebase |
| --- | --- | --- |
| 동작 | 양쪽 끝을 합친, 합류 커밋 M을 새로 만듦 | 내 커밋을 떼어서 상대 끝에 다시 붙임 |
| 히스토리 | 갈래가 남음 | 일직선 |

### 원인

rebase는 작업 트리가 깨끗해야 실행됨. `_posts` 폴더 안에서 `git add .` 실행 → `.`은 현재 폴더 하위만 대상 → `assets/` 쪽 변경은 stage되지 않음

### 재시도

```powershell
cd ..          # 레포 루트로 이동
git add -A     # 레포 전체 stage
git commit -m "..."
```

![git add -A 후에도 unstaged 상태](/assets/img/github/add-a-still-unstaged.png)

여전히 문제가 발생함..

---

## 3. 문제 발생3 : 대소문자만 다른 중복 파일 (Windows)

### 상황

add를 해도 stage가 안 되고, modified : assets/img/ti_clock/pipeline_Examp.png 문제가 발생함

### 원인 확인

```powershell
git ls-files assets/img/ti_clock # git이 추적 중인 파일 목록을 확인(git 인덱스)
```

![git ls-files 결과 - 대소문자 중복](/assets/img/github/ls-files-case-duplicate.png)

Examp.png랑 examp.png 2개가 존재함을 확인할 수 있음. 그러나 git add -A를 할 때 윈도우가 대소문자를 구분하지 않아서 작업 폴더에 파일이 하나(examp=Examp)로 생각.

윈도우가 대소문자를 구분하지 않는다는 근거는 아래와 같음.

![git restore 후 modified 파일명이 바뀜](/assets/img/github/restore-case-flip.png)

git restore 전에는 examp.png가 modified되지 않은 상태였으나.. git restore를 한 후에는 examp.png가 modified가 됐음.. 이 말은 윈도우가 Examp.png랑 examp.png를 구분하지 않아서 git restore Examp.png를 수행했을 때 examp.png를 이전 상태로 되돌리게 됐고, 그 결과 modified에 examp.png가 발생하게 됐음을 알 수 있다.

| 위치 | 파일 |
| --- | --- |
| Git 저장소 | 2개 (`pipeline_Examp.png`, `pipeline_examp.png`) |
| Windows 폴더 | 1개 (대소문자 구분 X) |

디스크의 파일 1개를 두 엔트리가 서로 차지 → 한쪽은 항상 modified.

GitHub Pages(리눅스)는 대소문자 구분 → 포스트가 참조하는 이름을 남겨야 함

### 포스트가 참조하는 이름 확인(대문자 png를 참조하는지 소문자 png를 참조하는지 확인 후 둘 중 하나를 지우기 위함)

```powershell
git grep -n -i "pipeline_examp" -- _posts
```

![git grep 결과 - 포스트는 소문자 참조](/assets/img/github/grep-post-image-ref.png)

### 중복 제거(소문자 png를 포스트가 참조함을 확인했으니 대문자 png를 삭제)

```powershell
git rm --cached assets/img/ti_clock/pipeline_Examp.png
git restore assets/img/ti_clock/pipeline_examp.png
git commit -m "대소문자 중복 이미지 정리"
```

### 그런데 rebase가 또 멈춤

![detached HEAD 상태에서 push 실패](/assets/img/github/push-detached-head.png)

일단 HEAD가 브랜치를 가리키지 않고 있음. 커밋을 하나 가리키고 있는 상태... git push는 현재 로컬의 브랜치를 원격의 같은 브랜치로 보내는 건데,, 현재 브랜치가 없으니 어디로 보낼 지 몰라 stop된 상태이다.

status 확인 결과 rebase가 진행 중인 채로 stop됨

![rebase 진행 중 상태](/assets/img/github/rebase-in-progress-status.png)

```
                     A1 ─ A2(5dda787)     ← 여기서 Examp.png 삭제(로컬에서만 확인가능, 원격에 push가 거부돼서 원격에서는 이 사실을 알 수 없음)
                    /
  ── O (중복 2개) ──
                    \
                     B1 … B6(d49a96d)    ← 원격 스냅샷: 중복 2개 그대로
```

---

## 4. 해결 : rebase 취소 후 merge

```powershell
git rebase --abort
git status                                   # working tree clean 확인
```

![rebase abort 후 working tree clean](/assets/img/github/rebase-abort-status.png)

```powershell
git pull --no-rebase --no-edit origin main   # merge 방식으로 받기
git push
```

```
Merge made by the 'ort' strategy.
...
   d49a96d..1e8168c  main -> main
```

merge는 로컬(중복 정리된 상태)을 기준으로 원격 변경만 합치므로 원격의 중복 파일이 디스크에 펼쳐지지 않음 → 통과

### merge vs rebase

```
merge                              rebase
  O ─ A1 ─ A2 ─── M                  O ─ B1 ─ … ─ B6 ─ A1' ─ A2'
   \             /
    B1 ─ … ─ B6
```

최종 파일 내용은 같고 히스토리 모양만 다름. merge는 갈래 + 합류 커밋(기존 커밋 유지), rebase는 일직선(커밋 재생성, 해시 변경, push한 커밋엔 사용 X). 둘 다 "공통 조상 기준으로 양쪽 변경을 모두 반영" (합집합/교집합 아님)

---

## 정리 / 재발 방지

TODO:

- git 명령은 레포 루트에서 실행 (`git add -A`)
- 작업 시작 전 `git pull --rebase` 먼저 ==> 로컬을 원격의 최신 상태로 업데이트 하기 위함
- `git config --global pull.rebase true`
- 대소문자만 바꾸는 이름 변경은 탐색기 대신 `git mv`
- GitHub 웹 업로드 때 생긴 폴더 생성용 `test` 파일 정리
- `git push --force`는 원격 커밋을 날리므로 지양
