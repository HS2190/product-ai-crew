# 아이리스 카탈로그

> 아이리스 원본 Figma 라이브러리에서 Plugin API로 읽은 목록(2026-12-08). 원본이 바뀌면 다시 뽑는다.
> **속성** 칸은 원본 `componentPropertyDefinitions` 그대로(`TEXT` · `BOOLEAN` · `SWAP`은 인스턴스에서 바꾸는 내용 속성). **규격** 칸은 원본 컴포넌트 설명을 그대로 옮긴 것. 둘에 없는 값은 이 파일에 적지 않는다.

## 컴포넌트 48종

분류: 행동 5 · 콘텐츠 9 · 알림 6 · 로딩 2 · 이동 7 · 겹쳐 뜨는 것 5 · 고르기 · 입력 10 · 보조 4(문서 템플릿 포함)

### 행동 · 5

| 컴포넌트 | 속성 | 규격 |
|---|---|---|
| Button | Variant = Solid/Outlined · Color = Primary/Assistive · Size = L/M/S · State = Default/Pressed/Disabled/Hover/Focused · Label `TEXT` · Show leading icon `BOOLEAN` · Leading icon `SWAP` · Show trailing icon `BOOLEAN` · Trailing icon `SWAP` | Hover: Solid Primary = primary/strong, Solid Assistive = fill/strong, Outlined = fill/normal. Focused: line/primary/strong 2px 외곽 링. 높이 고정 · 너비 자유 |
| Text button | Color = Primary/Assistive · Size = L/M/S · State = Default/Pressed/Disabled/Hover/Focused · Label `TEXT` | 컨테이너 없이 텍스트만으로 행동을 제시(v1 Ghost 버튼의 대체). Primary = label/primary Bold, Assistive = label/neutral Medium. Pressed = fill/normal 배경 |
| Chip | Variant = Solid/Outlined · Size = M/S · State = Default/Selected/Disabled/Hover · Label `TEXT` | 높이 고정 · 너비 자유. Selected: Solid = primary/normal, Outlined = fill/primary + line/primary/strong |
| Icon button | Variant = Solid/Outlined/Ghost · Size = L/M/S · State = Default/Disabled/Hover/Focused · Icon `SWAP` | Size L 48 · M 40 · S 32. 터치 타깃은 platform touch-target/min 이상 |
| Action area | Platform = Mobile/Web · Buttons = 1/2 | 화면 하단 고정 액션 영역. Mobile = 버튼 L FILL + 상단 라인 + safe-area 패딩 / Web = 우측 정렬 M. 주요 액션은 항상 오른쪽 |

### 콘텐츠 · 9

| 컴포넌트 | 속성 | 규격 |
|---|---|---|
| Section header | Size = L/M · Trailing = None/Text button · Title `TEXT` · Description `TEXT` · Action `TEXT` | Title(heading-1/headline-1) + Description(body-2, label/alternative) + 우측 Text button(선택) |
| Content badge | Tone = Positive/Cautionary/Negative/Neutral/Info · Style = Solid/Subtle · Label `TEXT` | 읽기 전용. Solid = status/* 배경, Subtle = background/status/* + status/* 글자 |
| Avatar | Size = XL/L/M/S · Type = Image/Initial · Initial `TEXT` | XL 64 · L 48 · M 40 · S 32. Initial = fill/primary + label/primary. 이미지는 인스턴스에서 채움 |
| List cell | Leading = None/Avatar · Trailing = None/Chevron/Switch · State = Default/Hover/Pressed · Title `TEXT` · Caption `TEXT` | Hover = fill/alternative, Pressed = fill/normal. 좌우 패딩 = platform page/margin |
| Card | Platform = Desktop/Mobile · State = Default/Hover · Title `TEXT` · Caption `TEXT` · Meta `TEXT` | Hover(Web) = Normal/small 그림자 + line/primary/normal |
| Accordion | State = Collapsed/Expanded · Title `TEXT` · Body `TEXT` | 헤더 상하 16 + chevron 회전. 하단 line/solid/neutral |
| Avatar group | Count = 3/5 · More `TEXT` | S 아바타 −8 겹침 + 2px 배경색 테두리, 3개 초과는 +N |
| Thumbnail | Ratio = 1:1/16:9/4:3 · Badge = None/Has | radius/md, 좌상단 Content badge 슬롯. 이미지는 인스턴스 fill로 |
| Table | Density = Default/Compact | 웹 데이터 테이블. 헤더 background/normal/alternative + label-2, 행 상하 12(Default)/8(Compact), 셀 좌우 16, 행 구분 line/solid/neutral. 모바일은 List cell로 대체 |

### 알림 · 6

| 컴포넌트 | 속성 | 규격 |
|---|---|---|
| Section message | Tone = Neutral/Positive/Cautionary/Negative/Info · Kicker `TEXT` · Title `TEXT` · Body `TEXT` | 본문 메시지 패널. background/status/* + line/status/* + 키커 status/* |
| Toast | Tone = Neutral/Positive/Negative/Info/Cautionary · Message `TEXT` | 짧은 결과 알림(2~3초). Neutral = inverse, 나머지 = status/* |
| Alert | Tone = Info/Positive/Cautionary/Negative/Neutral · Title `TEXT` · Body `TEXT` | 인라인 알림. 배경 background/status/*, 선 line/status/*, 아이콘 status/*. 닫기 가능 |
| Snackbar | Action = None/Has · Message `TEXT` · Action label `TEXT` | 액션이 있는 하단 알림(5초). Toast와 달리 실행 취소 등 텍스트 액션 포함. inverse 토큰 + Normal/large 그림자 |
| Fallback view | Type = Empty/Error · Title `TEXT` · Body `TEXT` | 빈 상태 · 오류 상태 화면. 일러스트 자리 64 + Title(headline-1) + Body + 액션 1개. Empty = 주요 액션, Error = 다시 시도 |
| Push badge | Type = Dot/Count · Count `TEXT` | Dot 8px / Count 18px(99+). status/negative. 아이콘 우상단 −2,−2 |

### 로딩 · 2

| 컴포넌트 | 속성 | 규격 |
|---|---|---|
| Skeleton | Shape = Text/Rect/Circle | 콘텐츠 로딩 자리표시. fill/normal, 실제 콘텐츠 크기 · 라디우스를 따름. 1.2s 쉬머(코드) |
| Loading | (없음) | 스피너 32px. track = fill/strong, arc = primary/normal, 1s 회전 |

### 이동 · 7

| 컴포넌트 | 속성 | 규격 |
|---|---|---|
| Top navigation | Platform = Web/iOS/Android · Title `TEXT` | 높이 = platform nav/top-height, 좌우 마진 = page/margin. Web: 로고 + 타이틀 · 메뉴 · 트레일링 / iOS: 중앙 타이틀 / Android: 좌측 타이틀 |
| Bottom navigation | Platform = iOS/Android · Selected = 1/2 | 하단 탭바 4개. iOS 49 + safe-area 34 = 83 / Android 80 + 인디케이터(fill/primary). 선택 = label/primary. 웹은 사용하지 않음(Top navigation 메뉴) |
| Tab | State = Selected/Default/Hover/Focused · Label `TEXT` | 언더라인 탭. Selected = label/normal + primary/normal 2px 인디케이터. 가로 나열 간격 space/16, 스크롤 가능 |
| Progress indicator | Type = Linear/Circular · Value = 30/70 | 진행률(결정형). Linear 6px / Circular 40px 스트로크 4. track fill/strong, fill primary/normal. 불확정 대기는 Loading |
| Progress tracker | Current = 1/2/3 | 다단계 플로우 위치. 완료 = primary + check, 현재 = primary + 번호, 예정 = 아웃라인. 3단계 기본, 코드에서 N단계 |
| Pagination | Current = 1/3 | 웹 목록 페이지 이동. 36px 셀, 현재 = primary/normal. 첫/끝 페이지에서 화살표 disable. 모바일은 Pagination dots 또는 무한 스크롤 |
| Pagination dots | Count = 3/5 · Current = 1/2 | 캐러셀 · 온보딩 위치. 현재 = 16×6 primary, 나머지 6×6 interaction/inactive |

### 겹쳐 뜨는 것 · 5

| 컴포넌트 | 속성 | 규격 |
|---|---|---|
| Tooltip | Placement = Top/Bottom · Label `TEXT` | 콜아웃 핀 · 짧은 보조 설명. inverse/background + inverse/label |
| Bottom sheet | Platform = iOS/Android · Title `TEXT` · Body `TEXT` | 상단 라디우스 = platform radius/sheet, 하단 패딩 = safe-area/bottom. 액션은 Button L 2개 FILL |
| Popup | Title `TEXT` · Body `TEXT` | 확인 다이얼로그. background/elevated + Spread/medium 그림자 + radius/xl. 액션 2개(보조 Outlined · 주요 Solid) |
| Popover | Placement = Top/Bottom · Title `TEXT` · Body `TEXT` | 요소에 붙는 리치 설명 · 온보딩 팁. Tooltip과 달리 제목 · 본문 · 액션 포함, 라이트 배경 |
| Menu | State = Default/Item hover · Item 1 `TEXT` · Item 2 `TEXT` · Item 3 `TEXT` | 컨텍스트 메뉴. Item hover = fill/normal. 파괴적 항목 마지막 + status/negative |

### 고르기 · 입력 · 10

| 컴포넌트 | 속성 | 규격 |
|---|---|---|
| Text field | State = Default/Focused/Filled/Error/Disabled · Label `TEXT` · Value `TEXT` · Helper `TEXT` | 단일 행 입력. 높이 = platform input/height. Focused = line/primary/strong 2px, Error = status/negative |
| Text area | State = Default/Focused/Filled/Disabled · Label `TEXT` · Value `TEXT` · Counter `TEXT` | 여러 줄 입력. 최소 높이 120, 세로 리사이즈 허용. 우하단 글자 수 카운터 |
| Search field | State = Default/Focused/Filled/Disabled · Placeholder `TEXT` | radius/full, 기본 fill/alternative 무테, Focused = 흰 배경 + line/primary/strong 2px. Filled에 clear 버튼 |
| Select | State = Default/Open/Filled/Error/Disabled · Label `TEXT` · Value `TEXT` · Helper `TEXT` | 드롭다운 선택. 트리거는 Text field와 같은 필드 규격(높이 platform input/height) + chevron. Open 상태에 메뉴(elevated + Normal/medium) 포함 |
| Switch | Value = On/Off · State = Enabled/Disabled | 토글. On = primary/normal, Off = interaction/inactive, Disabled = interaction/disable. 52×32, 노브 28 |
| Checkbox | Value = Checked/Unchecked/Indeterminate · State = Enabled/Disabled · Label `TEXT` | 20px. Checked/Indeterminate = primary/normal, Unchecked = line/normal/normal 1.5px, Disabled = interaction/disable. 터치 타깃은 인스턴스 래퍼에서 platform touch-target/min 확보 |
| Radio | Value = Selected/Unselected · State = Enabled/Disabled · Label `TEXT` | 20px. Selected = primary/normal + white dot 8. 그룹은 세로 space/8 간격 |
| Segmented control | Count = 2/3 · Selected = 1/2/3 · Label 1 · 2 · 3 `TEXT` | 2~3개 상호 배타 보기 전환. 트랙 fill/normal + 선택 세그먼트 elevated 흰 배경 + xsmall 그림자 |
| Slider | Value = 30/70 · State = Default/Disabled | 단일 값 슬라이더. 트랙 4px fill/strong, 채움 primary/normal, 노브 24 흰색 + primary 2px 보더. 터치 타깃 ≥ touch-target/min |
| Filter button | State = Default/Active · Count = None/Has · Label `TEXT` · Count label `TEXT` | 필터 시트 · 메뉴를 여는 트리거. Active = fill/primary + line/primary/strong, 적용 개수 뱃지. 리스트 상단 가로 스크롤 그룹 |

### 보조 · 4

| 컴포넌트 | 속성 | 규격 |
|---|---|---|
| Divider | Orientation = Horizontal/Vertical · Weight = Normal/Strong | 1px. Normal = line/solid/neutral, Strong = line/solid/normal. 가로는 FILL, 세로는 부모 높이 FILL |
| Scrim | Tone = Dimmer/Light | 화면 전체 FILL. Dimmer = material/dimmer(Popup · Bottom sheet 뒤), Light = background/transparent/alternative(블러 헤더용) |
| Grid | Breakpoint = xs/sm/md/lg/xl | 아래 「브레이크포인트」 값과 1:1. xs 2열(마진 page/margin) · sm 3열 · md 6열 · lg/xl 12열(컨테이너 1100/1440) · 거터 grid/gutter |
| ComponentDoc | (문서 템플릿 속성) | 컴포넌트 문서 칸. 화면에 쓰지 않는다 |

## 아이콘 72종 (`Icon/이름`, variant = line/fill)

search · close · chevron-down · chevron-up · chevron-left · chevron-right · arrow-left · arrow-right · plus · minus · check · menu · more-horizontal · more-vertical · home · bell · user · settings · heart · star · bookmark · share · edit · trash · calendar · filter · info · warning · external-link · eye · eye-off · check-circle · x-circle · camera · image · file · folder · download · upload · link · copy · phone · mail · chat · send · lock · unlock · shield · card · cart · bag · map-pin · globe · clock · play · pause · mic · volume · wifi · sun · moon · cloud · thumbs-up · flag · tag · gift · lightning · refresh · sign-out · qr-code · sliders · sort

## 토큰

### 색 · `iris/semantic` (Light · Dark, 73)

| 묶음 | 이름 |
|---|---|
| label | normal · neutral · alternative · primary · disable · strong · assistive |
| background | normal/normal · normal/alternative · elevated/normal · elevated/alternative · transparent/normal · transparent/alternative · status/positive · status/cautionary · status/negative · status/info · status/neutral |
| fill | normal · primary · strong · alternative |
| line | normal/normal · normal/neutral · normal/alternative · solid/normal · solid/neutral · solid/alternative · primary/normal · primary/strong · status/positive · status/cautionary · status/negative · status/info · status/neutral · strong |
| primary | normal · strong · heavy |
| status | positive · cautionary · negative · info · neutral |
| interaction | disable · inactive · hover · pressed · focus-ring |
| inverse | background · label · primary |
| static | white · black |
| material | dimmer |
| accent | blue · green · orange · red · teal · violet 각각 foreground · background · subtle |

- Light · Dark 실제 값은 [tokens-semantic.md](tokens-semantic.md) (예: material/dimmer = Light #171719 52% · Dark #171719 74%)
- `iris/atomic`(Value, 127)은 semantic이 가리키는 원색 단계. 화면에 직접 연결하지 않는다

### 플랫폼 · `iris/platform` (Web · iOS · Android)

| 토큰 | Web | iOS | Android |
|---|---|---|---|
| touch-target/min | 40 | 44 | 48 |
| nav/top-height | 64 | 44 | 56 |
| nav/bottom-height | 0 | 49 | 80 |
| safe-area/top | 0 | 59 | 24 |
| safe-area/bottom | 0 | 34 | 0 |
| artboard/width | 1440 | 375 | 360 |
| artboard/height | 900 | 812 | 800 |
| font/base-size | 16 | 17 | 16 |
| radius/sheet | 16 | 20 | 28 |
| input/height | 48 | 48 | 56 |
| page/margin | 24 | 20 | 16 |

### 간격 · 모서리 · 브레이크포인트

| 컬렉션 | 이름 = 값 |
|---|---|
| `iris/space` | space/0 · 2 · 4 · 6 · 8 · 10 · 12 · 14 · 16 · 20 · 24 · 32 · 40 · 48 · 56 · 64 · 72 · 80 · 96 · 120 (이름의 숫자 = 값) |
| `iris/radius` | none 0 · xs 8 · sm 10 · md 12 · lg 16 · xl 20 · full 999 |
| `iris/breakpoint` | xs 0 · sm 768 · md 992 · lg 1200 · xl 1600 · artboard/web 1440 · artboard/mobile 375 · container/max-lg 1100 · container/max-xl 1440 · grid/gutter 20 |
| `iris/opacity` | 5 · 8 · 12 · 16 · 22 · 28 · 43 · 52 · 61 · 74 · 88 |
| `iris/type` | 아래 「글자 토큰」 |

### 글자 토큰 · `iris/type` (34)

| 단계 | size | line-height | 단계 | size | line-height |
|---|---|---|---|---|---|
| display-1 | 56 | 72 | headline-1 | 18 | 26 |
| display-2 | 40 | 52 | headline-2 | 17 | 24 |
| display-3 | 36 | 48 | body-1 | 16 | 24 |
| title-1 | 32 | 44 | body-2 | 15 | 22 |
| title-2 | 28 | 38 | label-1 | 14 | 20 |
| title-3 | 24 | 32 | label-2 | 13 | 18 |
| heading-1 | 22 | 30 | caption-1 | 12 | 16 |
| heading-2 | 20 | 28 | caption-2 | 11 | 14 |

토큰 이름은 `size/[단계]` · `line-height/[단계]`. 그 밖에 `stroke/hairline` = 1 · `stroke/bar` = 6.

### 글자 스타일 16 (`Iris/…`, 원본 글꼴 Noto Sans KR)

| 스타일 | 굵기 · 크기 | 스타일 | 굵기 · 크기 |
|---|---|---|---|
| Display/1 | Bold 56 | Heading/2 | Bold 20 |
| Display/2 | Bold 40 | Headline/1 | Medium 18 |
| Display/3 | Bold 36 | Headline/2 | Medium 17 |
| Title/1 | Bold 32 | Body/1 | Regular 16 |
| Title/2 | Bold 28 | Body/2 | Regular 15 |
| Title/3 | Bold 24 | Label/1 | Medium 14 |
| Heading/1 | Bold 22 | Label/2 | Medium 13 |
| | | Caption/1 · 2 | Regular 12 · 11 |

### 그림자 7 (`Iris/Elevation/…`)

Normal/xsmall · small · medium · large · xlarge · Spread/small · medium

## 코드로 옮길 때 (CSS 변수 이름)

- 새 프로젝트 기본 규칙(운영 결정, 2026-12-08): `--iris-` + 토큰 경로에서 `/`를 `-`로. 예: `label/normal` → `--iris-label-normal`, `background/status/positive` → `--iris-background-status-positive`, `space/16` → `--iris-space-16`
- 이전 프로젝트처럼 줄인 이름(`--bg-alt` 등)을 이미 쓰고 있으면 바꾸지 않고, 프로젝트 코드에 대응표(Figma 토큰 경로 ↔ CSS 변수)를 둔다
- 모드(Light · Dark · 프로젝트 추가 모드)는 선택자로 나눈다
