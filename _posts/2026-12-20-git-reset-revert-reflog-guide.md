---
layout: single
title: "Git reset과 revert 차이"
excerpt: "Git reset과 revert, reflog의 차이와 soft·mixed·hard 복구, revert 충돌·force-with-lease 주의점을 정리했습니다."
classes: wide
toc: true
date: 2026-12-20 09:10:19 +0900
categories: ["블로그 & DevOps"]
tags: [개발 환경, 깃허브 블로그, 트러블슈팅]
---

> **한눈에 보기**
> 1. **커밋 전** 수정을 버리려면 `git restore <파일>`, 스테이징만 취소하려면 `git restore --staged <파일>`입니다.
> 2. **아직 push 안 한 커밋**을 취소할 때는 `git reset --soft`, `--mixed`, `--hard`를 씁니다. 기본값은 `--mixed`이고, `--hard`는 작업 파일의 변경까지 덮어씁니다.
> 3. **이미 push한 커밋**은 `git revert <커밋>`으로 반대 변경을 새 커밋으로 올려 되돌립니다. 이력이 남아 공유 브랜치에서도 안전합니다.
> 4. **`reset --hard` 실수**는 `git reflog`로 이전 해시를 찾아 `git reset --hard HEAD@{1}`처럼 복구합니다. 단, 커밋한 적 없는 변경은 되살릴 수 없습니다.

```text
상황별로 먼저 고를 명령 한 줄

  push 전 · 커밋 전        →  git restore             (작업 디렉터리 / 스테이징 되돌리기)
  push 전 · 커밋을 고칠 때  →  git commit --amend      (직전 커밋만)
  push 전 · 커밋을 취소할 때 →  git reset --soft|mixed|hard HEAD~1
  push 후 · 공유 브랜치     →  git revert <커밋>        (새 커밋으로 상쇄, 일반 push)
  reset --hard 실수         →  git reflog → git reset --hard <해시>
```

안녕하세요! 오늘은 Git을 쓰다 보면 누구나 한 번은 검색하게 되는 **"git reset과 revert는 뭐가 다르지?"**를 정리해 보겠습니다.

처음 Git을 배울 때는 커밋을 되돌리는 방법이 하나만 있는 줄 알지만, 막상 찾아보면 `restore`, `reset`, `revert`, `checkout`, `reflog`가 한꺼번에 나와서 더 헷갈립니다. 이 명령들은 모두 "되돌린다"는 말로 설명되지만 **되돌리는 대상이 다릅니다.** 어떤 것은 작업 중인 파일을 되돌리고, 어떤 것은 커밋 기록 자체를 이동시키고, 어떤 것은 과거 커밋의 반대 변경을 새 커밋으로 남깁니다.

가장 중요한 구분은 **그 커밋이 이미 원격 저장소(GitHub)에 올라갔는지**입니다. 아직 내 컴퓨터에만 있는 커밋은 기록을 고쳐도 남에게 영향이 없지만, 이미 push한 커밋의 기록을 바꾸면 함께 쓰는 사람들의 브랜치가 어긋납니다. 그래서 Git도 push 전에는 이력을 바꾸는 명령(`reset`, `amend`)을, push 후에는 이력을 보존하는 명령(`revert`)을 쓰도록 나누어 두었습니다.

이 글에 나오는 모든 명령과 출력은 리눅스의 Git 2.47.3에서 실제 저장소를 만들어 실행한 결과를 그대로 옮겼습니다. 작성자 이름과 이메일은 예시용 가명(`Hong Gil-dong`, `dev@example.com`)을 썼고, 커밋 해시는 실행 환경마다 달라지므로 본문의 해시는 예시로만 보시면 됩니다. 실습 경로는 `~/git-lab/...`로 표시했습니다.

## 이 글의 실습 환경

```bash
git --version
```

```text
git version 2.47.3
```

- 리눅스(비 root 계정), 로케일은 메시지 비교를 위해 `LC_ALL=C`로 맞췄습니다.
- 커밋 날짜는 실습 재현을 위해 2026년 12월 20일로 고정했습니다.
- 출력에서 `HEAD is now at ...` 같은 문장이나 오류 메시지는 실제 실행 결과를 그대로 담았고, 출력이 없는 명령(성공 시 아무것도 찍지 않는 `git restore` 등)은 명령 블록만 있습니다.

## 1장. 상황별 선택 표

명령 이름을 외우기보다 **지금 내 상황이 어느 칸에 해당하는지**를 먼저 찾아보세요.

| 지금 상황 | 먼저 쓸 명령 | 커밋 기록에 생기는 일 | 이미 push 했다면 |
|---|---|---|---|
| 커밋 전, 작업 중인 수정을 버리고 싶다 | `git restore <파일>` | 변동 없음 | 상관없음 |
| 커밋 전, `git add`한 것만 취소하고 싶다 | `git restore --staged <파일>` | 변동 없음 | 상관없음 |
| 직전 커밋 메시지를 고치거나 빠뜨린 파일을 넣고 싶다 | `git commit --amend` | 직전 커밋이 새 커밋으로 바뀜(해시 변경) | push 전에만 |
| 아직 push 안 한 최근 커밋을 취소하고 싶다(수정은 남김) | `git reset --soft HEAD~1` 또는 `--mixed` | 브랜치가 이전 커밋으로 이동 | 로컬에서만 |
| 최근 커밋과 그 변경까지 완전히 버리고 싶다 | `git reset --hard HEAD~1` | 이동하고 작업 파일도 덮어씀 | 로컬에서만 |
| 이미 push한 커밋을 되돌리고 싶다(공유 브랜치) | `git revert <커밋>` | 반대 변경을 새 커밋으로 추가 | 일반 `git push` |
| `reset --hard`를 잘못 실행했다 | `git reflog` → `git reset --hard <해시>` | 이전 커밋으로 복구 | 로컬 reflog만 |

한 줄로 줄이면 **"push 전에는 reset(또는 amend), push 후에는 revert"**입니다. 다만 직전 커밋을 고치는 `amend`도 push한 뒤에는 이력을 바꾸는 일이라, 공유 브랜치에서는 쓰지 않는 것이 원칙입니다.

## 2장. Git의 3영역과 HEAD: 무엇을 되돌리는가

`restore`, `reset`, `revert`가 왜 이렇게 다르게 동작하는지 알려면 Git이 파일을 세 곳에 나누어 둔다는 점을 먼저 알아야 합니다.

```text
   Working Tree              Staging Area (index)            Repository (.git)
   내가 편집 중인 파일        다음 커밋에 담을 목록            커밋들의 기록
        │   git add <파일>  ─────────────▶  │                        │
        │                                  │  git commit  ─────────▶│
        │  ◀── git restore <파일>  (index의 내용을 작업 디렉터리로 덮어씀)
        │  ◀── git restore --staged <파일>  (index만 HEAD로 되돌림)
        │  ◀── git reset --soft  (브랜치가 가리키는 커밋만 이동)
        │  ◀── git reset --mixed (브랜치 + index 이동, 작업 디렉터리는 유지)
        │  ◀── git reset --hard  (브랜치 + index + 작업 디렉터리까지 덮어씀)
```

| 영역 | 다른 이름 | 채우는 명령 | 되돌리는 대표 명령 |
|---|---|---|---|
| Working Tree | 작업 디렉터리 | (편집기로 직접 수정) | `git restore <파일>`, `git reset --hard` |
| Staging Area | index, 스테이징 | `git add <파일>` | `git restore --staged <파일>`, `git reset --mixed` |
| Repository | 커밋 기록, `.git` | `git commit` | `git reset`, `git revert` |

**HEAD**는 "지금 내가 서 있는 커밋"을 가리키는 포인터입니다. 보통은 현재 브랜치(`main`)를 가리키고, 브랜치가 다시 최신 커밋을 가리키는 구조입니다. 그래서 `HEAD~1`은 "첫 번째 부모 쪽으로 한 칸 이전 커밋", `HEAD^`는 "첫 번째 부모", `HEAD^2`는 "머지 커밋의 두 번째 부모"를 뜻합니다. 이 차이는 5장에서 실습으로 보여 드리겠습니다.

말로만 하면 헷갈리니 `git status` 출력을 실제로 하나 보겠습니다. 아래는 `app.py`는 `git add`해서 스테이징에 올라가 있고, `README.md`는 편집만 한 상태입니다.

```bash
git status --short
```

```text
 M README.md
M  app.py
```

```bash
git status
```

```text
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   app.py

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   README.md
```

`Changes to be committed:` 아래에 있는 것이 Staging Area에 올라간 변경, `Changes not staged for commit:` 아래에 있는 것이 Working Tree에만 있는 변경입니다. `git status --short`로 보면 왼쪽 열이 Staging Area, 오른쪽 열이 Working Tree입니다.

| 짧은 표시 | 뜻 |
|---|---|
| `M  app.py` | 스테이징에 올라간 수정(커밋하면 들어감) |
| <code>&#32;M README.md</code> | 작업 디렉터리에서만 수정(아직 <code>git add</code> 전) |
| `MM app.py` | 스테이징과 작업 디렉터리에 각각 다른 수정이 있음 |
| `?? notes.txt` | Git이 아직 추적하지 않는 untracked 파일 |

## 3장. 커밋 전 되돌리기: git restore

아직 커밋하지 않은 수정은 `git restore`로 되돌립니다. 2장에서 본 상태(`README.md`는 작업 디렉터리에서 수정, `app.py`는 스테이징됨)에서 시작합니다.

먼저 작업 디렉터리에서만 고친 `README.md`의 변경을 버려 보겠습니다.

```bash
git restore README.md
```

출력이 없다면 성공입니다. 상태를 보면 `README.md`가 목록에서 사라지고 스테이징된 `app.py`만 남습니다. 파일 내용도 원래대로 돌아왔습니다.

```bash
git status --short
```

```text
M  app.py
```

```bash
cat README.md
```

```text
# demo
```

이번에는 `app.py`의 스테이징을 취소해 보겠습니다. `--staged`만 붙이면 **스테이징 목록에서만 내려오고 파일 내용은 그대로 남습니다.**

```bash
git restore --staged app.py
```

```bash
git status --short
```

```text
 M app.py
```

이제 `app.py`는 작업 디렉터리에서만 수정된 상태(<code>&#32;M app.py</code>)가 됐습니다. 여기서 `git restore app.py`를 실행하면 파일 내용이 마지막 커밋(`print('v1')`)으로 돌아옵니다.

```bash
git restore app.py
```

```bash
git status
```

```text
On branch main
nothing to commit, working tree clean
```

```bash
cat app.py
```

```text
print('v1')
```

### 스테이징과 작업 디렉터리를 한 번에 되돌리려면 (`-SW`)

파일을 수정해서 `git add`까지 했는데 그 위에 또 수정한 상태(`MM app.py`)라면, `git restore app.py`만으로는 스테이징된 내용이 남습니다. 이때는 `--staged`와 `--worktree`를 함께 붙여 **둘 다 HEAD 기준으로** 되돌립니다. 짧게 `-SW`로 써도 됩니다.

```bash
git status --short
```

```text
MM app.py
```

```bash
git restore --staged --worktree app.py
```

```bash
git status --short
```

```bash
cat app.py
```

```text
print('v1')
```

반대로 스테이징만 되어 있고 작업 디렉터리가 index와 같은 상태에서 `git restore app.py`를 실행하면 아무 일도 일어나지 않습니다. `git restore`는 `--source`를 주지 않으면 **index의 내용을 작업 디렉터리로 복사**하기 때문에, index에 이미 새 내용이 있으면 같은 내용을 다시 덮어쓸 뿐입니다.

```bash
git restore app.py
```

```bash
git status --short
```

```text
M  app.py
```

```bash
git restore --staged --worktree app.py
```

### 예전 명령(`checkout --`, `reset HEAD`)과 비교

예전부터 쓰던 `git checkout -- <파일>`과 `git reset HEAD <파일>`도 계속 동작합니다. 다만 `checkout --`은 index 내용을 작업 디렉터리에 덮어쓰는 명령이라, 스테이징된 변경은 지우지 못합니다. 반면 `git checkout HEAD -- <파일>`은 index와 작업 디렉터리를 **둘 다** HEAD로 되돌립니다. 이처럼 `git checkout`은 하는 일이 여러 가지라 헷갈리기 쉬워서 Git 2.23(2019년 8월)에서 `git restore`(파일 복원)와 `git switch`(브랜치 이동)가 새로 나왔습니다.

```bash
git checkout -- app.py
```

```bash
git status --short
```

```text
M  app.py
```

```bash
git checkout HEAD -- app.py
```

```bash
git status --short
```

`git reset HEAD <파일>`은 스테이징만 취소하고 작업 디렉터리 변경은 남깁니다. 출력에 `Unstaged changes after reset:`이 찍히는 것이 정상입니다.

```bash
git reset HEAD app.py
```

```text
Unstaged changes after reset:
M	app.py
```

```bash
git status --short
```

```text
 M app.py
```

```bash
git restore app.py
```

```bash
git status --short
```

정리하면 다음 표와 같습니다.

| 하려는 일 | 새 명령(Git 2.23+) | 예전 명령 | index(스테이징)에 미치는 영향 |
|---|---|---|---|
| 작업 디렉터리 수정 버리기 | `git restore <파일>` | `git checkout -- <파일>` | 둘 다 index는 그대로, 작업 디렉터리만 index 내용으로 덮어씀 |
| 스테이징만 취소(수정 유지) | `git restore --staged <파일>` | `git reset HEAD <파일>` | index만 HEAD 내용으로 되돌림 |
| 스테이징과 작업 모두 되돌리기 | `git restore --staged --worktree <파일>` (`-SW`) | `git checkout HEAD -- <파일>` | 둘 다 HEAD로 되돌림 |
| 이전 커밋의 파일 내용만 꺼내기 | `git restore --source=HEAD~1 <파일>` | `git checkout HEAD~1 -- <파일>` | restore는 작업 디렉터리만, checkout은 index까지 바뀜 |

마지막 줄의 차이를 실제로 확인해 보겠습니다. 커밋이 두 개(`v1`, `v2`) 쌓인 저장소에서 `v1`을 꺼내 봅니다.

```bash
git restore --source=HEAD~1 app.py
```

```bash
cat app.py
```

```text
print('v1')
```

```bash
git status --short
```

```text
 M app.py
```

`git restore --source=HEAD~1 app.py`는 작업 디렉터리만 `v1`으로 바꾸고 index는 그대로 두어 <code>&#32;M app.py</code>가 됩니다. 반대로 예전 `git checkout HEAD~1 -- app.py`는 index까지 `v1`로 바꾸어 `M  app.py`(스테이징된 변경)가 됩니다.

```bash
git checkout HEAD~1 -- app.py
```

```bash
git status --short
```

```text
M  app.py
```

```bash
cat app.py
```

```text
print('v1')
```

## 4장. 직전 커밋 고치기: git commit --amend

방금 한 커밋의 메시지에 오타가 있거나, 파일 하나를 빠뜨린 것을 알아차렸다면 `git commit --amend`로 직전 커밋을 고칠 수 있습니다. 커밋을 새로 하나 더 만드는 것이 아니라 **직전 커밋 자체를 교체**합니다.

먼저 커밋 메시지를 고쳐 보겠습니다. 두 번째 커밋 메시지를 `seocnd: print v2`로 잘못 적었습니다.

```bash
git log --oneline
```

```text
6e9038b seocnd: print v2
99b2a6a first: add app
```

`git commit --amend -m 'second: print v2'`로 메시지를 바꿉니다.

```bash
git commit --amend -m 'second: print v2'
```

```text
[main 35a1e07] second: print v2
 Date: Sun Dec 20 09:01:00 2026 +0900
 1 file changed, 1 insertion(+), 1 deletion(-)
```

```bash
git log --oneline
```

```text
35a1e07 second: print v2
99b2a6a first: add app
```

출력을 보면 두 가지가 눈에 띕니다. 첫째, 커밋 해시가 바뀌었습니다(`6e9038b` → `35a1e07`). 커밋 해시는 커밋 내용·부모·작성자·시간·메시지를 모두 합쳐 계산하므로 메시지를 고치면 새 커밋이 됩니다. 둘째, 출력의 `Date:`가 원래 커밋의 작성 시각(`09:01`)으로 남아 있습니다. `amend`는 **작성자(author)와 작성 시각은 유지**하고 커미터(committer) 정보만 새로 기록합니다.

이번에는 빠뜨린 파일(`tests.py`)을 직전 커밋에 넣어 보겠습니다. 파일을 수정한 뒤 `git add`로 스테이징하고 `--no-edit`로 기존 메시지를 그대로 씁니다.

```bash
git status --short
```

```text
 M tests.py
```

```bash
git commit --amend --no-edit
```

```text
[main 796f69a] second: print v2
 Date: Sun Dec 20 09:01:00 2026 +0900
 2 files changed, 2 insertions(+), 2 deletions(-)
```

```bash
git log --oneline
```

```text
796f69a second: print v2
99b2a6a first: add app
```

```bash
git show --stat --oneline HEAD
```

```text
796f69a second: print v2
 app.py   | 2 +-
 tests.py | 2 +-
 2 files changed, 2 insertions(+), 2 deletions(-)
```

```bash
git status --short
```

커밋이 하나 늘지 않고 2개 그대로인 채 `tests.py` 변경이 두 번째 커밋에 합쳐졌습니다. `--no-edit`는 메시지 편집기를 열지 않고 기존 메시지를 그대로 쓰라는 뜻입니다.

### amend한 커밋이 이미 push되어 있었다면

`amend`로 커밋을 교체하면 해시가 바뀌므로, 원격에 올라가 있는 커밋을 amend하면 원격의 이력과 내 이력이 갈라집니다. 이 상태에서 평범하게 push하면 Git이 거절합니다.

```bash
git push -u origin main
```

```text
To ~/git-lab/amend-push.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

```bash
git push origin main
```

```text
To ~/git-lab/amend-push.git
   6540c1f..c220d61  main -> main
```

이제 메시지만 고쳐 amend한 뒤 push해 보겠습니다. 원격에는 예전 해시 `c220d61`이, 로컬에는 새 해시 `bbca47d`가 있어 원격이 내 로컬을 따라올 수 없습니다.

```bash
git commit --amend -m 'second: print v2'
```

```text
[main bbca47d] second: print v2
 Date: Sun Dec 20 09:02:00 2026 +0900
 1 file changed, 1 insertion(+), 1 deletion(-)
```

```bash
git push origin main
```

```text
To ~/git-lab/amend-push.git
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to '~/git-lab/amend-push.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

이때 **혼자만 쓰는 개인 브랜치**라면 `git push --force-with-lease`로 교체할 수 있습니다. 다만 여러 사람이 함께 쓰는 브랜치라면 amend를 하지 말고, 이미 올라간 커밋은 뒤에서 배울 `git revert`로 되돌리는 것이 안전합니다.

```bash
git push --force-with-lease origin main
```

```text
To ~/git-lab/amend-push.git
 + c220d61...bbca47d main -> main (forced update)
```

## 5장. git reset 3가지 모드: --soft, --mixed, --hard

`git reset`은 브랜치가 가리키는 커밋을 이전으로 옮깁니다. 이때 **어디까지 함께 되돌리는지**를 고르는 옵션이 `--soft`, `--mixed`, `--hard` 세 가지입니다. 아직 push하지 않은 내 로컬 커밋을 취소하거나 여러 커밋을 하나로 합칠 때 씁니다.

실습용으로 커밋 5개를 만들고, 5번째 커밋을 지우는 상황을 준비했습니다. `README.md`에는 스테이징된 수정이, `config.yml`에는 스테이징하지 않은 수정이 하나씩 더 있는 상태입니다.

```bash
git log --oneline
```

```text
90a61fd fifth: print v3
91f2035 fourth: debug off
56499f6 third: add usage
27ffd47 second: print v2
192f960 first: initial files
```

```bash
git status --short
```

```text
M  README.md
 M config.yml
```

### --soft: 커밋만 취소, 변경은 스테이징된 채 유지

```bash
git reset --soft HEAD~1
```

```bash
git status --short
```

```text
M  README.md
M  app.py
 M config.yml
```

```bash
git log --oneline -3
```

```text
91f2035 fourth: debug off
56499f6 third: add usage
27ffd47 second: print v2
```

```bash
git diff --cached --stat
```

```text
 README.md | 1 +
 app.py    | 2 +-
 2 files changed, 2 insertions(+), 1 deletion(-)
```

```bash
cat app.py
```

```text
print('v3')
```

`--soft`는 브랜치만 이전 커밋(`fourth: debug off`)으로 옮기고 index와 작업 디렉터리는 그대로 둡니다. 그래서 5번째 커밋에 들어 있던 `app.py` 변경(`v3`)이 스테이징된 상태로 남고, 원래 스테이징되어 있던 `README.md` 변경도 그대로 있습니다. 이 상태에서 바로 `git commit`을 하면 5번째 커밋에 있던 변경을 다른 파일과 합쳐 새 커밋으로 다시 만들 수 있습니다.

### --mixed: 커밋 취소 + 스테이징 해제, 수정은 작업 디렉터리에 유지

```bash
git reset --mixed HEAD~1
```

```text
Unstaged changes after reset:
M	README.md
M	app.py
M	config.yml
```

```bash
git status --short
```

```text
 M README.md
 M app.py
 M config.yml
```

```bash
git log --oneline -3
```

```text
91f2035 fourth: debug off
56499f6 third: add usage
27ffd47 second: print v2
```

```bash
git diff --stat
```

```text
 README.md  | 1 +
 app.py     | 2 +-
 config.yml | 1 +
 3 files changed, 3 insertions(+), 1 deletion(-)
```

```bash
cat app.py
```

```text
print('v3')
```

`--mixed`는 브랜치와 index를 함께 되돌립니다. index가 새 HEAD에 맞춰지므로 스테이징이 모두 풀리고, 변경은 전부 작업 디렉터리에 남습니다. 출력의 `Unstaged changes after reset:` 목록이 풀린 파일들입니다. `git commit`을 다시 하려면 원하는 파일만 골라 `git add`한 뒤 커밋하면 됩니다.

### --hard: 커밋 취소 + 스테이징 해제 + 작업 디렉터리까지 덮어쓰기

```bash
git reset --hard HEAD~1
```

```text
HEAD is now at 91f2035 fourth: debug off
```

```bash
git status --short
```

```bash
git log --oneline -3
```

```text
91f2035 fourth: debug off
56499f6 third: add usage
27ffd47 second: print v2
```

```bash
cat app.py
```

```text
print('v2')
```

```bash
cat README.md
```

```text
# demo
usage
```

```bash
cat config.yml
```

```text
debug: false
```

`--hard`는 세 영역을 모두 새 HEAD에 맞춥니다. 5번째 커밋의 `app.py` 변경은 물론, 스테이징되어 있던 `README.md`의 `more` 줄과 작업 중이던 `config.yml`의 `verbose` 줄까지 **전부 사라졌습니다.** 되돌릴 수 없는 변경이므로 실행 전에 정말 버려도 되는 변경인지 꼭 확인해야 합니다.

### 옵션을 생략하면 기본은 --mixed

`git reset HEAD~1`처럼 옵션을 빼면 `--mixed`로 동작합니다. 커밋 하나를 취소하고 수정은 남겨 다시 커밋하고 싶을 때 쓰는 가장 흔한 형태입니다.

```bash
git reset HEAD~1
```

```text
Unstaged changes after reset:
M	app.py
```

```bash
git status --short
```

```text
 M app.py
```

세 모드를 한 표로 정리했습니다.

| 명령 | 브랜치(HEAD) | Staging Area(index) | Working Tree | 주로 쓰는 경우 |
|---|---|---|---|---|
| `git reset --soft HEAD~1` | 이전 커밋으로 이동 | 유지(변경이 스테이징된 채 남음) | 유지 | 최근 커밋을 합치거나 메시지를 다시 쓰기 |
| `git reset --mixed HEAD~1` (기본) | 이동 | 새 HEAD에 맞춤(스테이징 해제) | 유지 | 커밋만 취소하고 수정은 남겨 다시 커밋 |
| `git reset --hard HEAD~1` | 이동 | 새 HEAD에 맞춤 | 덮어씀(변경 삭제) | 변경까지 버리고 완전히 초기화 |

`--soft`는 공식 문서에서도 여러 커밋을 하나로 합치는 예로 안내합니다. 예를 들어 최근 3개 커밋을 하나로 합치려면 `git reset --soft HEAD~3` 후 `git commit`을 한 번 하면 됩니다.

### `HEAD~1`과 `HEAD^`, `HEAD^2`의 차이

`~`(틸드)와 `^`(캐럿)는 둘 다 "이전 커밋"을 가리키지만, 머지 커밋 앞에서는 뜻이 달라집니다. 아래처럼 `feature` 브랜치를 `--no-ff`로 머지해 머지 커밋 `D`가 생긴 저장소를 봅시다.

```bash
git log --oneline --graph
```

```text
*   98caa4b D: merge feature
|\  
| * a23c1b6 B: feature work
* | e226c04 C: main work
|/  
* 209fce9 A: base
```

| 표기 | 가리키는 커밋 | 이유 |
|---|---|---|
| `HEAD~1` | `C: main work` | 첫 번째 부모를 한 번 거슬러 올라감 |
| `HEAD^` | `C: main work` | `HEAD^1`과 같음(첫 번째 부모) |
| `HEAD^1` | `C: main work` | 머지 당시 내가 있던 가지(`main`) 쪽 부모 |
| `HEAD^2` | `B: feature work` | 머지해 들어온 가지(`feature`) 쪽 부모 |
| `HEAD~2` | `A: base` | 첫 번째 부모를 두 번 거슬러 올라감 |

실제 출력으로 확인하면 다음과 같습니다.

```bash
git log --oneline -1 HEAD~1
```

```text
e226c04 C: main work
```

```bash
git log --oneline -1 HEAD^1
```

```text
e226c04 C: main work
```

```bash
git log --oneline -1 HEAD^
```

```text
e226c04 C: main work
```

```bash
git log --oneline -1 HEAD^2
```

```text
a23c1b6 B: feature work
```

```bash
git log --oneline -1 HEAD~2
```

```text
209fce9 A: base
```

`~N`은 "첫 번째 부모를 N번", `^N`은 "N번째 부모를 한 번"이라고 기억하면 됩니다. 머지 커밋을 되돌릴 때 어느 부모를 기준으로 할지(`-m 1`) 정하는 이야기는 6장에서 다시 나옵니다.

## 6장. 이미 push한 커밋 되돌리기: git revert

이미 원격에 올라간 커밋은 `reset`으로 이력을 바꾸지 않고, **그 커밋이 한 일을 정확히 반대로 하는 새 커밋**을 만들어 되돌립니다. 이것이 `git revert`입니다. 기존 이력은 그대로 남고 앞에 "Revert ..." 커밋이 하나 추가되므로, 그대로 push하면 다른 사람의 저장소와 충돌하지 않습니다.

### 6-1. 새 커밋으로 안전하게 상쇄하기

커밋 4개(`first` ~ `fourth`)가 있는 저장소에서 마지막 `fourth: add usage` 커밋을 되돌려 보겠습니다. `git revert`는 보통 커밋 메시지 편집기를 열기 때문에, 기본 메시지를 그대로 쓰려면 `--no-edit`를 붙입니다.

```bash
git log --oneline
```

```text
d368f1f fourth: add usage
1022f8c third: print v3
3d46030 second: print v2
da2c85b first: add app
```

```bash
git revert --no-edit HEAD
```

```text
[main 7443183] Revert "fourth: add usage"
 Date: Sun Dec 20 09:04:00 2026 +0900
 1 file changed, 1 deletion(-)
```

```bash
git log --oneline
```

```text
7443183 Revert "fourth: add usage"
d368f1f fourth: add usage
1022f8c third: print v3
3d46030 second: print v2
da2c85b first: add app
```

```bash
git show --stat --oneline HEAD
```

```text
7443183 Revert "fourth: add usage"
 README.md | 1 -
 1 file changed, 1 deletion(-)
```

```bash
cat README.md
```

```text
# demo
```

`fourth: add usage` 커밋은 그대로 남아 있고, 그 위에 `Revert "fourth: add usage"`라는 새 커밋이 추가됐습니다. 새 커밋의 변경은 원래 커밋의 반대(추가한 줄을 삭제)이고, `README.md`도 `usage` 줄이 빠진 이전 내용으로 돌아왔습니다. 기본 커밋 메시지 본문에는 `This reverts commit <원래 커밋 해시>.`가 자동으로 들어갑니다.

### 6-2. 여러 커밋 한 번에 되돌리기: 범위 지정

`git revert`는 범위(`A..B`)를 주면 여러 커밋을 한꺼번에 되돌립니다. 다만 git log의 범위와 마찬가지로 **시작 커밋 A는 포함되지 않고, A 다음 커밋부터 B까지**가 대상입니다. 아래 저장소에서 `HEAD~2`는 `second: print v2`이므로, `HEAD~2..HEAD`는 그다음 커밋인 `third`와 `fourth` 두 개만 되돌립니다.

```bash
git log --oneline
```

```text
d368f1f fourth: add usage
1022f8c third: print v3
3d46030 second: print v2
da2c85b first: add app
```

```bash
git revert --no-edit HEAD~2..HEAD
```

```text
[main 7443183] Revert "fourth: add usage"
 Date: Sun Dec 20 09:04:00 2026 +0900
 1 file changed, 1 deletion(-)
[main 12a6589] Revert "third: print v3"
 Date: Sun Dec 20 09:04:00 2026 +0900
 1 file changed, 1 insertion(+), 1 deletion(-)
```

```bash
git log --oneline
```

```text
12a6589 Revert "third: print v3"
7443183 Revert "fourth: add usage"
d368f1f fourth: add usage
1022f8c third: print v3
3d46030 second: print v2
da2c85b first: add app
```

```bash
cat app.py
```

```text
print('v2')
```

```bash
cat README.md
```

```text
# demo
```

두 커밋이 `fourth`, `third` 순서(최신 커밋부터)로 차례로 revert됐습니다. `HEAD~2`(`second`)가 빠진 것을 확인할 수 있습니다. 시작 커밋까지 함께 되돌리고 싶다면 한 칸 앞에서 범위를 시작하면 됩니다. `HEAD~3..HEAD`는 `second`, `third`, `fourth` 세 커밋을 모두 되돌립니다.

```bash
git revert --no-edit HEAD~3..HEAD
```

```text
[main 7443183] Revert "fourth: add usage"
 Date: Sun Dec 20 09:04:00 2026 +0900
 1 file changed, 1 deletion(-)
[main 12a6589] Revert "third: print v3"
 Date: Sun Dec 20 09:04:00 2026 +0900
 1 file changed, 1 insertion(+), 1 deletion(-)
[main 26a56b1] Revert "second: print v2"
 Date: Sun Dec 20 09:04:00 2026 +0900
 1 file changed, 1 insertion(+), 1 deletion(-)
```

```bash
git log --oneline
```

```text
26a56b1 Revert "second: print v2"
12a6589 Revert "third: print v3"
7443183 Revert "fourth: add usage"
d368f1f fourth: add usage
1022f8c third: print v3
3d46030 second: print v2
da2c85b first: add app
```

```bash
cat app.py
```

```text
print('v1')
```

정리하면 `git revert HEAD~2..HEAD`는 **2개**, `git revert HEAD~3..HEAD`는 **3개** 커밋을 되돌립니다. 범위 앞에 해시를 직접 쓰는 경우에도 왼쪽 해시 다음 커밋부터가 대상이라는 점은 같습니다. 여러 커밋을 되돌릴 때 커밋을 하나씩 만들지 않고 한 번에 커밋하고 싶다면 `git revert --no-commit <범위>`로 변경만 스테이징한 뒤 직접 커밋해도 됩니다.

### 6-3. 머지 커밋 되돌리기: `-m 1`

머지 커밋은 부모가 두 개라서 "어느 쪽을 기준으로 되돌릴지"가 정해지지 않으면 revert할 수 없습니다. 머지 커밋을 그냥 revert해 보면 다음처럼 거절됩니다.

```bash
git log --oneline --graph
```

```text
*   98caa4b D: merge feature
|\  
| * a23c1b6 B: feature work
* | e226c04 C: main work
|/  
* 209fce9 A: base
```

```bash
git revert HEAD
```

```text
error: commit 98caa4b69fb4f2a9df1081cd24622b6ad21d720e is a merge but no -m option was given.
fatal: revert failed
```

이때 `-m 1`(또는 `--mainline 1`)로 **기준이 되는 부모**를 지정합니다. 번호는 1부터 시작하고, 머지할 때 내가 서 있던 브랜치(`main`)가 첫 번째 부모, 머지해 들어온 브랜치(`feature`)가 두 번째 부모입니다. `-m 1`은 "main 쪽을 유지하고 feature로 들어온 변경을 되돌린다"는 뜻입니다.

```bash
git revert -m 1 --no-edit HEAD
```

```text
[main c64c1d4] Revert "D: merge feature"
 Date: Sun Dec 20 09:04:00 2026 +0900
 1 file changed, 1 deletion(-)
 delete mode 100644 feature.txt
```

```bash
git log --oneline --graph
```

```text
* c64c1d4 Revert "D: merge feature"
*   98caa4b D: merge feature
|\  
| * a23c1b6 B: feature work
* | e226c04 C: main work
|/  
* 209fce9 A: base
```

```bash
ls
```

```text
base.txt
main.txt
```

`feature.txt`가 사라지고 `base.txt`, `main.txt`만 남았습니다. 여기서 한 가지 함정이 있습니다. 되돌린 뒤 나중에 같은 `feature` 브랜치를 다시 머지해도 Git은 "이미 머지된 이력"으로 보고 아무것도 가져오지 않습니다.

```bash
git merge --no-ff feature -m 'E: merge feature again'
```

```text
Already up to date.
```

feature의 변경을 다시 살리려면 머지 커밋이 아니라 **방금 만든 revert 커밋을 revert**해야 합니다. 그러면 커밋 메시지는 `Reapply "D: merge feature"`가 되고 파일이 다시 돌아옵니다.

```bash
git revert --no-edit HEAD
```

```text
[main da37c93] Reapply "D: merge feature"
 Date: Sun Dec 20 09:06:00 2026 +0900
 1 file changed, 1 insertion(+)
 create mode 100644 feature.txt
```

```bash
ls
```

```text
base.txt
feature.txt
main.txt
```

```bash
git log --oneline --graph
```

```text
* da37c93 Reapply "D: merge feature"
* c64c1d4 Revert "D: merge feature"
*   98caa4b D: merge feature
|\  
| * a23c1b6 B: feature work
* | e226c04 C: main work
|/  
* 209fce9 A: base
```

공식 문서에서도 머지 커밋을 revert하면 "그 머지가 가져온 변경은 앞으로 다시 머지해도 들어오지 않는다"고 경고합니다. 머지 자체를 되돌리는 일은 신중하게 하고, 기능 하나만 문제라면 그 기능을 만든 개별 커밋을 revert하는 편이 다루기 쉽습니다.

### 6-4. revert 충돌 해결: `--continue`와 `--abort`

되돌리려는 커밋 뒤에 같은 줄을 다시 수정한 커밋이 있으면 revert 도중 충돌이 납니다. `second: print v2` 커밋을 `third: print v3` 커밋 다음 시점에서 되돌려 보겠습니다.

```bash
git revert HEAD~1
```

```text
Auto-merging app.py
CONFLICT (content): Merge conflict in app.py
error: could not revert a2e48ff... second: print v2
hint: After resolving the conflicts, mark them with
hint: "git add/rm <pathspec>", then run
hint: "git revert --continue".
hint: You can instead skip this commit with "git revert --skip".
hint: To abort and get back to the state before "git revert",
hint: run "git revert --abort".
hint: Disable this message with "git config advice.mergeConflict false"
```

`CONFLICT (content)`가 나오고 `git revert`가 멈춥니다. 이때 `git status`로 현재 상태를 확인합니다.

```bash
git status
```

```text
On branch main
You are currently reverting commit a2e48ff.
  (fix conflicts and run "git revert --continue")
  (use "git revert --skip" to skip this patch)
  (use "git revert --abort" to cancel the revert operation)

Unmerged paths:
  (use "git restore --staged <file>..." to unstage)
  (use "git add <file>..." to mark resolution)
	both modified:   app.py

no changes added to commit (use "git add" and/or "git commit -a")
```

충돌한 파일(`app.py`)을 열면 Git이 양쪽 내용을 표시한 충돌 표시가 들어 있습니다.

```bash
cat app.py
```

```text
<<<<<<< HEAD
print('v3')
=======
print('v1')
>>>>>>> parent of a2e48ff (second: print v2)
```

여기서 선택지는 세 가지입니다.

1. **취소하고 원래대로**: `git revert --abort`를 실행하면 revert를 시작하기 전 상태로 돌아갑니다.
2. **충돌을 해결하고 계속**: 파일을 직접 편집해 원하는 내용으로 고친 뒤 `git add <파일>`로 충돌 해결을 표시하고 `git revert --continue`를 실행합니다.
3. **이 커밋만 건너뛰기**: `git revert --skip`을 실행하면 현재 커밋을 건너뛰고 나머지 revert를 계속합니다.

먼저 `--abort`로 깨끗하게 되돌려 보겠습니다.

```bash
git revert --abort
```

```bash
git status
```

```text
On branch main
nothing to commit, working tree clean
```

이번에는 다시 revert를 시작해 `app.py`를 `print('v2 and v3 merged')`로 정리하고 `git add` 후 `--continue`로 마무리합니다.

```bash
git revert --continue
```

```text
[main 3547ca1] Revert "second: print v2"
 1 file changed, 1 insertion(+), 1 deletion(-)
```

```bash
git log --oneline -3
```

```text
3547ca1 Revert "second: print v2"
ee127df third: print v3
a2e48ff second: print v2
```

```bash
cat app.py
```

```text
print('v2 and v3 merged')
```

충돌이 났을 때 가장 흔한 실수는 충돌 표시가 남은 파일을 그대로 커밋해 버리는 것입니다. `git status`에 `both modified:`가 떠 있으면 아직 해결되지 않은 파일이 있다는 뜻이니, 파일을 열어 `<<<<<<<`, `=======`, `>>>>>>>` 표시를 모두 지운 뒤 `git add`하고 `--continue`하세요.

### 6-5. revert 후 push는 평범하게

revert는 이력을 바꾸지 않으므로 push도 평범한 `git push`로 됩니다. 예전 커밋 `third: print v3`를 원격에 올린 뒤, 그 커밋을 revert해서 다시 push해 보겠습니다.

```bash
git push -u origin main
```

```text
To ~/git-lab/revert-push.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

```bash
git push origin main
```

```text
To ~/git-lab/revert-push.git
   e8565ef..1f53ee4  main -> main
```

```bash
git revert --no-edit HEAD
```

```text
[main 45b2653] Revert "third: print v3"
 Date: Sun Dec 20 09:05:00 2026 +0900
 1 file changed, 1 insertion(+), 1 deletion(-)
```

```bash
git push origin main
```

```text
To ~/git-lab/revert-push.git
   1f53ee4..45b2653  main -> main
```

```bash
git log --oneline origin/main
```

```text
45b2653 Revert "third: print v3"
1f53ee4 third: print v3
e8565ef second: print v2
6540c1f first: print v1
```

push 결과에 `forced update`가 아니라 `1f53ee4..45b2653  main -> main`처럼 일반 업데이트로 표시되는 점이 `reset --hard` 후 강제 push와의 큰 차이입니다. 원격 이력에는 `third` 커밋과 그 반대의 `Revert "third: print v3"` 커밋이 함께 남습니다.

## 7장. reset --hard 실수 복구: git reflog

`git reset --hard HEAD~1`을 실행한 직후 "아, 그 커밋이 필요한 거였는데!" 하고 깨닫는 경우가 있습니다. 다행히 `reset --hard`로 브랜치에서 떨어져 나간 커밋은 Git이 바로 지우지 않고 객체로 보관하며, **reflog**에 어디로 이동했는지 기록이 남습니다.

세 커밋(`v1` ~ `v3`)이 쌓인 저장소에서 `v3` 커밋을 `reset --hard`로 날려 보겠습니다. 그 전에 `app.py`에 커밋하지 않은 작업 중 변경(`print('work in progress')`)도 하나 있는 상태입니다.

```bash
git log --oneline
```

```text
371675d third: print v3
e8565ef second: print v2
6540c1f first: print v1
```

```bash
git status --short
```

```text
 M app.py
```

```bash
git reset --hard HEAD~1
```

```text
HEAD is now at e8565ef second: print v2
```

```bash
git log --oneline
```

```text
e8565ef second: print v2
6540c1f first: print v1
```

```bash
cat app.py
```

```text
print('v2')
```

로그에서는 `v3` 커밋이 사라졌고, `app.py`도 `v2` 내용으로 돌아갔습니다. 작업 중이던 `work in progress` 변경도 함께 사라졌습니다. 이제 `git reflog`를 확인합니다.

```bash
git reflog
```

```text
e8565ef HEAD@{0}: reset: moving to HEAD~1
371675d HEAD@{1}: commit: third: print v3
e8565ef HEAD@{2}: commit: second: print v2
6540c1f HEAD@{3}: commit (initial): first: print v1
```

reflog를 위에서부터 읽으면 됩니다. 맨 위 `HEAD@{0}`이 방금 실행한 `reset: moving to HEAD~1`이고, 그 아래 `HEAD@{1}`이 날아간 `third: print v3` 커밋입니다. 괄호 안의 `HEAD@{1}`은 "HEAD가 한 번 전에 가리키던 곳"이라는 뜻입니다. 이제 바로 그 커밋으로 되돌립니다.

```bash
git reset --hard HEAD@{1}
```

```text
HEAD is now at 371675d third: print v3
```

```bash
git log --oneline
```

```text
371675d third: print v3
e8565ef second: print v2
6540c1f first: print v1
```

```bash
cat app.py
```

```text
print('v3')
```

`v3` 커밋이 돌아왔고 파일도 `print('v3')`로 복구됐습니다. 하지만 **커밋하지 않았던 `work in progress` 변경은 돌아오지 않았습니다.** reflog가 다루는 것은 커밋(브랜치가 가리켰던 해시)뿐이고, 작업 디렉터리에서만 편집하다가 버려진 내용은 저장된 적이 없기 때문입니다.

### 해시를 직접 찾아 복구하기

`HEAD@{1}` 표기가 헷갈리거나 여러 번의 reset이 섞여 있으면, reflog에서 원하는 커밋의 해시를 직접 찾아 쓰면 됩니다. 아래는 `v1`까지 두 커밋을 더 되돌린 뒤 reflog를 다시 본 모습입니다.

```bash
git reset --hard HEAD~2
```

```text
HEAD is now at 6540c1f first: print v1
```

```bash
git reflog
```

```text
6540c1f HEAD@{0}: reset: moving to HEAD~2
371675d HEAD@{1}: reset: moving to HEAD@{1}
e8565ef HEAD@{2}: reset: moving to HEAD~1
371675d HEAD@{3}: commit: third: print v3
e8565ef HEAD@{4}: commit: second: print v2
6540c1f HEAD@{5}: commit (initial): first: print v1
```

세 번째 줄 `HEAD@{3}`에 `371675d commit: third: print v3`가 보입니다. 이 해시를 복사해서 `git reset --hard 371675d`를 실행합니다.

```bash
git reset --hard 371675d
```

```text
HEAD is now at 371675d third: print v3
```

```bash
git log --oneline
```

```text
371675d third: print v3
e8565ef second: print v2
6540c1f first: print v1
```

```bash
cat app.py
```

```text
print('v3')
```

reflog는 `git reflog --date=iso`처럼 `--date` 옵션을 붙이면 언제 이동했는지까지 보여 주어, 여러 작업이 섞였을 때 찾기 편합니다. reflog는 **그 저장소의 로컬 기록**이라 push되지 않고 clone한 다른 컴퓨터에는 없습니다.

### untracked 파일과 커밋 전 변경은 reflog로 못 살린다

`git reset --hard`는 추적 중인(tracked) 파일만 HEAD 내용으로 덮어씁니다. 새로 만든 untracked 파일은 보통 그대로 남습니다. 아래처럼 `notes.txt`를 만든 뒤 `reset --hard HEAD`를 실행해 보겠습니다.

```bash
git status --short
```

```text
?? notes.txt
```

```bash
git reset --hard HEAD
```

```text
HEAD is now at 371675d third: print v3
```

```bash
ls
```

```text
app.py
notes.txt
```

untracked 파일은 남아 있지만, `git clean -fd`로 지워 버리면 reflog에는 아무 기록이 없어 Git으로는 되살릴 수 없습니다.

```bash
git clean -fd
```

```text
Removing notes.txt
```

```bash
ls
```

```text
app.py
```

```bash
git reflog -n 3
```

```text
371675d HEAD@{0}: reset: moving to HEAD
371675d HEAD@{1}: reset: moving to 371675d
6540c1f HEAD@{2}: reset: moving to HEAD~2
```

`git reflog -n 3` 출력 어디에도 `notes.txt`가 삭제됐다는 기록은 보이지 않습니다. reflog는 커밋과 브랜치 이동만 기록하기 때문입니다. 정리하면 다음과 같습니다.

| 잃어버린 것 | reflog로 복구 | 이유와 예방 |
|---|---|---|
| 커밋한 적이 있는 내용(`reset --hard`, `amend`, `rebase`로 떨어진 커밋) | 가능 | reflog에 이전 해시가 남음. 기본 보존 기간은 도달 가능한 항목 90일, 도달 불가 항목 30일 |
| 커밋 전 작업 디렉터리에서 고치던 내용 | 불가 | 커밋된 적이 없어 Git 객체에 없음. 작업 전 `git stash` 또는 임시 커밋 |
| 스테이징만 하고 커밋하지 않은 변경 | 불가 | reflog는 커밋 이동 기록만 남김. 커밋 전에는 다른 명령으로 덮어쓰지 않기 |
| `git clean -fd`로 지운 untracked 파일 | 불가 | Git이 관리한 적 없음. `git clean`은 `-n`(미리 보기) 없이 습관적으로 쓰지 않기 |
| 다른 컴퓨터(clone)나 원격 저장소에서 찾기 | 불가 | reflog는 로컬 전용이며 push되지 않음 |

또한 `git reset --hard`가 untracked 파일을 항상 남겨 두는 것은 아닙니다. 공식 문서에는 되돌릴 커밋과 다른 내용이라 체크아웃 과정에서 덮어써야 하는 untracked 파일은 지워질 수 있다고 적혀 있습니다. 중요한 파일이라면 `git status`로 untracked 파일부터 확인하는 습관이 좋습니다.

## 8장. 원격 저장소 push 주의: --force와 --force-with-lease

이력을 바꾼 뒤 원격에 push하려고 하면 Git이 먼저 거절합니다. 아래는 `dev-a`가 세 커밋을 push한 뒤 마지막 커밋을 `reset --hard HEAD~1`로 취소하고 평범하게 push한 결과입니다.

```bash
git push -u origin main
```

```text
To ~/git-lab/remote.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

```bash
git log --oneline
```

```text
371675d third: print v3
e8565ef second: print v2
6540c1f first: print v1
```

```bash
git reset --hard HEAD~1
```

```text
HEAD is now at e8565ef second: print v2
```

```bash
git push origin main
```

```text
To ~/git-lab/remote.git
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to '~/git-lab/remote.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

`! [rejected] main -> main (non-fast-forward)`는 내가 push하려는 커밋이 원격 브랜치의 연장선(조상)이 아니어서 그대로는 옮길 수 없다는 뜻입니다. reset으로 원격에 없는 커밋 쪽으로 브랜치를 되돌렸기 때문입니다. **혼자만 쓰는 브랜치**에서 방금 reset한 내용으로 원격도 교체하려면 `--force-with-lease`를 씁니다. 내가 마지막으로 본 원격 상태(`371675d`)가 그대로일 때만 강제로 업데이트하라는 뜻입니다.

```bash
git push --force-with-lease origin main
```

```text
To ~/git-lab/remote.git
 + 371675d...e8565ef main -> main (forced update)
```

이번에는 같은 원격 저장소를 다른 작업자(`dev-b`)가 clone해서 커밋 두 개를 push했습니다. 그런데 `dev-a`는 이 변화를 모른 채 자기 커밋을 amend해서 다시 이력을 바꿨습니다.

```bash
git push origin main
```

```text
To ~/git-lab/remote.git
   e8565ef..ebf6b1b  main -> main
```

```bash
git log --oneline -2
```

```text
ebf6b1b feat: print v3-b
f0f03cc fix: print v2-b
```

```bash
git commit --amend --no-edit
```

```text
[main 5dc0cc8] second: print v2
 Date: Sun Dec 20 09:01:00 2026 +0900
 1 file changed, 1 insertion(+), 1 deletion(-)
```

```bash
git log --oneline -1
```

```text
5dc0cc8 second: print v2
```

이 상태에서 `--force-with-lease`를 쓰면 안전하게 거절됩니다. `dev-a`가 마지막으로 본 원격은 `e8565ef`인데 실제 원격은 `ebf6b1b`(동료가 올린 커밋)라서, "내가 본 뒤에 원격이 바뀌었다"고 알려 주는 것입니다.

```bash
git push --force-with-lease origin main
```

```text
To ~/git-lab/remote.git
 ! [rejected]        main -> main (stale info)
error: failed to push some refs to '~/git-lab/remote.git'
```

반면 `--force`는 이런 확인 없이 원격을 덮어씁니다. 아래처럼 실행하면 동료가 올린 커밋 두 개가 원격 브랜치에서 사라집니다.

```bash
git push --force origin main
```

```text
To ~/git-lab/remote.git
 + ebf6b1b...5dc0cc8 main -> main (forced update)
```

```bash
git log --oneline origin/main
```

```text
5dc0cc8 second: print v2
6540c1f first: print v1
```

동료(`dev-b`)의 로컬 저장소에는 아직 커밋이 남아 있어 완전히 사라진 것은 아니지만(아래 마지막 출력처럼), 원격에서는 사라졌으니 동료가 그대로 push하면 다시 거절당하고, 이력을 정리하려면 추가 작업이 필요합니다. 공유 브랜치에서 `--force`를 쓸 일은 사실상 없습니다.

```bash
git log --oneline -1
```

```text
ebf6b1b feat: print v3-b
```

| 상황 | 권장 방식 | 명령 예시 |
|---|---|---|
| 내 개인 브랜치(나만 push)에서 이력을 정리했다 | 안전한 강제 push | `git push --force-with-lease origin 내-브랜치` |
| 여러 사람이 쓰는 브랜치(main 등)에서 커밋을 취소하고 싶다 | 이력을 보존하는 되돌리기 | `git revert <커밋>` 후 `git push origin main` |
| push 직전에 원격이 바뀌었는지 확인하고 싶다 | `git fetch` 후 내 이력과 비교 | `git fetch origin` → `git log --oneline HEAD..origin/main` |
| GitHub 브랜치 보호 규칙이 걸린 브랜치 | 서버가 강제 push를 거부 | revert 커밋이나 새 PR로 반영 |

`--force-with-lease`도 만능은 아닙니다. 공식 문서는 편집기나 백그라운드 작업이 원격 추적 브랜치를 자동으로 `git fetch`해 갱신하면 lease 보호가 약해질 수 있다고 설명합니다. 특정 해시를 명시하는 `--force-with-lease=main:<내가 본 해시>`나 `--force-if-includes` 같은 보조 옵션도 있지만, 애초에 **공유 브랜치는 이력을 바꾸지 않는 revert**가 가장 안전합니다. GitHub의 브랜치 보호 설정에서도 force push 허용 여부를 막을 수 있으니, 팀 저장소라면 함께 켜 두는 것이 좋습니다.

## 9장. 자주 겪는 오류와 함정 6종

| 증상·오류 메시지 | 원인 | 해결 |
|---|---|---|
| `reset --hard` 후 커밋이 사라짐 | 브랜치 포인터가 이전 커밋으로 이동했고, 커밋 객체는 reflog에 남아 있음 | `git reflog`로 해시를 찾아 `git reset --hard HEAD@{1}` 또는 해시 지정. 커밋하지 않은 변경은 복구 불가 |
| `amend` 후 push가 `! [rejected] ... (non-fast-forward)` | 커밋 해시가 바뀌어 원격 이력과 갈라짐 | 공유 브랜치면 amend하지 말고 revert. 개인 브랜치만 `git push --force-with-lease` |
| `git revert HEAD~2..HEAD`에서 `HEAD~2` 커밋이 안 되돌려짐 | `A..B` 범위는 A를 제외하고 A 다음부터 B까지 | 시작 커밋까지 포함하려면 `HEAD~3..HEAD`처럼 한 칸 앞에서 시작하거나 해시를 직접 지정 |
| `error: commit ... is a merge but no -m option was given.` | 머지 커밋은 부모가 둘 이상이라 기준 부모 지정이 필요 | `git revert -m 1 <머지 커밋>` (`1`은 머지 당시 내가 있던 mainline 쪽 부모) |
| `CONFLICT (content): Merge conflict in app.py` 후 멈춤 | 되돌리는 커밋과 이후 커밋이 같은 줄을 수정함 | 파일을 편집해 충돌 표시를 지우고 `git add` → `git revert --continue`. 취소는 `git revert --abort` |
| `git restore <파일>`을 했는데 스테이징된 변경이 그대로 | `git restore`는 `--source`가 없으면 index 내용을 작업 디렉터리로 복사할 뿐, index는 건드리지 않음 | 둘 다 되돌리려면 `git restore --staged --worktree <파일>`(`-SW`) 또는 `git restore --source=HEAD -SW <파일>` |

참고로 revert 충돌 때 `fatal: revert failed`나 `error: could not revert <해시>...`가 함께 나와도, 이는 실패해서 끝난 것이 아니라 **충돌 해결을 기다리는 중간 상태**입니다. `git status`를 보면 `You are currently reverting commit ...` 안내가 나옵니다.

## 마무리: 상황별 공식과 체크리스트

| 하고 싶은 일 | 명령 | 기억할 점 |
|---|---|---|
| 커밋 전 작업 디렉터리 수정 버리기 | `git restore <파일>` | index에서 복사하므로 스테이징은 남음 |
| 커밋 전 스테이징만 취소 | `git restore --staged <파일>` | 파일 내용은 그대로 |
| 스테이징과 작업 모두 HEAD로 | `git restore --staged --worktree <파일>` (`-SW`) | `--source=HEAD~1`을 붙이면 다른 커밋 기준 |
| 직전 커밋 메시지·누락 파일 고치기 | `git commit --amend` (`--no-edit`) | 새 해시가 됨. push 전에만 |
| 최근 커밋 취소(수정 유지) | `git reset --soft HEAD~1` 또는 `--mixed` | 기본은 `--mixed` |
| 최근 커밋과 변경 모두 버리기 | `git reset --hard HEAD~1` | 커밋 전 변경은 복구 불가 |
| 이미 push한 커밋 되돌리기 | `git revert <커밋>` | 새 커밋으로 상쇄, 일반 push |
| 여러 커밋 되돌리기 | `git revert HEAD~2..HEAD` | 왼쪽 끝 커밋은 제외 |
| 머지 커밋 되돌리기 | `git revert -m 1 <머지 커밋>` | `1`은 유지할 부모 |
| `reset --hard` 실수 복구 | `git reflog` → `git reset --hard <해시>` | 커밋한 내용만 복구 가능 |
| 개인 브랜치 강제 push | `git push --force-with-lease` | 공유 브랜치는 revert |

실행 전에 스스로 확인할 체크리스트 일곱 가지입니다.

1. `git status`와 `git log --oneline`으로 지금 어느 커밋에 서 있는지 확인했는가.
2. 그 커밋이 이미 원격에 push되었는가. push 전이면 reset·amend, push 후면 revert다.
3. `git reset --hard`를 실행하기 전에 남겨야 할 변경을 커밋하거나 `git stash` 했는가.
4. revert 범위의 왼쪽 커밋이 의도와 맞는가. `A..B`는 A를 제외한다.
5. 머지 커밋을 되돌린다면 `-m 1`의 기준 부모가 맞는가.
6. 공유 브랜치라면 `--force` 대신 revert를 골랐는가.
7. `reset --hard`를 잘못 실행했다면 다른 명령으로 덮어쓰기 전에 먼저 `git reflog`를 확인했는가.

Git의 되돌리기 명령은 이름이 비슷해 헷갈리지만, 기준은 하나입니다. **"이미 남에게 공유된 이력인가?"** 공유 전이라면 내 기록을 깔끔하게 고치면 되고(`restore`, `amend`, `reset`), 공유 후라면 이력을 보존한 채 반대 변경을 새로 쌓아야 합니다(`revert`). 그리고 실수로 `reset --hard`를 했을 때 당황하지 않으려면 `git reflog`를 기억해 두세요. 오늘 정리한 명령은 작은 연습 저장소를 하나 만들어 직접 실행해 보시면 훨씬 오래 남습니다. GitHub Actions로 배포 자동화를 붙이는 방법이 궁금하다면 [깃허브 액션 CI/CD 자동화 예제](/%EB%B8%94%EB%A1%9C%EA%B7%B8%20%26%20devops/github-actions-ci-cd-guide/) 편도 이어서 보시면 좋습니다.
