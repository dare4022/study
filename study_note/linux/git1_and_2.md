# Git 1 · Git 2 정리

**[비솔] AI 융합 전문가 양성 과정 · 2026.11.26**

Git 1 되돌리기 · 브랜치 · 충돌 (34쪽부터) · Git 2 원격 저장소 (32쪽까지)

- 원본: [git1_and_2.html](https://github.com/dare4022/study/blob/main/stud/linux_and_git/git1_and_2.html)
- ➕ 슬라이드에 없는 추가 내용
- ✅ 원본 강의 노트에서 WSL Ubuntu 실행 확인으로 표시한 내용
- 원본의 설명, 실습, 확인 문제, 오류 정정과 보충 내용을 유지하고, HTML 도식을 Markdown 표와 흐름으로 변환했다. 혼동하기 쉬운 설명을 일부 보완했다.
- 명령어는 실습 예시다. 파일명·브랜치명·계정명·경로·해시 등을 자기 환경에 맞게 바꾼다. 임시 환경에서 별도 검증한 범위 외에는 원본 예시를 유지했으며 새로 실행하지 않았다. 실제 GitHub 계정 및 Vercel에는 변경을 가하지 않았다.

**이번 변환에서 실행 확인:** 임시 로컬 저장소에서 add/restore, .gitignore, 브랜치 생성·병합, 충돌 표시 및 해결, 로컬 원격 저장소의 fetch/pull/push를 재현했다. GitHub 웹 메뉴와 SSH 인증은 재검증하지 않았다.

## 목차

- **Git 1. 내 컴퓨터에서 버전 관리 (34쪽부터)**
  - 1. 되돌리기
  - 2. .gitignore
  - 3. 브랜치
  - 4. 충돌
  - 5. stash, tag
- **Git 2. GitHub로 협업 (32쪽까지)**
  - 6. 원격 저장소
  - 7. SSH 키
  - 8. 올리기: remote add, push
  - 9. 받아 오기: clone, fetch, pull
  - 10. push가 거절될 때
  - 11. 실습
  - 12. RAG➕
- 13. 🔍 슬라이드 바로잡기
- 14. ➕ 더 알아보기 (슬라이드에 없음)

---

> 💡 **한 줄 요약** — 실수는 어디까지 갔느냐에 따라 `restore`, `amend`, `revert`로 되돌린다. 새 일은 브랜치에서 하고 `merge`로 합치며, 같은 줄을 다르게 고쳤으면 파일을 열어 직접 정한다. 저장소는 `push`로 GitHub에 올리고 `pull`로 받는다.

---

## Git 1. 내 컴퓨터에서 버전 관리 (34쪽부터)

### 1. 되돌리기

| 상황 | 명령 | 되돌아가는 곳 |
| --- | --- | --- |
| 파일을 잘못 고쳤다 (add 전) | `git restore 파일` | 스테이징 영역의 내용으로 (add하지 않았다면 마지막 커밋과 동일). **고치던 내용은 사라진다** |
| 잘못 담았다 (add 후) | `git restore --staged 파일` | 스테이징에서 꺼낸다. 고친 내용은 그대로 |
| 방금 커밋의 메시지가 틀렸다 | `git commit --amend -m "새 메시지"` | 직전 커밋을 고쳐 쓴다 |
| 예전 커밋을 취소하고 싶다 | `git revert 커밋` | 반대로 고치는 새 커밋을 만든다 |

**앞으로**

**작업 디렉터리** git add → **스테이징 영역** git commit → **저장소**

**뒤로 — 담은 것만 꺼내기 (고친 내용은 그대로)**

**작업 디렉터리** git restore --staged ← **스테이징 영역**  **저장소**

**뒤로 — 고친 것을 버리고 스테이징 영역의 내용으로**

**작업 디렉터리** (고치던 내용이 사라진다) git restore ← **스테이징 영역** (add하지 않았다면 마지막 커밋과 동일)

> `git restore 파일` 로 버린 미커밋 변경은 Git으로 복구할 수 없는 경우가 많다. `git diff` 로 먼저 확인한다.

#### amend, revert, reset

> ⚠️ reset --hard는 추적 파일의 미커밋 변경을 삭제할 수 있다. 아래는 각각 별개의 선택지이며 모든 reset 명령을 차례로 실행하는 것이 아니다. 실제 저장소에서는 실행 전에 상태와 변경 내용을 확인한다.

|  | amend | revert | reset |
| --- | --- | --- | --- |
| 하는 일 | 직전 커밋을 고쳐 쓴다 | 취소하는 커밋을 새로 만든다 | 커밋을 없던 일로 한다 |
| 이력 | 바뀐다 (해시가 달라진다) | 그대로 남는다 | 바뀐다 |
| 언제 | 아직 올리지 않은 내 커밋 | 이미 남과 공유한 커밋 | 아직 올리지 않은 내 커밋 |

```bash
git reset --soft HEAD~1    # 커밋만 취소. 담긴 채로 남는다 (HEAD~1 = 한 커밋 전)
git reset HEAD~1           # 커밋과 add 취소. 고친 내용은 남는다
git reset --hard HEAD~1    # 전부 취소. 고친 내용도 사라진다
git reflog                 # HEAD가 지나온 자리. reset으로 사라진 커밋의 해시를 여기서 찾는다
git reset --hard 해시      # 그 커밋으로 되돌아간다
```

| 조건 | 선택 | 결과 |
| --- | --- | --- |
| 이미 push 했나? | 예 | **git revert** — 취소 커밋을 새로 만든다 / 이력은 그대로 |
| 아니오 → 바로 직전 커밋인가? | 예 | **git commit --amend** — 직전 커밋을 고쳐 쓴다 |
| 아니오 → 더 앞의 커밋까지 | — | **git reset** — 커밋을 없던 일로 / `--hard` 는 내용도 지운다 |

> 공유했으면 revert. 혼자만 갖고 있을 때만 amend, reset.

### 2. .gitignore

데이터셋, 로그, 모델 파일은 Git에 넣지 않는다. 프로젝트 폴더에 `.gitignore` 파일을 만들어 제외할 것을 적는다.

```gitignore
dataset/
*.log
*.pt
```

| 적는 것 | 제외되는 것 | 이유 |
| --- | --- | --- |
| `dataset/` `data/` | 이미지, 영상 데이터 | 수 GB. 저장소가 무거워진다 |
| `*.pt` `*.pth` `*.onnx` | 모델 가중치 | 파일 하나가 수백 MB |
| `*.log` `runs/` | 학습 로그, 결과 폴더 | 실행할 때마다 바뀐다 |
| `__pycache__/` `.venv/` | 파이썬 캐시, 가상환경 | 각자 컴퓨터에서 다시 만들어진다 |
| `.env` | API 키, 비밀번호 | 올리면 유출이다 |

- `.gitignore` 파일 자체는 커밋한다. 그래야 동료의 컴퓨터에서도 같은 규칙이 적용된다
- 이미 커밋된 파일은 `.gitignore`에 적어도 계속 추적된다. `git rm --cached -r dataset`으로 추적에서 뺀다

**실습 2**

```bash
echo "잘못 쓴 줄" >> README.md
git restore README.md
touch tmp.txt && git add tmp.txt
git restore --staged tmp.txt && rm tmp.txt
mkdir -p dataset/ok && touch dataset/ok/IMG_1.jpg train.log model.pt
nano .gitignore                # dataset/  *.log  *.pt 세 줄
git status -s                  # ?? .gitignore 만 나온다
git add .gitignore && git commit -m ".gitignore 추가: 데이터와 로그 제외"
```

### 3. 브랜치

브랜치 = 하던 것을 건드리지 않고 갈라서 작업하는 가지. 폴더 복사가 아니라 **커밋을 가리키는 이름표 하나**가 더 생기는 것이라 순식간에 만들어진다.

| 명령 | 하는 일 |
| --- | --- |
| `git branch` | 브랜치 목록. `*`가 현재 위치 |
| `git branch 이름` | 브랜치를 만들기만 한다 |
| `git switch 이름` | 그 브랜치로 이동한다. 폴더에 보이는 파일도 그 브랜치의 것으로 바뀐다 |
| `git switch -c 이름` | 만들고 바로 이동한다 (가장 자주 쓴다) |
| `git branch -d 이름` | 병합이 끝난 브랜치를 지운다 |

#### git checkout과 git switch

| 하고 싶은 일 | 예전 명령 | 지금 명령 |
| --- | --- | --- |
| 브랜치로 이동 | `git checkout 이름` | `git switch 이름` |
| 만들고 이동 | `git checkout -b 이름` | `git switch -c 이름` |
| 파일을 스테이징 영역의 내용으로 | `git checkout 파일` | `git restore 파일` |

✅ `git checkout -b dev`, `git checkout dev`, `git switch dev` 모두 같은 "Switched to …"가 나왔다. checkout은 브랜치 이동과 파일 되돌리기를 한 명령으로 하던 것이고, 그 둘이 switch와 restore로 나뉘었다. 인터넷 자료에는 checkout이 아직 많다.

#### 병합

```bash
git switch main        # 합쳐질 쪽으로 먼저 이동한다
git merge report       # report의 커밋을 main에 합친다
git branch -d report   # 끝난 브랜치는 지운다
git log --oneline --graph --all   # 갈라졌다 합쳐진 모양 보기
```

| 상황 | 결과 |
| --- | --- |
| 가지를 친 뒤 main이 그대로였다 | **Fast-forward**. 새 커밋 없이 main 이름표만 앞으로 옮긴다 |
| 양쪽 다 새 커밋이 있다 | **병합 커밋**이 하나 생긴다 (Merge made by the 'ort' strategy.) |
| fast-forward가 되는데도 병합 커밋을 남기고 싶다 | `git merge --no-ff 이름` |

rebase(가지의 출발점을 옮겨 한 줄로 만들기)와 cherry-pick(커밋 하나만 골라 가져오기)도 소개했다. 이 과정에서는 merge로 통일한다.

#### main → dev → 개인 브랜치

**개인 브랜치** (각자 여기서 작업하고 커밋 / `lsc` `a` `b` `c` `d`) merge → **dev** (모두의 작업을 모아 / 함께 돌려 보는 곳) merge → **main** (확인이 끝난 것만 / 항상 실행되는 상태)

> 가지는 main → dev → 개인 브랜치 순서로 치고, 합칠 때는 그 반대로 올라온다

```bash
git switch -c dev          # main에서 dev를 만든다
git switch -c lsc          # dev에서 내 브랜치를 만든다
# (작업, add, commit)
git switch dev
git merge lsc              # 내 작업을 dev에 합친다
git switch main
git merge dev              # 확인이 끝난 dev를 main에 합친다
```

✅ 위 순서를 그대로 실행했다. 첫 개인 브랜치는 Fast-forward로, 두 번째 개인 브랜치는 병합 커밋으로 dev에 들어갔고, `git merge dev`는 Fast-forward였다.

※ 슬라이드의 이름 짓기 표와 다른 점은 바로잡기 B-2

### 4. 충돌

두 브랜치가 **같은 파일의 같은 줄을 서로 다르게** 고쳤을 때 난다. 오류가 아니라 Git이 "어느 쪽으로 할까요"라고 묻는 것이다.

```bash
git merge title
```

예시 출력:

```text
CONFLICT (content): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```

| 표시 | 의미 |
| --- | --- |
| `<<<<<<< HEAD` | 표시 줄 · 여기부터 내 브랜치(main) |
| `# Vision Inspect` | main 에서 고친 내용 |
| `=======` | 표시 줄 · 두 내용의 경계 |
| `# vision-inspect (불량 검사)` | title 에서 고친 내용 |
| `>>>>>>> title` | 표시 줄 · 가져오는 브랜치의 끝 |

> 세 개의 충돌 표시 줄은 Git이 넣은 것이다. 해결이 끝난 파일에는 한 줄도 남아 있으면 안 된다.

#### 해결 네 단계

```bash
nano README.md        # 1. 파일 열기
                      # 2. 남길 내용만 남기고 표시 세 줄을 지운다
git add README.md     # 3. 해결했다고 알린다
git commit -m "제목 충돌 해결"   # 4. 병합을 마무리한다

```

병합 중 취소할 때만 (위의 커밋을 완료하기 전):

```bash
git merge --abort     # 병합 중인 상태를 취소
```

VS Code에서는 표시 위에 "현재 변경 사항 수락"(내 브랜치), "수신 변경 사항 수락"(가져오는 브랜치), "두 변경 사항 모두 수락" 버튼이 나온다.

| 두 브랜치가 한 일 | 결과 |
| --- | --- |
| 서로 다른 파일을 고쳤다 | 보통 충돌 없음 |
| 같은 파일의 서로 다른 줄을 고쳤다 | 보통 충돌 없음 |
| 같은 파일의 같은 줄을 다르게 고쳤다 | 충돌. 사람이 정한다 |
| 한쪽은 고치고 다른 쪽은 그 파일을 지웠다 | 충돌 |

줄이는 습관: 작게 자주 커밋하고 자주 합친다 · 시작하기 전에 최신 내용을 받는다 · 한 브랜치에서는 한 가지 일만 한다.

### 5. stash, tag

```bash
git stash          # 추적 중인 파일의 변경을 잠깐 치워 둔다 (새 파일은 기본적으로 제외)
git stash pop      # 다시 꺼낸다
git tag v0.1       # 중요한 커밋에 이름 붙이기 (제출한 버전, 발표한 버전)
```

브랜치를 옮기려는데 "Your local changes would be overwritten"이 나오면 커밋하거나 `git stash` 한 뒤 옮긴다.

---

## Git 2. GitHub로 협업 (32쪽까지)

### 6. 원격 저장소

**내 컴퓨터** (로컬 저장소) push → ← pull **GitHub** (원격 저장소 / 별명 `origin`) clone · pull → ← push **동료 컴퓨터** (로컬 저장소)

> 각자의 컴퓨터에 저장소가 통째로 있고, GitHub의 저장소 하나를 사이에 두고 주고받는다

원격 저장소가 있으면 백업(내 컴퓨터가 고장 나도 이력이 남는다), 공유, 협업이 된다.

#### GitHub에 빈 저장소 만들기

오른쪽 위 + → New repository → 이름 입력 → Create repository. **README, .gitignore, license 추가는 체크하지 않는다.** 체크하면 GitHub 쪽에 커밋이 생겨 첫 push가 거절된다.

### 7. SSH 키

> 이미 SSH 키가 있다면 기존 개인 키를 덮어쓰지 않는다. 필요하면 기존 키의 공개 키를 사용하거나 별도 파일명으로 새 키를 만들고 passphrase를 설정한다.

GitHub는 2021년 8월부터 Git 작업에 계정 비밀번호를 받지 않는다. SSH 키 또는 토큰을 쓴다.

**개인 키** (`~/.ssh/id_ed25519` / 내 컴퓨터에만 둔다) 한 쌍 ⇄ **공개 키** (`~/.ssh/id_ed25519.pub` / GitHub에 등록한다)

**git push** (개인 키로 증명) → **GitHub** (등록된 공개 키와 / 맞는지 확인) 맞으면 → **push 허용**

> 개인 키(.pub 이 붙지 않은 파일)는 메신저, 메일, 저장소 어디에도 올리지 않는다

```bash
ssh-keygen -t ed25519 -C "내이메일"     # 저장 위치와 passphrase를 확인하며 진행
cat ~/.ssh/id_ed25519.pub               # 출력된 한 줄 전체를 복사
# GitHub: 프로필 메뉴 Settings → SSH and GPG keys → New SSH key → 붙여 넣기
ssh -T git@github.com                   # Hi 계정이름! 이 나오면 성공
```

|  | SSH 주소 | HTTPS 주소 |
| --- | --- | --- |
| 모양 | `git@github.com:kim/vision-inspect.git` | `https://github.com/kim/vision-inspect.git` |
| 인증 | SSH 키 (한 번 등록) | 개인 액세스 토큰 |
| 이 수업 | push 할 저장소 | 남의 공개 저장소를 받을 때 |

### 8. 올리기: remote add, push

```bash
cd ~/vision-inspect
git remote add origin git@github.com:내계정/vision-inspect.git   # 주소 등록. origin은 별명
git remote -v                                                   # 등록된 주소 확인
git push -u origin main                                         # 올리기. -u 는 브랜치마다 처음 한 번
```

**올리는 방향**

**작업 디렉터리** add → **스테이징 영역** commit → **로컬 저장소** (내 컴퓨터의 .git) push → **원격 저장소** (GitHub (origin))

**받는 방향**

**작업 디렉터리** (pull 은 여기까지 바뀐다) merge ← **로컬 저장소** (fetch 는 여기까지) fetch ← **원격 저장소** (GitHub (origin))

> `pull = fetch + merge (수업의 설정 기준)`. `clone` 은 처음 한 번, 전부 받아 온다.

| 막혔을 때 | 확인할 것 |
| --- | --- |
| `Permission denied (publickey)` | 공개 키가 등록됐는지, 한 줄 전체를 복사했는지 |
| `remote origin already exists` | 이미 등록됐다. `git remote set-url origin 주소`로 고친다 |
| `src refspec main does not match any` | 커밋이 없거나 브랜치 이름이 main이 아니다. `git branch`로 확인 |

### 9. 받아 오기: clone, fetch, pull

| 명령 | 하는 일 |
| --- | --- |
| `git clone 주소` | 원격 저장소를 통째로 받는다. 폴더 만들기, 이력 전체 받기, origin 등록까지 해 준다 |
| `git fetch` | 새 커밋을 받아 오기만 한다. 내 파일은 그대로 |
| `git pull` | fetch 후 merge 또는 rebase(설정에 따름). 내 브랜치와 폴더의 파일까지 바뀔 수 있다 |

- `origin/main` = 마지막으로 원격과 통신했을 때의 원격 main 위치. fetch나 pull을 해야 새로 고쳐진다
- `git status`의 **ahead 1** = 올리지 않은 내 커밋이 1개 → push / **behind 1** = 받지 않은 커밋이 1개 → pull
- 작업을 시작하기 전에 `git pull`부터 한다

```bash
git config --global pull.rebase false   # 처음 한 번: pull 할 때 병합(merge) 방식으로 합친다
```

### 10. push가 거절될 때

```text
 ! [rejected]        main -> main (fetch first)
hint: Updates were rejected because the remote contains work that you do not have locally.
```

**1. lee가 push** (c4 가 먼저 올라간다) → **2. kim이 커밋** (c4 를 모른 채 c5) → **3. kim이 push** (거절 (fetch first)) → **4. git pull** (c4 를 받아 병합) → **5. git push** (성공)

> 거절은 lee의 c4 를 덮어쓰지 않도록 GitHub가 막아 준 것이다

거절은 동료의 커밋을 덮어쓰지 않도록 막아 준 것이다. `git push --force`로 밀어 넣지 않는다. 동료가 올린 커밋이 사라진다.

#### 혼자 쓸 때의 하루, 태그 올리기

```bash
git pull                        # 시작할 때
# (수정 · add · commit 을 여러 번)
git push                        # 끝낼 때

git tag -a v1.0 -m "중간 발표 제출"
git push origin v1.0            # 태그는 따로 올려야 한다
```

### 11. 실습

**실습 1** — 저장소를 GitHub에 올리기: 빈 저장소 만들기 → SSH 키 등록 → `ssh -T` 확인 → `git remote add origin` → `git push -u origin main` → 브라우저에서 확인 (dataset 폴더는 없어야 한다).

**실습 1-2** (2인 1조) — push 거절을 일부러 만들고 해결하기

```bash
# B (초대를 수락한 뒤)
mkdir ~/team && cd ~/team
git clone git@github.com:A계정/vision-inspect.git && cd vision-inspect
echo "메모" > notes.txt && git add notes.txt && git commit -m "notes 추가" && git push
# A (pull 하지 않은 채로)
echo "kim" > kim.txt && git add kim.txt && git commit -m "kim.txt 추가"
git push            # ! [rejected] main -> main (fetch first)
git pull            # Merge made by the 'ort' strategy.
git push
# B
git pull && git log --oneline --graph
```

#### 확인 문제

| 문제 | 정답 |
| --- | --- |
| origin은 무엇인가 | 원격 저장소 주소의 별명. `git remote -v`로 실제 주소를 본다 |
| fetch와 pull의 차이 | pull = fetch + merge (수업의 설정 기준). fetch는 내 파일을 그대로 둔다 |
| push가 rejected (fetch first) | `git pull` 후 다시 push |
| 이미 push 한 커밋을 취소하려면 | `git revert`. 이력을 바꾸지 않아 동료의 저장소와 어긋나지 않는다 |
| report를 main에 합치려면 어느 브랜치에서 merge 하나 | main. `git switch main` → `git merge report` |
| 충돌을 해결한 뒤 실행하는 두 명령 | `git add`, `git commit` |
| GitHub에 등록하는 키 | 공개 키(`.pub`) |

### 12. RAG➕

슬라이드에는 없는 내용이다.

- **RAG**(Retrieval-Augmented Generation, 검색 증강 생성) — AI가 답하기 전에 관련 문서를 먼저 찾아오고, **찾아온 문서를 근거로** 답하게 하는 방식
- AI가 근거 없이 그럴듯한 말을 지어내는 것(환각)을 줄이려고 쓴다. 줄이는 것이지 없애는 것은 아니다
- "근거 없는 것은 출력 금지"는 그 원칙을 한 줄로 적은 것이다. AI에게 시킬 때도 "문서에 없으면 모른다고 답하라"고 적어 준다

---

## 13. 🔍 슬라이드 바로잡기

슬라이드에서 틀렸거나 지금 환경과 다른 부분을 모았습니다. 슬라이드와 이 표가 다르면 이 표를 기준으로 보세요.

| # | 슬라이드 내용 | 바로잡기 |
| --- | --- | --- |
| B-1 | "`git checkout 이름`은 `git switch 이름`과 같다" | 이름이 브랜치일 때만 같다. ✅ `git checkout README.md`처럼 **파일 이름**을 주면 묻지 않고 고치던 내용을 지웠다. 같은 것을 `git switch README.md`로 하면 "invalid reference" 오류가 나고 내용은 남았다. switch가 더 안전하다. |
| B-2 | 브랜치 이름: "test, new, 내이름 같은 이름은 일주일 뒤에 아무도 모른다" | 수업에서는 개인 이름 브랜치(lsc, a, b …)를 썼다. 연습이나 "한 사람이 한 가지를 맡는" 작은 팀에서는 문제없다. 한 사람이 여러 일을 하게 되면 `feature/label-report`처럼 일의 이름으로 짓는다. 슬라이드의 단정이 지나쳤다. |
| B-3 | 슬라이드에 dev 브랜치가 없다 | 슬라이드는 "작업 브랜치 → main"만 다룬다. 수업에서 한 "개인 브랜치 → dev → main"은 3장에 따로 적었다. |
| B-4 | reflog = "사라진 커밋 되찾기" | 빠진 것 둘. 커밋한 적 없는 내용(`reset --hard`나 `restore`로 지운 고치던 줄)은 reflog에 없어 되찾지 못한다. 그리고 reflog는 그 컴퓨터에만 있다. ✅ clone 받은 저장소의 reflog에는 clone 이후의 기록 두 줄만 있었다. |
| B-5 | 충돌 퀴즈 5번: "git diff 로 <<<< 를 찾는다" | 더 확실한 방법이 있다. ✅ `git diff --check`가 "leftover conflict marker"라고 줄 번호까지 알려 줬다. 그리고 ✅ 표시 줄을 지우지 않고 add, commit 해도 **Git은 막지 않았다.** 확인은 사람이 해야 한다. |
| B-6 | Git 2: "어제는 내 컴퓨터 안에서만 했다", "어제의 저장소" | Git 1 뒷부분과 Git 2를 같은 날 했다. "어제"가 아니라 "앞에서"가 맞다. |
| B-7 | GitHub 화면 그림과 메뉴 이름(New repository, SSH and GPG keys, Collaborators) | 그림은 단순하게 그린 것이고, 자료를 만들 때 GitHub 화면에서 직접 눌러 확인하지는 않았다. 메뉴 위치가 다르면 실제 화면을 따른다. |

---

## 14. ➕ 더 알아보기 (슬라이드에 없음)

### 14-1. 어느 브랜치가 이미 합쳐졌나

```bash
git branch --merged dev       # dev에 이미 합쳐진 브랜치 (지워도 된다)
git branch --no-merged main   # main에 아직 안 합쳐진 브랜치
```

✅ 개인 브랜치 둘을 dev에 합친 뒤 `--merged dev`에는 둘 다 나왔고, `--no-merged main`에는 dev와 개인 브랜치가 나왔다.

### 14-2. dev와 개인 브랜치를 GitHub에 올리고 받기

```bash
git push -u origin dev        # 브랜치마다 처음 한 번은 -u
git branch -a                 # remotes/origin/dev 처럼 원격의 브랜치까지 본다
git switch dev                # 받은 쪽: 원격에만 있는 브랜치도 이름만 치면 만들어져 따라간다
```

✅ clone 받은 저장소에는 처음에 main만 있었고, `git switch dev`를 치자 "branch 'dev' set up to track 'origin/dev'"가 나왔다. (GitHub 대신 같은 컴퓨터 안의 연습용 원격 저장소로 확인했다.)

### 14-3. 표시 줄이 남았는지 커밋 전에 확인

```bash
git diff --check              # leftover conflict marker 가 나오면 아직 남은 것
```

### 14-4. WSL과 Windows의 SSH 키는 따로다

WSL에서 만든 키는 WSL의 `~/.ssh`에 있다. Windows의 Git Bash나 VS Code(Windows 쪽)는 다른 홈 폴더를 쓰므로 그 키를 보지 못한다. 수업처럼 WSL 터미널에서 push 하면 문제없다.

### 14-5. 인터넷 자료의 checkout 읽는 법

| 자료에 나온 것 | 바꿔 읽기 |
| --- | --- |
| `git checkout -b feature` | `git switch -c feature` |
| `git checkout main` | `git switch main` |
| `git checkout -- 파일` | `git restore 파일` |

---

원본 자료: © AllThatAI · 이석창

- 이전 노트: [linux3_and_git.html](https://github.com/dare4022/study/blob/main/stud/linux_and_git/linux3_and_git.html)
- 다음 노트: [git2_and_vercel.html](https://github.com/dare4022/study/blob/main/stud/linux_and_git/git2_and_vercel.html)
