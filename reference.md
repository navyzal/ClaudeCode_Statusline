# Vic_Statusline reference

`statusline-command.sh` 가 그리는 줄들과 그 의미. 디버깅·커스터마이즈 시 참조.

## 출력 라인 (최대 8줄)

| 순서 | 내용 | 색 | 데이터 출처 |
|---|---|---|---|
| 1 | `<user> \| <branch> [(wt: name)]` | 파랑·시안 | `whoami`, `git rev-parse --abbrev-ref HEAD` |
| 2 | `<dir>` | 노랑 | stdin `.workspace.current_dir` 또는 `.cwd` |
| 3 | `Claude: <email> \| Codex: <email>` | Claude 오렌지 / Codex 블루 | `$CLAUDE_CONFIG_DIR/.claude.json` (기본 `~/.claude.json`) `.oauthAccount.emailAddress`, `~/.codex/auth.json` `.tokens.id_token`(JWT) 의 `email` 클레임 |
| 4 | `[Context Window] <bar> <pct>% \| <model> \| <effort>` | 임계값 색 + 시안/마젠타 | stdin `.context_window`, `.model`, `.effort` |
| 5 | `*Claude Code ~5h <bar> <pct>% \| <remaining> \| (<reset>)` | Claude 오렌지 | stdin `.rate_limits.five_hour` |
| 6 | `*Claude Code ~7d <bar> <pct>% \| <remaining> \| (<reset>)` | Claude 오렌지 | stdin `.rate_limits.seven_day` |
| 7 | `Codex Review ~5h …` *또는* `Codex {OpenAI\|Azure} 💰 $cost (today)` | Codex 블루 | `$CLAUDE_CONFIG_DIR/scripts/codex-usage.sh` (기본 `~/.claude`) |
| 8 | `Codex Review ~7d …` (구독 모드 한정) | Codex 블루 | 동일 |

계정 줄(순서 3)은 로그인되어 있으면 항상 표시되며, 한쪽이 로그아웃 상태면 그 자리에 `-` 가
나온다. API-key 모드에서는 7/8 이 한 줄(`Codex {provider} 💰 $cost`) 로 합쳐진다.

## Codex 헬퍼

`codex-usage.sh` 는 `~/.codex/auth.json` 의 `auth_mode` 로 모드를 판정:

- `apikey`  → API-key 모드. 오늘(로컬 자정 기준) 의 `response.completed` 토큰을
  PRICING 표(공시 단가 또는 placeholder) 로 곱해 `$cost` 추정.
- 그 외     → 구독 모드. `~/.codex/logs_2.sqlite` 의 rate_limits 이벤트에서
  `~5h` / `~7d` 사용률·리셋 시각을 읽음.

60 초 캐시 (`/tmp/codex-usage-cache.<uid>.json`) — 매 statusline 호출마다
SQLite 를 두드리지 않게 함.

## 디자인 의도

- **컨텍스트 바**는 임계값 색(녹·황·적) 으로 칠해서 "곧 컨텍스트 한계" 를 즉시
  알아차리게 한다. 반면 Claude/Codex rate-limit 바는 *공급자 식별* 이 더 중요해
  브랜드 컬러로 고정 (오렌지=Claude, 블루=Codex).
- `wt: <name>` 워크트리 태그: 메인 체크아웃이 아닌 linked worktree 에서 작업할
  때 무심코 잘못된 작업 트리에 커밋하는 사고를 막기 위함.
