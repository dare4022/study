# 셸 스크립트 · Git 1 정리

**[비솔] AI 융합 전문가 양성 과정 · 2026.11.25**

Linux 기초 5 셸 스크립트와 텍스트 처리 · Git 1 내 컴퓨터에서 버전 관리 (33쪽까지)

- 원본: [linux3_and_git.html](https://github.com/dare4022/study/blob/main/stud/linux_and_git/linux3_and_git.html)
- ➕ 슬라이드에 없는 추가 내용
- ✅ 원본 강의 노트에서 WSL Ubuntu 실행 확인으로 표시한 내용
- 원본의 설명, 실습, 확인 문제, 오류 정정과 보충 내용을 유지하고, HTML 도식을 Markdown 표와 흐름으로 변환했다. 혼동하기 쉬운 설명을 일부 보완했다.
- 명령어는 실습 예시다. 파일명·브랜치명·계정명·경로·해시 등을 자기 환경에 맞게 바꾼다. 임시 환경에서 별도 검증한 범위 외에는 원본 예시를 유지했으며 새로 실행하지 않았다. 실제 GitHub 계정 및 Vercel에는 변경을 가하지 않았다.

**이번 변환에서 실행 확인:** 임시 샘플 파일로 변수, 폴더별 개수, cut/sort/uniq, awk, sed, jpg 파일 수와 Git add·diff 예제를 검증했다. 강의의 실제 데이터가 아닌 샘플로 확인했으며, 실제 학습 수치 자체를 재검증한 것은 아니다.

## 목차

- **PART 5. 셸 스크립트와 텍스트 처리**
  - 1. 실습 준비
  - 2. 셸 스크립트 기초
  - 3. 조건과 반복
  - 4. 텍스트 처리
  - 5. 실무 도구
  - 6. 종합 실습
- **Git 1. 내 컴퓨터에서 버전 관리 (33쪽까지)**
  - 7. 왜 Git인가
  - 8. 설치와 설정
  - 9. 저장하기: init · status · add · commit
  - 10. 이력 보기: log · show · blame · diff
  - 11. 매일 반복하는 다섯 단계
- 12. 🔍 슬라이드 바로잡기
- 13. ➕ 더 알아보기 (슬라이드에 없음)

---

> 💡 **한 줄 요약** — 여러 번 치는 명령은 `.sh` 파일 하나로 묶어 실행한다. CSV와 로그는 `cut | sort | uniq -c`, `awk`, `sed`로 뽑고 세고 바꾼다. 그렇게 만든 파일은 Git으로 `git add → git commit` 해서 이력을 남긴다.

---

## PART 5. 셸 스크립트와 텍스트 처리

### 1. 실습 준비

> 아래는 원본 수업에서 사용한 설치 스크립트 예시다. 내려받은 스크립트는 내용을 먼저 확인한 후 실행한다. 이번 변환에서는 외부 setup.sh를 실행하지 않았다.

```bash
mkdir ~/day3
cd ~/day3
wget https://real.allthatai.kr/class/bisol/files/setup.sh
bash setup.sh
```

| 쓴 것 | 뜻 |
| --- | --- |
| `~` | 내 홈 디렉터리. 일반 계정이면 `/home/계정명` ✅ |
| `wget 주소` | 주소의 파일을 **현재 폴더**에 내려받는다 |
| `bash setup.sh` | 스크립트를 실행한다. 연습 데이터가 만들어진다 |

| 만들어지는 것 | 내용 |
| --- | --- |
| `dataset/` | 불량 검사 이미지 폴더: ok 12장, ng 5장, unknown 3장 |
| `labels.csv` | 파일이름, 라벨, 작업자 (10줄) |
| `train.log` | 학습 기록: epoch, loss, acc (5줄) |

이 데이터는 이미지를 **정상(ok) / 비정상(ng)**으로 나누는 **분류** 문제를 흉내 낸 것이다. `unknown`은 세 번째 종류가 아니라 아직 판정하지 못한 것이다.

| train.log의 낱말 | 뜻 |
| --- | --- |
| `epoch` | 학습 데이터 전체를 한 번 다 본 횟수 |
| `loss` | 모델의 예측이 정답에서 벗어난 정도. **작을수록 좋다** |
| `acc` | accuracy(정확도). 전체 중 맞힌 비율. **클수록 좋다** (0.88 = 88%) |

### 2. 셸 스크립트 기초

**셸 스크립트** = 터미널에 칠 명령어를 순서대로 적어 둔 텍스트 파일. 위에서 아래로 한 줄씩 실행된다.

**1. 만든다** (`nano hello.sh` / 첫 줄은 `#!/bin/bash`) → **2. 권한을 준다** (`chmod +x hello.sh` / 처음 한 번만) → **3. 실행한다** (`./hello.sh` / 위에서 아래로 한 줄씩)

> 확장자 `.sh` 는 사람이 알아보기 위한 약속이다. 없어도 실행은 된다.

```bash
#!/bin/bash
echo "안녕하세요"
echo "오늘 날짜: $(date +%Y-%m-%d)"
echo "현재 위치: $(pwd)"
```

| 쓰기 | 뜻 |
| --- | --- |
| `#!/bin/bash` | 이 파일은 bash로 실행하라는 표시. 항상 첫 줄에 쓴다 |
| `#` 으로 시작하는 줄 | 주석. 실행되지 않는 메모 |
| `./hello.sh` | 현재 폴더의 hello.sh를 실행. 실행 권한(x)이 필요하다 |
| `bash hello.sh` | 실행 권한이 없어도 실행된다 |

#### 변수와 따옴표

```bash
name="vision"
count=3
echo "$name 프로젝트, 이미지 $count 장"    # vision 프로젝트, 이미지 3 장
```

- 만들 때는 `이름=값`, 쓸 때는 앞에 `$`. **`=` 양옆에 공백을 넣으면 안 된다** (`name: command not found`)
- 큰따옴표 `"$name"`은 변수를 값으로 바꾸고, 작은따옴표 `'$name'`은 글자 그대로 둔다
- 파일 이름에 공백이 있을 수 있으니 변수는 항상 `"$변수"`처럼 큰따옴표로 감싼다

#### 명령어 결과를 값으로 쓰기

```bash
today=$(date +%Y%m%d)
n=$(ls dataset/ok | wc -l)
echo "양품 이미지 $n 장"        # 양품 이미지 12 장
echo $((5 + 3)) $((5 * 3))      # 8 15  — 숫자 계산은 $(( ))
```

#### 인자

| 요소 | 의미 |
| --- | --- |
| `bash` | bash로 / 실행 |
| `greet.sh` | **$0** / 스크립트 이름 |
| `apple` | **$1** / 첫 번째 인자 |
| `banana` | **$2** / 두 번째 인자 |
| `2` | **$#** / 인자의 개수 |

> 셸이 해석한 명령 줄 인자가 차례로 `$0`, `$1`, `$2` 에 담긴다. 따옴표로 감싼 문자열은 공백이 있어도 하나의 인자가 된다.

**실습 1**: 이름을 인자로 받아 인사, 오늘 날짜, ng 폴더의 이미지 수를 출력하는 `info.sh`.

```bash
#!/bin/bash
echo "$1 님, 안녕하세요"
echo "오늘은 $(date +%Y-%m-%d) 입니다"
echo "ng 폴더에는 이미지가 $(ls dataset/ng | wc -l) 장 있습니다"
```

### 3. 조건과 반복

#### if

```bash
#!/bin/bash
if [ -f "$1" ]; then
    echo "$1 파일이 있습니다"
elif [ -d "$1" ]; then
    echo "$1 은 디렉터리입니다"
else
    echo "$1 이(가) 없습니다"
fi
```

`[` 뒤와 `]` 앞에는 반드시 공백. 위에서부터 차례로 묻고, 처음으로 참이 된 한 곳만 실행한다.

| 조건 | 뜻 | 조건 | 뜻 |
| --- | --- | --- | --- |
| `[ -f 경로 ]` | 파일이 있다 | `[ -z "$변수" ]` | 변수가 비어 있다 |
| `[ -d 경로 ]` | 디렉터리가 있다 | `[ "$a" = "$b" ]` | 문자열이 같다 |
| `[ ! -f 경로 ]` | 파일이 없다 | `[ "$n" -ge 3 ]` | 숫자가 3 이상이다 |

숫자 비교: `-eq` 같다 · `-ne` 다르다 · `-gt` 초과 · `-ge` 이상 · `-lt` 미만 · `-le` 이하

#### 성공과 실패

- 모든 명령어는 끝날 때 숫자를 남긴다. **0이면 성공, 0이 아니면 실패**. `echo $?`로 본다
- `A && B` — A가 성공하면 B 실행 / `A || B` — A가 실패하면 B 실행
- `exit 1` — 스크립트를 실패로 끝낸다 / `set -e` — 명령이 실패하면 스크립트를 멈춘다 (예외는 바로잡기 B-3)

#### for, while

```bash
for d in dataset/*/; do              # 폴더를 하나씩
  n=$(ls "$d" | wc -l)
  echo "$d : $n 장"
done

while IFS=, read -r file label worker; do   # CSV를 한 줄씩, 쉼표에서 잘라 변수 셋에
    echo "$file 은 $label ($worker 작업)"
done < labels.csv
```

위 for 문이 **실습 2**의 `count.sh`다. 결과: `dataset/ng/ : 5 장`, `dataset/ok/ : 12 장`, `dataset/unknown/ : 3 장`.

#### 함수와 디버깅

```bash
count_images() {
    ls "$1" | wc -l          # 함수 안의 $1 은 함수가 받은 값
}
echo "ok: $(count_images dataset/ok) 장"

bash -x 파일.sh              # 실제로 실행되는 명령을 한 줄씩 보여 준다
```

### 4. 텍스트 처리

| 명령어 | 하는 일 | 예 |
| --- | --- | --- |
| `cut` | 열 잘라내기 | `cut -d, -f2 labels.csv` (쉼표로 나눈 2번째 열) |
| `sort` | 정렬 | `-n` 숫자로, `-r` 거꾸로, `-k6` 6번째 열 기준 |
| `uniq` | **붙어 있는** 같은 줄을 하나로 합친다 | `uniq -c`는 몇 번 나왔는지 세어 앞에 붙인다 |
| `awk` | 열 뽑기, 조건으로 거르기, 합계 | `awk '{print $2, $6}' train.log` |
| `sed` | 글자 바꾸기 | `sed 's/unknown/ng/' labels.csv` |

#### 종류별로 몇 개인지 세는 공식

**1. 열 뽑기** (`cut -d, -f3` / kim · lee · kim …) | → **2. 정렬** (`sort` / kim · kim · lee …) | → **3. 같은 줄 세기** (`uniq -c` / 4 kim · 3 lee · 3 park) | → **4. 많은 순으로** (`sort -rn` / 4 kim · 3 park · 3 lee)

> 라벨별 이미지 수, 작업자별 작업량, IP별 접속 횟수가 모두 이 한 줄이다. 2번 sort 를 빼면 개수가 틀린다.

`uniq`는 붙어 있는 같은 줄만 합치므로 **앞에 반드시 sort**가 와야 한다. ✅ `ok, ng, ok, ok` 네 줄에 `uniq`만 쓰면 `ok ng ok`, `sort | uniq`는 `ng ok`가 나왔다.

#### awk

| 요소 | 의미 |
| --- | --- |
| `epoch` | $1 |
| `1` | **$2** |
| `loss` | $3 |
| `0.912` | $4 |
| `acc` | $5 |
| `0.61` | **$6** |

> awk 는 줄을 공백에서 잘라 번호를 붙인다. `awk '{print $2, $6}'` 는 이 줄에서 `1 0.61` 을 출력한다.

```bash
awk '{print $2, $6}' train.log              # epoch 번호와 정확도만
awk '$6 >= 0.85' train.log                  # 정확도 0.85 이상인 줄
awk -F, '$2 == "ng" {print $1}' labels.csv  # 라벨이 ng인 파일 이름 (-F, 는 쉼표로 나눔)
awk '{sum += $6} END {print sum / NR}' train.log   # 정확도 평균 0.784 (원본 데이터 기준)
sort -k6 -rn train.log | head -1            # 정확도가 가장 높은 epoch → epoch 4 ... acc 0.88
```

awk 안의 `$1`은 스크립트 인자가 아니라 "1번째 열"이다. 그래서 awk 명령은 작은따옴표로 감싼다.

#### sed

| 요소 | 의미 |
| --- | --- |
| `s` | 바꿔라 / (substitute) |
| `/` | — |
| `unknown` | 찾을 말 |
| `/` | — |
| `ng` | 바꿀 말 |
| `/` | — |
| `g` | 줄 안의 전부 / (없으면 첫 번째만) |

> `img_005.jpg,unknown,lee` → `img_005.jpg,ng,lee`. 결과는 화면에만 나오고 원본 파일은 그대로다.

| 쓰기 | 뜻 |
| --- | --- |
| `sed 's/a/b/'` | 줄마다 처음 나오는 a만 b로 |
| `sed 's/a/b/g'` | 줄 안의 모든 a를 b로 |
| `sed '1d'` | 1번째 줄 삭제 |
| `sed -i 's/a/b/' 파일` | 화면에 출력하지 않고 **파일을 직접 고친다**. 되돌릴 수 없으니 복사본을 만든 뒤에 쓴다 |

**실습 3** (한 줄로 답하기)

```bash
cut -d, -f3 labels.csv | sort | uniq -c | sort -rn | head -1   # 가장 많이 라벨링한 작업자 → 4 kim
awk -F, '$3 == "kim" && $2 == "ok"' labels.csv                 # kim이 ok로 라벨링한 줄
awk '$4 < 0.5 {print $2}' train.log                            # loss가 0.5보다 작은 epoch → 3, 4, 5
sort -k4 -n train.log | head -1                                # loss가 가장 낮은 epoch → epoch 4
sed 's/img_/part_/' labels.csv > new.csv                       # img_ 를 part_ 로 바꿔 저장
```

### 5. 실무 도구

#### 환경변수와 PATH

```bash
echo $HOME     # /home/계정명
echo $PATH     # /usr/local/bin:/usr/bin:/bin: ...
which ls       # /usr/bin/ls
```

**`ls` 라고 치면 — PATH 의 폴더를 차례로 뒤진다**

**ls** (입력한 명령) → **/usr/local/bin** (없음) → **/usr/bin** (ls 있음) 실행 → **/usr/bin/ls**

**`hello.sh` 라고 치면 — 현재 폴더는 PATH 에 없다**

**hello.sh** (입력한 명령) → **PATH 의 모든 폴더** (어디에도 없음) 실패 → **command not found**

> `./hello.sh` 는 위치를 직접 알려 주는 것이라 PATH 를 뒤지지 않는다

현재 폴더는 보통 PATH에 포함되지 않는다. 그래서 내 스크립트는 `hello.sh`가 아니라 `./hello.sh`로 실행한다.

| 디렉터리 | 들어 있는 것 |
| --- | --- |
| `/usr` | 설치된 프로그램과 그 부속 파일. 명령어는 `/usr/bin`에 있다 |
| `/lib` | 프로그램이 실행될 때 함께 불러 쓰는 라이브러리(공용 부품) |

```bash
export DATA_DIR=~/day3/dataset   # 내가 실행하는 스크립트와 프로그램에도 전달되는 변수
alias day3='cd ~/day3'           # 긴 명령에 짧은 별명
nano ~/.bashrc                   # 계속 쓰려면 맨 아래에 적는다 (터미널을 열 때마다 실행되는 스크립트)
source ~/.bashrc                 # 지금 터미널에 바로 적용
```

#### tar, wget, du/df, nohup

```bash
tar -czf dataset.tar.gz dataset      # 묶기 (c 묶기, z gzip 압축, f 파일 이름)
tar -tzf dataset.tar.gz              # 풀지 않고 내용만 보기
tar -xzf dataset.tar.gz              # 풀기

wget 주소                            # 현재 폴더에 내려받기
curl -O 주소                         # 같은 일을 curl로

du -sh dataset                       # 이 폴더가 차지하는 용량
df -h                                # 디스크 전체의 남은 공간

nohup bash train.sh > train_out.log 2>&1 &   # 터미널을 닫아도 계속 실행
tail -f train_out.log                        # 출력을 실시간으로 보기 (Ctrl+C로 보기만 멈춤)
```

### 6. 종합 실습

| 미션 | 할 일 | 쓰는 것 |
| --- | --- | --- |
| 1. `backup.sh` | 폴더 이름을 인자로 받아 오늘 날짜가 붙은 복사본을 만든다. 인자가 없으면 사용법을 출력하고 끝낸다 | `[ -z "$1" ]`, `exit 1`, `"${1}_$(date +%Y%m%d)"`, `cp -r` |
| 2. `rename.sh` | `IMG_1.jpg`를 `ng_001.jpg`처럼 폴더이름_번호로 바꾼다 | for 안에 for, `basename`, `printf "%s_%03d.jpg"`, `mv` |
| 3. `report.sh` | 폴더별 이미지 수, 라벨 통계, 정확도가 가장 높은 epoch를 `report_날짜.txt`에 저장한다 | 실습 2의 for, 세는 공식, `sort \| head`, `>`와 `>>` |

---

## Git 1. 내 컴퓨터에서 버전 관리 (33쪽까지)

### 7. 왜 Git인가

- 파일 이름으로 버전을 관리하면(`report_최종.sh`, `report_진짜최종.sh`) 무엇이 바뀌었는지, 어느 것이 최신인지 알 수 없다
- 여럿이 공유 폴더의 같은 파일을 고치면 나중에 저장한 사람의 내용만 남는다
- Git은 **언제, 누가, 무엇을, 왜** 바꿨는지 남기고, 어느 시점으로든 돌아갈 수 있게 한다. 각자의 변경을 따로 기록해 두었다가 합친다

|  | Git | GitHub |
| --- | --- | --- |
| 정체 | 내 컴퓨터에 설치하는 버전 관리 프로그램 | Git 저장소를 인터넷에 올려 두는 서비스 |
| 인터넷 | 없어도 모든 기능이 동작한다 | 필요하다 |
| 쓰는 때 | 이력을 남기고 되돌릴 때 (오늘) | 여럿이 같은 저장소로 협업할 때 (다음 시간) |

#### 이름에 "허브"가 붙은 것들➕

| 구분 | 내용 |
| --- | --- |
| GitHub | Git 저장소 / 코드와 이력 |
| Docker Hub | 도커 이미지 / 실행 환경을 통째로 묶은 것 |
| AI Hub | AI 학습용 데이터셋 / aihub.or.kr |
| Unity Hub | PC에 설치한 유니티 에디터의 / 버전과 프로젝트 관리 |

> 앞의 셋은 인터넷에 올려 두고 받아 가는 곳, Unity Hub 는 PC에 설치하는 관리 프로그램

앞의 셋은 인터넷에 올려 두고 받아 가는 곳이고, Unity Hub는 PC에 설치하는 관리 프로그램이다. 이름만 비슷하다.

### 8. 설치와 설정

```bash
git --version                                    # git version 2.53.0 (숫자는 달라도 된다)
git config --global user.name "kim"
git config --global user.email "kim@example.com"
git config --global init.defaultBranch main
git config --list
```

커밋마다 누가 했는지 기록되므로 이름과 이메일을 처음 한 번 등록한다. GitHub와 연결하여 기여 기록을 표시하려면 계정에 등록된 이메일 또는 GitHub의 비공개 noreply 이메일을 사용할 수 있다.

### 9. 저장하기: init · status · add · commit

```bash
mkdir ~/vision-inspect
cd ~/vision-inspect
git init          # 이 폴더가 저장소가 된다. .git 폴더가 생긴다
```

`.git` 폴더에 모든 이력이 들어 있다. 이 폴더를 지우면 이력이 전부 사라진다.

#### 파일이 지나가는 세 곳

**작업 디렉터리** (내가 고치는 곳 / 평소처럼 만들고 고치는 폴더) git add → **스테이징 영역** (이번에 기록할 것을 / 골라 담는 곳) git commit → **저장소** (기록이 쌓이는 곳 / `.git` 폴더 안)

> add 는 상자에 넣기, commit 은 송장을 붙여 보내기. 세 곳 모두 내 컴퓨터 안에 있다.

`git add` → `git commit` → 저장소로 간다. 택배에 비유하면 add는 상자에 넣기, commit은 송장을 붙여 보내기다.

#### 파일의 네 가지 상태

**Untracked** (Git이 아직 모르는 / 새 파일) git add → **Staged** (다음 커밋에 / 들어갈 것) git commit → **Committed** (기록 완료 / 깨끗한 상태) 수정 → **Modified** (고쳤지만 / 아직 안 담음)

> Modified 가 된 파일은 다시 `git add` 로 Staged 가 된다. `git status` 는 파일이 지금 어느 칸에 있는지 알려 준다.

```bash
git status              # 지금 상태 보기. 가장 자주 치는 명령
git status -s           # 짧게: ?? 새 파일, A 담김, M 수정됨
git add README.md       # 담기
git add .               # 현재 폴더의 바뀐 파일을 모두 담기
git commit -m "README 추가"
```

예시 출력:

```text
[main (root-commit) 172d42c] README 추가
 1 file changed, 2 insertions(+)
```

| 출력의 부분 | 뜻 |
| --- | --- |
| `main` | 브랜치 |
| `172d42c` | 커밋 번호(해시). 사람마다 다르다 |
| `README 추가` | 커밋 메시지 |

#### 커밋 메시지

- 나쁜 예: `수정`, `asdf`, `최종` — 나중에 무엇을 했는지 알 수 없다
- 좋은 예: `count.sh 추가: 폴더별 이미지 수 세기` — 한 줄로 무엇을 했는지 쓴다
- 한 가지 일을 끝낼 때마다 커밋한다. 여러 일을 한 커밋에 섞지 않는다

#### 커밋 안에 든 것

- Git은 바뀐 줄이 아니라 **그 순간의 프로젝트 전체**를 기록한다(스냅샷). 바뀌지 않은 파일은 다시 저장하지 않고 이전 것을 가리킨다
- `cat .git/HEAD` → `ref: refs/heads/main` (지금 서 있는 곳)
- `cat .git/refs/heads/main` → 커밋 해시 한 줄. **브랜치는 커밋 하나를 가리키는 이름표**다

### 10. 이력 보기: log · show · blame · diff

| 명령 | 보여 주는 것 |
| --- | --- |
| `git log` | 커밋마다 해시, 작성자, 날짜, 메시지. `q`로 빠져나온다 |
| `git log --oneline` | 커밋 하나를 한 줄로 |
| `git log --stat` | 커밋마다 어떤 파일이 몇 줄 바뀌었는지 |
| `git log -p` | 커밋마다 바뀐 내용까지 |
| `git log -3` | 최근 3개만 |
| `git log -- count.sh` | 이 파일을 건드린 커밋만 |
| `git show 해시` | 커밋 하나를 자세히 |
| `git blame count.sh` | 파일의 줄마다 마지막으로 고친 커밋과 사람 |
| `git diff` | 고쳤지만 아직 담지 않은 변경. `-` 지워진 줄, `+` 새로 들어간 줄 |
| `git diff --staged` | 이미 add 한 것의 변경 |

#### 과거 다녀오기, 파일 하나만 되살리기

```bash
git switch --detach 7123d24             # 그 커밋 시점으로 이동 (구경만 한다)
git switch -                            # 원래 브랜치로 돌아온다

git show 7123d24:count.sh               # 그때의 파일 내용을 화면으로만 확인
git restore --source=7123d24 count.sh   # 파일 하나만 그때 내용으로 되돌린다
git restore count.sh                    # 방금 되돌린 것을 취소 (스테이징 영역의 내용으로; add하지 않았다면 마지막 커밋 내용)
```

#### 지우기와 이름 바꾸기

| 하고 싶은 일 | 명령 |
| --- | --- |
| 파일을 지운다 | `git rm 파일` |
| 이름을 바꾸거나 옮긴다 | `git mv 옛이름 새이름` |
| Git 관리에서만 빼고 파일은 남긴다 | `git rm --cached 파일` |

### 11. 매일 반복하는 다섯 단계

**1. 파일 수정** (평소처럼 작업) → **2. git status** (무엇이 바뀌었나) → **3. git diff** (어떻게 바뀌었나) → **4. git add** (기록할 것 담기) → **5. git commit** (메시지와 함께 기록)

> 한 가지 일이 끝날 때마다 1번부터 다시 돈다. 하루에 열 번, 스무 번 커밋해도 된다.

**실습 1** — 저장소를 만들고 커밋 세 개 남기기

```bash
mkdir ~/vision-inspect && cd ~/vision-inspect && git init
nano README.md                 # 첫 줄 "# vision-inspect", 둘째 줄 설명
git add README.md && git commit -m "README 추가"
nano count.sh                  # 3장의 for 문 스크립트
git add count.sh && git commit -m "count.sh 추가: 폴더별 이미지 수 세기"
nano count.sh                  # 출력 문구 수정
git diff
git add count.sh && git commit -m "count.sh 출력에 jpg 표시"
git log --oneline              # 커밋 세 개가 보이면 완료
```

**실습 1-2** — 이력 읽고 과거 다녀오기 (해시는 사람마다 다르다. 자기 `git log --oneline`에 나온 값을 쓴다)

```bash
git log --stat
git blame count.sh
git show 해시
git switch --detach 두번째커밋해시
cat count.sh                   # (jpg) 가 없는 옛 내용
git switch -
git restore --source=두번째커밋해시 count.sh && git status -s
git restore count.sh
```

#### 확인 문제

| 문제 | 정답 |
| --- | --- |
| `git add`와 `git commit`의 차이 | add는 스테이징 영역에 담기, commit은 담긴 것을 메시지와 함께 저장소에 기록 |
| `git status -s`의 `??`와 `M` | `??` Git이 아직 모르는 새 파일, `M` 추적 중인 파일이 바뀐 것 |
| add 한 뒤 `git diff`가 비어 있는 까닭 | `git diff`는 담지 않은 변경만 본다. 담은 것은 `git diff --staged` |
| 브랜치 `main`의 정체 | 커밋 하나를 가리키는 이름표 |
| `count.sh`를 건드린 커밋만 한 줄씩 | `git log --oneline -- count.sh` |

---

## 12. 🔍 슬라이드 바로잡기

슬라이드에서 틀렸거나 지금 환경과 다른 부분을 모았습니다. 슬라이드와 이 표가 다르면 이 표를 기준으로 보세요.

| # | 슬라이드 내용 | 바로잡기 |
| --- | --- | --- |
| B-1 | Git 1: "어제 만든 스크립트", "어제 만든 count.sh" | 셸 스크립트와 Git을 같은 날 했으므로 "오늘 오전에 만든"이 맞다. |
| B-2 | `for f in dataset/ng/*.jpg` | 맞는 파일이 하나도 없으면 반복을 건너뛰지 않는다. ✅ 빈 폴더에서 실행하니 `파일: empty/*.jpg`가 한 번 출력됐다. 파일을 옮기거나 지우는 스크립트라면 반복 안에서 `[ -f "$f" ]`로 확인한다. |
| B-3 | `set -e` = "하나라도 실패하면 전체를 멈춘다" | 멈추지 않는 경우가 있다. ✅ `ls nope.txt \|\| echo 없음`, `if ls nope.txt; then`, `ls nope.txt \| wc -l` 세 줄을 지나 스크립트가 끝까지 실행됐다. `\|\|`·`&&`로 이은 명령, if의 조건, 파이프의 마지막이 아닌 명령의 실패는 멈춤 대상이 아니다. |
| B-4 | `sort -k6 -rn` = "6번째 열을 기준으로" | `-k6`은 "6번째 열부터 줄 끝까지"가 기준이다. train.log는 6번째가 마지막 열이라 결과가 같다 ✅. 뒤에 열이 더 있는 파일이면 `-k6,6`으로 쓴다. |
| B-5 | `n=$(ls "$d" \| wc -l)` = 이미지 수 | 정확히는 폴더 안 **항목 수**다. jpg가 아닌 파일이나 하위 폴더가 있으면 같이 센다. 실습 데이터에는 jpg만 있어 맞는다. jpg만 세려면 원본의 `ls "$d"*.jpg \| wc -l`를 쓸 수 있지만 일치하는 파일이 없으면 오류가 발생할 수 있다. 임시 환경에서 검증한 대안: `find "$d" -maxdepth 1 -type f -name '*.jpg' -printf '.' \| wc -c` (GNU find). |
| B-6 | Git 1: "바뀌지 않은 파일은 복사하지 않고 … 용량도 늘지 않는다" | 바뀌지 않은 파일은 맞다. 바뀐 파일은 새 객체가 되며, Git은 압축 및 델타 압축으로 저장 공간을 줄일 수 있다. 큰 데이터 파일을 자주 바꿔 커밋하면 저장소가 커진다. |
| B-7 | wget = "현재 폴더에 내려받기" | 빠진 것: 같은 이름의 파일이 이미 있으면 덮어쓰지 않는다. ✅ `setup.sh`를 두 번 받으니 `setup.sh.1`이 생겼다. 다시 받을 때는 먼저 지운다. |

---

## 13. ➕ 더 알아보기 (슬라이드에 없음)

### 13-1. loss와 acc 읽기

```text
epoch 4 loss 0.391 acc 0.88
epoch 5 loss 0.402 acc 0.86
```

실습 데이터에서 epoch 5는 4보다 loss가 올라가고 acc가 내려갔다. 오래 학습할수록 항상 좋아지는 것은 아니다. 그래서 `sort -k6 -rn train.log | head -1`로 가장 좋았던 epoch를 찾는다.

### 13-2. 스크립트 맨 위에 적어 두는 안전장치

```bash
#!/bin/bash
set -e                      # 명령이 실패하면 멈춘다 (예외는 바로 위 표 B-3)
if [ -z "$1" ]; then        # 인자가 없으면 사용법을 알려 주고 끝낸다
    echo "사용법: $0 [폴더]"
    exit 1
fi
```

### 13-3. uniq를 줄여 쓰기

✅ `sort 파일 | uniq`와 `sort -u 파일`은 같은 결과가 나왔다. 개수가 필요할 때만 `sort | uniq -c`를 쓴다.

### 13-4. add 한 뒤에 또 고치면

```bash
git add README.md
# (README.md를 또 고침)
git status -s        # AM README.md
```

✅ 왼쪽 글자는 담긴 것, 오른쪽 글자는 담은 뒤에 또 바뀐 것이다. 이대로 커밋하면 **add 한 시점의 내용만** 기록되고 뒤에 고친 것은 남는다. 다시 `git add` 해야 들어간다.

### 13-5. git commit -am

`git commit -am "메시지"`는 add와 commit을 한 번에 한다. ✅ 단, 이미 추적 중인 파일만 담는다. 새로 만든 파일(`??`)은 들어가지 않고 "nothing added to commit but untracked files present"가 나왔다. 새 파일은 `git add`가 먼저다.

### 13-6. Git에 올리면 안 되는 것

오늘 만든 `dataset/` 같은 이미지 데이터, 모델 파일, 로그, 비밀번호가 든 파일은 커밋하지 않는다. 제외하는 방법(`.gitignore`)은 Git 1의 뒷부분에서 배운다.

---

원본 자료: © AllThatAI · 이석창

- 이전 노트: [linux2.html](https://github.com/dare4022/study/blob/main/stud/linux_and_git/linux2.html)
- 다음 노트: [git1_and_2.html](https://github.com/dare4022/study/blob/main/stud/linux_and_git/git1_and_2.html)
