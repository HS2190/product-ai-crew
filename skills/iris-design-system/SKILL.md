---
name: iris-design-system
description: 아이리스(Iris) 디자인 시스템 — 컴포넌트 49종 · 아이콘 72종 · 토큰(색 · 간격 · 모서리 · 글자 · 그림자 · 플랫폼) 카탈로그와 "같은 일을 하는 부품 중 무엇을 쓰나" 선택 가이드. session.md(또는 personal conventions)의 design_system 값이 iris-design-system일 때 디자이너 단계가 적용한다. 크루 밖에서는 사용자가 "아이리스로 그려줘"라고 할 때 사용.
---

# iris-design-system — 아이리스 디자인 시스템

사용자가 직접 만든 디자인 시스템. 색 · 글자 · 이름 체계는 아이리스 자체 규칙이고(2026-12-24 재설계), 컴포넌트 속성은 Style × Tone × Size × State 네 축으로 맞춘다. 글꼴은 Pretendard.

## 언제 적용되나 (오케스트레이터 「작업 시작 절차 5」 · 「5a」 그대로)

1. 프로젝트 `session.md`에 `design_system:` 값이 적혀 있으면 그 값을 쓴다. `none`이 적혀 있으면 회사 기본값이 있어도 5a에서 추천하고 사용자가 고른다
2. `session.md`에 값이 없으면 회사 conventions 「고정 디자인 시스템」을 본다. 그 프로젝트의 예외가 적혀 있으면 예외, 없으면 기본값. `company: personal`의 기본값은 `design_system: iris-design-system`
3. 그래도 없으면 `none` → 5a에서 추천하고 사용자가 고를 때까지 멈춘다
4. 이렇게 정해진 값이 `iris-design-system`일 때만 이 스킬을 `design_skill`로 디자이너에게 넘긴다. 사용자가 5a에서 아이리스를 고르면 그 값을 `session.md`의 `design_system:`에 적는다

## 파일

| 파일 | 내용 | 언제 읽나 |
|---|---|---|
| [catalog.md](catalog.md) | 컴포넌트 속성 · 규격, 아이콘, 토큰 값, CSS 변수 이름 | 그리기 전 매번 (어떤 부품 · 토큰이 있는지) |
| [tokens-semantic.md](tokens-semantic.md) | 색 토큰 77개의 Light · Dark 실제 값 | 색 값 · 대비를 확인할 때 |
| [selection-guide.md](selection-guide.md) | 같은 일을 하는 부품 중 무엇을 쓰나, 토큰 쓰는 법, 새 요소가 필요할 때 | 부품을 고를 때 · 검수할 때 |

## 쓰는 순서

1. `catalog.md`에서 필요한 부품을 찾는다. 있으면 그대로 쓴다
2. 같은 일을 하는 부품이 여럿이면 `selection-guide.md`로 고른다
3. 색 · 간격 · 모서리 · 글자 · 그림자는 모두 토큰으로 연결한다(Hex · px 하드코딩 금지). 화면 프레임에 플랫폼 모드(Web · iOS · Android)를 지정한다
4. 원본 컴포넌트에 그대로 매핑되지 않는 요소는 모두 `selection-guide.md` 「카탈로그에 없는 것이 필요할 때」 순서로 처리하고, 처리 결과(프로젝트 변형 · 프로젝트 조합 · 한 번만 쓰는 요소)를 `design_spec`의 「신규 컴포넌트 후보 · 프로젝트 확장」 표에 적는다
5. 접근성은 디자이너 · 리뷰어 기준(`agents/designer/CLAUDE.md`, `agents/reviewer/CLAUDE.md` 「디자이너 검수」의 접근성 항목)을 그대로 따른다. 아이리스에서 특히 볼 것은 `selection-guide.md` 「접근성」

## Figma에서

- 원본 라이브러리 위치(파일 · 페이지)는 공개 레포에 적지 않는다. 사용자에게 묻거나 사용자의 개인 설정에서 확인한다
- 원본은 **읽기만** 한다. 넓힌 변형 · 새 모드 · 글꼴 변경은 프로젝트 파일에서만 한다
- 원본 라이브러리의 컴포넌트 · 변수를 import해 쓴다. import가 안 되면 비슷한 모양을 직접 그리지 말고 오케스트레이터 5b 규칙대로 알린다
- 프로젝트 파일로 복사해 쓰는 경우 외부 연결이 남지 않게 그 파일의 컴포넌트 · 변수로 다시 연결한다

## 모드

- 색 `iris/semantic`: 원본은 Light · Dark. 프로젝트에서 톤을 바꿀 때는 그 파일에 모드를 추가한다(예: 주색을 무채색으로 바꾼 모드)
- 플랫폼 `iris/platform`: Web · iOS · Android. 높이 · 마진 · 안전 영역 · 누름 영역 값은 `catalog.md` 표
- 원본 글꼴은 Pretendard(글자 스타일 `Iris/…` 15개). 바꿀 때는 프로젝트 파일의 글자 스타일만 바꾼다

## 이 스킬 밖

- 회사 · 프로젝트와 상관없는 디자인 원칙: `workspace/_memory/designer-profile.md` 「디자인 원칙」
- 개인 작업 기본값: `workspace/_memory/companies/personal/conventions.md`
