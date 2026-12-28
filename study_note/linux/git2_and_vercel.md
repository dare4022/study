# Git 2 · 대시보드 배포 정리

**[비솔] AI 융합 전문가 양성 과정 · 2026.11.27**

Git 2 협업 흐름 · Fork · 실무 습관 (33쪽부터) · HTML을 GitHub와 Vercel로 배포

- 원본: [git2_and_vercel.html](https://github.com/dare4022/study/blob/main/stud/linux_and_git/git2_and_vercel.html)
- ➕ 슬라이드에 없는 추가 내용
- ✅ 원본 강의 노트에서 WSL Ubuntu 실행 확인으로 표시한 내용
- 원본의 설명, 실습, 확인 문제, 오류 정정과 보충 내용을 유지하고, HTML 도식을 Markdown 표와 흐름으로 변환했다. 혼동하기 쉬운 설명을 일부 보완했다.
- 명령어는 실습 예시다. 파일명·브랜치명·계정명·경로·해시 등을 자기 환경에 맞게 바꾼다. 임시 환경에서 별도 검증한 범위 외에는 원본 예시를 유지했으며 새로 실행하지 않았다. 실제 GitHub 계정 및 Vercel에는 변경을 가하지 않았다.

**이번 변환에서 실행 확인:** 임시 로컬 원격 저장소에서 브랜치별 upstream 설정, push, 원본/fork의 fetch·pull·push 동기화 및 예시 HTML에서 키 이름 검색을 검증했다. GitHub 웹에서 PR을 생성하거나 Vercel에 실제 배포하지 않았다.

## 목차

- **Git 2. GitHub로 협업 (33쪽부터)**
  - 1. 이름 정리: master, main, origin
  - 2. 협업의 기본 순서
  - 3. Fork로 남의 저장소에 기여하기
  - 4. 실무 습관
- **대시보드를 만들어 배포하기**
  - 5. HTML 한 장을 웹에 올리기
  - 6. 프로젝트의 세 부분과 AI 도구
- 7. 🔍 슬라이드 바로잡기
- 8. ➕ 더 알아보기 (슬라이드에 없음)

---

> 💡 **한 줄 요약** — 새 일은 브랜치에서 하고 `git push -u origin 브랜치명`으로 올린 뒤 Pull Request로 합친다. 권한이 없는 저장소는 Fork 해서 내 복사본에 올리고 원본으로 PR을 보낸다. GitHub 저장소를 Vercel에 연결하면 HTML이 주소가 있는 웹 페이지가 된다.

---

## Git 2. GitHub로 협업 (33쪽부터)

### 1. 이름 정리: master, main, origin

| 이름 | 정체 |
| --- | --- |
| `master` | 예전부터 쓰던 기본 브랜치 이름. 일부 Git 버전 및 기본 설정에서 사용하는 이름 |
| `main` | GitHub가 새 저장소에 흔히 쓰는 기본 브랜치 이름. 이 수업은 main으로 통일한다 |
| `origin` | 원격 저장소(GitHub) 주소에 붙인 별명. 브랜치가 아니다 |
| `origin main` | "origin이라는 원격 저장소의 main 브랜치". `git push origin 브랜치명`의 뒷부분 |

✅ `init.defaultBranch` 설정이 없는 상태에서 `git init`을 하니 "Using 'master' as the name for the initial branch"라는 안내와 함께 master가 만들어졌다. `git branch -M main`으로 이름을 main으로 바꿨다.

#### 브랜치 만들기 세 가지

| 명령 | 하는 일 |
| --- | --- |
| `git branch 브랜치명` | 만들기만 한다. 이동하지 않는다 |
| `git checkout -b 브랜치명` | 만들고 전환 (예전 명령) |
| `git switch -c 브랜치명` | 만들고 전환 (지금 명령) |

#### -u (upstream)

**내 컴퓨터의 브랜치** (`feat1`) -u 로 짝을 정한다 ⇄ **GitHub의 브랜치** (`origin/feat1`)

**1. 처음 한 번** (`git push -u origin feat1`) → **2. 그다음부터** (`git push` 만 쳐도 / 짝에게 올라간다) → **3. 새 브랜치를 만들면** (그 브랜치에서 다시 / `-u` 한 번)

> u 는 upstream. 짝은 브랜치마다 따로 기억된다.

✅ 짝을 정하지 않은 브랜치에서 `git push`만 치면 "fatal: The current branch feat1 has no upstream branch"가 나왔다. `-u`로 한 번 올린 뒤에는 `git push`만으로 올라갔다. 짝은 **브랜치마다 따로**다. 새 브랜치 feat2에서는 다시 같은 오류가 났다. (바로잡기 B-1)

### 2. 협업의 기본 순서

모두가 main에 직접 push 하면 확인 없이 반영되어 main이 수시로 깨진다. 그래서 브랜치에서 작업하고 Pull Request로 합친다.

**1. 브랜치** (`switch -c`) → **2. 커밋** (`add` `commit`) → **3. push** (`push -u`) → **4. Pull Request** (GitHub 화면에서) → **5. 리뷰 · merge** (동료가 확인) → **6. 정리** (`pull` / 브랜치 삭제)

> 1~3번과 6번은 터미널, 4~5번은 GitHub 웹 화면에서 한다

```bash
git switch -c readme-usage
nano README.md
git commit -am "사용법에 count.sh 추가"
git push -u origin readme-usage
# GitHub: Compare & pull request → 제목과 설명 → Create pull request → 리뷰 → Merge
git switch main
git pull                          # 병합된 내용을 받는다
git branch -d readme-usage        # 다 쓴 브랜치 삭제
```

- **Pull Request(PR)**는 Git 명령이 아니라 GitHub의 기능이다. "내 브랜치를 base 브랜치에 합쳐 달라"는 요청이자 리뷰 자리
- PR을 만들 때 base(합쳐질 브랜치)와 compare(내 브랜치)의 방향을 확인한다
- 설명에는 **무엇을, 왜, 어떻게 확인했는지**를 적는다
- 수정 요청을 받으면 PR을 새로 만들지 않는다. 같은 브랜치에서 고쳐 commit, push 하면 PR에 자동으로 추가된다
- Issue에 할 일을 적고, PR 설명에 `Closes #3`을 적으면 병합될 때 Issue 3번이 닫힌다

#### PR에 충돌이 표시될 때

```bash
git switch main && git pull
git switch readme-usage
git merge main                 # 여기서 CONFLICT → 파일을 열어 표시 세 줄을 지우고 정리
git add README.md && git commit -m "main 과 충돌 해결"
git push                       # PR의 충돌 표시가 사라진다
```

#### Merge 버튼의 세 가지 방식

| 방식 | 남는 이력 |
| --- | --- |
| Create a merge commit (기본) | 가지 모양과 커밋이 그대로 남는다. 이 수업은 이것을 쓴다 |
| Squash and merge | 여러 커밋을 하나로 뭉쳐 올린다 |
| Rebase and merge | 커밋을 한 줄로 옮겨 붙인다 |

### 3. Fork로 남의 저장소에 기여하기

| 방식 | 언제 |
| --- | --- |
| Collaborator 초대 | 팀 프로젝트. 초대받은 사람은 그 저장소에 직접 push 할 수 있다 |
| Fork | push 권한이 없는 저장소에 기여할 때. 내 계정으로 복사해 와서 거기서 작업한다 |

**원본(강사) 저장소** (나는 push 할 수 없다) 1. Fork → ← 5. PR **내 계정의 fork** (별명 `origin`) 2. clone → ← 4. push **내 컴퓨터** (3. 브랜치 · 커밋)

**강사가 merge 한 뒤 — 최신본 받기**

**원본(강사) 저장소** (merge 된 최신본) 6. Sync fork → Update branch → **내 계정의 fork** 7. git pull → **내 컴퓨터** (`git switch main` 먼저)

> `git pull` 이 받아 오는 곳은 원본이 아니라 내 fork 다. 그래서 6번이 먼저다.

#### 수업에서 한 순서

1. 강사 저장소 주소에서 **Fork**
2. 내 GitHub에 생긴 fork 저장소를 **clone**
3. 브랜치를 만든다
4. 커밋하고 **내 fork**로 push
5. 원본(강사) 저장소로 **PR**을 보낸다. base가 원본 저장소인지 확인
6. 강사가 merge 하면 내 fork 페이지에서 **Sync fork → Update branch**
7. `git switch main && git pull` — 내 컴퓨터까지 최신본으로 동기화 완료

```bash
git clone git@github.com:내계정/저장소이름.git
cd 저장소이름
git switch -c add-내이름
mkdir -p students && nano students/내이름.md
git add students && git commit -m "자기소개 추가 (내이름)"
git push -u origin add-내이름
# GitHub: PR 보내기 → 강사가 merge → 내 fork에서 Sync fork → Update branch
git switch main && git pull
```

6번을 건너뛰고 7번만 하면 받을 것이 없다. ✅ 원본에만 새 커밋이 있는 상태에서 `git pull`을 하니 "Already up to date."가 나왔다. `origin`은 원본이 아니라 **내 fork**를 가리키기 때문이다.

### 4. 실무 습관

#### README

저장소에 들어온 사람이 가장 먼저 읽는다. **무엇을 하는 프로젝트인지, 어떻게 실행하는지**는 꼭 있어야 한다. 마크다운으로 쓴다.

| 쓰는 법 | 보이는 모습 | 쓰는 법 | 보이는 모습 |
| --- | --- | --- | --- |
| `# 제목` `## 작은 제목` | 제목 | `**굵게**` | 굵은 글씨 |
| `- 항목` | 글머리 목록 | `` `코드` `` | 문장 안의 코드 |
| `1. 항목` | 번호 목록 | `[글자](주소)` | 링크 |

수업에서 마크다운 편집기로 **Typora**를 썼다(체험판). VS Code에서도 `.md` 파일을 열고 미리보기(Ctrl+Shift+V)로 볼 수 있다.

#### 저장소에 올리면 안 되는 것

| 구분 | 내용 |
| --- | --- |
| 코드 · README | 스크립트, 파이썬, 설정 / **→ GitHub 저장소** |
| 데이터셋 | 이미지, 영상, CSV 원본 / **→ 드라이브 · 사내 서버** |
| 모델 가중치 | .pt · .onnx / **→ 릴리스 첨부 · 모델 허브** |
| 비밀 정보 | .env, API 키 / **→ 내 컴퓨터에만** |

> 수업에서는 대용량·민감한 파일을 제외하고 주로 첫 칸을 Git에 올린다. 나머지는 어디서 받는지만 README에 적는다.

- 비밀 키를 올렸다면 파일을 지우는 것으로 끝나지 않는다. 이력에 남으므로 **그 키를 폐기하고 새로 발급**받는 것이 먼저다
- 커밋 전 확인: `git status`로 올리려는 파일 목록을 보고, `git add .` 대신 파일 이름을 적어 담는다
- 이미 추적 중인 파일을 저장소에서만 빼기: `git rm --cached 파일` 후 `.gitignore`에 적는다
- `.env`는 올리지 않고, 값이 빈 `.env.example`을 올린다

#### 커밋 메시지 머리말

| 머리말 | 뜻 | 예 |
| --- | --- | --- |
| `feat` | 기능 추가 | feat: 라벨별 개수 리포트 추가 |
| `fix` | 버그 수정 | fix: 빈 폴더에서 count.sh 가 멈추는 문제 |
| `docs` | 문서만 수정 | docs: README에 실행 방법 추가 |
| `refactor` | 동작은 같고 구조만 정리 | refactor: 반복 코드를 함수로 분리 |
| `chore` | 설정, 잡일 | chore: .gitignore 에 runs/ 추가 |

#### 팀 실습 전에 정할 것

저장소 주인 · 브랜치 이름 규칙 · 커밋 메시지 규칙 · 병합 규칙(본인 것은 본인이 Merge 하지 않는다) · 충돌이 나면 PR을 올린 사람이 해결 · 막히면 10분 안에 팀에 말한다.

#### 확인 문제

| 문제 | 정답 |
| --- | --- |
| Pull Request는 Git 명령인가 | 아니다. GitHub의 기능이다 |
| 리뷰에서 수정 요청을 받았다. PR을 새로 만드나 | 아니다. 같은 브랜치에 커밋을 추가해 push |
| PR이 병합된 뒤 내 컴퓨터에서 할 일 | `git switch main`, `git pull`, 브랜치 삭제 |
| 권한이 없는 남의 저장소에 기여하려면 | Fork 한 뒤 Pull Request |
| API 키가 든 .env를 push 했다. 가장 먼저 할 일 | 키를 폐기하고 재발급 |
| `git add .` 대신 파일 이름을 적어 담는 이유 | 엉뚱한 파일이 섞이는 것을 막으려고 |

---

## 대시보드를 만들어 배포하기

### 5. HTML 한 장을 웹에 올리기

**1. 공공데이터** (data.go.kr 에서 / 데이터를 받는다) → **2. index.html** (화면을 만든다) 올리기 → **3. GitHub** (저장소에 / 소스 보관) Import · Deploy → **4. Vercel** (배포) → **5. 웹 주소** (누구나 열 수 있다)

> Git 연동을 설정해 두면, 설정된 배포 브랜치와 조건에 맞는 새 커밋이 올라올 때 Vercel이 다시 배포할 수 있다

1. [data.go.kr](https://www.data.go.kr)(공공데이터포털) 가입, 로그인
2. 공공데이터 → 데이터 목록 → "경기도_태양광 발전소 현황"을 받아 대시보드 HTML을 만든다
3. [vercel.com](https://vercel.com)에 GitHub 계정으로 가입하고, 안내에 따라 GitHub에 Vercel을 설치(연결)한다
4. 내 GitHub에 저장소를 만든다: `my-dashboard`
5. 저장소에 HTML 파일을 올리고 이름을 `index.html`로 바꾼다
6. Vercel 오른쪽 위에서 **새 프로젝트 만들기**(Create New → Project)
7. 내 저장소를 **Import** → **Deploy**

| 맡은 것 | 역할 |
| --- | --- |
| HTML | 화면에 무엇을 어떻게 보여 줄지(화면 구성). 계산이나 동작은 HTML이 아니라 그 안의 JavaScript가 한다 |
| Git · GitHub | 소스 코드 저장소 |
| Vercel | 배포. 저장소의 파일을 인터넷 주소로 내보낸다. 서버 인프라를 직접 관리하지 않고 배포할 수 있는 호스팅 플랫폼 |

정적 웹사이트에서 `index.html`을 기본 파일로 쓰는 까닭: 주소만 치고 들어왔을 때 웹 서버가 기본으로 보여 주는 파일의 이름이다.

### 6. 프로젝트의 세 부분과 AI 도구

| 구분 | 내용 |
| --- | --- |
| 프론트엔드 | 사용자가 보는 화면 / **리액트(React)** |
| 백엔드 | 데이터 저장과 처리 / **파이썬 · DB** |
| AI 모델 | 이미지 판정 같은 예측 / **이 과정의 본론** |

> 서비스 하나는 이 세 부분으로 나뉜다

수업에서 소개한 AI 도구의 쓰임(강사 의견): 이미지는 GPT, 동영상은 Google Flow, 기획·설계·문서·책 집필·코딩은 Claude.

---

## 7. 🔍 슬라이드 바로잡기

슬라이드에서 틀렸거나 지금 환경과 다른 부분을 모았습니다. 슬라이드와 이 표가 다르면 이 표를 기준으로 보세요.

| # | 슬라이드 내용 | 바로잡기 |
| --- | --- | --- |
| B-1 | "-u 는 처음 한 번만 붙인다. 다음부터는 git push 만 치면 된다" | "처음 한 번"은 **브랜치마다** 한 번이다. ✅ 새 브랜치에서 `git push`만 치면 "has no upstream branch" 오류가 났다. |
| B-2 | 슬라이드에 master가 없다 | 오래된 저장소와 인터넷 자료에는 master가 많다. ✅ 설정 없는 Git은 지금도 master로 만든다. `git branch -M main`으로 바꾼다. 내 브랜치가 master인데 `git push origin main`을 치면 "src refspec main does not match any"가 난다. |
| B-3 | 병합 뒤 정리: `git branch -d 브랜치` | Squash and merge로 합친 경우에는 지워지지 않는다. ✅ "error: the branch 'sq' is not fully merged"가 나왔다. 내용이 main에 들어간 것을 확인했으면 `git branch -D 브랜치`(대문자)로 지운다. |
| B-4 | Fork 그림: `git remote add upstream …`, `git pull upstream main` | 수업에서는 이 명령 대신 GitHub의 Sync fork 버튼을 썼다. 둘 다 된다. ✅ 명령으로 하면 `git pull upstream main` 뒤 `git push`까지 해야 내 fork도 맞춰진다(pull 직후 상태는 ahead 3이었다). |
| B-5 | "공개 저장소면 수 분 안에 자동 수집되어 악용된다", "수백만 원이 나온 사례도 있다" | 자료를 만들 때 출처를 붙이지 않았고 직접 확인한 수치가 아니다. "공개 저장소에 올린 키는 노출된 것으로 보고 바로 폐기한다"가 근거 없이도 말할 수 있는 범위다. |
| B-6 | 배포(Vercel)가 슬라이드에 없다 | 수업에서 한 순서를 5장에 적었다. Vercel 화면의 버튼 이름은 직접 눌러 확인하지 않았다. 화면과 다르면 화면을 따른다. |
| B-7 | GitHub·Vercel 화면 순서 전반 (Fork, Sync fork, Compare & pull request, Collaborators) | WSL에서 확인한 것은 Git 명령뿐이다. 웹 화면은 확인하지 않았다. |

---

## 8. ➕ 더 알아보기 (슬라이드에 없음)

### 8-1. 대시보드에 API 키를 넣었다면

공공데이터포털의 API 인증키를 HTML(JavaScript)에 적어 공개 저장소에 올리면 4장의 "올리면 안 되는 것"에 해당한다. 저장소를 비공개로 해도 배포된 페이지의 소스 보기에서 그대로 보인다. 인증키가 포함되지 않은 데이터 파일(CSV·JSON)을 HTML에 넣으면 키 노출을 피할 수 있다. 데이터 자체에 민감 정보가 없는지도 확인한다. 내 `index.html`에서 키 문자열을 찾아본다.

```bash
grep -n -i "servicekey\|apikey\|api_key" index.html
```

### 8-2. 고친 것을 다시 배포하기

Vercel은 기본 배포 브랜치가 main으로 설정되어 있고 자동 배포가 활성화되어 있으면 새 커밋에 따라 다시 배포한다. 그래서 고칠 때는 배포 화면이 아니라 저장소를 고친다.

```bash
git clone git@github.com:내계정/my-dashboard.git
cd my-dashboard
# (index.html 수정)
git add index.html && git commit -m "fix: 제목 수정" && git push
```

이 수업의 강의 자료실도 같은 방식(저장소에 push → Vercel이 배포)으로 운영된다.

### 8-3. fork를 명령으로 맞추기

```bash
git remote add upstream https://github.com/강사계정/저장소이름.git   # 처음 한 번
git switch main
git pull upstream main      # 원본의 최신 내용을 내 컴퓨터로
git push                    # 내 fork(origin)에도 올린다
git remote -v               # origin = 내 fork, upstream = 원본
```

✅ 연습용 저장소 셋(원본, fork, 내 컴퓨터)으로 위 순서를 실행해 원본의 새 파일이 들어오는 것을 확인했다.

### 8-4. 지금 브랜치의 짝 확인

```bash
git branch -vv        # [origin/feat1] 처럼 짝이 대괄호로 나온다. 없으면 아직 -u 를 안 한 것
```

---

원본 자료: © AllThatAI · 이석창

- 이전 노트: [git1_and_2.html](https://github.com/dare4022/study/blob/main/stud/linux_and_git/git1_and_2.html)
