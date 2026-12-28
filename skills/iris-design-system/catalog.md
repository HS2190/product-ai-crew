# 아이리스 카탈로그

> 아이리스 원본 Figma 라이브러리에서 Plugin API로 읽은 목록(2026-12-24, 아이리스 자체 색 · 글자 · 이름 체계). 원본이 바뀌면 다시 뽑는다.
> **속성** 칸은 원본 `componentPropertyDefinitions` 그대로(`TEXT` · `BOOLEAN` · `SWAP`은 인스턴스에서 바꾸는 내용 속성). **규격** 칸은 원본 컴포넌트 설명을 옮긴 것. 둘에 없는 값은 이 파일에 적지 않는다.

## 속성 이름 규칙

같은 뜻의 속성은 모든 컴포넌트에서 같은 이름 · 같은 값을 쓴다.

| 축 | 값 |
|---|---|
| Style (모양) | Filled · Outline · Ghost · Soft |
| Tone (의미) | 행동: Brand · Neutral · Danger / 알림 · 배지: Neutral · Info · Success · Warning · Danger |
| Size | L · M · S (Avatar는 XL까지) |
| State | Default · Hover · Pressed · Focused · Disabled (컴포넌트에 따라 Selected · Open · Filled · Error 등) |

## 컴포넌트 49종

분류: 행동 5 · 콘텐츠 9 · 알림 6 · 로딩 2 · 이동 7 · 겹쳐 뜨는 것 6 · 고르기 · 입력 10 · 보조 4(문서 템플릿 포함)

### 행동 · 5

| 컴포넌트 | 속성 | 규격 |
|---|---|---|
| Button | Style = Filled/Outline · Tone = Brand/Neutral/Danger · Size = L/M/S · State = Default/Hover/Pressed/Focused/Disabled/Loading · Label `TEXT` · Show leading icon `BOOLEAN` · Leading icon `SWAP` · Show trailing icon `BOOLEAN` · Trailing icon `SWAP` | Hover: Filled Brand = brand/dark, Filled Neutral = fill/strong, Outline = fill/default. Focused: 포커스 링. Loading: 글자 자리 유지 + 가운데 스피너(L 20 · M 16 · S 16, 글자색), 누를 수 없음. 높이 고정 · 너비 자유 |
| Text button | Tone = Brand/Neutral · Size = L/M/S · State = Default/Pressed/Disabled/Hover/Focused · Label `TEXT` | 컨테이너 없이 텍스트만으로 행동을 제시. Brand = text/brand Bold, Neutral = text/secondary Medium. Pressed = fill/default 배경 |
| Chip | Style = Filled/Outline · Size = M/S · State = Default/Hover/Pressed/Focused/Selected/Disabled · Label `TEXT` | 높이 고정 · 너비 자유. Hover = state/hover, Pressed = state/pressed, Focused = 포커스 링. Selected: Filled = brand/default, Outline = fill/brand + border/brand-dark |
| Icon button | Style = Filled/Outline/Ghost · Size = L/M/S · State = Default/Hover/Pressed/Focused/Disabled · Icon `SWAP` | Size L 48 · M 40 · S 32. Filled 아이콘 = text/on-color, Disabled 아이콘 = text/disabled. Hover = Filled brand/dark · 그 외 state/hover, Pressed = Filled brand/darker · 그 외 state/pressed. 터치 타깃은 platform touch-target/min 이상 |
| Button bar | Platform = Mobile/Web · Buttons = 1/2 | 화면 하단 고정 액션 영역. Mobile = 버튼 L FILL + 상단 라인 + safe-area 패딩 / Web = 우측 정렬 M. 주요 액션은 항상 오른쪽 |

### 콘텐츠 · 9

| 컴포넌트 | 속성 | 규격 |
|---|---|---|
| Section header | Size = L/M · Trailing = None/Text button · Show description `BOOLEAN` · Title `TEXT` · Description `TEXT` · Action `TEXT` | Title(title/xs · body/l) + Description(body/s, text/tertiary) + 우측 Text button(선택) |
| Badge | Tone = Neutral/Info/Success/Warning/Danger · Style = Filled/Soft · Label `TEXT` | 읽기 전용. Filled = feedback/*/solid 바탕 + text/on-color 글자, Soft = feedback/*/surface 바탕 + feedback/*/text 글자 |
| Avatar | Size = XL/L/M/S · Type = Image/Initial · Initial `TEXT` | XL 64 · L 48 · M 40 · S 32. Initial = fill/brand + text/brand. 이미지는 인스턴스에서 채움 |
| List item | Leading = None/Avatar/Icon · Trailing = None/Chevron/Switch/Checkbox · State = Default/Hover/Pressed/Disabled · Title `TEXT` · Caption `TEXT` · Leading icon `SWAP` | Hover = fill/subtle, Pressed = fill/default, Disabled = 글자 · 아이콘 text/disabled(Avatar 48%, 스위치 · 체크박스는 Disabled 변형). Icon = 40 칸 fill/default 바탕 + icon/20 text/secondary, Checkbox = 라벨 없는 상자. Trailing은 Chevron 이동 · Switch 설정 · Checkbox 여러 개 고르기 · None 정보. 좌우 패딩 = platform page/margin |
| Card | Platform = Desktop/Mobile · State = Default/Hover · Title `TEXT` · Caption `TEXT` · Meta `TEXT` | Hover(Web) = elevation/2 그림자 + border/brand |
| Accordion | State = Collapsed/Expanded · Title `TEXT` · Body `TEXT` | 헤더 상하 16 + chevron 회전. 하단 border/strong |
| Avatar group | Count = 3/5 · More `TEXT` | S 아바타 −8 겹침 + 2px 배경색 테두리, 3개 초과는 +N |
| Thumbnail | Ratio = 1:1/16:9/4:3 · Badge = None/Has | radius/md, 좌상단 Badge 슬롯. 이미지는 인스턴스 fill로 |
| Table | Density = Default/Compact | 웹 데이터 테이블. 헤더 surface/subtle + detail, 행 상하 12(Default)/8(Compact), 셀 좌우 16, 행 구분 border/strong. 모바일은 List item으로 대체 |

### 알림 · 6

| 컴포넌트 | 속성 | 규격 |
|---|---|---|
| Inline message | Tone = Neutral/Info/Success/Warning/Danger · Overline `TEXT` · Title `TEXT` · Body `TEXT` | 본문 메시지 패널. feedback/*/surface + feedback/*/border, 아이콘 feedback/*/default, Overline 글자 feedback/*/text |
| Toast | Tone = Neutral/Info/Success/Danger/Warning · Message `TEXT` | 짧은 결과 알림(2~3초). 아이콘 없음. Neutral = inverse/surface + inverse/text, 나머지 = feedback/*/solid 바탕 + text/on-color 글자. 그림자 elevation/3 |
| Alert | Actions = 1/2 · Title `TEXT` · Body `TEXT` | 확인 대화상자. 너비 320 · 여백 20 · radius 16, surface/raised + elevation/4. 제목 title/xs text/default, 본문 body/s text/secondary. 버튼 1개(확인) 또는 2개(취소 + 주요). 페이지 안에 머무는 안내는 Inline message |
| Snackbar | Action = None/Has · Message `TEXT` · Action label `TEXT` | 액션이 있는 하단 알림(5초). Toast와 달리 실행 취소 등 텍스트 액션 포함. inverse 토큰 + elevation/4 |
| Empty state | Type = Empty/Error · Title `TEXT` · Body `TEXT` | 빈 상태 · 오류 상태 화면. 일러스트 자리 64 + Title(body/l) + Body + 액션 1개. Empty = 주요 액션, Error = 다시 시도 |
| Notification badge | Type = Dot/Count · Count `TEXT` | Dot 8px / Count 18px(99+). feedback/danger/solid 바탕 + text/on-color 숫자. 아이콘 우상단 −2,−2 |

### 로딩 · 2

| 컴포넌트 | 속성 | 규격 |
|---|---|---|
| Skeleton | Shape = Text/Rect/Circle | 콘텐츠 로딩 자리표시. fill/default, 실제 콘텐츠 크기 · 라디우스를 따름. 1.2s 쉬머(코드) |
| Loading | (없음) | 스피너 32px, 두께 3 고리. track = fill/strong, arc = brand/default, 1s 회전 |

### 이동 · 7

| 컴포넌트 | 속성 | 규격 |
|---|---|---|
| Top bar | Platform = Web/iOS/Android · Show leading `BOOLEAN` · Show trailing `BOOLEAN` · Title `TEXT` | 높이 = platform nav/top-height, 좌우 마진 = page/margin. Web: 로고 + 타이틀 · 메뉴 · 트레일링 / iOS: 중앙 타이틀 / Android: 좌측 타이틀 |
| Bottom bar | Platform = iOS/Android · Selected = 1/2 | 하단 탭바 4개. iOS 49 + safe-area 34 = 83 / Android 80 + 인디케이터(fill/brand). 선택 = text/brand. 웹은 사용하지 않음(Top bar 메뉴) |
| Tab | State = Default/Hover/Pressed/Focused/Selected/Disabled · Label `TEXT` | 언더라인 탭. Selected = text/default + brand/default 2px 인디케이터. Hover = state/hover, Pressed = state/pressed, Focused = 포커스 링, Disabled = text/disabled. 가로 나열 간격 space/16, 스크롤 가능 |
| Progress indicator | Type = Linear/Circular · Value = 30/70 | 진행률(결정형). Linear 6px / Circular 40px 스트로크 4. track fill/strong, fill brand/default. 불확정 대기는 Loading |
| Stepper | Current = 1/2/3 | 다단계 플로우 위치. 완료 = brand/default + text/on-color check(icon/16), 현재 = brand/default + 번호, 예정 = 아웃라인. 3단계 기본, 코드에서 N단계 |
| Pagination | Current = 1/3 | 웹 목록 페이지 이동. 36px 셀, 현재 = brand/default. 첫/끝 페이지에서 화살표 disable. 칸 Hover = state/hover, Focused = 그 칸에 포커스 링(변형 없이 코드). 모바일은 Pagination dots 또는 무한 스크롤 |
| Pagination dots | Count = 3/5 · Current = 1/2 | 캐러셀 · 온보딩 위치. 현재 = 16×6 brand/default, 나머지 6×6 state/inactive |

### 겹쳐 뜨는 것 · 6

| 컴포넌트 | 속성 | 규격 |
|---|---|---|
| Tooltip | Placement = Top/Bottom/Left/Right · Label `TEXT` | 콜아웃 핀 · 짧은 보조 설명. inverse/surface + inverse/text |
| Bottom sheet | Platform = iOS/Android · Title `TEXT` · Body `TEXT` | 상단 라디우스 = platform radius/sheet, 하단 패딩 = safe-area/bottom. 액션은 Button L 2개 FILL. 그림자 elevation/4 |
| Popup | Title `TEXT` · Body `TEXT` | 자유 콘텐츠 모달(폼 · 상세). 확인만 받을 때는 Alert. surface/raised + elevation/4 그림자 + radius/xl. 액션 2개(보조 Outline · 주요 Filled) |
| Popover | Placement = Top/Bottom/Left/Right · Title `TEXT` · Body `TEXT` | 요소에 붙는 리치 설명 · 온보딩 팁. Tooltip과 달리 제목 · 본문 · 액션 포함, 라이트 배경. 그림자 elevation/3 |
| Menu | Items = 3 | 컨텍스트 메뉴. Menu item 3개를 조립하고 항목마다 상태를 인스턴스에서 고른다. 파괴적 항목은 마지막에 Tone=Danger. 그림자 elevation/3 |
| Menu item | Tone = Default/Danger · State = Default/Hover/Selected/Disabled (Danger는 Selected 없음) · Label `TEXT` · Icon `SWAP` | 메뉴 한 줄, 높이 40 · 아이콘 16. Hover = state/hover, Selected = 오른쪽 check(icon/16 brand/default), Disabled = 글자 · 아이콘 text/disabled, Danger = 글자 · 아이콘 feedback/danger/default |

### 고르기 · 입력 · 10

| 컴포넌트 | 속성 | 규격 |
|---|---|---|
| Text field | State = Default/Hover/Focused/Filled/Error/Disabled · Label `TEXT` · Value `TEXT` · Helper `TEXT` | 단일 행 입력. 높이 = platform input/height. Hover = border/translucent/hover, Focused = border/brand-dark 2px, Error = feedback/danger/default |
| Text area | State = Default/Hover/Focused/Filled/Error/Disabled · Label `TEXT` · Value `TEXT` · Counter `TEXT` | 여러 줄 입력. 최소 높이 120, 세로 리사이즈 허용. 우하단 글자 수 카운터. Hover = border/translucent/hover, Error = 테두리 feedback/danger/border 2px + 카운터 빨강 |
| Search field | State = Default/Hover/Focused/Filled/Disabled · Placeholder `TEXT` | radius/full, 기본 fill/subtle 무테, Hover = fill/default, Focused = 흰 배경 + border/brand-dark 2px. Filled에 clear 버튼 |
| Select | State = Default/Hover/Open/Filled/Error/Disabled · Label `TEXT` · Value `TEXT` · Helper `TEXT` | 드롭다운 선택. 트리거는 Text field와 같은 필드 규격(높이 platform input/height) + chevron. Hover = border/translucent/hover. Open 상태에 메뉴(surface/raised + elevation/3) 포함 |
| Switch | Value = On/Off · State = Enabled/Hover/Focused/Disabled | 토글. On = brand/default(Hover brand/dark), Off = state/inactive(Hover state/inactive-hover), Disabled = state/disabled. Focused = 트랙 전체에 포커스 링. 52×32, 노브 28 |
| Checkbox | Value = Checked/Unchecked/Indeterminate · State = Enabled/Hover/Focused/Disabled · Label `TEXT` | 20px. Checked/Indeterminate = brand/default, Unchecked = border/translucent/default 1.5px, Disabled = state/disabled. Hover = 칠한 것 brand/dark · 빈 것 안쪽 state/hover, Focused = 상자에만 포커스 링. 터치 타깃은 인스턴스 래퍼에서 platform touch-target/min 확보 |
| Radio | Value = Selected/Unselected · State = Enabled/Hover/Focused/Disabled · Label `TEXT` | 20px. Selected = brand/default + text/on-color 점 8. Hover = 칠한 것 brand/dark · 빈 것 안쪽 state/hover, Focused = 동그라미에만 포커스 링. 그룹은 세로 space/8 간격 |
| Segmented control | Count = 2/3 · Selected = 1/2/3 · State = Default/Focused/Disabled · Label 1 · 2 · 3 `TEXT` | 2~3개 상호 배타 보기 전환. 트랙 fill/default + 선택 세그먼트 surface/raised + elevation/1 그림자. Focused = 선택된 칸에 포커스 링, Disabled = 바탕 state/disabled + 글자 text/disabled. 선택 안 된 칸 Hover는 글자 text/secondary(변형 없이 코드) |
| Slider | Value = 30/70 · State = Default/Hover/Focused/Disabled | 단일 값 슬라이더. 트랙 4px fill/strong, 채움 brand/default, 노브 24 흰색 + brand/default 2px 보더. Hover = 손잡이 둘레 40px fill/brand, Focused = 손잡이에 포커스 링. 터치 타깃 ≥ touch-target/min |
| Filter button | State = Default/Active · Count = None/Has · Label `TEXT` · Count label `TEXT` | 필터 시트 · 메뉴를 여는 트리거. Active = fill/brand + border/brand-dark, 적용 개수 배지. 리스트 상단 가로 스크롤 그룹 |

### 보조 · 4

| 컴포넌트 | 속성 | 규격 |
|---|---|---|
| Divider | Orientation = Horizontal/Vertical · Weight = Normal/Strong | 1px. Normal = border/strong, Strong = border/default. 가로는 FILL, 세로는 부모 높이 FILL |
| Scrim | Tone = Dimmer/Light | 화면 전체 FILL. Dimmer = scrim(Popup · Bottom sheet 뒤), Light = surface/glass-subtle(블러 헤더용) |
| Grid | Breakpoint = xs/sm/md/lg/xl | 아래 「브레이크포인트」 값과 1:1. xs 2열(마진 page/margin) · sm 3열 · md 6열 · lg/xl 12열(컨테이너 1100/1440) · 거터 grid/gutter |
| ComponentDoc | (문서 템플릿 속성) | 컴포넌트 문서 칸. 화면에 쓰지 않는다 |

## 아이콘 72종 (`Icon/이름`, variant = line/fill)

search · close · chevron-down · chevron-up · chevron-left · chevron-right · arrow-left · arrow-right · plus · minus · check · menu · more-horizontal · more-vertical · home · bell · user · settings · heart · star · bookmark · share · edit · trash · calendar · filter · info · warning · external-link · eye · eye-off · check-circle · x-circle · camera · image · file · folder · download · upload · link · copy · phone · mail · chat · send · lock · unlock · shield · card · cart · bag · map-pin · globe · clock · play · pause · mic · volume · wifi · sun · moon · cloud · thumbs-up · flag · tag · gift · lightning · refresh · sign-out · qr-code · sliders · sort

기본 색은 text/default. Phosphor Icons 기반(MIT).

크기는 `iris/size`의 4단계만 쓴다: icon/16(옆 글자 14px 이하) · icon/20(옆 글자 16 ~ 18px, 기본) · icon/24(상단 · 하단 바, Icon button L) · icon/32(Empty state 그림 자리). 예: Button L 20 · M 16 · S 16, Menu 16.

## 토큰

### 색 · `iris/semantic` (Light · Dark, 88)

이름 구조는 `분류/역할/정도`. 정도는 default · subtle · strong · dark · darker처럼 하는 일을 말하는 단어를 쓴다.

| 분류 | 이름 |
|---|---|
| brand | default · dark · darker |
| text | strong · default · secondary · tertiary · hint · disabled · brand · on-color(색 바탕 위 글자 · 아이콘. 라이트 흰색 · 다크 gray/950) |
| surface | default · subtle · raised · raised-subtle · glass · glass-subtle |
| border | default · strong · subtle · contrast · translucent/default · translucent/strong · translucent/subtle · translucent/hover · brand · brand-dark |
| fill | default · strong · subtle · brand |
| feedback | success · warning · danger · info · neutral 각각 default(아이콘 · 흰 바탕 위 글자) · solid(색으로 채운 바탕) · text(surface 위 글자) · surface · border (danger만 dark · darker 추가) |
| state | hover · pressed · focus-ring · inactive · inactive-hover · disabled |
| inverse | surface · text · brand |
| scrim · fixed | scrim · fixed/white · fixed/black |
| accent | purple · blue · teal · green · orange · red 각각 text · solid · surface |

- Light · Dark 실제 값은 [tokens-semantic.md](tokens-semantic.md) (예: scrim = Light #0C0C0E 48% · Dark #0C0C0E 64%)
- 브랜드 = violet/600 #6551F8 (Dark violet/400 #999CFE)
- `iris/atomic`(Value, 136)은 semantic이 가리키는 원료 색. 계열 gray · violet · green · amber · red · purple · blue · teal · orange · common, 단계 50 ~ 950(gray는 980까지, 낮을수록 밝음) + 투명 변형(`gray/500a8`처럼 투명도 단계만). 화면에 직접 연결하지 않는다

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

### 간격 · 모서리 · 투명도 · 브레이크포인트

| 컬렉션 | 이름 = 값 |
|---|---|
| `iris/space` | space/0 · 2 · 4 · 6 · 8 · 10 · 12 · 14 · 16 · 20 · 24 · 32 · 40 · 48 · 56 · 64 · 72 · 80 · 96 · 120 (이름의 숫자 = 값) |
| `iris/radius` | none 0 · xs 8 · sm 10 · md 12 · lg 16 · xl 20 · full 999 |
| `iris/opacity` | 4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 · 96 (두 배 단계 + 사이 1.5배. Figma 값은 0~100, 코드에서는 ÷100) |
| `iris/breakpoint` | xs 0 · sm 768 · md 992 · lg 1200 · xl 1600 · artboard/web 1440 · artboard/mobile 375 · container/max-lg 1100 · container/max-xl 1440 · grid/gutter 20 |
| `iris/type` | 아래 「글자」 |
| `iris/size` | icon/16 · 20 · 24 · 32 · focus-ring/width 2 · focus-ring/offset 2 |
| `iris/motion` | 아래 「포커스 링 · 움직임」 |

### 글자 · `iris/type` + 글자 스타일 15 (`Iris/…`, 글꼴 Pretendard)

규칙: 크기는 작은 글자 2px · 제목 4px · 큰 글자 8px 이상 간격(최소 12px). 줄 높이는 크기 × 1.2(display) · 1.35(title) · 1.5(body · detail)를 4px 격자에 맞춤(detail만 12/18 예외). 자간 = −1.4% × log₂(크기 ÷ 12).

| 스타일 | 크기 / 줄 높이 | 자간 | 굵기 |
|---|---|---|---|
| display/l | 60 / 72 | −3.3% | Bold |
| display/m | 48 / 56 | −2.8% | Bold |
| display/s | 40 / 48 | −2.4% | Bold |
| title/l | 32 / 44 | −2.0% | Bold |
| title/m | 28 / 36 | −1.7% | Bold |
| title/s | 24 / 32 | −1.4% | Bold |
| title/xs | 20 / 28 | −1.0% | SemiBold |
| body/l | 18 / 28 | −0.8% | Regular (강조 `-strong` SemiBold) |
| body/m | 16 / 24 | −0.6% | Regular (강조 `-strong` SemiBold) |
| body/s | 14 / 20 | −0.3% | Regular (강조 `-strong` SemiBold) |
| detail | 12 / 18 | 0% | Regular (강조 `-strong` SemiBold) |

변수 이름은 `size/[단계]` · `line-height/[단계]`(예: `size/body/m`). 그 밖에 `stroke/hairline` = 1 · `stroke/bar` = 6.

### 그림자 4 (`Iris/elevation/1~4`)

두 겹: 가까운 그림자(y = 단계, 흐림 = 단계 × 2, 8%) + 먼 그림자(y = 단계 × 4, 흐림 = 단계 × 8, 4 · 8 · 12 · 16%). 색 gray/980, 퍼짐 없음.

| 단계 | 쓰는 곳 |
|---|---|
| elevation/1 | 스위치 손잡이 · 세그먼트 선택 |
| elevation/2 | 카드 · 슬라이더 손잡이 |
| elevation/3 | 메뉴 · 팝오버 · 토스트 · 선택 메뉴 |
| elevation/4 | 스낵바 · 바텀시트 · 팝업 |

### 포커스 링 · 움직임 (`iris/size` · `iris/motion`)

- 포커스 링: 두께 `focus-ring/width` 2 · 간격 `focus-ring/offset` 2 · 색 `state/focus-ring` · 링 모서리 = 부품 모서리 + 4. 키보드로 옮겨 왔을 때만 보인다. Figma에서는 Focused 변형 안의 `focus-ring` 레이어(부품보다 사방 4px 큼)로 그린다
- 입력칸(Text field · Text area · Search field · Select)은 링 대신 테두리를 2px border/brand-dark로
- 움직임 시간: `motion/duration/fast` 120ms(누름 0.97배 · 마우스 올림 색 · 스위치 · 체크) · `base` 200ms(툴팁 · 메뉴 · 팝오버 · 토스트 · 탭 밑줄) · `slow` 280ms(바텀시트 · 팝업)
- 가속 곡선: `motion/easing/out` cubic-bezier(0.23, 1, 0.32, 1) 나타나기 · 사라지기 / `in-out` cubic-bezier(0.77, 0, 0.175, 1) 화면 안 자리 옮기기 / `sheet` cubic-bezier(0.32, 0.72, 0, 1) 바텀시트
- UI 움직임은 300ms를 넘지 않는다. 닫힐 때는 열릴 때보다 한 단계 빠르게. 움직임 줄이기 설정이면 이동 없이 투명도만

## 코드로 옮길 때 (CSS 변수 이름)

- 새 프로젝트 기본 규칙(운영 결정, 2026-12-08): `--iris-` + 토큰 경로에서 `/`를 `-`로. 예: `text/default` → `--iris-text-default`, `feedback/success/surface` → `--iris-feedback-success-surface`, `space/16` → `--iris-space-16`
- 이전 프로젝트처럼 줄인 이름(`--bg-alt` 등)을 이미 쓰고 있으면 바꾸지 않고, 프로젝트 코드에 대응표(Figma 토큰 경로 ↔ CSS 변수)를 둔다
- 모드(Light · Dark · 프로젝트 추가 모드)는 선택자로 나눈다
- 아이리스 npm 패키지(`@hs2190.an/iris-tokens` · `@hs2190.an/iris-react`)는 0.3.0(2026-12-28)부터 Figma와 같은 이름이다. 패키지를 쓰면 패키지 변수 이름을 그대로 쓴다: 색 `--iris-semantic-text-default`, 글자 `--iris-font-size-body-m`, 그림자 `--iris-elevation-3`, 움직임 `--iris-motion-duration-fast`. 0.2.0 이하 이름은 패키지 CHANGELOG 대응표로 옮긴다
- 0.4.0(2026-12-28)부터 `Button`의 기본 `type`은 `"button"`이다. 폼을 보내는 버튼에는 `type="submit"`을 직접 단다. 0.4.0에서 바뀐 동작(키보드 · 화면 읽기 프로그램)은 selection-guide.md 「접근성」
