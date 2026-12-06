---
layout: post
date: 2026-10-07 15:16:46 +0900
title: '[Automaton] AI 에이전트의 슬롭(Slop)을 걷어내보자'
categories:
  - automaton
tags:
  - automaton
  - configurations
  - ai-agents
---

* Kramdown table of contents
{:toc .toc}

#### 참고 문서

- [쓰레기 코드 ☠️ 없애는 법 \| Nomad Coders](https://www.youtube.com/watch?v=3JCgiVYlLFo)


## 개요

슬롭(slop)이란 AI가 생성한 저품질의 글이나 이미지, 코드 등을 의미하는 말이다.

[니콜라스가 이걸 걷어내는 방법을 영상](https://www.youtube.com/watch?v=3JCgiVYlLFo)으로 올렸다. 따라해보자.


## Karpathy Skills

[Karpathy Skills](https://github.com/multica-ai/andrej-karpathy-skills)은 LLM이 멋대로 가정하고, 코드를 과하게 추상화하고, 요청과 무관한 곳까지 고치는 버릇을 4가지 원칙으로 막는 지침이다.

### 설치 방법: Claude Code

플러그인을 사용자 스코프로 설치한다:

```bash
# 마켓플레이스 등록: 마켓플레이스를 등록하고 스냅샷을 로컬로 내려받는 명령
claude plugin marketplace add multica-ai/andrej-karpathy-skills

# 플러그인 설치
claude plugin install --scope user andrej-karpathy-skills@karpathy-skills
```

⚠️ 이 플러그인은 훅 없이 `karpathy-guidelines` 스킬 하나만 담고 있어서, Claude가 필요하다고 판단할 때만 불러온다. 항상 적용하고 싶으면 아래처럼 `~/.claude/CLAUDE.md`에 덧붙인다:

```powershell
# PowerShell
irm https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/CLAUDE.md | Add-Content "$HOME\.claude\CLAUDE.md"

# Ubuntu
curl -fsSL https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/CLAUDE.md >> ~/.claude/CLAUDE.md
```

그리고 `CLAUDE.md` 열어서 기존 지침과 꼬이지 않게 정리하면 됨. 제목은 `## Karpathy Guidelines` 정도가 적당함.

### 설치 방법: 기타 에이전트

Cursor는 저장소의 규칙 파일 `.cursor/rules/karpathy-guidelines.mdc`를 프로젝트의 `.cursor/rules/`에 복사하거나, `skills/karpathy-guidelines/SKILL.md`를 `~/.cursor/skills/`에 넣어 개인 스킬로 쓴다. 

그 밖의 에이전트는 `CLAUDE.md` 내용을 각자의 지침 파일에 합친다. 아래는 Codex의 사용자 지침 파일 `~/.codex/AGENTS.md`에 넣는 예다.

```powershell
# PowerShell
irm https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/CLAUDE.md | Add-Content "$HOME\.codex\AGENTS.md"

# Ubuntu
curl -fsSL https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/CLAUDE.md >> ~/.codex/AGENTS.md
```


## Attention Span

[Attention Span](https://github.com/alexgreensh/attention-span)은 코딩 능력은 그대로 두고 답변을 결론부터, 짧게, 훑어보기 쉽게 바꾸는 출력 스타일(output style) 모음이다.

### 설치 방법: Claude Code

플러그인을 설치한 뒤 출력 스타일을 고른다.

```bash
# 마켓플레이스 등록
claude plugin marketplace add alexgreensh/attention-span

# 플러그인 설치
claude plugin install --scope user attention-span@attention-span
```

세 스타일 모두 `keep-coding-instructions: true`라서 Claude Code의 코딩 지침은 유지하고 답변 형식만 바꾼다.

⚠️ 플러그인을 설치만 하면 Claude Code 기본값인 `Default`가 그대로 유지된다. 세 스타일 모두 자동으로 적용하는 `force-for-plugin` 설정이 없어서 직접 골라야 한다.

방법은 두 가지인데, 하나는 채팅 세션에서 `/config`로 Output style을 선택하는 방법이다. 다만 이렇게 하면 해당 프로젝트만 설정된다.

🚨 만약 전역으로 적용하고 싶으면 `~/.claude/settings.json`에 `outputStyle` 필드를 추가한다. 값은 `<플러그인>:<스타일>` 형식이고 대소문자를 구분한다. 플러그인 이름인 `attention-span:`을 생략하거나 철자가 정확히 맞지 않으면 `Default`로 처리된다.

```json
{ 
  "outputStyle": "attention-span:Attention-kind"
}
```

- `Default`: 출력 스타일을 쓰지 않는 상태. Claude Code의 기본 지침만으로 답한다.
- `attention-span:Attention-kind`: ADHD(🤔) 친화적인 기본형. 쉬운 말로 결론부터 짧게 답하고, 꼭 필요한 부분만 자세히 푼다.
- `attention-span:Spartan`: 가장 건조한 형태. 결론부터 화살표 목록으로 답하고, 인사말이나 군더더기를 모두 뺀다.
- `attention-span:Rundown`: 브리핑 형태. TL;DR로 시작하고, 진행 상태는 체크박스로, 선택지는 이모지로 표시한다. 작업 현황 보고나 스탠드업에 맞춘 형태다.

### 설치 방법: 기타 에이전트

스타일 파일에서 Claude Code 전용 frontmatter를 잘라내고 본문만 각 에이전트의 지침 파일에 덧붙인다. 아래는 특정 출력 스타일을 Codex의 `~/.codex/AGENTS.md`에 넣는 예로, 표시 주석으로 감싸 두면 나중에 업데이트하거나 지우기 쉽다. Antigravity CLI는 `~/GEMINI.md`, Devin은 `~/.codeium/windsurf/memories/`에 넣는다.

```powershell
# PowerShell: Spartan 출력 스타일 설정하기
New-Item -ItemType Directory -Force "$HOME\.codex" | Out-Null
$s = irm https://raw.githubusercontent.com/alexgreensh/attention-span/main/output-styles/spartan.md
$body = $s -replace '(?s)^.*?<!-- body-start -->[^\n]*\n', ''
Add-Content "$HOME\.codex\AGENTS.md" "`n<!-- attention-span:start -->`n$body<!-- attention-span:end -->"

# Ubuntu: Spartan 출력 스타일 설정하기
mkdir -p ~/.codex
curl -sfL https://raw.githubusercontent.com/alexgreensh/attention-span/main/output-styles/spartan.md -o /tmp/attention-span.md \
  && { printf '\n<!-- attention-span:start -->\n'; sed '1,/<!-- body-start -->/d' /tmp/attention-span.md; printf '<!-- attention-span:end -->\n'; } >> ~/.codex/AGENTS.md
```


## Superpowers

[Superpowers](https://github.com/obra/superpowers)는 코딩 에이전트용 스킬 모음이자 개발 방법론이다. 바로 코드부터 짜지 않고 브레인스토밍, 설계 승인, 구현 계획, 서브에이전트 기반 구현, TDD, 코드 리뷰, 브랜치 마무리 순서로 진행하게 한다. 

🚨 스킬의 사이즈가 조금 큰 편이라서, 부담스러우면 아래의 Verification Before Completion만 설치하는 것도 좋음.

### 설치 방법: Claude Code

공식 마켓플레이스에 있으므로 등록 단계 없이 바로 설치한다.

```bash
claude plugin install --scope user superpowers@claude-plugins-official
```

스킬 15개와 SessionStart 훅으로 구성된다. 훅이 세션을 시작하거나 `/clear`, 컨텍스트 압축을 할 때마다 `using-superpowers` 스킬 본문을 컨텍스트에 주입한다. 이 본문이 작업 전에 맞는 스킬부터 찾아 쓰라고 지시하므로, 스킬을 따로 부르지 않아도 상황에 맞춰 불러온다. ⚠️ 그 대가로 켜 두기만 해도 매 세션 일정량의 토큰을 차지한다. 정확한 값은 `claude plugin details superpowers`의 `Always-on`에서 확인할 것.

### 설치 방법: 기타 에이전트

각 에이전트의 플러그인(확장) 설치 방식으로 설치한다.

```bash
# Codex: /plugins에서 superpowers 검색 후 Install Plugin

# Cursor: 에이전트 채팅에서
/add-plugin superpowers

# Gemini CLI
gemini extensions install https://github.com/obra/superpowers
```

그 밖의 에이전트는 [Superpowers 설치 안내](https://github.com/obra/superpowers#installation)를 참고한다.


## Verification Before Completion

[Verification Before Completion](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md)은 에이전트가 "다 됐다", "테스트 통과했다"고 말하기 전에 검증 명령을 직접 실행하고 결과를 확인하게 만드는 스킬. Superpowers 스킬 모음에 포함되어 있다.

### 설치 방법: Claude Code

`SKILL.md` 하나를 사용자 스킬 디렉터리에 받아 둔다.

```powershell
# PowerShell
New-Item -ItemType Directory -Force "$HOME\.claude\skills\verification-before-completion" | Out-Null
iwr https://raw.githubusercontent.com/obra/superpowers/main/skills/verification-before-completion/SKILL.md `
  -OutFile "$HOME\.claude\skills\verification-before-completion\SKILL.md"

# Ubuntu
mkdir -p ~/.claude/skills/verification-before-completion
curl -fsSL -o ~/.claude/skills/verification-before-completion/SKILL.md \
  https://raw.githubusercontent.com/obra/superpowers/main/skills/verification-before-completion/SKILL.md
```

### 설치 방법: 기타 에이전트

npm 패키지 [`skills`](https://github.com/vercel-labs/skills)를 `npx`로 실행해 이 스킬을 받는다. 아래는 Codex의 사용자 스코프에 설치하는 예로, 다른 에이전트는 `--agent` 값만 바꾼다.

```bash
npx skills add obra/superpowers --skill verification-before-completion --agent codex -g
```


## Anti Slop

프로젝트별로 설정하는 거라서 아래 글로 이동함:

[이 블로그 내부 링크 \| AI 에이전트 초기 설정 모음 (프로젝트 스코프)](/automaton/automaton-ai-에이전트-초기-설정-모음-프로젝트-스코프-ai-agents-project-scope-initial-setup/)


끗.
