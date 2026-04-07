# Dev Command Defense — Design Spec

## Overview
터미널/쉘 명령어가 위에서 떨어지고, 타이핑해서 파괴하는 타자 디펜스 게임.
웹 브라우저(Chrome)에서 실행. 빌드 도구 없이 단일 HTML 파일.

## Tech Stack
- 순수 HTML + CSS + JS (단일 `index.html`)
- `requestAnimationFrame` 기반 게임 루프
- 외부 의존성 없음

## Visual Style
- 레트로 터미널: 검정 배경, 초록/앰버 텍스트, 모노스페이스 폰트
- CRT 스캔라인 효과 (CSS)

## Screens

### 1. Start Screen
- 타이틀 "DEV COMMAND DEFENSE"
- "Press Enter to Start" 깜빡임
- 터미널 부팅 느낌의 애니메이션 (선택적)

### 2. Game Screen
- **상단 HUD**: 점수 (좌), WPM (중), 라이프 ♥♥♥ (우)
- **메인 영역**: 명령어들이 상단에서 하단으로 떨어짐
- **하단 입력창**: 터미널 프롬프트 스타일 (`$ _`)
- 현재 매칭 중인 명령어는 하이라이트 (타이핑된 글자는 밝은 초록)

### 3. Game Over Screen
- "GAME OVER" 표시
- 최종 점수, WPM, 파괴한 명령어 수
- "Press Enter to Restart"

## Game Mechanics

### Falling Commands
- 화면 상단 랜덤 X 위치에 생성 (텍스트가 화면 밖으로 나가지 않도록 bounds 체크)
- **delta-time 기반** 이동 (px/second 단위, 프레임레이트 독립적)
- 바닥에 닿으면 라이프 -1, 빨간 플래시 효과
- 라이프 0 = 게임 오버

### Typing & Matching
- 하단 입력창에 타이핑
- 입력 문자열로 시작하는 명령어가 있으면 해당 명령어 하이라이트
- **복수 매칭 시**: 바닥에 가장 가까운(Y 좌표가 가장 큰) 명령어를 우선 선택
- 완전히 일치하면 명령어 파괴 (파괴 이펙트) + 점수 획득
- 입력창 자동 클리어
- **오타 처리**: Backspace로 글자 삭제 가능. Escape로 입력 전체 취소.

### Scoring
- 기본: 명령어 길이 × 10
- 속도 보너스: 명령어 파괴까지 걸린 시간 기준 (3초 이내 ×2.0, 5초 이내 ×1.5, 그 외 ×1.0)
- WPM: 게임 시작 이후 총 타이핑 글자수 기반으로 계산 (총 글자수 / 5 / 경과분)

## Difficulty Progression
시간 경과에 따라 자동 상승:

| 시간 | 떨어지는 속도 | 생성 간격 | 명령어 풀 |
|------|-------------|----------|----------|
| 0-30s | 느림 (30px/s) | 3초 | 짧은 명령어 (ls, cd, pwd, cat) |
| 30-60s | 보통 (50px/s) | 2.5초 | 중간 명령어 (git push, npm run, mkdir -p) |
| 60-120s | 빠름 (75px/s) | 2초 | 긴 명령어 (docker-compose up, git rebase -i) |
| 120s+ | 매우 빠름 (100px/s) | 1.5초 | 전체 풀 (chmod 755, ssh -i key.pem user@host) |

## Command Data
카테고리별 명령어 풀:

- **파일시스템**: ls, cd, pwd, mkdir, rm, cp, mv, touch, cat, head, tail, find, chmod, chown
- **Git**: git init, git add, git commit, git push, git pull, git branch, git checkout, git merge, git rebase, git stash, git log, git diff, git clone
- **패키지매니저**: npm install, npm run dev, npm init, yarn add, pip install, brew install
- **Docker**: docker run, docker build, docker ps, docker-compose up, docker-compose down
- **네트워크**: curl, wget, ping, ssh, scp, netstat
- **기타**: echo, grep, awk, sed, tar, zip, unzip, man, which, env, export

## Implementation Structure
단일 `index.html` 내부:

```
<style> ... </style>   — 레트로 터미널 CSS
<div id="game"> ... </div> — 게임 컨테이너
<script>
  - COMMANDS: 명령어 데이터 배열
  - GameState: 상태 관리 객체
  - spawnCommand(): 새 명령어 생성
  - update(): 프레임마다 위치 업데이트 + 충돌 검사
  - render(): DOM 업데이트
  - handleInput(): 타이핑 매칭 로직
  - gameLoop(): requestAnimationFrame 루프
</script>
```

## Out of Scope (MVP)
- 사운드 효과
- 리더보드 / 점수 저장
- 카테고리 선택
- 모바일 지원
- 멀티플레이어
