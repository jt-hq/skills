# JT·Laka 공용 스킬

Orca 탭 하나에서 Claude와 Codex를 함께 쓰기 위한 도구입니다.

| 경로 | 용도 |
| --- | --- |
| `bin/pair` | Claude(개발자)와 Codex(PM)를 같은 탭의 두 창에서 실행 |
| `skills/pm-consult` | 개발자와 PM의 역할, 착수·설계 변경·PR 전 협의 기준 |
| `skills/session-title` | 같은 탭에 연결된 두 대화의 이름 변경 |

## 설치

Git, Python 3, Orca, Claude Code, Codex CLI를 준비하고 Claude와 Codex에 로그인하세요. 터미널에서 `pair`를 실행하려면 `~/.local/bin`이 `PATH`에 있어야 합니다.

처음 설치할 때는 아래 두 블록을 순서대로 실행하세요. 첫 번째 명령에 성공하면 두 번째 블록으로 넘어가세요. 이미 이 저장소를 `~/.jt-skills`에 받아 두었다면 두 번째 블록부터 실행하세요.

```sh
git clone https://github.com/jt-hq/skills.git ~/.jt-skills
```

`~/.agents/skills`나 `~/.claude/skills`가 다른 저장소를 가리키는 링크라면, 아래 명령은 그 저장소 안에 새 링크를 만듭니다. 설치 위치를 먼저 확인하세요.

```sh
mkdir -p ~/.agents/skills ~/.claude/skills ~/.local/bin
for target in ~/.agents/skills/pm-consult ~/.agents/skills/session-title \
              ~/.claude/skills/pm-consult ~/.claude/skills/session-title ~/.local/bin/pair; do
  case $target in */pair) source=~/.jt-skills/bin/pair ;; *) source=~/.jt-skills/skills/${target##*/} ;; esac
  if [ -e "$target" ] || [ -L "$target" ]; then
    [ "$target" -ef "$source" ] || echo "건너뜀(이미 있음): $target"
  else
    ln -s "$source" "$target"
  fi
done
```

이미 같은 파일에 연결된 경로는 그대로 둡니다. `건너뜀`이 표시되면 그 경로에 다른 파일이나 링크가 있다는 뜻입니다. 기존 설정을 유지해도 됩니다. 공용 버전으로 바꾸려면 해당 파일이나 링크를 백업 위치로 옮긴 뒤 두 번째 블록을 다시 실행하세요.

## 사용

`pair`는 Claude를 `--dangerously-skip-permissions`로, Codex를 `--dangerously-bypass-approvals-and-sandbox`로 실행합니다. 두 에이전트 모두 사용자 승인 없이 명령을 실행하고 파일을 수정할 수 있습니다. Codex는 샌드박스도 사용하지 않으므로 신뢰하는 저장소에서만 실행하세요.

Orca 터미널에서 작업할 저장소의 `main` 브랜치를 열고 `pair`를 실행하세요.

- `pair --name "<제목>"`으로 시작하면 두 대화와 Orca 탭에 같은 이름을 붙입니다.
- 이미 작업 중이라면 `pair --title "<제목>"`으로 두 대화의 이름을 바꿀 수 있습니다.

## 업데이트

```sh
git -C ~/.jt-skills pull --ff-only
```

설치할 때 만든 링크가 업데이트된 파일을 가리킵니다. 이미 열려 있는 Claude와 Codex 대화에서는 바뀐 스킬을 다시 읽으라고 알려 주세요.
