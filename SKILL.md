---
name: Vic_Statusline
description: Install my custom Claude Code statusline (git + context/model/effort + Claude/Codex rate-limit bars + Codex API-key cost) onto a new machine. TRIGGER on Korean phrases "빅스테이터스라인", "내 statusline 세팅 복원", "statusline 스킬 설치", "Vic_Statusline 설치" or English "install Vic_Statusline", "restore my statusline", "set up custom statusline". Also handles syncing the live scripts back into this skill as a snapshot before pushing to git.
---

# Vic_Statusline

Claude Code 의 `statusLine` 세트를 다른 PC 로 이식하기 위한 스킬.

한 세트로 묶여야 동작하는 자산:

- `~/.claude/statusline-command.sh` — 메인 렌더러
- `~/.claude/scripts/codex-usage.sh` — Codex 사용량 SQLite 헬퍼
- `~/.claude/settings.json` 의 `statusLine` 블록

**설정 디렉토리**: 위 `~/.claude` 는 기본값이다. `CLAUDE_CONFIG_DIR` 가 설정돼 있으면
(예: `~/.claude-extra`) 그 디렉토리가 대상이다. 아래 명령은 전부
`CFG="${CLAUDE_CONFIG_DIR:-$HOME/.claude}"` 기준으로 쓴다. 설치 전에
`echo "${CLAUDE_CONFIG_DIR:-$HOME/.claude}"` 로 대상 디렉토리를 사용자에게 확인시킬 것.

세부 동작·각 줄 의미는 `reference.md` 참조.

## 호출 분기

### 1. Install — 새 PC 에 내 statusline 복원

트리거: "Vic_Statusline 설치", "내 statusline 세팅 복원해줘", "statusline 스킬 설치",
"install Vic_Statusline".

#### 사전 조건 체크
- `jq` 설치 여부: `command -v jq`. 없으면 중단 + 안내 (`brew install jq` / `apt install jq`).
- `$CFG` 디렉토리 존재 여부 확인. 없으면 `mkdir -p`.

#### 절차
이 스킬 디렉토리(`$CFG/skills/Vic_Statusline/`) 의 `assets/` 2 개를 대상 경로로
복사한다. 기존 파일은 전부 `.bak.<YYYYMMDD-HHMMSS>` 로 백업 후 덮어쓴다.

```bash
CFG="${CLAUDE_CONFIG_DIR:-$HOME/.claude}"
SKILL_DIR="$CFG/skills/Vic_Statusline"
TS=$(date +%Y%m%d-%H%M%S)
mkdir -p "$CFG/scripts"

backup_if_exists() {
  local f=$1
  [ -f "$f" ] && cp -p "$f" "${f}.bak.${TS}"
}

# 1) 쉘 스크립트 2 개
for pair in \
  "$SKILL_DIR/assets/statusline-command.sh:$CFG/statusline-command.sh" \
  "$SKILL_DIR/assets/codex-usage.sh:$CFG/scripts/codex-usage.sh"
do
  src=${pair%%:*}
  dst=${pair##*:}
  backup_if_exists "$dst"
  cp "$src" "$dst"
  chmod +x "$dst"
done
```

#### settings.json 머지

`$CFG/settings.json` 이 없으면 `{}` 로 신규 생성. 있으면 `.bak.<ts>` 로 백업 후
`jq` 로 머지:

```bash
SETTINGS="$CFG/settings.json"
[ -f "$SETTINGS" ] && cp -p "$SETTINGS" "${SETTINGS}.bak.${TS}" || echo '{}' > "$SETTINGS"

jq --arg cfg "$CFG" '
  # --- statusLine: 내 값으로 덮어쓰기 ---
  .statusLine = {
    "type": "command",
    "command": ("bash " + $cfg + "/statusline-command.sh")
  }
' "$SETTINGS" > "${SETTINGS}.tmp" && mv "${SETTINGS}.tmp" "$SETTINGS"
```

#### 구버전 정리

예전 버전은 활동 배너와 자동 핸드오프용 훅을 등록했다. 지금은 쓰지 않으므로 설치할 때마다
아래를 실행해 제거한다 (없으면 아무 일도 하지 않고, 다른 훅은 보존한다). 훅 등록을 먼저
지운 뒤 스크립트를 `.bak.<ts>` 로 옮긴다.

```bash
jq '
  if .hooks then
    .hooks |= with_entries(
      .value |= map(
        if any(.hooks[]?; (.command // "") | test("(claude-activity|context-threshold-check)\\.sh"))
        then .hooks |= map(select((.command // "") | test("(claude-activity|context-threshold-check)\\.sh") | not))
             | select((.hooks | length) > 0)
        else . end
      )
      | select((.value | length) > 0)
    )
    | if .hooks == {} then del(.hooks) else . end
  else . end
' "$SETTINGS" > "${SETTINGS}.tmp" && mv "${SETTINGS}.tmp" "$SETTINGS"

for old in claude-activity.sh context-threshold-check.sh; do
  if [ -f "$CFG/scripts/$old" ]; then
    mv "$CFG/scripts/$old" "$CFG/scripts/${old}.bak.${TS}"
  fi
done
```

`CLAUDE_CONFIG_DIR` 로 설정 디렉토리를 여러 개 쓰면 **각각에 설치**한다. Codex 캐시
(`/tmp/codex-usage.<uid>.json`) 를 공유하므로 한쪽만 구버전이면 다른 쪽 표시도 틀어진다.

#### 설치 검증
- `jq '.statusLine' "$SETTINGS"` 출력 확인.
- `bash "$CFG/statusline-command.sh" <<< '{"session_id":"t","context_window":{"used_percentage":12},"model":{"display_name":"x"},"effort":{"level":"high"}}'`
  가 2~8줄 출력하는지 + context 줄의 effort 컬럼에 `high` 가 보이는지 + 계정 줄의
  Claude 이메일이 `$CFG/.claude.json` 의 계정과 같은지.

완료 후 사용자에게 "Claude Code 를 재시작하면 새 statusline 이 적용됩니다." 안내.

### 2. Sync — 원본 PC 의 최신 스크립트를 이 스킬에 반영

트리거: "Vic_Statusline 동기화", "statusline 스킬 최신화", "sync Vic_Statusline".

현재 PC 가 *원본 PC* (= `$CFG/statusline-command.sh` 가 최신) 라고 가정하고, 그
내용을 스킬의 `assets/` 로 복사해서 스냅샷을 갱신한다.

```bash
CFG="${CLAUDE_CONFIG_DIR:-$HOME/.claude}"
SKILL_DIR="$CFG/skills/Vic_Statusline"
cp "$CFG/statusline-command.sh"             "$SKILL_DIR/assets/statusline-command.sh"
cp "$CFG/scripts/codex-usage.sh"            "$SKILL_DIR/assets/codex-usage.sh"
chmod +x "$SKILL_DIR/assets/"*.sh
date -u +"%Y-%m-%dT%H:%M:%SZ" > "$SKILL_DIR/assets/.synced_at"
```

동기화 후 "git add / commit / push 해서 다른 PC 에 반영하세요" 안내.

### 3. Uninstall — 옵션

트리거: "Vic_Statusline 제거".

- `settings.json` 의 `.statusLine` 삭제.
- 구버전 훅과 스크립트가 남아 있으면 위 "구버전 정리" 를 실행.
- 쉘 스크립트 2 개 (statusline-command / codex-usage) 는 `.bak.<ts>` 로 남기고 원본은 삭제.

## 지금 작동 여부 체크

설치 후 문제가 있으면:

- `ls -la ~/.codex/logs_2.sqlite` 없으면 Codex 줄은 당연히 안 뜸.
- statusline 전체가 안 뜨면 Claude Code 재시작 필요.

## 범위 밖

- 이 스킬은 `statusLine` 만 건든다. `enabledPlugins`, `permissions`,
  `model`, `effortLevel` 등 나머지 `settings.json` 키는 일절 건드리지 않는다.
- Codex CLI 자체의 설치/설정(`~/.codex/auth.json`, `config.toml`) 은 별개. Codex
  가 없으면 해당 줄만 안 뜨고 나머지는 정상 동작.
