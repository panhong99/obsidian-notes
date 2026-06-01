# Obsidian ↔ 원격 서버 자동 동기화 설정 가이드

## 개요

원격 서버(SSH)에서 작업한 세션 노트를 자동으로 로컬 Obsidian에 동기화하는 구조.

```
원격 서버 (SSH)                     로컬
─────────────────────               ──────────────────────
~/pan_note/{프로젝트}/               obsidian-notes vault
  YYYY-MM-DD.md  →  git push  →  obsidian-git auto pull  →  Obsidian
```

---

## 1. GitHub repo 준비

GitHub에서 **private repo** 생성: `obsidian-notes`

---

## 2. 원격 서버 설정 (SSH 접속 후)

```bash
# 노트 디렉토리 생성 및 git 초기화
mkdir -p ~/pan_note
cd ~/pan_note
git init
git remote add origin https://github.com/<username>/obsidian-notes.git

# 초기 커밋 및 push
echo "# Dev Notes" > README.md
git add . && git commit -m "init"
git branch -m master pan       # 브랜치명 변경
git push -u origin pan
```

### GitHub 인증 (PAT 사용)

GitHub은 비밀번호 인증 불가 → Personal Access Token 필요

1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. `repo` 권한으로 토큰 발급
3. remote URL에 토큰 포함:

```bash
git remote set-url origin https://<username>:<token>@github.com/<username>/obsidian-notes.git
```

### 프로젝트 폴더 추가

```bash
mkdir ~/pan_note/{프로젝트명}
```

---

## 3. 로컬 Obsidian 설정

### vault 열기

```bash
# 로컬 터미널에서 repo clone
git clone https://github.com/<username>/obsidian-notes.git ~/원하는경로/obsidian-notes
cd ~/원하는경로/obsidian-notes
git checkout pan
```

Obsidian 실행 → **보관함 폴더 열기** → 위에서 clone한 `obsidian-notes` 폴더 선택

### obsidian-git 플러그인 설치

Obsidian → Settings → Community plugins → `obsidian-git` 검색 → Install → Enable

### 플러그인 설정

Settings → obsidian-git → Automatic 섹션:
- `Auto pull interval (minutes)` → `5`
- `Pull on startup` → **ON**

---

## 4. 여러 서버 운영

모든 서버에서 동일한 repo를 clone해서 사용:

```bash
git clone https://<username>:<token>@github.com/<username>/obsidian-notes.git ~/pan_note
cd ~/pan_note
git checkout pan
```

### 폴더 구조 (충돌 방지)

```
pan_note/
  프로젝트A/          ← 서버 A 전용
    2026-06-01.md
  프로젝트B/          ← 서버 B 전용
    2026-06-01.md
  프로젝트A/          ← 같은 프로젝트, 여러 서버
    serverA/
      2026-06-01.md
    serverB/
      2026-06-01.md
```

---

## 5. 세션 종료 루틴

```bash
cd ~/pan_note
git pull --rebase origin pan          # 충돌 방지
git add .
git commit -m "YYYY-MM-DD {프로젝트} 세션 노트"
git push origin pan
```

→ 5분 내로 Obsidian에 자동 반영

---

## 6. 각 프로젝트 CLAUDE.md

Claude Code는 프로젝트 루트의 `CLAUDE.md`를 세션 시작 시 자동으로 읽음.  
매 프로젝트마다 아래 항목을 포함해서 작성:

```markdown
## 프로젝트 개요
## 주요 경로
## 아키텍처/구조 메모
## 작업 컨벤션
## 세션 노트 경로: ~/pan_note/{프로젝트명}/
```

---

## 구조 요약

```
GitHub (obsidian-notes repo, pan 브랜치)
  ↑ push                    ↓ auto pull (5분)
원격 서버 ~/pan_note/    로컬 Obsidian vault
  프로젝트A/
  프로젝트B/
  _setup/                  ← 이 파일
```
