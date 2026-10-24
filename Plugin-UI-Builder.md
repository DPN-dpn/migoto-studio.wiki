# 플러그인 UI 빌더 및 컴포넌트 가이드 (Plugin UI Builder)

Migoto Studio는 플러그인 개발자가 원시 HTML/DOM을 직접 다루지 않고도, 에디터의 고유 테마와 반응형 레이아웃에 완벽히 녹아드는 GUI를 선언적으로 구축할 수 있도록 강력한 **고수준 UI 빌더 API (`context.ui`)**를 제공합니다.

---

## 📌 목차
1. [UI 빌더 아키텍처 및 표준 규칙](#1-ui-빌더-아키텍처-및-표준-규칙)
   - [컴포넌트 최상위 엘리먼트 통일 표준](#컴포넌트-최상위-엘리먼트-통일-표준)
   - [표준 폼 유효성 검사 및 에러 피드백 API](#표준-폼-유효성-검사-및-에러-피드백-api)
   - [레이아웃 및 폼 반응형 표준 규칙](#레이아웃-및-폼-반응형-표준-규칙-코어-기본-탑재)
2. [입력 및 폼 컨트롤](#2-입력-및-폼-컨트롤)
   - [createInput (텍스트 입력)](#contextuicreateinputoptions)
   - [createNumberInput (숫자 스텝퍼)](#contextuicreatenumberinputoptions)
   - [createSelect (드롭다운 & 컴팩트 모드)](#contextuicreateselectoptions)
   - [createCheckbox (체크박스)](#contextuicreatecheckboxoptions)
   - [createKeyInput (3DMigoto 키 바인딩)](#contextuicreatekeyinputoptions)
   - [createFilePicker (파일 선택기)](#contextuicreatefilepickeroptions)
   - [createSearchInput (검색창)](#contextuicreatesearchinputoptions)
   - [createChipGroup (다중/단일 선택 칩 그룹)](#contextuicreatechipgroupoptions)
   - [createCodeEditor (미니 코드 에디터)](#contextuicreatecodeeditoroptions)
3. [버튼 및 액션 바](#3-버튼-및-액션-바)
   - [createButton (버튼 및 아이콘 지원)](#contextuicreatebuttonoptions)
   - [createIconButton (컴팩트 정사각형 아이콘 버튼)](#contextuicreateiconbuttonoptions)
   - [createToggleButton (상태 토글 버튼)](#contextuicreatetogglebuttonoptions)
   - [createButtonRow (버튼 정렬 행)](#contextuicreatebuttonrowbuttons-htmlelement)
4. [고수준 뷰어 및 데이터 표시 컴포넌트](#4-고수준-뷰어-및-데이터-표시-컴포넌트)
   - [createBadge (상태 배지)](#contextuicreatebadgeoptions)
   - [createCodeBlock (원클릭 복사형 코드 블록)](#contextuicreatecodeblockoptions)
   - [createListItem (모딩 리스트 아이템)](#contextuicreatelistitemoptions)
   - [createCard (컨테이너 카드)](#contextuicreatecardoptions)
   - [createConsole (로그 콘솔)](#contextuicreateconsoleoptions)
   - [createTable (데이터 테이블)](#contextuicreatetableoptions)
   - [createDetails (접이식 상세)](#contextuicreatedetailsoptions)
   - [createProgressBar (진행 바)](#contextuicreateprogressbaroptions)
5. [레이아웃 및 컨테이너 컴포넌트](#5-레이아웃-및-컨테이너-컴포넌트)
   - [createToolbar (상단 툴바 / 액션 바)](#contextuicreatetoolbaroptions)
   - [createStatusBar (하단 상태 표시줄)](#contextuicreatestatusbaroptions)
   - [createRow (가로 정렬)](#contextuicreaterowoptions)
   - [createColumn (세로 정렬)](#contextuicreatecolumnoptions)
   - [createGrid (반응형 그리드)](#contextuicreategridoptions)
   - [createSplitView (분할 뷰)](#contextuicreatesplitviewoptions)
   - [createTabs (탭 컨테이너)](#contextuicreatetabsoptions)
   - [createCollapsible (아코디언)](#contextuicreatecollapsibleoptions)
   - [createSegmentedControl (세그먼트 선택기)](#contextuicreatesegmentedcontroloptions)
   - [createScrollContainer (스크롤 뷰)](#contextuicreatescrollcontaineroptions)
   - [createDivider (구분선)](#contextuicreatedivideroptions)
   - [createDropZone (드래그앤드롭 영역)](#contextuicreatedropzoneoptions)
   - [attachTooltip (툴팁 부착)](#contextuiattachtooltipelement-options)
6. [모달 다이얼로그 및 전용 작업 탭](#6-모달-다이얼로그-및-전용-작업-탭)
   - [createModal (커스텀 모달 다이얼로그)](#contextuicreatemodaloptions)
   - [openTab (메인 에디터 전용 탭 열기)](#contextuiopentaboptions)
   - [openFormTab (선언형 폼 탭 열기)](#contextuiopenformtaboptions)
   - [openSubWindow (독립 서브 윈도우 띄우기 & PiP OS 분리)](#contextuiopensubwindowoptions)
   - [openNativeWindow (순수 독립 OS 윈도우 띄우기)](#contextuiopennativewindowoptions)
   - [openDiffTab (전용 Diff 비교 탭)](#contextuiopendifftaboptions)
   - [openRestoreModal (백업 복원 모달)](#contextuiopenrestoremodaloptions)
   - [openKeyBindingModal (키 바인딩 모달)](#contextuiopenkeybindingmodaloptions)
   - [confirm / prompt / showToast](#대화상자-및-알림)
7. [메뉴바 및 사이드바 통합 API](#7-메뉴바-및-사이드바-통합-api)
   - [registerMenuItem (메뉴바 항목 등록)](#contextuiregistermenuitemoptions)
   - [registerSidebarView (사이드바 패널 등록)](#contextuiregistersidebarviewoptions)
   - [registerStatusBarItem (하단 상태바 항목 등록)](#contextuiregisterstatusbaritemoptions)

---

## 1. UI 빌더 아키텍처 및 표준 규칙

### 컴포넌트 최상위 엘리먼트 통일 표준
- 모든 UI 빌더 컴포넌트(`createInput`, `createButton`, `createModal`, `createChipGroup`, `createSplitView`, `createCard` 등)는 **인스턴스 자체가 최상위 `HTMLElement`를 직접 상속/확장(`Object.assign`)하여 반환**됩니다.
- 따라서 `.element`나 `.toElement()`를 추출하지 않고 `container.append(widget)`처럼 네이티브 DOM 메서드에 바로 전달할 수 있습니다. (기존 `.element`, `.getElement()` 호환성도 100% 유지)
- `createRow`, `createColumn`, `createGrid`, `createCard`, `createScrollContainer`, `createSplitView`, `createTabs`, `createCollapsible`의 `children`/`content` 배열에도 위젯 인스턴스 자체를 그대로 전달할 수 있습니다. 코어가 `context.ui.toElement()`를 통해 자동으로 최상위 엘리먼트를 언래핑하여 DOM에 부착합니다.

### 표준 폼 유효성 검사 및 에러 피드백 API
입력 컴포넌트(`createInput`, `createNumberInput`, `createSelect`, `createKeyInput`, `createSearchInput`, `createFilePicker`)는 모두 표준 에러 검증 메서드를 제공합니다:
- `widget.setError('이미 존재하는 섹션명입니다.')`: 필드에 빨간색 테두리와 포커스 링, 하단 경고 메시지(`⚠️`)를 띄웁니다.
- `widget.clearError()`: 에러 상태 및 메시지를 제거하고 원래 스타일로 복원합니다.
- `widget.hasError()`: 현재 에러 상태인지 여부(`boolean`)를 확인합니다.

### 레이아웃 및 폼 반응형 표준 규칙 (코어 기본 탑재)
1. **Flex & Split 계층의 높이 100% 자동 방어**:
   - `createSplitView` 컨테이너 및 좌/우 패널, `createTabs` 패널 컨테이너는 코어 차원에서 `height: 100% !important; min-height: 0 !important; overflow: hidden !important; display: flex !important; flex-direction: column !important;`가 기본 강제됩니다.
   - 스플릿 내부나 탭 내부에 `createScrollContainer`나 `createColumn`을 배치해도 높이를 잃지 않고 뷰포트에 맞추어 자연스럽게 스크롤바가 작동합니다.
2. **모든 폼 컨트롤의 너비 100% 자동 반응 (`min-width: 0`)**:
   - `createSelect`, `createInput`, `createNumberInput`, `createSearchInput` 등 모든 폼 위젯의 외곽 래퍼 및 내부 입력 엘리먼트에 `width: 100%; max-width: 100%; min-width: 0; box-sizing: border-box; text-overflow: ellipsis;`가 기본 내장됩니다.
3. **컴포넌트 외곽 마진 제로화 (Gap 기반 정렬 표준화)**:
   - 모든 위젯은 기본적으로 `margin: 0`을 유지합니다. 요소 간 여백은 부모 컨테이너(`createColumn({ gap: 8 })`, `createRow({ gap: 6 })`)의 `gap` 속성에 의해서만 일관되게 제어됩니다.

---

## 2. 입력 및 폼 컨트롤

#### `context.ui.createInput(options)`
- **옵션**:
  - `label?: string`: 폼 라벨
  - `type?: string`: 인풋 타입 (기본 `'text'`, `'password'` 등)
  - `placeholder?: string`: 플레이스홀더
  - `value?: string`: 초기 입력값
  - `onInput?: (value: string) => void`: 입력 콜백
- **반환값**: `{ element, input, getValue(): string, setValue(val: string): void, setError(msg: string): void, clearError(): void, hasError(): boolean, getElement(): HTMLElement }`

#### `context.ui.createNumberInput(options)`
- **옵션**:
  - `label?: string`: 폼 라벨
  - `value?: number`: 초기 숫자 (기본 `0`)
  - `min?: number`, `max?: number`, `step?: number`: 최소/최대/증감 단위
  - `onChange?: (value: number) => void`: 값 변경 콜백
- **반환값**: `{ element, input, getValue(): number, setValue(val: number): void, setError, clearError, hasError }`

#### `context.ui.createSelect(options)`
- **옵션**:
  - `label?: string`: 폼 라벨 (기본 폼 모드에서는 상단 라벨, 컴팩트 모드에서는 인라인 라벨)
  - `options: Array<string | { value: string, label: string }>`: 선택 목록
  - `value?: string`: 초기 선택값
  - `variant?: 'default' | 'compact'`: 컴팩트 모드 여부 (`'compact'` 지정 시 툴바 등에 최적화된 작은 크기와 인라인 배치)
  - `inline?: boolean`: 한 줄 인라인 배치 강제 여부 (`true` 시 `variant: 'compact'`와 동일)
  - `prefix?: string`: 선택창 앞쪽에 붙는 작은 배지/태그 텍스트 (예: `'위'`, `'앞'`, `'축'`)
  - `title?: string`: 마우스 오버 툴팁 안내 문구
  - `disabled?: boolean`: 비활성화 여부
  - `onChange?: (value: string) => void`: 값 변경 콜백
- **반환값**: `{ element, row, select, getValue(): string, setValue(val: string): void, setOptions(opts, selected?): void, setDisabled(d): void, setError, clearError, hasError, getElement(): HTMLElement }`

```typescript
// 툴바 전용 인라인 / 컴팩트 셀렉트 예시
const axisSelect = context.ui.createSelect({
  variant: 'compact',
  prefix: '위', // 앞쪽에 붙는 작은 태그
  options: ['+Y (기본)', '-Y', '+Z (Z-Up)', '-Z'],
  value: '+Y (기본)',
  onChange: (val) => viewer.setOrientation(val),
});
```

#### `context.ui.createCheckbox(options)`
- **옵션**:
  - `label: string`: 체크박스 라벨
  - `checked?: boolean`: 초기 체크 상태
  - `onChange?: (checked: boolean) => void`: 상태 변경 콜백
- **반환값**: `{ element, checkbox, isChecked(): boolean, setChecked(c: boolean): void }`

#### `context.ui.createKeyInput(options)`
3DMigoto 가상 키와 수식키를 감지하는 전용 단축키 입력 필드입니다.
- **옵션**:
  - `label?: string`: 폼 라벨
  - `value?: string`: 초기 키 문자열 (예: `'no_modifiers VK_F4'`)
  - `onChange?: (rawKey: string, details: { raw: string, display: string, tokens: string[] }) => void`: 키 변경 콜백
- **반환값**: `{ element, getValue(): string, getDisplayValue(): string, setValue(rawKey: string): void, setError, clearError, hasError }`

#### `context.ui.createFilePicker(options)`
- **옵션**:
  - `label?: string`: 폼 라벨
  - `value?: string`: 초기 파일 경로
  - `placeholder?: string`: 안내 문구
  - `filterExtensions?: string[]`: 선택 가능 확장자 (예: `['ini', 'txt']`)
  - `onChange?: (path: string) => void`: 파일 선택 완료 콜백
- **반환값**: `{ element, getValue(): string, setValue(path: string): void, setError, clearError, hasError }`

#### `context.ui.createSearchInput(options)`
- **옵션**:
  - `placeholder?: string`: 검색 안내 텍스트
  - `value?: string`: 초기 검색어
  - `onSearch?: (query: string) => void`: 검색 실행 콜백
  - `debounceMs?: number`: 디바운스 대기 시간 (기본 `200`ms)
- **반환값**: `{ element, getValue(): string, setValue(query: string): void, clear(): void, focus(): void, setError, clearError, hasError }`

#### `context.ui.createChipGroup(options)`
다중 선택 태그 그룹 또는 단일 선택 세그먼트 버튼 그룹을 생성합니다.
- **옵션**:
  - `label?: string`: 폼 라벨
  - `multiple?: boolean`: 다중 선택 허용 여부 (`true` 시 태그 다중 선택, `false` 시 단일 라디오/세그먼트 모드)
  - `options: Array<string | { value: string, label: string, tooltip?: string, disabled?: boolean }>`: 옵션 목록
  - `value?: string | string[]`: 초기 선택값
  - `variant?: 'default' | 'compact' | 'segmented'`: 스타일 변형
  - `disabled?: boolean`: 전체 비활성화 여부
  - `onChange?: (value: string | string[]) => void`: 선택 변경 콜백
- **반환값**: `{ element, container, getValue(): string | string[], setValue(val): void, setOptions(opts): void, setDisabled(d): void }`

```typescript
const partChips = context.ui.createChipGroup({
  label: '적용 부위',
  multiple: true,
  options: [
    { value: 'head', label: '머리' },
    { value: 'body', label: '몸체' },
    { value: 'dress', label: '의상' },
  ],
  value: ['head'],
  onChange: (selected) => console.log('선택된 부위:', selected),
});
```

#### `context.ui.createCodeEditor(options)`
- **옵션**:
  - `label?: string`: 에디터 상단 라벨
  - `value?: string`: 초기 코드 내용
  - `placeholder?: string`: 안내 문구
  - `rows?: number`: 초기 행 수
  - `onInput?: (value: string) => void`: 내용 변경 콜백
- **반환값**: `{ element, container, textarea, getValue(): string, setValue(val: string): void }`

---

## 3. 버튼 및 액션 바

#### `context.ui.createButton(options)`
- **옵션**:
  - `text?: string`: 버튼 텍스트
  - `icon?: string`: 내장 아이콘(`'refresh'`, `'plus'`, `'trash'`, `'copy'`, `'check'`, `'edit'`, `'folder'`, `'play'`, `'settings'`, `'search'`, `'close'`) 또는 커스텀 SVG
  - `iconOnly?: boolean`: 텍스트 없이 아이콘만 표시하는 정사각형 컴팩트 모드
  - `title?: string`: 마우스 오버 툴팁 및 aria-label
  - `variant?: 'primary' | 'secondary' | 'small' | 'danger' | 'ghost'`: 버튼 스타일 (기본 `'secondary'`)
  - `disabled?: boolean`: 비활성화 여부
  - `onClick?: (e: MouseEvent) => void | Promise<void>`: 클릭 이벤트 핸들러
- **반환값**: `ButtonInstance` (`HTMLButtonElement` 직접 확장, `.setText(t)`, `.setIcon(i)`, `.setDisabled(d)` 내장)

#### `context.ui.createIconButton(options)`
툴바나 리스트 우측에 최적화된 컴팩트 정사각형 아이콘 전용 버튼을 생성합니다 (`createButton({ icon, iconOnly: true, ... })`의 단축 헬퍼).
- **옵션**:
  - `icon: string`: 내장 아이콘 이름 또는 SVG 문자열
  - `title?: string`: 툴팁 설명
  - `variant?: 'primary' | 'secondary' | 'small' | 'danger' | 'ghost'`: 버튼 스타일
  - `disabled?: boolean`: 비활성화 여부
  - `onClick?: (e: MouseEvent) => void | Promise<void>`: 클릭 이벤트 핸들러
- **반환값**: `ButtonInstance`

#### `context.ui.createToggleButton(options)`
클릭 시 켜짐/꺼짐(Active) 상태가 전환되는 상태 토글 버튼을 생성합니다. 3D 뷰어의 와이어프레임 토글, 그리드 토글, 자동 회전 버튼 등 상태를 시각적으로 기억해야 하는 컨트롤에 최적입니다.
- **옵션**:
  - `text?: string`: 버튼 텍스트
  - `icon?: string`: 버튼 아이콘 (예: `'📐'`, `'▦'`, `'🔄'`)
  - `active?: boolean`: 초기 활성 상태 여부 (기본 `false`)
  - `title?: string`: 툴팁 설명
  - `variant?: 'default' | 'small' | 'accent'`: 버튼 크기 및 스타일
  - `disabled?: boolean`: 비활성화 여부
  - `onChange?: (isActive: boolean) => void`: 상태 토글 시 호출되는 콜백
- **반환값**: `{ element, button, getElement(): HTMLElement, isActive(): boolean, setActive(active: boolean, triggerOnChange?: boolean): void, setText(t): void, setIcon(i): void, setDisabled(d): void }`

```typescript
const btnWireframe = context.ui.createToggleButton({
  text: '와이어프레임',
  icon: '📐',
  active: false,
  onChange: (isActive) => viewer.setWireframe(isActive),
});
// btnWireframe.setActive(true); // 코드로 활성화
// btnWireframe.isActive();      // 현재 상태 확인
```

#### `context.ui.createButtonRow(buttons: (HTMLElement | any)[])`
- **반환값**: `HTMLElement`
- 여러 버튼 및 위젯을 가로로 정렬하는 버튼 바 레이아웃 컨테이너를 생성합니다. 위젯 객체를 전달해도 자동 언래핑됩니다.

---

## 4. 고수준 뷰어 및 데이터 표시 컴포넌트

#### `context.ui.createBadge(options)`
상태나 태그를 나타내는 컴팩트 배지를 생성합니다.
- **옵션**:
  - `text: string`: 배지 텍스트
  - `variant?: 'primary' | 'success' | 'warning' | 'danger' | 'neutral'`: 테마 색상 (기본 `'primary'`)
- **반환값**: `{ element, setText(text: string): void, setVariant(variant: string): void }`

#### `context.ui.createCodeBlock(options)`
모나코 서식 테마와 원클릭 복사 버튼이 내장된 프리셋 코드 뷰어입니다.
- **옵션**:
  - `code: string`: 표시할 코드 내용
  - `language?: string`: 문법 언어 라벨 (기본 `'ini'`)
- **반환값**: `{ element, setCode(code: string): void }`

#### `context.ui.createListItem(options)`
제목, 부제목, 상태 배지, 클릭 액션이 결합된 표준 모딩 리스트 아이템입니다.
- **옵션**:
  - `title: string`: 항목 제목
  - `subtitle?: string`: 부제목 또는 설명
  - `badge?: { text: string, variant?: 'primary' | 'success' | 'warning' | 'danger' | 'neutral' }`: 상태 배지
  - `actions?: HTMLElement[]`: 우측 추가 버튼/액션 목록
  - `onClick?: () => void`: 아이템 클릭 콜백
- **반환값**: `{ element, update(options): void }`

#### `context.ui.createCard(options)`
- **옵션**:
  - `title?: string`: 카드 상단 제목
  - `content?: HTMLElement | string`: 카드 본문 내용
- **반환값**: `{ element, container, setTitle(title: string): void, setContent(content: HTMLElement | string): void }`

#### `context.ui.createConsole(options)`
- **옵션**:
  - `title?: string`: 콘솔 제목
  - `placeholder?: string`: 빈 상태 문구
- **반환값**: `{ element, container, append(text: string): void, clear(): void, getText(): string }`

#### `context.ui.createTable(options)`
- **옵션**:
  - `headers: string[]`: 테이블 컬럼 헤더 목록
  - `rows: Array<Array<string | HTMLElement>>`: 데이터 행 배열
- **반환값**: `{ element, table, setRows(rows): void, appendRow(row): void, clear(): void }`

#### `context.ui.createDetails(options)`
- **옵션**:
  - `summary: string`: 요약 제목
  - `content: HTMLElement | string`: 펼쳐질 내용
  - `open?: boolean`: 초기 펼침 여부
- **반환값**: `HTMLDetailsElement`

#### `context.ui.createProgressBar(options?)`
- **옵션**: `{ value?: number, max?: number, label?: string }`
- **반환값**: `{ element, setValue(val: number): void, setMax(max: number): void, setLabel(text: string): void }`

---

## 5. 레이아웃 및 컨테이너 컴포넌트

#### `context.ui.createToolbar(options)`
서브창, 뷰어, 에디터 패널 상단에 좌측 그룹, 중앙 제어부, 우측 액션 버튼들을 한 줄로 정렬할 수 있는 전용 툴바 컨테이너입니다.
- **옵션**:
  - `left?: (HTMLElement | any)[]`: 좌측 배치 위젯 목록
  - `center?: (HTMLElement | any)[]`: 중앙 배치 컨트롤 목록
  - `right?: (HTMLElement | any)[]`: 우측 배치 액션 버튼 목록
  - `className?: string`, `style?: Record<string, string>`
- **반환값**: `{ element, leftContainer, centerContainer, rightContainer, appendLeft(...items), appendCenter(...items), appendRight(...items), clearLeft(), clearCenter(), clearRight(), getElement(): HTMLElement }`

```typescript
const toolbar = context.ui.createToolbar({
  left: [titleSpan, statusBadge],
  center: [axisUpSelect, axisForwardSelect],
  right: [btnWireframe, btnGrid, btnAutoRotate, btnResetCam, btnReload],
});
```

#### `context.ui.createStatusBar(options)`
하단에 실시간 수치(버텍스, 삼각형, 활성 파츠 수 등)와 상태 메시지를 표시하고, 60fps 고속으로 값을 갱신할 수 있는 상태 표시줄 컨테이너입니다.
- **옵션**:
  - `items?: StatusBarItemDef[]`: 좌측 표시 항목 배열 (`{ id, label, value?, icon?, tooltip?, onClick? }`)
  - `rightItems?: StatusBarItemDef[]`: 우측 고정 항목 배열
  - `className?: string`, `style?: Record<string, string>`
- **반환값**: `{ element, setValue(id, value): void, setLabel(id, label): void, setItemVisible(id, visible): void, getItemValue(id), addItem(item, pos?): void, removeItem(id): void, getElement(): HTMLElement }`

```typescript
const statusbar = context.ui.createStatusBar({
  items: [
    { id: 'vertex', label: '버텍스', value: '70,511' },
    { id: 'tris', label: '삼각형', value: '35,000' },
    { id: 'parts', label: '파츠 수', value: '12' },
  ],
  rightItems: [
    { id: 'file', label: '모드 파일', value: 'RoxyOG.ini' },
  ],
});

// 실시간 초고속 값 갱신 (60fps DOM 부하 없음)
statusbar.setValue('tris', '42,000 / 70,000');
```

#### `context.ui.createRow(options)`
- **옵션**: `{ gap?: number, align?: 'start' | 'center' | 'end', justify?: 'start' | 'center' | 'end' | 'between', children?: any[] }`
- **반환값**: `{ element, append(...children: any[]): void, clear(): void }`

#### `context.ui.createColumn(options)`
- **옵션**: `{ gap?: number, align?: 'start' | 'center' | 'end' | 'stretch', children?: any[] }`
- **반환값**: `{ element, append(...children: any[]): void, clear(): void }`

#### `context.ui.createGrid(options)`
- **옵션**: `{ columns?: number | string, gap?: number, children?: any[] }`
- **반환값**: `{ element, append(...children: any[]): void, clear(): void }`

#### `context.ui.createSplitView(options)`
Flexbox 계층 붕괴가 100% 방어된 분할 뷰 컨테이너를 생성합니다.
- **옵션**:
  - `direction?: 'horizontal' | 'vertical'`: 분할 방향 (기본 `'horizontal'`)
  - `initialRatio?: number`: 첫 번째 패널의 초기 비율 (0.0 ~ 1.0, 기본 `0.5`)
  - `minSize?: number`: 최소 크기 (px, 기본 `100`)
  - `firstPane?: any`: 첫 번째 패널 내용 (DOM 또는 위젯 객체)
  - `secondPane?: any`: 두 번째 패널 내용 (DOM 또는 위젯 객체)
- **반환값**: `{ element, container, firstPane: HTMLElement, secondPane: HTMLElement, setRatio(ratio: number): void }`

#### `context.ui.createTabs(options)`
- **옵션**:
  - `tabs: Array<{ id: string, label: string, icon?: string, content: any }>`: 탭 정의 목록
  - `activeId?: string`: 초기 활성 탭
  - `onChange?: (tabId: string) => void`: 탭 변경 콜백
- **반환값**: `{ element, container, switchTab(id: string): void, getActiveTab(): string }`

#### `context.ui.createCollapsible(options)`
- **옵션**:
  - `title: string`: 헤더 제목
  - `content: any`: 본문 내용 (DOM 또는 위젯 객체)
  - `collapsed?: boolean`: 초기 접힘 여부 (기본 `false`)
  - `onToggle?: (collapsed: boolean) => void`: 토글 콜백
- **반환값**: `{ element, toggle(): void, expand(): void, collapse(): void, isCollapsed(): boolean }`

#### `context.ui.createSegmentedControl(options)`
- **옵션**:
  - `options: Array<{ value: string, label: string, icon?: string }>`: 세그먼트 항목
  - `value?: string`: 초기 선택값
  - `onChange?: (value: string) => void`: 값 변경 콜백
- **반환값**: `{ element, getValue(): string, setValue(val: string): void }`

#### `context.ui.createScrollContainer(options)`
- **옵션**: `{ maxHeight?: string, maxWidth?: string, children?: any[] }`
- **반환값**: `{ element, container, append(...children: any[]): void, scrollToTop(): void }`

#### `context.ui.createDivider(options?)`
- **옵션**: `{ vertical?: boolean, margin?: number }`
- **반환값**: `HTMLElement`

#### `context.ui.createDropZone(options)`
- **옵션**:
  - `label?: string`: 드롭 안내 문구
  - `onDrop: (files: File[]) => void`: 파일 드롭 콜백
- **반환값**: `{ element, setLabel(text: string): void }`

#### `context.ui.attachTooltip(element, options)`
- **옵션**: `{ text: string, position?: 'top' | 'bottom' | 'left' | 'right' }`
- **반환값**: `() => void` (툴팁 해제 클린업 함수)

---

## 6. 모달 다이얼로그 및 전용 작업 탭

#### `context.ui.createModal(options)`
설정 팝업, 섹션 등록 폼, 확인/취소 알림 등 커스텀 다이얼로그 모달을 생성합니다. 배경 어둡게 처리(딤), ESC 키 및 배경 클릭 자동 닫기, 반응형 크기 조절, 하단 액션 버튼 행을 표준 탑재합니다.
- **옵션**:
  - `title?: string`: 모달 상단 타이틀
  - `description?: string`: 보조 설명 문구
  - `content?: HTMLElement | (HTMLElement)[]`: 본문 컨텐츠 (위젯 인스턴스 직접 전달 가능)
  - `actions?: HTMLElement[]`: 하단 버튼 행 배열
  - `width?: 'small' | 'medium' | 'large' | number | string`: 모달 너비 (`'small'` 360px, `'medium'` 480px, `'large'` 640px 또는 직접 지정)
  - `closeOnBackdrop?: boolean`: 배경 클릭 시 닫기 여부 (기본 `true`)
  - `closeOnEsc?: boolean`: ESC 키 입력 시 닫기 여부 (기본 `true`)
  - `showCloseButton?: boolean`: 우측 상단 닫기(X) 버튼 표시 (기본 `true`)
  - `onOpen?: () => void`: 모달 오픈 시 콜백
  - `onClose?: () => void`: 모달 닫힘 시 콜백
- **반환값**: `{ element, panel, header, body, footer, open(): void, close(): void, isOpen(): boolean, setTitle(t): void, setDescription(d): void, setContent(c): void }`

```typescript
const modal = context.ui.createModal({
  title: '해시 스킵 섹션 추가',
  description: '특정 부위를 투명화/제거하기 위한 섹션을 등록합니다.',
  width: 'medium',
  content: formContainer,
  actions: [
    context.ui.createButton({
      text: '취소',
      variant: 'ghost',
      onClick: () => modal.close(),
    }),
    context.ui.createButton({
      text: '추가',
      variant: 'primary',
      onClick: () => {
        saveSection();
        modal.close();
      },
    }),
  ],
});

modal.open();
```

#### `context.ui.openTab(options)`
메인 에디터 영역에 독립된 플러그인 탭을 생성하고 포커스합니다. 탭 전환 시 DOM 트리와 입력 상태가 영구 보존됩니다:
```typescript
const tab = context.ui.openTab({
  id: 'my-custom-canvas',
  title: '모드 캔버스',
  icon: '🎮',
  render(container) {
    container.innerHTML = `<div style="padding: 20px;">커스텀 뷰</div>`;
    return () => {
      // 탭이 닫힐 때 정리
    };
  }
});
```

#### `context.ui.openFormTab(options)`
선언형 폼 스키마(`FormConfig`)를 기반으로 메인 에디터 영역에 완성형 GUI 폼 탭을 즉시 생성합니다:
```typescript
context.ui.openFormTab({
  id: 'key-toggle-wizard',
  title: '토글 키 설정',
  icon: '🎛️',
  form: {
    title: '3DMigoto 토글 키 마법사',
    fields: [
      { id: 'section', type: 'text', label: '섹션 이름', default: 'KeyToggleDress' },
      { id: 'key', type: 'key', label: '단축키', default: 'VK_F4' },
      { id: 'mode', type: 'select', label: '토글 모드', options: ['cycle', 'hold'], default: 'cycle' },
    ],
    submitLabel: 'INI 문서에 적용',
    onSubmit: (values) => {
      context.ini.upsertSection(values.section, { key: values.key, type: values.mode });
      context.ui.showToast('토글 섹션이 적용되었습니다.', 'info');
    }
  }
});
```

#### `context.ui.openDiffTab(options)`
대규모 코드 차이점을 좌우(Side-by-Side)로 비교할 수 있는 Monaco Diff 전용 탭을 엽니다:
```typescript
const diffTab = context.ui.openDiffTab({
  title: '모드 전후 비교',
  originalTitle: '수정 전 원본',
  modifiedTitle: 'AI 추천 수정본',
  originalText: beforeCode,
  modifiedText: afterCode,
  languageId: 'migoto',
});
```

#### `context.ui.openRestoreModal(options)`
플러그인이 생성해둔 자동 백업 내역을 열람하고 원클릭 복원할 수 있는 모달을 표시합니다:
```typescript
await context.ui.openRestoreModal({
  file: currentFile,
  onRestore: (backupContent) => {
    context.editor.setText(backupContent);
  }
});
```

#### `context.ui.openKeyBindingModal(options)`
키보드/마우스 입력을 실시간으로 감지하고 3단계 수식키 부정 조건을 설정할 수 있는 키 도우미 대화상자를 엽니다.

#### 대화상자 및 알림
- **`context.ui.confirm(title, message): Promise<boolean>`**: 확인/취소 팝업 대화상자
- **`context.ui.prompt(title, message, defaultValue?): Promise<string | null>`**: 텍스트 입력 프롬프트 모달
- **`context.ui.showToast(message, type?): void`**: 토스트 알림 출력 (`'info'` | `'warn'` | `'error'`)
- **`context.ui.showModal(title, render)`**: 임의의 커스텀 모달 다이얼로그 팝업

#### `context.ui.openSubWindow(options)`
메인 에디터 화면(사이드바/메인 탭)에 구애받지 않고, **독립된 서브 윈도우(Pop-out Window)**를 띄워 넓은 마법사, 실시간 프리뷰 캔버스, 전용 도구 UI를 구성할 수 있습니다. 메인 창의 테마와 CSS 스타일이 자동으로 복제 주입됩니다.

```typescript
const subWin = context.ui.openSubWindow({
  id: 'my-sub-tool',
  title: '독립 모드 도구',
  width: 700,
  height: 520,
  minWidth: 400,
  minHeight: 300,
  resizable: true,
  // 포커스 모드: 'alwaysOnTop' | 'parentLinked' | 'independent' (기본: 'parentLinked')
  focusMode: 'parentLinked',
  render(container, handle) {
    const card = context.ui.createCard({
      title: '서브창 도구',
      content: '독립된 창에서 자유롭게 UI를 구성합니다.',
    });
    container.append(card.element);

    return () => {
      // 서브창이 닫힐 때 정리(cleanup) 로직
      console.log('서브창 정리 완료');
    };
  },
});

// 프로그래밍 방식으로 서브창 제어
// subWin.focus();
// subWin.setTitle('새로운 타이틀');
// subWin.resize(800, 600);
// subWin.setFocusMode('alwaysOnTop');
// subWin.setInitialData({ folder: newFolder }); // 초기 데이터 동적 갱신 (PiP 분리 시 전달 및 열려있는 OS 창 실시간 갱신)
// subWin.postMessage({ type: 'SYNC', data }); // 서브윈도우/독립 OS 창으로 실시간 메시지 전송
// const unlisten = subWin.onMessage((msg) => { ... }); // 메시지 수신 리스너 등록
// await subWin.togglePopout(); // 별도 OS 윈도우(PiP) 팝아웃 토글
// subWin.close();
```

##### 3대 포커스 및 레이어 모드 (`focusMode`)
- **`'alwaysOnTop'` (항상 맨 위)**: 다른 외부 프로그램이나 게임 창보다 화면 최상단에 계속 유지됩니다. 실시간 단축키 가이드 및 오버라이드 모니터링에 적합합니다.
- **`'parentLinked'` (에디터 연동 - 기본값)**: 평소에는 다른 창 뒤로 갈 수 있지만, 메인 Migoto Studio 에디터를 클릭하거나 포커스하면 **서브창이 자동으로 메인 창과 함께 맨 위로 올라옵니다.**
- **`'independent'` (독립 창)**: 메인 에디터와 완전히 독립된 창으로 동작합니다. 듀얼 모니터 환경에서 다른 모니터로 이동시켜 작업하기에 최적입니다.

##### PiP 별도 OS 윈도우 분리 & 하단 상태표시줄 통합 관리
- **원클릭 데스크톱 OS 창 분리**: 서브창 상단 컨트롤러의 **PiP 버튼**(`⧉`)을 클릭하면 즉시 메인 에디터와 완전히 독립된 OS 윈도우(`WebviewWindow`)로 분리됩니다.
- **메인 화면 자동 숨김 & 하단 상태표시줄 드롭다운**: 분리 즉시 메인 화면의 큰 창은 숨겨지며, 화면을 가리는 불필요한 칩 대신 **하단 상태표시줄에 `🗔 열린 창 (N) ▾` 버튼**이 나타납니다.
  - 드롭다운을 통해 현재 열려 있는 모든 별도 OS 창 목록을 확인/포커스할 수 있으며, `[내장 창으로 복원]` 버튼을 눌러 언제든 본래 내장 창으로 즉시 복귀시킬 수 있습니다.
- **마스터-슬레이브 윈도우 상태 동기화**:
  - 원본(메인) 창을 닫으면 모든 별도 OS 창이 안전하게 함께 닫힙니다.
  - 원본 창을 최소화하면 모든 별도 OS 창도 자동으로 함께 최소화되고, 메인 창을 다시 복원하면 함께 최소화되었던 별도 OS 창들도 자동으로 원상 복원됩니다.
- **내장 창과 별도 OS 창 듀얼 렌더링 패턴 (권장)**:
  `entry: 'subwindow.js'`를 옵션으로 지정하고, 해당 파일에 `export default async function(context)`를 구현하면 내장 창과 독립 창 양쪽에서 동일한 UI 렌더링 로직을 공유할 수 있습니다:

```javascript
// subwindow.js
function renderViewer(container, context) {
  // 공통 UI 구성 코드
}

// 별도 OS 창으로 떴을 때 실행
export default async function(context) {
  renderViewer(context.container, context);
}

// 내장 창으로 떴을 때 실행
export async function openViewer(context) {
  context.ui.openSubWindow({
    id: 'my-viewer',
    title: '🧊 3D 뷰어',
    entry: 'subwindow.js',
    initialData: { folder: context.workspace.getCurrentFolder() },
    render(container, handle) {
      renderViewer(container, context);

      // 모드 폴더 변경 시 서브창 initialData 및 분리된 OS 창 실시간 갱신
      context.workspace.onDidChangeActiveFolder((newFolder) => {
        handle.setInitialData({ folder: newFolder });
        handle.postMessage({ type: 'CHANGE_FOLDER', folder: newFolder });
      });
    }
  });
}
```

---

#### `context.ui.openNativeWindow(options)`
서브 윈도우를 거치지 않고, 처음부터 메인 창과 분리된 순수 독립 OS 창을 열 때 사용합니다:

```typescript
const nativeWin = await context.ui.openNativeWindow({
  id: 'my-native-tool',
  title: '독립 OS 윈도우 도구',
  width: 900,
  height: 600,
  entry: 'subwindow.js', // 독립 창 실행 엔트리 스크립트
  initialData: { folder: '...' },
});

// 메인 창 ➔ 독립 창 실시간 메시지 전송
nativeWin.postMessage({ type: 'SYNC', time: Date.now() });

// 독립 창 ➔ 메인 창 메시지 수신
nativeWin.onMessage((msg) => {
  console.log('수신:', msg);
});
```

---

## 7. 메뉴바 및 사이드바 통합 API

#### `context.ui.registerMenuItem(options)`
상단 메뉴바의 **[플러그인]** 메뉴에 항목을 등록합니다:
- 플러그인이 메뉴 항목을 1개만 등록하면 직접 1단 메뉴 항목으로 추가됩니다.
- 2개 이상 등록하면 플러그인 이름의 서브메뉴(▶)로 자동 번들링됩니다.
```typescript
context.ui.registerMenuItem({
  label: '도구 열기…',
  shortcut: 'Ctrl+Shift+Z',
  action: () => openMyTool(context),
});
```

#### `context.ui.registerSidebarView(options)`
좌측 액티비티 바에 전용 탭 아이콘을 등록하고, 클릭 시 사이드바 패널을 표시합니다:
```typescript
context.ui.registerSidebarView({
  id: 'my-sidebar-panel',
  title: '내 도구 패널',
  icon: 'MOD',
  render(container) {
    const header = context.ui.createPanelHeader('사이드바 도구');
    container.append(header);
    return () => {
      // 패널 언마운트 정리
    };
  }
});
```

#### `context.ui.registerStatusBarItem(options)`
하단 상태표시줄에 클릭 가능한 상태 표시 위젯을 추가합니다 (`{ id, text, tooltip?, onClick? }`).

#### `context.ui.getTheme()` & `context.ui.onDidChangeTheme(listener)`
현재 에디터 테마(`'dark'` | `'light'`)를 반환하거나 테마 변경 이벤트를 실시간으로 감지합니다:
```typescript
const theme = context.ui.getTheme(); // 'dark' | 'light'
const unlistenTheme = context.ui.onDidChangeTheme(({ theme }) => {
  // 테마 전환 시 커스텀 Canvas 또는 SVG 차트 재렌더링
});
```

---

## 🔗 관련 문서
- 📖 [플러그인 시스템 전체 가이드 (Plugin-System)](Plugin-System)
- ⚙️ [코어 엔진 API 레퍼런스 (Plugin-API-Reference)](Plugin-API-Reference)
- 🤖 [외부 AI 플러그인 제작 지침서 (docs/AGENTS.md)](https://github.com/DPN-dpn/migoto-studio/blob/main/docs/AGENTS.md)

