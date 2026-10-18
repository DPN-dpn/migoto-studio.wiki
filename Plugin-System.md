# 플러그인 시스템 및 개발 가이드

Migoto Studio는 다양한 모딩 도구와 에셋 뷰어를 안전하게 추가하고 확장할 수 있는 독립형 플러그인 시스템을 갖추고 있습니다.

---

## 📌 목차
- [1. 아키텍처 및 철학](#1-아키텍처-및-철학)
- [2. 기본 내장 플러그인 (공식 참조 예제)](#2-기본-내장-플러그인-공식-참조-예제)
- [3. 플러그인 패키지 구조 및 매니페스트 (`plugin.json`)](#3-플러그인-패키지-구조-및-매니페스트-pluginjson)
- [4. 플러그인 기본 작성법](#4-플러그인-기본-작성법)
- [5. 플러그인 공식 API 상세 레퍼런스 (`context`)](#5-플러그인-공식-api-상세-레퍼런스-context)
  - [**1) 고수준 UI 빌더 API (`context.ui`)**](#1-고수준-ui-빌더-api-contextui)
  - [2) INI 문서 파싱 및 조작 API (`context.ini`)](#2-ini-문서-파싱-및-조작-api-contextini)
  - [3) 에디터 제어 API (`context.editor`)](#3-에디터-제어-api-contexteditor)
  - [4) 작업영역 및 파일 입출력 API (`context.workspace`)](#4-작업영역-및-파일-입출력-api-contextworkspace)
  - [5) 문법 린터 확장 API (`context.linter`)](#5-문법-린터-확장-api-contextlinter)
  - [6) 템플릿 등록 API (`context.templates`)](#6-템플릿-등록-api-contexttemplates)
  - [7) 영구 저장소 (`context.storage`)](#7-영구-저장소-contextstorage)
  - [8) 네트워크 요청 (`context.fetch`)](#8-네트워크-요청-contextfetch)
  - [9) 시스템 프로세스 실행 (`context.system`)](#9-시스템-프로세스-실행-contextsystem)

---

## 1. 아키텍처 및 철학

- **코어 탈종속화 (Decoupled Core)**:
  - 코어 에디터는 플러그인에 종속되지 않습니다. 모든 플러그인을 비활성화하더라도 파일 탐색기, 문법 린터, 키 입력 도우미, 파일 비교(Diff) 등 핵심 기능은 100% 온전하게 작동합니다.
- **공식 플러그인 API 및 UI 빌더 기반 개발**:
  - 원시 HTML 문자열이나 복잡한 저수준 DOM 조작을 탈피하고, Migoto Studio가 제공하는 선언적이고 타입 안전한 공식 API(`context.ui`, `context.editor` 등)를 통해 UI와 로직을 우아하게 구성할 수 있습니다.
- **자동 생명주기 및 리소스 정리**:
  - 플러그인이 비활성화되면 등록되었던 사이드바 탭, 상태바 위젯, 커스텀 에셋 뷰어가 자동으로 해제되어 메모리 누수 없이 깨끗하게 복구됩니다.
- **플러그인별 독립 격리 스토리지**:
  - 플러그인마다 분리된 네임스페이스의 저장소(`context.storage`)를 제공하여 설정값을 안전하게 영속화합니다.

---

## 2. 기본 내장 플러그인 (공식 참조 예제)

Migoto Studio 소스코드의 `default-plugins/` 디렉터리에는 실제 동작하는 5개의 플러그인이 모듈화되어 포함되어 있어, 새 플러그인 제작 시 완벽한 표준 참조 코드로 활용할 수 있습니다:

| 플러그인 | 위치 | 버전 | 설명 | 활용 API |
| :--- | :--- | :--- | :--- | :--- |
| **Python Runner** | `default-plugins/python-runner/` | `1.3.0` | 파이썬 자동화 스크립트 실행, 넓은 에디터 탭 및 사이드바 지원 (공식 파일 선택기 `createFilePicker` 적용) | `context.ui` (createFilePicker, Select, CodeEditor, Console, openTab, registerMenuItem), `context.system.exec` |
| **DDS / 텍스처 뷰어** | `default-plugins/asset-viewer/` | `1.3.0` | BC1~BC7, sRGB/Linear 감마 보정, 채널 필터링 지원 캔버스 뷰어 및 파일 선택기 | `context.editor.registerCustomViewer`, `context.ui.registerMenuItem`, `context.workspace.pickFile` |
| **AI Assistant** | `default-plugins/ai-assistant/` | `1.2.0` | INI 구조 분석, 스마트 섹션 교체, Google Gemini / OpenAI / Ollama 원클릭 연동 지원 AI 도구 | `context.ini`, `context.ui` (Card, registerMenuItem), `context.storage`, `context.fetch` |
| **커스텀 린트** | `default-plugins/custom-lint/` | `1.4.0` | 원본 3DMigoto ini에 없는 범용 XXMI 기본 규격 전담 (네임스페이스 선언/교차참조, 리소스 실재성 검사) | `context.linter.registerRule`, `context.linter.registerAllowedVariable`, `context.ui.registerMenuItem` |
| **ZZMI 지원** | `default-plugins/zzmi-support/` | `1.3.2` | ZZMI 전용 문법(슬롯픽스, WEngineFX) 및 TTL(Transparency Texture Lib) 반투명 라이브러리 구문·템플릿 지원 | `context.linter.registerAllowedResource`, `context.linter.registerAllowedVariable`, `context.linter.registerDiagnosticFilter`, `context.templates.registerTemplate`, `context.ui.openFormTab` |

### 💡 모딩 문법 플러그인 역할 분담 및 사후 보정 원칙
- **커스텀 린트 (`custom-lint`)**: 특정 게임이나 전용 라이브러리에 종속되지 않는 **순수 범용 XXMI 기본 문법**만을 전담합니다 (`namespace = ...`, `$\Namespace\Var`, `CommandList\Namespace\Action`, 모드 폴더 내 에셋 실재성). 외부 플러그인의 존재 여부와 무관하게 네임스페이스 미선언 시 독립적으로 경고를 생성합니다.
- **게임/라이브러리 전용 지원 플러그인 (예: `zzmi-support`)**: 특정 게임/라이브러리의 **특화 문법 및 템플릿**(`CommandList\ZZMI\...`, `Resource\ZZMI\...`, TTL 라이브러리의 `run = CommandList\TTL\Draw`, `$\TTL\alpha`, `Resource\TTL\TransparencyTex` 등)만을 전담합니다. 커스텀 린트가 먼저 네임스페이스 경고를 생성하더라도, ZZMI 플러그인이 **사후 진단 필터링(`context.linter.registerDiagnosticFilter`)** 을 통해 해당 경고를 가로채어 문제없는 정상 코드로 보정함으로써, 플러그인 간 직접적인 코드 결합 없이도 완벽한 모듈식 독립성을 유지합니다.

---

## 3. 플러그인 패키지 구조 및 매니페스트 (`plugin.json`)

플러그인은 독립된 디렉터리 또는 배포용 `.zip` 아카이브로 구성되며, 단일 파일 또는 다중 파일 구조를 모두 지원합니다.

### A. 단일 파일 구조
```
my-mod-plugin/
├── plugin.json       # 플러그인 메타데이터 매니페스트 (필수)
├── index.js          # 플러그인 실행 진입점 (ES Module)
├── icon.svg          # 플러그인 전용 아이콘 벡터 파일 (권장)
└── README.md         # 플러그인 설명 및 안내 문서 (권장)
```

### B. 다중 파일 분할 구조 (Multi-File Plugins - 번들러 불필요)
코드의 가독성과 모듈화를 위해 플러그인을 여러 개의 파일(`ui.js`, `constants.js`, `config.json`, `style.css` 등)로 분리하여 작성할 수 있습니다.  
Migoto Studio 코어의 **가상 모듈 링커(Virtual Module Linker)** 가 상대 경로 `import`(`import ... from './ui.js'`)를 런타임에 자동으로 해석하고 연결하므로, Vite나 esbuild 같은 별도의 번들러 빌드 없이 순수 JS/ESM으로 여러 파일에 코드를 나누어 작성할 수 있습니다.

```
my-advanced-plugin/
├── plugin.json       # 플러그인 매니페스트 (필수)
├── index.js          # 메인 진입점 (activate / deactivate export)
├── ui.js             # UI 빌더 및 컴포넌트 뷰 로직
├── constants.js      # 상수 및 기본값 정의
├── config.json       # JSON 설정 데이터 (import config from './config.json' 지원)
├── style.css         # 플러그인 전용 스타일 (import './style.css' 시 자동 주입 및 언로드 시 자동 정리)
└── icon.svg          # 플러그인 아이콘
```

### `plugin.json` 작성 규격
```json
{
  "id": "my-mod-tool",
  "name": "내 커스텀 모드 도구",
  "version": "1.0.0",
  "description": "3DMigoto 모드 개발을 지원하는 커스텀 플러그인입니다.",
  "author": "ModderName",
  "icon": "icon.svg",
  "category": "tools",
  "location": "좌측 사이드바 탭",
  "main": "index.js"
}
```

- `id`: 고유 식별자 (영문 소문자, 숫자, 하이픈 권장, 기존 플러그인과 중복 불가)
- `name`: 화면에 표시될 플러그인 이름
- `version`: 시맨틱 버전 (예: `1.0.0`)
- `description`: 플러그인 설명
- `author`: 제작자 이름
- `icon`: 액티비티 바 및 플러그인 목록에 표시될 아이콘. 외부 의존 없이 플러그인 폴더 하나로 완결되도록 아래 형태를 지원합니다:
  - **자체 아이콘 파일 (권장)**: `icon.svg` (플러그인 폴더 내 `icon.svg` 벡터 파일이 자동으로 인식 및 로드됨)
  - **직접 입력한 SVG 마크업**: `<svg viewBox="0 0 24 24" ...>...</svg>`
  - **이모지 및 텍스트 약어**: 이모지 문자열 또는 2~3글자 영문 텍스트
- `category`: `tools` | `assets` | `ai` | `general`
- `main`: 진입점 스크립트 파일명 (생략 시 `index.js`, `plugin.js`, `main.js` 순으로 자동 탐색)

---

## 4. 플러그인 기본 작성법

플러그인은 `activate`와 `deactivate` 생명주기 함수를 가진 객체를 `default`로 export합니다.

### 1) TypeScript 환경 (`definePlugin`)
TypeScript로 플러그인을 제작할 때는 `definePlugin` 헬퍼 함수를 사용하여 완전한 타입 추론과 자동 완성을 지원받을 수 있습니다:

```typescript
import { definePlugin, type PluginContext } from './api';

export default definePlugin({
  activate(context: PluginContext) {
    context.ui.showToast('플러그인이 성공적으로 로드되었습니다.', 'info');
  },
  deactivate() {
    // 플러그인 비활성화 시 정리 작업 (필요한 경우)
  }
});
```

### 2) JavaScript 환경 (바닐라 JS)
```javascript
export default {
  activate(context) {
    context.ui.showToast('플러그인이 성공적으로 로드되었습니다.', 'info');
  },
  deactivate() {
    // 정리 작업
  }
};
```

### 3) 다중 파일 모듈 분할 환경 (Multi-File ESM - 번들러 불필요)
플러그인 규모가 커질 경우, Vite나 esbuild 같은 외부 번들러 없이 순수 JS/ESM 규격으로 기능별 모듈을 분리하여 작성할 수 있습니다. 에디터 내부의 **가상 모듈 링커(Virtual Module Linker)** 가 상대 경로를 런타임에 자동으로 해석하고 연결합니다.

```javascript
// constants.js
export const DEFAULT_KEY = 'VK_F4';
export const DEFAULT_TYPE = 'cycle';
```

```javascript
// ui.js
import { DEFAULT_KEY, DEFAULT_TYPE } from './constants.js';
import config from './config.json';
import './style.css'; // 플러그인 로드 시 자동 스타일 주입

export function openWizardTab(context) {
  context.ui.openFormTab({
    id: 'my-wizard-tab',
    title: '모드 설정 마법사',
    icon: '🧩',
    config: {
      title: '토글 키 설정',
      fields: [
        { id: 'section', label: '섹션명', type: 'text', default: 'KeyToggleOutfit', required: true },
        { id: 'key', label: '단축키', type: 'key', default: DEFAULT_KEY, required: true },
        { id: 'type', label: '모드', type: 'select', default: DEFAULT_TYPE, options: ['cycle', 'hold'] },
      ],
      onSubmit: (values) => {
        context.ini.upsertSection(values.section, { key: values.key, type: values.type });
        context.ui.showToast(`[${values.section}] 섹션이 저장되었습니다!`, 'info');
      },
    },
  });
}
```

```javascript
// index.js
import { openWizardTab } from './ui.js';

export default {
  activate(context) {
    context.ui.registerMenuItem({
      label: '마법사 열기',
      shortcut: 'Ctrl+Shift+Z',
      action: () => openWizardTab(context),
    });
    context.ui.showToast(`${context.manifest.name} 활성화됨`, 'info');
  },
  deactivate() {}
};
```

---

## 5. 플러그인 공식 API 상세 레퍼런스 (`context`)

플러그인 `activate(context)` 함수로 전달되는 `context` 객체는 에디터, UI, 작업영역, 시스템 프로세스를 제어할 수 있는 고수준 메서드를 제공합니다.

### 1) 고수준 UI 빌더 API (`context.ui`)

Migoto Studio 내장 스타일 체계와 연동되어 일관된 디자인의 UI 요소를 간결하게 생성합니다:

> [!TIP]
> **컴포넌트 최상위 엘리먼트 통일 표준 (`.element` 및 `.getElement()`, `context.ui.toElement`)**
> * 모든 UI 빌더 컴포넌트(`createInput`, `createNumberInput`, `createSelect`, `createKeyInput`, `createSplitView`, `createScrollContainer`, `createCard` 등)는 **라벨을 포함한 최상위 DOM 요소를 항상 `.element` 속성 및 `.getElement()` 메서드로 통일 제공**합니다. (기존 `.row`, `.container`도 100% 하위 호환됩니다.)
> * `createRow`, `createColumn`, `createGrid`, `createCard`, `createScrollContainer`, `createSplitView`, `createTabs`, `createCollapsible`의 `children`/`content` 배열에는 DOM 요소뿐만 아니라 **위젯 인스턴스 자체를 그대로 전달**할 수 있습니다. 코어가 `toElement()`를 통해 자동으로 최상위 엘리먼트를 언래핑하여 DOM에 부착합니다.

> [!NOTE]
> **표준 폼 유효성 검사 및 에러 피드백 API (`setError`, `clearError`, `hasError`)**
> * 입력 컴포넌트(`createInput`, `createNumberInput`, `createSelect`, `createKeyInput`, `createSearchInput`, `createFilePicker`)는 모두 표준 에러 검증 메서드를 제공합니다:
>   * `widget.setError('이미 존재하는 섹션명입니다.')`: 필드에 빨간색 테두리와 포커스 링, 하단 경고 메시지(`⚠️`)를 즉시 띄웁니다.
>   * `widget.clearError()`: 에러 상태 및 메시지를 제거하고 원래 스타일로 복원합니다.
>   * `widget.hasError()`: 현재 에러 상태인지 여부(`boolean`)를 확인합니다.

#### `context.ui.createPanelHeader(title: string)`
- **반환값**: `HTMLElement`
- 패널 상단 표준 섹션 헤더를 생성합니다.

#### `context.ui.createSelect(options)`
- **매개변수**:
  - `label?: string`: 폼 라벨
  - `options: Array<string | { value: string, label: string }>`: 선택 목록
  - `value?: string`: 초기 선택값
  - `onChange?: (value: string) => void`: 값 변경 콜백
- **반환값**: `{ element, row, select, getValue(): string, setValue(val: string): void, setError(msg: string): void, clearError(): void, hasError(): boolean, getElement(): HTMLElement }`

#### `context.ui.createInput(options)`
- **매개변수**:
  - `label?: string`: 폼 라벨
  - `type?: string`: 인풋 타입 (기본 `text`, `password` 등)
  - `placeholder?: string`: 플레이스홀더
  - `value?: string`: 초기 입력값
  - `onInput?: (value: string) => void`: 입력 콜백
- **반환값**: `{ element, row, input, getValue(): string, setValue(val: string): void, setError(msg: string): void, clearError(): void, hasError(): boolean, getElement(): HTMLElement }`

#### `context.ui.createCheckbox(options)`
- **매개변수**:
  - `label: string`: 체크박스 라벨
  - `checked?: boolean`: 초기 체크 상태
  - `onChange?: (checked: boolean) => void`: 상태 변경 콜백
- **반환값**: `{ row, checkbox, isChecked(): boolean, setChecked(c: boolean): void }`

#### `context.ui.createButton(options)`
- **매개변수**:
  - `text: string`: 버튼 텍스트
  - `variant?: 'primary' | 'secondary' | 'small' | 'danger'`: 버튼 스타일 (기본 `secondary`)
  - `disabled?: boolean`: 비활성화 여부
  - `onClick?: (e: MouseEvent) => void | Promise<void>`: 클릭 이벤트 핸들러
- **반환값**: `HTMLButtonElement`

#### `context.ui.createButtonRow(buttons: HTMLElement[])`
- **반환값**: `HTMLElement`
- 여러 버튼을 가로로 정렬하는 버튼 바 레이아웃 컨테이너를 생성합니다.

#### `context.ui.createCodeEditor(options)`
- **매개변수**:
  - `label?: string`: 에디터 상단 라벨
  - `value?: string`: 초기 코드 내용
  - `placeholder?: string`: 안내 문구
  - `rows?: number`: 초기 행 수
  - `onInput?: (value: string) => void`: 내용 변경 콜백
- **반환값**: `{ container, textarea, getValue(): string, setValue(val: string): void }`

#### `context.ui.createConsole(options)`
- **매개변수**:
  - `title?: string`: 콘솔 제목 (기본 `Console`)
  - `placeholder?: string`: 비어있을 때 표시할 안내 문구
  - `onClear?: () => void`: 콘솔 지우기 버튼 클릭 콜백
- **반환값**:
  - `container`: 전체 컨테이너 요소
  - `output`: 텍스트 출력 프리뷰 요소
  - `append(text: string)`: 콘솔 끝에 로그 추가 및 자동 스크롤
  - `set(text: string)`: 콘솔 내용 전체 치환
  - `clear()`: 콘솔 내용 비우기

#### `context.ui.createDetails(options)`
- **매개변수**:
  - `summary: string`: 접이식 요약 제목
  - `children?: HTMLElement[]`: 내부에 포함할 자식 요소 배열
  - `open?: boolean`: 초기 펼침 여부
- **반환값**: `HTMLDetailsElement`

#### `context.ui.createChatMessage(options)`
- **매개변수**:
  - `role: 'user' | 'assistant'`: 발화자 역할
  - `badge: string`: 역할 배지 텍스트 (예: `USER`, `AI`)
  - `content: string`: 메시지 본문 (마크다운 코드 블록 ` ``` ` 지원)
  - `onInsertCode?: (code: string) => void`: 코드 블록 내 '에디터에 삽입' 버튼 클릭 시 콜백
  - `onCopyCode?: (code: string) => void`: 코드 블록 내 '복사' 버튼 클릭 시 콜백
#### `context.ui.createBadge(options)`
- **매개변수**: `text: string` 또는 `{ text: string, variant?: 'accent' | 'muted' | 'success' | 'warning' | 'danger' | 'info', icon?: string, monospace?: boolean, title?: string, className?, style? }`
- **반환값**: `BadgeInstance & HTMLElement` (`{ element, setText(text), getText(), setVariant(variant), getVariant() }`)
- **특징**: 단축키(`VK_F4`), 조건문(`$arm == 0`), 파트 상태 등을 표시하는 인라인 배지 위젯입니다. 고정폭(monospace) 폰트와 테마 컬러가 자동 적용되며, HTMLElement로 직접 부모에 append하거나 동적 텍스트/스타일 제어가 가능합니다.

#### `context.ui.createCodeBlock(options)`
- **매개변수**: `code: string` 또는 `{ code: string, language?: string, copyable?: boolean, maxHeight?: number | string, wrap?: boolean, className?, style? }`
- **반환값**: `CodeBlockInstance` (`{ element, container, pre, getCode(), setCode(code) }`)
- **특징**: INI 코드나 결과 미리보기를 위한 전용 코드 블록 위젯입니다. 테마 다크 배경과 가로 스크롤, 우측 상단 '복사' 버튼이 기본 탑재되어 있습니다.

#### `context.ui.createListItem(options)`
- **매개변수**: `{ title: string, subtitle?: string, badge?: string | HTMLElement | BadgeOptions, selected?: boolean, disabled?: boolean, onClick?: () => void, actions?: HTMLElement[], className?, style? }`
- **반환값**: `ListItemInstance` (`{ element, setSelected(bool), isSelected(), setTitle(t), setSubtitle(s), setBadge(b) }`)
- **특징**: 토글 키 목록, 메쉬 부위 목록, 드로우콜 목록 등을 위한 표준 2행 리스트 아이템입니다. 마우스 호버, 선택 시 하이라이트 테두리, 우측 배지 및 클릭 이벤트를 기본 탑재합니다.

#### `context.ui.createProgressBar(options?)`
- **매개변수**:
  - `value?: number`: 현재 진행값 (기본 0)
  - `max?: number`: 최대값 (기본 100)
  - `label?: string`: 진행률 바 상단 라벨
- **반환값**:
  - `container`: 전체 컨테이너 요소
  - `setProgress(val: number, max?: number)`: 진행률 수치 변경 및 애니메이션 갱신
  - `setLabel(text: string)`: 라벨 텍스트 변경

#### `context.ui.createSplitView(options)`
- **매개변수**:
  - `direction?: 'horizontal' | 'vertical'`: 분할 방향 (기본값: `'horizontal'`. 좌우 분할 또는 상하 분할)
  - `first?: HTMLElement`, `second?: HTMLElement`: 좌/우 또는 상/하 패널에 배치할 기본 요소
  - `initialSize?: number | string`: 첫 번째 패널의 초기 크기 (예: `260`, `'260px'`, `'40%'`)
  - `minFirstSize?: number`, `minSecondSize?: number`: 각 패널의 최소 크기 (px, 기본값: `50`)
  - `resizable?: boolean`: 마우스 드래그를 통한 크기 조절 허용 여부 (기본값: `true`)
  - `storageKey?: string`: 사용자가 조절한 크기를 `localStorage`에 자동 영구 보존할 고유 키
  - `onResize?: (firstSize: number, secondSize: number) => void`: 크기 변경 콜백
- **반환값**: `{ container, firstPane, secondPane, splitter, setSize(size), getSize(), reset(), dispose() }`
- **특징**: 마우스 드래그를 통한 실시간 패널 크기 조절, 스플리터 더블 클릭 시 초기 크기 복원, 커스텀 테마 리사이저 바를 완벽 지원합니다. 각 패널(`firstPane`, `secondPane`) 및 루트 컨테이너, 리사이저 바 모두 코어 차원에서 `display: flex; height: 100%; flex: 1 1 0%; align-items: stretch; overflow: hidden; min-height: 0;`가 기본 보장되어, 내부 내용물 분량에 관계없이 뷰포트나 탭 패널 전체 높이에 맞추어 완벽하게 늘어납니다.

#### `context.ui.createRow(options)`
- **매개변수**: `{ children?, gap?: number | string, align?: 'start'|'center'|'end'|'stretch', justify?: 'start'|'center'|'end'|'space-between', wrap?: boolean, className?, style? }`
- **반환값**: `HTMLElement`
- 가로 방향 Flexbox 레이아웃 컨테이너를 생성합니다.

#### `context.ui.createColumn(options)`
- **매개변수**: `{ children?, gap?: number | string, align?: 'start'|'center'|'end'|'stretch', justify?: 'start'|'center'|'end'|'space-between', fill?: boolean, className?, style? }`
- **반환값**: `HTMLElement`
- 세로 방향 Flexbox 레이아웃 컨테이너를 생성합니다. `fill: true` 설정 시 `flex: 1 1 0%`, `min-height: 0`, `overflow: hidden`이 자동 부여되어 상단 툴바와 함께 배치된 내부 스크롤 컨테이너(`createScrollContainer`)나 탭(`createTabs`)이 화면 밖으로 넘치지 않고 정확히 뷰포트에 구속되어 스크롤바가 정상 동작합니다.

#### `context.ui.createGrid(options)`
- **매개변수**: `{ columns?: number | string, gap?: number | string, children?, className?, style? }`
- **반환값**: `HTMLElement`
- 2단 또는 다단 Grid 레이아웃 컨테이너를 생성합니다.

#### `context.ui.createDivider(options?)`
- **매개변수**: `{ vertical?: boolean, margin?: number | string, className? }`
- **반환값**: `HTMLElement`
- 수평 또는 수직 구분선 요소를 생성합니다.

#### `context.ui.createScrollContainer(options)`
- **매개변수**:
  - `content?: HTMLElement | HTMLElement[]`: 초기 스크롤 내용물
  - `direction?: 'vertical' | 'horizontal' | 'both'`: 스크롤 방향 (기본값: `'vertical'`)
  - `maxHeight?: number | string`: 최대 높이 제한 (생략 시 `flex: 1 1 0%`, `height: 100%` 자동 적용)
  - `height?: number | string`: 컨테이너 높이
  - `flex?: number | string`: Flex 축소/팽창 비율
  - `style?: Partial<CSSStyleDeclaration>`: 추가 인라인 스타일
  - `autoScroll?: boolean`: `append` 시 자동으로 스크롤 하단 이동 여부
- **반환값**: `{ container, content, append(...items), clear(), scrollToTop(smooth?), scrollToBottom(smooth?), getScrollTop(), setScrollTop(val) }`
- **특징**: `flex: 1 1 0%`, `min-height: 0`, `scrollbar-gutter: stable`, `scrollbar-width: thin` 및 **전용 WebKit 테마 스크롤바(`::-webkit-scrollbar`)**가 코어에 기본 내장되어 있어, 별도의 보조 CSS나 `!important` 없이도 패널 내부에서 뷰포트에 맞추어 자연스럽게 스크롤바가 상시 가시화됩니다.

#### `context.ui.createTabs(options)`
- **매개변수**:
  - `tabs: Array<{ id: string, label: string, icon?: string, badge?: string, content: HTMLElement, disabled?: boolean }>`: 탭 정의 목록
  - `defaultTab?: string`: 초기 활성 탭 ID (기본값: 첫 번째 탭)
  - `className?: string`: 커스텀 CSS 클래스
  - `onChange?: (tabId: string) => void`: 탭 전환 이벤트 콜백
- **반환값**: `{ container, tabNav, tabContent, switchTab(tabId), getActiveTab(): string, setTabBadge(tabId, badge?), setTabDisabled(tabId, disabled) }`
- **특징**: 플러그인 전용 탭이나 사이드바 내에서 하위 카테고리/섹션을 매끄럽게 전환할 수 있는 인라인 탭 컴포넌트입니다. 탭 컨테이너와 패널 전체에 `flex: 1 1 0%`, `min-height: 0`, `height: 100%`, `overflow: hidden`이 적용되어 자식 스크롤 요소의 크기 단절 현상이 없습니다.

#### `context.ui.createCollapsible(options)`
- **매개변수**:
  - `title: string`: 아코디언 헤더 제목
  - `subtitle?: string`: 헤더 부제목
  - `badge?: { text: string, variant?: 'neutral' | 'info' | 'success' | 'warning' | 'danger' }`: 헤더 배지
  - `defaultOpen?: boolean`: 초기 펼침 상태 (기본값: `true`)
  - `content: HTMLElement | HTMLElement[]`: 본문 내용 요소
  - `headerActions?: HTMLElement[]`: 헤더 우측 액션 버튼들
  - `className?: string`: 커스텀 CSS 클래스
  - `onToggle?: (isOpen: boolean) => void`: 접기/펼치기 콜백
- **반환값**: `{ container, header, body, toggle(), open(), close(), isOpen(): boolean, setTitle(title: string) }`
- **특징**: 화살표 인디케이터 클릭 애니메이션과 시각적 그룹화를 제공하는 아코디언 접기/펼치기 컴포넌트입니다.

#### `context.ui.createSegmentedControl(options)`
- **매개변수**:
  - `label?: string`: 상단/좌측 라벨
  - `options: Array<{ value: string, label: string, icon?: string, disabled?: boolean }>`: 선택 옵션 목록
  - `value?: string`: 초기 선택값 (기본값: 첫 번째 옵션)
  - `className?: string`: 커스텀 CSS 클래스
  - `disabled?: boolean`: 전체 비활성화 여부
  - `onChange?: (value: string) => void`: 값 변경 콜백
- **반환값**: `{ row, container, getValue(): string, setValue(value: string), setDisabled(disabled: boolean) }`
- **특징**: 라디오 버튼보다 훨씬 직관적이고 현대적인 알약(Pill) 스타일의 옵션 선택 세그먼트 컨트롤입니다 (예: 순환/홀드 모드 전환).

#### `context.ui.createSearchInput(options)`
- **매개변수**:
  - `placeholder?: string`: 플레이스홀더 텍스트
  - `value?: string`: 초기 검색어
  - `debounceMs?: number`: 타이핑 디바운스 대기 시간 (ms, 기본값: `200`)
  - `className?: string`: 커스텀 CSS 클래스
  - `onSearch?: (query: string) => void`: 디바운스 적용 검색 콜백
  - `onClear?: () => void`: 초기화 콜백
- **반환값**: `{ container, input, clearBtn, getValue(): string, setValue(val: string, triggerSearch?: boolean), clear(), focus() }`
- **특징**: 검색 돋보기 아이콘, 실시간 입력 디바운스 최적화, 텍스트가 있을 때만 노출되는 원클릭 지우기(✕) 버튼이 통합된 검색 입력 위젯입니다.

#### `context.ui.createFilePicker(options)`
- **매개변수**:
  - `label?: string`: 입력 필드 라벨
  - `placeholder?: string`: 경로 플레이스홀더
  - `value?: string`: 초기 파일 경로
  - `buttonText?: string`: 버튼 텍스트 (기본값: `'찾아보기…'`)
  - `filter?: string`: 파일 확장자 필터 (선택)
  - `className?: string`: 커스텀 CSS 클래스
  - `onChange?: (path: string) => void`: 경로 변경 콜백
  - `onBrowse?: () => Promise<string | null> | string | null`: 커스텀 탐색 핸들러 (생략 시 기본 플랫폼 파일 선택 대화상자 호출)
- **반환값**: `{ row, input, browseBtn, getValue(): string, setValue(val: string), focus() }`
- **특징**: 텍스트 경로 입력창과 [찾아보기…] 버튼이 결합되어 에디터 네이티브 파일 열기 대화상자와 직접 연동됩니다.

#### `context.ui.createNumberInput(options)`
- **매개변수**:
  - `label?: string`: 입력 필드 라벨
  - `value?: number`: 초기 숫자값 (기본값: `0`)
  - `min?: number`: 최소값 제한
  - `max?: number`: 최대값 제한
  - `step?: number`: 증감 단위 (기본값: `1`)
  - `precision?: number`: 소수점 표기 자릿수
  - `integerOnly?: boolean`: 정수만 허용 여부
  - `placeholder?: string`: 플레이스홀더
  - `disabled?: boolean`: 비활성화 여부
  - `className?: string`: 커스텀 CSS 클래스
  - `onChange?: (value: number) => void`: 값 변경 콜백
- **반환값**: `{ element, row, container, input, btnDec, btnInc, getValue(): number, setValue(val: number): void, setDisabled(disabled: boolean): void, focus(): void, setError(msg: string): void, clearError(): void, hasError(): boolean, getElement(): HTMLElement }`
- **특징**: `[◀] [ 0.50 ] [▶]` 형태의 직관적인 좌우 증감 스텝퍼 버튼, 마우스 휠 스크롤 증감, 버튼 길게 누르기(Long Press) 연속 가속 증감, `min`/`max` 범위 및 `precision` 자릿수 자동 보정이 내장된 정밀 숫자 입력 위젯입니다. 라벨과 위젯 전체를 포함하는 최상위 `.element`를 제공하여 `createRow`나 `children`에 바로 넘길 수 있으며, `setError`를 통한 인라인 유효성 검사 경고를 지원합니다.

#### `context.ui.attachTooltip(element, options)`
- **매개변수**:
  - `element: HTMLElement`: 툴팁을 연결할 대상 DOM 요소
  - `options: string | { text: string, position?: 'top' | 'bottom' | 'left' | 'right', delayMs?: number, maxWidth?: number | string }`: 툴팁 텍스트 또는 상세 설정
- **반환값**: `() => void` (툴팁 이벤트 리스너 해제 함수)
- **특징**: 마우스 호버 시 뷰포트 경계를 인식하여 위치가 자동 보정되는 부드러운 다크/라이트 테마 플로팅 툴팁입니다.

#### `context.ui.createDropZone(options)`
- **매개변수**:
  - `label?: string`: 메인 안내 문구 (기본값: `'파일을 이곳에 드롭하세요'`)
  - `sublabel?: string`: 보조 안내 문구
  - `icon?: string`: 드롭존 아이콘 (기본값: `'📁'`)
  - `accept?: string[]`: 허용할 파일 확장자 목록 (예: `['.dds', '.ini']`)
  - `className?: string`: 커스텀 CSS 클래스
  - `onDrop?: (files: File[]) => void`: 드래그 앤 드롭 완료 콜백
  - `onClick?: () => void`: 클릭 시 동작 (생략 시 기본 파일 선택 대화상자)
- **반환값**: `{ container, labelEl, sublabelEl, iconEl, setLabel(label: string, sublabel?: string), dispose() }`
- **특징**: 마우스 드래그 진입 시 테마 액센트 컬러로 점선 테두리가 활성화되며, 지정한 확장자 필터링을 거친 파일 배열을 콜백으로 전달합니다.

#### `context.ui.createBadge(options)`
- **매개변수**: `string | { text: string, variant?: 'accent' | 'muted' | 'success' | 'warning' | 'danger' | 'info', icon?: string, monospace?: boolean, className?: string }`
- **반환값**: `{ element, setText(text), setVariant(variant), getElement(): HTMLElement }`
- **특징**: 단축키(`VK_F4`), 조건문(`$arm == 0`), 플러그인 상태값 등을 고정폭(monospace) 폰트와 테마 배지로 표시합니다. 단순 텍스트(`createBadge('v1.0')`) 또는 옵션 객체를 전달할 수 있습니다.

#### `context.ui.createCodeBlock(options)`
- **매개변수**:
  - `code: string`: 표시할 원본 코드 문자열
  - `copyable?: boolean`: 원클릭 클립보드 복사 버튼 내장 여부 (기본값: `true`)
  - `maxHeight?: number | string`: 최대 높이 (생략 시 무제한, 스크롤 지원)
  - `wrap?: boolean`: 긴 라인 자동 줄바꿈 여부 (기본값: `false`)
  - `className?: string`: 커스텀 CSS 클래스
- **반환값**: `{ element, container, pre, getCode(): string, setCode(code: string), getElement(): HTMLElement }`
- **특징**: INI 구문이나 스크립트 코드 스니펫을 테마 다크 배경과 가로 스크롤로 깔끔하게 렌더링하며, 우측 상단 '복사' 버튼 클릭 시 클립보드 복사 및 '복사됨 ✓' 상태 전환이 기본 지원됩니다.

#### `context.ui.createListItem(options)`
- **매개변수**:
  - `title: string`: 아이템 메인 제목
  - `subtitle?: string`: 부제목/설명
  - `badge?: string | HTMLElement | BadgeOptions`: 우측 배지
  - `actions?: HTMLElement[]`: 우측 액션 버튼들
  - `selected?: boolean`: 초기 선택 하이라이트 여부 (기본값: `false`)
  - `disabled?: boolean`: 비활성화 여부
  - `className?: string`: 커스텀 CSS 클래스
  - `onClick?: () => void`: 클릭 콜백
- **반환값**: `{ element, setSelected(selected: boolean), isSelected(): boolean, setTitle(title: string), setSubtitle(sub?: string), setBadge(badge?), getElement(): HTMLElement }`
- **특징**: 모딩 도구의 토글 키 목록, 메쉬 부품 목록, 드로우콜 목록, 템플릿 목록 등을 구현할 수 있는 고수준 리스트 아이템입니다. 마우스 호버, 선택 시 하이라이트 테두리, 제목/설명 2행 레이아웃을 기본 탑재합니다.

#### `context.ui.createTable(options)`
- **매개변수**:
  - `headers: string[]`: 테이블 컬럼 헤더 목록
  - `rows?: Array<Array<string | HTMLElement>>`: 초기 행 데이터 배열
- **반환값**:
  - `container`: 전체 테이블 스크롤 컨테이너
  - `setRows(rows)`: 전체 테이블 데이터 치환
  - `addRow(row)`: 단일 행 추가
  - `clear()`: 모든 행 제거

#### `context.ui.createKeyInput(options)`
- **매개변수**:
  - `label?: string`: 입력창 라벨
  - `value?: string`: 초기 키 바인딩 문자열 (예: `'no_modifiers alt VK_F4'`)
  - `placeholder?: string`: 플레이스홀더 (기본값: `'예: no_modifiers VK_F4'`)
  - `description?: string`: 하단 도움말 설명 문구
  - `onChange?: (rawKey: string, details?: { raw: string, display: string, tokens: string[] }) => void`: 키 값 변경 콜백. 두 번째 인자로 UI 표시용 정제 문자열(`display`)과 토큰 배열을 함께 전달
- **반환값**: `{ element, row, input, getValue(): string, setValue(val: string): void, getDisplayValue(): string, setError(msg: string): void, clearError(): void, hasError(): boolean, getElement(): HTMLElement }`
- **특징**: 직접 텍스트 입력 외에도 내장된 **[⌨️ 감지]** 버튼을 통해 사용자가 키보드를 누르면 수식키(`Ctrl`, `Alt`, `Shift`)와 3DMigoto 가상 키(`VK_*`)를 실시간으로 자동 캡처하여 완성해 줍니다. `.getDisplayValue()`를 호출하면 부정키(`no_*`)가 제거된 깔끔한 화면 표시용 텍스트(`Alt + F4`)를 즉시 얻을 수 있으며, `setError`를 통한 인라인 유효성 피드백을 지원합니다.

#### `context.ui.createCard(options)`
- **매개변수**:
  - `title?: string`: 카드 제목
  - `subtitle?: string`: 카드 부제목/설명
  - `badge?: string`: 우측 상단 배지 텍스트
  - `content?: HTMLElement | HTMLElement[]`: 카드 본문 요소들
  - `actions?: HTMLElement[]`: 카드 우측 상단 또는 하단에 배치할 액션 버튼들
- **반환값**: `HTMLElement`
- 플러그인 전용 탭이나 사이드바에서 시각적 그룹화를 제공하는 스타일 카드를 생성합니다.

#### `context.ui.createForm(config)`
- **매개변수**: `FormConfig`
  - `title?: string`: 폼 제목
  - `description?: string`: 폼 상단 안내 문구
  - `fields: FormFieldDef[]`: 입력 필드 정의 목록
    - `id: string`: 필드 고유 키
    - `type: 'text' | 'number' | 'select' | 'checkbox' | 'key' | 'textarea' | 'color'`: 필드 유형
    - `label: string`: 필드 라벨
    - `default?: any`: 기본값
    - `placeholder?: string`: 안내 문구
    - `description?: string`: 필드 부가 설명
    - `options?: Array<string | { value: string, label: string }>`: `select` 유형 전용 목록
    - `min?: number`, `max?: number`, `step?: number`, `precision?: number`, `integerOnly?: boolean`: `number` 유형 범위 및 정밀도 (좌우 증감 스텝퍼 버튼 기본 연동)
    - `required?: boolean`: 필수 입력 여부
  - `submitLabel?: string`: 제출 버튼 문구 (기본값: `'적용'`)
  - `showReset?: boolean`: 초기화 버튼 표시 여부
  - `onSubmit?: (values: Record<string, any>) => void | Promise<void>`: 적용 버튼 클릭 콜백
- **반환값**: `FormInstance`
  - `container: HTMLElement`: 폼 렌더링 컨테이너
  - `getValues(): Record<string, any>`: 전체 필드 현재값 추출
  - `setValues(values: Partial<Record<string, any>>)`: 값 프로그래밍 방식 설정
  - `reset()`: 기본값으로 리셋
  - `validate(): boolean`: 유효성 검사

### 💡 플러그인 UI 레이아웃 및 폼 반응형 표준 규칙 (코어 기본 탑재)
1. **Flex & Split 계층의 높이 100% 자동 방어**:
   - `createSplitView` 컨테이너 및 좌/우 패널(`firstPane`, `secondPane`), `createTabs` 패널 컨테이너는 코어 차원에서 `height: 100% !important; min-height: 0 !important; min-width: 0 !important; overflow: hidden !important; display: flex !important; flex-direction: column !important;`가 기본 강제됩니다.
   - 스플릿 내부나 탭 내부에 `createScrollContainer`나 `createColumn`을 배치해도 높이를 잃지 않고 뷰포트에 맞추어 자연스럽게 스크롤바가 작동합니다.
2. **모든 폼 컨트롤의 너비 100% 자동 반응 (`min-width: 0`)**:
   - `createSelect`, `createInput`, `createNumberInput`, `createSearchInput` 등 모든 폼 위젯의 외곽 래퍼 및 내부 입력 엘리먼트에 `width: 100%; max-width: 100%; min-width: 0; box-sizing: border-box; text-overflow: ellipsis;`가 기본 내장됩니다.
   - 좁은 스플릿 패널이나 `createRow` 내부에 배치해도 긴 텍스트로 인해 부모 너비를 뚫고 나가 옆 요소를 찌그러뜨리지 않습니다.
3. **컴포넌트 외곽 마진 제로화 (Gap 기반 정렬 표준화)**:
   - 모든 위젯은 기본적으로 `margin: 0`을 유지합니다. 요소 간 여백은 부모 컨테이너(`createColumn({ gap: 8 })`, `createRow({ gap: 6 })`)의 `gap` 속성에 의해서만 일관되게 제어되므로 패널 최상단 위젯의 불필요한 위쪽 들뜸 현상이 발생하지 않습니다.

---

### 2) UI 통합 API (`context.ui`)

- **`context.ui.registerSidebarView(options)`**
  - 좌측 액티비티 바에 전용 탭을 등록하고 클릭 시 표시될 사이드바 패널을 연결합니다:
  ```typescript
  context.ui.registerSidebarView({
    id: 'my-tool',
    title: '내 모드 도구',
    icon: 'MOD',
    render(container) {
      const header = context.ui.createPanelHeader('내 도구 패널');
      container.append(header);
      return () => {
        // 패널 언마운트 시 정리 로직 (선택 사항)
      };
    }
  });
  ```
- **`context.ui.showModal(title, render)`**
  - 화면 중앙에 커스텀 모달 다이얼로그를 엽니다:
  ```typescript
  context.ui.showModal('고급 설정', (container, close) => {
    const btn = context.ui.createButton({
      text: '닫기',
      onClick: () => close()
    });
    container.append(btn);
  });
  ```
- **`context.ui.showToast(message, type?)`**
  - 우측 상단에 알림 토스트를 출력합니다 (`type`: `'info'` | `'warn'` | `'error'`).
- **`context.ui.registerStatusBarItem(options)`**
  - 하단 상태바에 클릭 가능한 버튼 항목을 추가합니다 (`{ id, text, tooltip?, onClick? }`).
- **`context.ui.openTab(options)`**
  - 사이드바 공간이 좁거나 전용 GUI/에셋 뷰어 작업 공간이 필요할 때 메인 에디터 영역에 독립된 탭을 생성하고 포커스합니다:
  ```typescript
  const tab = context.ui.openTab({
    id: 'my-custom-tab',
    title: '모드 캔버스',
    icon: '🎮',
    render(container) {
      container.innerHTML = `<div style="padding: 24px;">커스텀 GUI 화면</div>`;
      return () => {
        // 탭이 닫힐 때 리소스 정리
      };
    }
  });
  ```
  - 동일한 `id`로 재호출 시 중복 생성되지 않고 기존 탭으로 안전하게 전환됩니다.
  - **작업 상태 영구 보존**: 탭 간 전환 시(예: INI 에디터나 다른 플러그인 탭으로 이동했다 돌아올 때) DOM 트리를 파괴하지 않고 상태를 완벽히 유지하므로, 입력 중이던 텍스트/숫자 필드, 드롭다운 선택값, 스크롤 위치 및 에디터 커서가 휘발되지 않고 그대로 보존됩니다.
- **`context.ui.openFormTab(options)`**
  - 선언형 폼 스키마(`FormConfig`)를 전달받아 메인 에디터 영역에 테마 스타일이 완비된 고품질 GUI 폼 탭을 즉시 생성합니다:
  ```typescript
  const tab = context.ui.openFormTab({
    id: 'key-toggle-wizard',
    title: '토글 키 설정',
    icon: '🎛️',
    form: {
      title: '3DMigoto 토글 키 생성 마법사',
      description: '단축키와 모드를 지정하여 현재 INI 파일에 토글 섹션을 간편하게 생성합니다.',
      fields: [
        { id: 'section', type: 'text', label: '섹션 이름', default: 'KeyToggleDress' },
        { id: 'key', type: 'key', label: '단축키', default: 'VK_F4' }, // 키 감지 버튼 내장
        { id: 'mode', type: 'select', label: '토글 모드', options: ['cycle', 'hold'], default: 'cycle' },
        { id: 'var', type: 'text', label: '변수명', default: '$dress' },
      ],
      submitLabel: 'INI 문서에 적용',
      onSubmit: (values) => {
        context.ini.upsertSection(values.section, {
          key: values.key,
          type: values.mode,
          [values.var]: '0, 1',
        });
        context.ui.showToast('토글 섹션이 적용되었습니다.', 'info');
      }
    }
  });
  ```
- **`context.ui.registerMenuItem(options)`**
  - 상단 메인 툴바의 **[플러그인]** 메뉴에 플러그인 전용 메뉴 항목을 등록합니다.
    - **1개 등록 시**: 상단 메뉴에 직접 1단 메뉴 항목으로 바로 연결됩니다.
    - **2개 이상 등록 시**: 플러그인 이름의 서브메뉴(▶)로 깔끔하게 자동 묶여 하위 항목으로 노출됩니다.
  ```typescript
  const unregister = context.ui.registerMenuItem({
    label: '토글 키 설정 열기…',
    shortcut: 'Ctrl+Shift+T', // 선택 사항 (표시용 텍스트)
    action: () => {
      openMyTab(context);
    }
  });
  ```

---

### 3) 에디터 제어 및 실시간 반응 API (`context.editor`)

- `getText()`: 현재 열려 있는 에디터 문서의 전체 문자열을 가져옵니다.
- `getSelectedText()`: 현재 사용자가 드래그하여 선택한 텍스트를 가져옵니다.
- `setText(text)`: 에디터의 전체 내용을 새로운 텍스트로 치환합니다 (Monaco 에디터의 편집 트랜잭션을 적용하여 사용자의 실행 취소/다시 실행(`Ctrl+Z` / `Ctrl+Y`) 기록을 온전히 보존합니다).
- `getLine(lineNumber)`: 특정 줄 번호(1-indexed)의 텍스트 내용을 반환합니다.
- `getLineCount()`: 현재 문서의 전체 줄 수를 반환합니다.
- `insertText(text)`: 에디터의 현재 커서 위치에 텍스트를 삽입합니다.
- `replaceSelection(text)`: 현재 선택 영역을 새 텍스트로 치환합니다.
- `getCursor()`: 현재 커서의 위치 `{ lineNumber, column }`를 반환합니다.
- `setCursor(line, col)`: 커서 위치를 지정된 좌표로 이동하고 화면 중앙으로 스크롤합니다.
- `onDidChangeText(listener)`: 사용자가 에디터 내용을 수정할 때마다 실시간으로 호출되는 이벤트 리스너를 등록합니다 (플러그인 비활성화 시 자동 해제).
- `onDidChangeCursor(listener)`: 커서 위치가 변경될 때마다 호출되는 리스너를 등록합니다.
- `registerContextMenuAction(options)`: Monaco 에디터 내 마우스 우클릭 컨텍스트 메뉴에 플러그인 전용 메뉴를 등록합니다 (`{ id, label, onClick }`).
- **`registerCustomViewer(options)`**:
  - 특정 파일 확장자를 열었을 때 일반 텍스트 대신 커스텀 인터랙티브 뷰어 탭으로 렌더링하도록 등록합니다:
  ```typescript
  context.editor.registerCustomViewer({
    id: 'model-viewer',
    name: '3D 모델 뷰어',
    extensions: ['buf', 'ib'],
    render(container, file) {
      // container에 WebGL 캔버스나 UI 마운트
      // file: { name, path, bytes }
      return () => {
        // 뷰어 탭이 닫힐 때 리소스 정리
      };
    }
  });
  ```
- **`proposeChanges(newText)` (추천 ⭐)**:
  - 현재 문서에 변경 사항을 즉시 덮어쓰지 않고, 에디터 내에서 추가/삭제된 줄을 대조 검토할 수 있는 인라인 Diff 모드를 실행합니다.
  - 상단 툴바(전체 수락/되돌리기) 및 변경 줄의 블록별 버튼으로 사용자가 수락하거나 취소할 수 있습니다.
  - 사용자의 확정/취소 결과를 `{ accepted: boolean }`으로 비동기 반환합니다.
  ```typescript
  const result = await context.editor.proposeChanges(modifiedIni);

  if (result.accepted) {
    context.ui.showToast('변경사항이 반영되었습니다.', 'info');
  } else {
    context.ui.showToast('변경이 취소되고 원래 코드로 복원되었습니다.', 'warn');
  }
  ```

---

### 4) 작업영역 및 파일 입출력 API (`context.workspace`)

- `getCurrentFile()`: 현재 편집 중인 파일 정보 `{ name, path, location }` 또는 `null` 반환
- `getCurrentFolder()`: 현재 열려 있는 프로젝트/모드 루트 폴더 경로 반환
- `openFile(pathOrName)`: 지정된 경로의 파일을 에디터에서 열기
- `saveCurrentFile()`: 현재 열려 있는 파일을 디스크에 즉시 저장
- `readTextFile(path)`: 대상 텍스트 파일 내용을 읽어 반환 (`Promise<string>`)
- `writeTextFile(path, text)`: 대상 경로에 텍스트 파일 내용을 저장하거나 새로 생성 (`Promise<void>`)
- `readBinaryFile(path)`: 대상 바이너리 파일 바이트 배열을 읽어 반환 (`Promise<Uint8Array>`)
- `writeBinaryFile(path, bytes)`: 바이너리 파일(이미지, 3D 버퍼 등)을 저장하거나 새로 생성 (`Promise<void>`)
- `readDirectory(dirPath?)`: 특정 폴더 또는 작업영역 전체의 디렉터리 항목 목록(`DirEntry[]`)을 트리로 읽어옵니다.
- `pickFile(options?)`: 사용자가 시스템 파일 대화창에서 파일을 선택할 수 있도록 트리거합니다 (`Promise<string | null>`).
- `showInFolder(path)`: 운영체제 파일 탐색기에서 해당 파일의 위치를 강조 표시하여 엽니다.
- `onDidChangeActiveFile(listener)`: 사용자가 다른 탭이나 파일로 전환할 때 실시간으로 통보받는 이벤트 리스너를 등록합니다.
- **`search(query, options?)`**:
  - 열려 있는 모든 에디터 탭 및 열려 있는 모드 폴더 전체를 대상으로 텍스트/정규식 전역 검색을 수행합니다 (`Promise<WorkspaceSearchResult[]>`):
  ```typescript
  const results = await context.workspace.search('CommandList', {
    caseSensitive: false,
    wholeWord: true,
    isRegex: false,
    includePatterns: ['*.ini'],
  });
  // results: [ { filePath, fileName, line, column, lineContent, matchedText }, ... ]
  ```
- **`createBackup(filePath?, label?)`**:
  - 대상 파일(생략 시 현재 활성 파일)의 안전 백업을 생성하고 백업 식별자/경로를 반환합니다 (`Promise<string | null>`).
- **`getOpenTabs()`**:
  - 현재 에디터에 열려 있는 모든 탭의 목록(`PluginTabInfo[]`: id, title, path, isDirty, kind, isActive)을 반환합니다.
- **`focusTab(tabId)`**:
  - 특정 탭으로 즉시 포커스를 이동하고 활성화합니다.
- **`closeTab(tabId)`**:
  - 특정 탭을 닫습니다 (저장되지 않은 변경 사항이 있는 경우 사용자 확인 절차가 실행됩니다).


---

### 5) 시스템 프로세스 실행 API (`context.system` - 데스크톱 환경)

외부 파이썬 스크립트, CLI 변환 도구 등을 비동기 프로세스로 실행하고 표준 출력을 수집합니다:

```typescript
const result = await context.system.exec('python', ['extract.py', '--all'], cwd);
if (result.exitCode === 0) {
  console.log('실행 성공:', result.stdout);
} else {
  console.error('실행 에러:', result.stderr);
}
```

---

### 6) 플러그인 독립 영속 스토리지 (`context.storage`)

플러그인별 고유 네임스페이스로 브라우저 로컬 스토리지에 데이터를 안전하게 저장합니다:

```typescript
// 값 조회 (기본값 지원)
const lastScript = context.storage.get('last_script', 'print("Hello 3DMigoto")');

// 값 저장
context.storage.set('last_script', currentCode);
```

---

### 7) 네트워크 통신 API (`context.fetch`)

외부 REST API, 모드 리소스 저장소, AI 엔드포인트와 통신할 때 표준 `fetch` 인터페이스를 지원합니다.

---

### 8) 린터 및 문법 검사 확장 API (`context.linter`)

플러그인에서 커스텀 진단/린트 규칙을 추가하거나, 네임스페이스 및 프레임워크 전용 변수/리소스를 허용 목록에 등록합니다:

- **`registerRule(rule)`**: 커스텀 린트 규칙을 등록합니다.
  - `ctx` 객체는 현재 파일뿐만 아니라 모드 폴더 전체를 조회할 수 있는 고수준 헬퍼를 제공합니다:
    - `model`: Monaco 텍스트 모델 (`getLineCount()`, `getLineContent(line)`, `getValue()`)
    - `file`: 현재 열린 파일 메타데이터 (`{ name, path, location } | null`)
    - `folder`: 현재 열린 모드 폴더 경로 (`string | null`, 단일 INI 열기 시 `null`)
    - `fileExists(relPath)`: 모드 폴더 내 파일 존재 여부 비동기 확인 (`Promise<boolean>`)
    - `readTextFile(path)`: 모드 폴더 내 다른 INI/텍스트 파일 내용 비동기 읽기 (`Promise<string>`)
    - `getAllFiles()`: 모드 폴더 내 전체 상대 경로 목록 반환 (`string[]`)
    - `isAllowedResource(name)`: 다른 플러그인에 의해 등록된 허용 리소스 여부 동적 확인 (`(name: string) => boolean`)
    - `isAllowedVariable(name)`: 다른 플러그인에 의해 등록된 허용 변수 여부 동적 확인 (`(name: string) => boolean`)
  ```typescript
  context.linter.registerRule({
    id: 'verify-files',
    name: '모드 파일 실재성 검사',
    check: async (ctx) => {
      // 단일 INI 파일 모드인 경우 건너뛰기
      if (!ctx.folder) return [];

      const diags = [];
      // 모드 폴더 내 전체 파일 목록 조회
      const allFiles = ctx.getAllFiles ? ctx.getAllFiles() : [];
      // 검증 로직 수행...
      if (missing) {
        diags.push({
          severity: 'warning', // 'error' | 'warning' | 'info'
          message: '참조된 리소스 파일을 찾을 수 없습니다.',
          startLineNumber: 10,
          startColumn: 1,
          endLineNumber: 10,
          endColumn: 20,
        });
      }
      return diags;
    }
  });
  ```

- **`registerAllowedVariable(patternOrPredicate)`**:
  - 외부 네임스페이스 변수(`$\Namespace\var`, `$Namespace\var`), 풀 변수 등 로컬 INI의 `[Constants]`에 선언되지 않아도 정상으로 취급해야 하는 변수 패턴이나 동적 검증 함수를 등록합니다:
  - 문자열(`string`), 정규식(`RegExp`), 또는 `(name: string) => boolean` 콜백 함수를 전달할 수 있습니다.
  ```typescript
  // 정규식으로 등록 (예: 모든 네임스페이스 변수 또는 TTL 변수 허용)
  context.linter.registerAllowedVariable(/^\$?(\\)?[a-zA-Z0-9_]+\\[a-zA-Z0-9_]+/i);
  context.linter.registerAllowedVariable(/^\\?ttl\\/i);

  // 동적 판정 콜백 등록 (예: 모드 폴더 색인 결과와 대조)
  context.linter.registerAllowedVariable((varName) => {
    return myNamespaceIndex.hasVariable(varName);
  });
  ```

- **`registerAllowedResource(pattern)`**:
  - ZZMI나 특수 인젝터의 내장 커맨드리스트(예: `CommandList\ZZMI\SetTextures`, `CommandList\TTL\Draw`), 공유 셰이더 및 전용 리소스 등 로컬 INI에 정의되지 않아도 정상으로 취급해야 하는 리소스/섹션 패턴을 등록합니다:
  ```typescript
  context.linter.registerAllowedResource(/^commandlist\\zzmi\\/i);
  context.linter.registerAllowedResource(/^commandlist\\ttl\\/i);
  context.linter.registerAllowedResource('CommandList\\ZZMI\\SetTextures');
  context.linter.registerAllowedResource('Resource\\TTL\\TransparencyTex');
  ```

- **`registerAllowedUsedVariable(pattern)` / `registerAllowedUsedResource(pattern)`**:
  - 외부 프레임워크나 셰이더 엔진에서 암묵적으로 참조되어 에디터에 '선언되었으나 사용되지 않음(Unused)' 경고가 뜨지 않아야 하는 변수나 리소스를 등록합니다:
  ```typescript
  context.linter.registerAllowedUsedVariable(/^\\?ttl\\/i);
  context.linter.registerAllowedUsedResource(/^resource\\ttl\\/i);
  ```

- **`registerDiagnosticFilter(filter)`**:
  - 린터 실행 파이프라인의 최종 단계에서 Monaco 진단 마커를 사후 필터링하는 함수를 등록합니다 (`(diag, ctx) => boolean`).
  - 범용 린터(`custom-lint`)나 코어 린터가 먼저 발생시킨 경고 중, 특정 프레임워크나 라이브러리 표준(예: ZZMI의 TTL 투명도 라이브러리 구문 등)에 해당하는 경고를 가로채어 정상 코드로 보정(마커 억제)할 때 사용합니다.
  - `false`를 반환하면 해당 마커가 제거되며, `true`를 반환하면 유지됩니다. 플러그인이 비활성화되면 자동으로 등록이 해제됩니다.
  ```typescript
  context.linter.registerDiagnosticFilter((diag, ctx) => {
    const msg = diag.message || '';
    // TTL 관련 네임스페이스 및 변수 경고를 문제없는 코드로 바로잡음
    if (msg.includes("'TTL'") || msg.includes("'ttl'")) return false;
    if (/\bttl[\\_]/i.test(msg) || /\$?\\?ttl\\/i.test(msg)) return false;
    return true;
  });
  ```

---

### 9) 코드 템플릿 및 스니펫 등록 API (`context.templates`)

템플릿 패널 및 에디터 코드 자동완성에 플러그인 전용 코드 조각을 동적으로 등록합니다:

```typescript
// ZZMI 슬롯픽스 템플릿 등록
context.templates.registerTemplate({
  id: 'zzmi_slot_fix',
  group: 'ZZMI (젠레스 존 제로)',
  label: 'ZZMI 텍스처 슬롯픽스 (SlotFix)',
  description: 'ZZMI 텍스처 슬롯 매핑 및 WEngineFX 이펙트 구문',
  body: [
    '; ZZMI SlotFix (Texture Slot Mapping)',
    'Resource\\ZZMI\\Diffuse = ref Resource${1:Diffuse}',
    'Resource\\ZZMI\\NormalMap = ref Resource${2:NormalMap}',
    'Resource\\ZZMI\\LightMap = ref Resource${3:LightMap}',
    'Resource\\ZZMI\\MaterialMap = ref Resource${4:MaterialMap}',
    'Resource\\ZZMI\\WEngineFX = ref Resource${5:WEngineFX}',
    'run = CommandList\\ZZMI\\SetTextures',
  ].join('\n') + '\n',
});

// ZZMI TTL 반투명 드로우 템플릿 등록
context.templates.registerTemplate({
  id: 'zzmi_ttl_draw',
  group: 'ZZMI (젠레스 존 제로)',
  label: 'ZZMI TTL 투명도 드로우 (단일 투명도)',
  description: '텍스처 없이 지정한 알파 값으로 반투명을 렌더링하는 TTL 기본 드로우 구문',
  body: [
    '; --- ZZMI TTL Transparency Draw ---',
    '$\\TTL\\alpha = ${1:0.5}',
    'run = CommandList\\TTL\\Draw',
  ].join('\n') + '\n',
});
```

---

### 10) INI 구조 파싱 및 스마트 병합 API (`context.ini`)

3DMigoto 및 XXMI 모드 파일의 INI 구조(섹션, 키-값, 변수, 조건문, 주석)를 손쉽게 분석하고, AI나 외부 도구가 생성한 코드 조각을 기존 파일의 배치와 주석을 깨뜨리지 않고 안전하게 제자리(in-place) 교체하거나 병합할 수 있는 고수준 분석 API입니다.

#### (1) `context.ini.parse(text?: string): IniDocument`
- **매개변수**: `text?: string` (생략 시 현재 에디터에 열려 있는 활성 문서의 텍스트가 자동으로 전달됩니다)
- **반환값**: `IniDocument` 객체
  - `preamble: string`: 첫 번째 `[Section]`이 시작되기 전 문서 최상단의 주석 및 전역 선언부
  - `sections: IniSection[]`: 문서 내에 선언된 모든 섹션 객체 배열
    - `name: string`: 섹션 헤더 이름 (대괄호 제외, 예: `TextureOverrideCharacter`)
    - `startLine: number`, `endLine: number`: 1-based 시작 줄 번호 및 종료 줄 번호
    - `raw: string`: 헤더를 포함한 섹션 본문 전체 원문 문자열
    - `properties: Record<string, string>`: 파싱된 `key = value` 사전
    - `variables: Record<string, string>`: 섹션 내부에 선언되거나 사용된 `$var = value` 변수 사전
    - `comments: string[]`: 섹션 내부 주석 라인 목록
  - `properties: Record<string, string>`: 문서 전체에서 추출된 키-값 집계
  - `variables: Record<string, string>`: 문서 전체에서 선언된 `$변수 = 값` 집계
  - `comments: string[]`: 문서 전체의 주석 라인 목록
  - `getSection(name: string): IniSection | undefined`: 대소문자를 구분하지 않고 특정 이름의 섹션을 검색
  - `hasSection(name: string): boolean`: 특정 이름의 섹션이 존재하는지 확인
  - `getSectionsByGroup(group: string): IniSection[]`: 특정 분류 그룹에 속하는 섹션 배열 반환

#### (2) `context.ini.classifySection(name: string): string`
- **매개변수**: `name: string` (섹션 헤더 이름)
- **반환값**: 3DMigoto/XXMI 엔진 규격에 따라 판정된 섹션 분류명 문자열
  - `'텍스처 오버라이드'`: `[TextureOverride...]`
  - `'키 (단축키)'`: `[Key...]`
  - `'셰이더 오버라이드'`: `[ShaderOverride...]`
  - `'상수 (전역)'`: `[Constants...]`
  - `'커맨드 리스트'`: `[CommandList...]`
  - `'리소스'`: `[Resource...]`
  - `'커스텀 셰이더'`: `[CustomShader...]`
  - `'설정'`: `[Present]`, `[Rendering]`, `[Logging]` 등 엔진 전역 설정 섹션
  - `'기타'`: 위 규칙에 해당하지 않는 사용자 정의 섹션

#### (3) `context.ini.merge(targetText: string, sourceText: string, options?): IniMergeResult`
- **매개변수**:
  - `targetText: string`: 대상 원본 INI 파일 내용 (기존 에디터 내용 등)
  - `sourceText: string`: 새로 병합할 INI 코드 스니펫 (AI 응답 코드, 템플릿 코드 등)
  - `options?: { replaceInPlace?: boolean; preserveComments?: boolean; appendNewSections?: boolean }`
    - `replaceInPlace` (기본값: `true`): 기존에 존재하는 섹션의 위치(줄 번호 순서)를 그대로 유지하면서 내용만 교체
    - `preserveComments` (기본값: `true`): 대상 문서의 원본 주석 및 헤더 프리앰블 보존
    - `appendNewSections` (기본값: `true`): 대상 문서에 없던 신규 섹션은 파일 맨 끝에 추가
- **반환값**: `IniMergeResult`
  - `mergedText: string`: 병합이 완료된 최종 텍스트
  - `hasChanges: boolean`: 실제 내용 변경이 일어났는지 여부
  - `replacedSections: string[]`: 기존 위치에서 교체된 섹션 이름 목록
  - `addedSections: string[]`: 파일 끝에 새로 추가된 섹션 이름 목록
  - `untouchedSections: string[]`: 변경 없이 원본 그대로 유지된 섹션 이름 목록

#### (4) `context.ini.formatSection(name: string, properties: Record<string, string>, options?): string`
- **매개변수**:
  - `name: string`: 섹션 헤더 이름
  - `properties: Record<string, string>`: 섹션에 기록할 키-값 목록
  - `options?: { variables?: Record<string, string>; comments?: string[]; indent?: string }`
- **반환값**: 표준 규격으로 포맷팅된 INI 섹션 텍스트 문자열

#### (5) `context.ini.upsertSection(contentOrName, sectionOrKeyValues, maybeKeyValues?)`
- **매개변수**:
  - 현재 활성 에디터에 즉시 반영: `upsertSection(sectionName: string, keyValues: Record<string, string>): void`
  - 문자열 변환 반환: `upsertSection(content: string, sectionName: string, keyValues: Record<string, string>): string`
- 대상 INI 파일에 해당 섹션이 이미 존재하면 기존 위치(줄 번호 순서)와 주석을 그대로 보존하면서 키-값을 갱신하고, 존재하지 않으면 파일 맨 끝에 새 섹션을 생성합니다.

#### (6) `context.ini.deleteSection(contentOrName, sectionName?)`
- **매개변수**:
  - 현재 활성 에디터에서 즉시 제거: `deleteSection(sectionName: string): void`
  - 문자열 변환 반환: `deleteSection(content: string, sectionName: string): string`
- INI 문서에서 특정 이름의 섹션과 헤더, 본문 줄을 깨끗하게 제거합니다.

#### (7) `context.ini.formatKeyToggle(options)`
- **매개변수**:
  - `sectionName: string`: 섹션 헤더 이름 (예: `'KeyToggleOutfit'`)
  - `key: string`: 단축키 조합 문자열 (예: `'no_modifiers alt VK_F4'`)
  - `type?: 'cycle' | 'hold'`: 토글 동작 방식 (기본값: `'cycle'`)
  - `states?: number`: 순환할 상태 개수 (예: 3 -> `0, 1, 2`)
  - `variableName?: string`: 토글할 변수명 (예: `'$outfit'`)
  - `comments?: string[]`: 섹션 상단 주석 배열
- **반환값**: 3DMigoto 표준 문법에 맞게 생성된 `[KeyToggle...]` 섹션 텍스트 블록

#### (8) `context.ini.getSections(content?: string): string[]`
- 문서 내에 선언된 모든 섹션 이름 배열(예: `['Constants', 'KeyToggleDress', 'TextureOverrideBody']`)을 반환합니다. 인수를 생략하면 현재 활성 에디터 문서를 분석합니다.

#### (9) `context.ini.getVariables(content?: string): Record<string, string>`
- 문서 내에 선언된 모든 변수와 기본값 사전(예: `{ "$dress": "0", "$active": "1" }`)을 반환합니다. 인수를 생략하면 현재 활성 에디터 문서를 분석합니다.

#### (10) `context.ini.extractSymbols(text?: string): IniSymbolsResult`
- **반환값**: `{ variables: Record<string, string>, resources: string[], commandLists: string[], sections: string[] }`
- INI 문서 전체를 초고속 스캔하여 정의된 전역/로컬 변수, 리소스 섹션, 커맨드 리스트 섹션, 일반 섹션 목록을 정밀하게 구조화하여 반환합니다. 인수를 생략하면 현재 활성 문서를 분석합니다.

#### (11) 3DMigoto 키 바인딩 유틸리티
- **`context.ini.parseKeyBinding(text: string): KeyBindingComponents`**:
  - `"ctrl no_alt VK_F4"`와 같은 3DMigoto 단축키 문자열을 `{ vk: 'VK_F4', ctrl: 'require', alt: 'exclude', shift: 'none', win: 'none' }` 구조체로 분해합니다.
- **`context.ini.formatKeyBinding(options): string`**:
  - 수식키 상태와 가상키를 3DMigoto 공식 문법 문자열로 조합합니다.
- **`context.ini.getKeyList(): VkKeyItem[]`**:
  - 3DMigoto 엔진에서 사용 가능한 전체 가상 키(`VK_*`) 목록(카테고리, 라벨, 코드)을 반환합니다.

#### (12) `context.ini.formatDisplayKey(rawKey?: string, fallback?: string): string`
- **매개변수**:
  - `rawKey?: string`: 원시 3DMigoto 키 바인딩 문자열 (예: `'no_modifiers alt VK_F4'`)
  - `fallback?: string`: 빈 값일 때 반환할 대체 문자열 (기본값: `''`)
- **반환값**: 부정 키(`no_*`)를 제거하고 수식키를 대문자화하며 가상 키 명칭을 정제한 화면 표시용 문자열 (예: `'Alt + F4'`)

#### (13) `context.ini.getSectionRaw(iniTextOrSectionName: string, sectionName?: string): string | null`
- **매개변수**:
  - 현재 활성 에디터에서 조회: `getSectionRaw(sectionName: string): string | null`
  - 텍스트에서 직접 조회: `getSectionRaw(iniText: string, sectionName: string): string | null`
- **반환값**: 헤더(`[SectionName]`)부터 다음 섹션 직전까지의 해당 섹션 원본 텍스트 블록 전체. `drawindexed = auto` 다중 호출이나 주석 순서, `if-endif` 조건 블록을 원본 그대로 보존할 때 사용합니다.

#### (14) `context.ini.setSectionRaw(iniTextOrSectionName: string, sectionNameOrNewBlock: string, maybeNewBlock?: string): string`
- **매개변수**:
  - 현재 활성 에디터에 제자리 교체: `setSectionRaw(sectionName: string, newSectionBlock: string): void`
  - 문자열 변환 반환: `setSectionRaw(iniText: string, sectionName: string, newSectionBlock: string): string`
- **반환값**: 교체된 전체 INI 텍스트. 기존 섹션 위치(줄 번호)를 그대로 유지하면서 새 블록 내용으로 안전하게 치환합니다.

#### (15) `context.ini.parseSectionLines(iniOrBlockText: string, sectionName?: string): IniSectionLine[] | null`
- **매개변수**:
  - 단일 섹션 원본 블록 파싱: `parseSectionLines(rawBlock: string): IniSectionLine[]`
  - 전체 INI 텍스트에서 특정 섹션 파싱: `parseSectionLines(iniText: string, sectionName: string): IniSectionLine[] | null`
  - 현재 활성 에디터에서 특정 섹션 파싱: `parseSectionLines(sectionName: string): IniSectionLine[] | null`
- **반환값**: 줄 단위 분석 객체 배열 (`IniSectionLine[]`)
  - `raw: string`: 원본 라인 텍스트
  - `type: 'comment' | 'condition' | 'property' | 'other'`: 라인 성격
  - `key?: string`, `value?: string`: 속성 줄인 경우 키와 값
  - `isProperty?: boolean`: 키-값 속성 여부
  - `conditionType?: 'if' | 'elif' | 'else' | 'endif'`: 조건문 라인 유형

#### 활용 예제 (스마트 섹션 분석 및 병합)
```typescript
// 1. 현재 열린 문서 파싱
const doc = context.ini.parse();
console.log('총 섹션 수:', doc.sections.length);

// 2. 텍스처 오버라이드 섹션만 필터링
const textureSections = doc.getSectionsByGroup('텍스처 오버라이드');
for (const sec of textureSections) {
  console.log(`발견된 텍스처 섹션: [${sec.name}] (라인: ${sec.startLine}~${sec.endLine})`);
}

// 3. 토글 키 섹션 텍스트 생성 후 원클릭 업서트
const toggleBlock = context.ini.formatKeyToggle({
  sectionName: 'KeyToggleHair',
  key: 'no_modifiers VK_F4',
  type: 'cycle',
  states: 3,
  variableName: '$hair',
  comments: ['머리 모양 순환 토글'],
});

// 현재 열린 INI 파일에 섹션 추가/업데이트 (기존 섹션 위치 보존)
context.ini.upsertSection('KeyToggleHair', {
  key: 'no_modifiers VK_F4',
  type: 'cycle',
  '$hair': '0, 1, 2',
});

// 4. UI 표시용 단축키 정제
const badgeText = context.ini.formatDisplayKey('no_modifiers alt VK_F4'); // 'Alt + F4'

// 5. 다중 drawindexed 및 조건문이 포함된 메쉬 섹션 원본 조작
const rawSection = context.ini.getSectionRaw('TextureOverrideBody');
if (rawSection) {
  const lines = context.ini.parseSectionLines(rawSection);
  const drawCalls = lines.filter(l => l.key?.toLowerCase() === 'drawindexed');
  console.log('총 드로우 콜 수:', drawCalls.length);

  // 원본 구조 보존 교체
  context.ini.setSectionRaw('TextureOverrideBody', updatedBlock);
}
```

---

## 6. 종합 작성 예제: 사이드바 유틸리티 도구

아래 예제는 고수준 UI 빌더를 사용하여 사이드바 패널을 등록하고, 에디터 선택 텍스트를 처리하여 결과를 삽입하는 완전한 플러그인 구현입니다:

```typescript
import { definePlugin } from './api';

export default definePlugin({
  activate(context) {
    context.ui.registerSidebarView({
      id: 'quick-replacer',
      title: '빠른 변환기',
      icon: 'REP',
      render(container) {
        // 1. 헤더 생성
        const header = context.ui.createPanelHeader('텍스트 치환 도구');

        // 2. 검색어 및 치환어 입력 필드
        const findInput = context.ui.createInput({
          label: '찾을 단어',
          placeholder: '예: TextureOverride',
        });

        const replaceInput = context.ui.createInput({
          label: '바꿀 단어',
          placeholder: '예: CustomOverride',
        });

        // 3. 로그 콘솔 뷰어
        const consoleView = context.ui.createConsole({
          title: '치환 로그',
          placeholder: '변환 버튼을 누르면 작업 로그가 출력됩니다.',
        });

        // 4. 실행 버튼
        const executeBtn = context.ui.createButton({
          text: '선택 영역 치환 실행',
          variant: 'primary',
          onClick: () => {
            const findText = findInput.getValue();
            const replaceText = replaceInput.getValue();

            if (!findText) {
              context.ui.showToast('찾을 단어를 입력해주세요.', 'warn');
              return;
            }

            const selected = context.editor.getSelectedText();
            if (!selected) {
              context.ui.showToast('에디터에서 치환할 영역을 먼저 선택하세요.', 'warn');
              return;
            }

            const updated = selected.replaceAll(findText, replaceText);
            context.editor.replaceSelection(updated);

            consoleView.append(`[치환 완료] "${findText}" -> "${replaceText}"\n`);
            context.ui.showToast('치환이 완료되었습니다.', 'info');
          },
        });

        const btnRow = context.ui.createButtonRow([executeBtn]);

        // 5. 컨테이너에 요소 조립
        container.append(header, findInput.row, replaceInput.row, btnRow, consoleView.container);
      },
    });
  },

  deactivate() {
    console.log('[quick-replacer] 플러그인이 비활성화되었습니다.');
  },
});
```

---

## 7. 실전 응용 예제: 상단 메뉴와 선언형 폼 탭을 활용한 토글 키 마법사

사이드바의 협소한 공간 대신 넓은 에디터 탭을 띄우고, 키보드 감지와 INI 자동 수정을 단 50줄로 완성하는 실전 예제입니다:

```javascript
// index.js
export default {
  activate(context) {
    // 1. 상단 메뉴바의 [플러그인] 메뉴에 등록
    context.ui.registerMenuItem({
      label: '토글 키 설정 마법사…',
      shortcut: 'Ctrl+Shift+K',
      action: () => openToggleWizard(context),
    });

    context.ui.showToast('토글 키 마법사가 활성화되었습니다. 상단 [플러그인] 메뉴에서 실행하세요.', 'info');
  },

  deactivate() {
    console.log('토글 키 마법사 플러그인 정리 완료');
  },
};

function openToggleWizard(context) {
  // 현재 문서의 기존 변수들 자동 추출
  const vars = context.ini.getVariables();
  const existingVarList = Object.keys(vars);

  // 2. 에디터 영역에 넓은 선언형 폼 탭 열기
  context.ui.openFormTab({
    id: 'toggle-key-wizard-tab',
    title: '토글 키 설정 마법사',
    icon: '🎛️',
    form: {
      title: '3DMigoto 토글 키 간편 설정',
      description: '단축키와 순환 상태를 지정하면 현재 열린 INI 파일에 [Key...] 섹션을 자동으로 생성/교체합니다.',
      fields: [
        {
          id: 'sectionName',
          type: 'text',
          label: '섹션 이름',
          default: 'KeyToggleOutfit',
          placeholder: 'KeyToggle...',
          required: true,
        },
        {
          id: 'key',
          type: 'key', // ⌨️ 실시간 키 캡처 버튼 지원
          label: '발동 단축키',
          default: 'no_modifiers VK_F4',
          description: '단축키를 직접 입력하거나 [⌨️ 감지] 버튼을 눌러 키보드 키를 누르세요.',
        },
        {
          id: 'mode',
          type: 'select',
          label: '토글 방식',
          options: [
            { value: 'cycle', label: '순환 토글 (cycle)' },
            { value: 'hold', label: '누르고 있을 때만 변경 (hold)' },
          ],
          default: 'cycle',
        },
        {
          id: 'varName',
          type: 'text',
          label: '제어할 변수명',
          default: existingVarList[0] || '$outfit',
          placeholder: '$변수명',
          required: true,
        },
        {
          id: 'states',
          type: 'number',
          label: '상태 개수 (순환 단계)',
          default: 2,
          min: 2,
          max: 20,
        },
      ],
      submitLabel: 'INI 문서에 즉시 적용',
      onSubmit: (values) => {
        // 3. 값 유효성 및 INI 반영
        const statesList = Array.from({ length: values.states }, (_, i) => i).join(', ');
        const props = {
          key: values.key,
          type: values.mode,
          [values.varName]: statesList,
        };

        // 스마트 업서트 (기존 섹션은 제자리 교체, 없으면 파일 끝에 추가)
        context.ini.upsertSection(values.sectionName, props);
        context.ui.showToast(`[${values.sectionName}] 토글 섹션이 성공적으로 반영되었습니다!`, 'info');
      },
    },
  });
}
```

---

## 8. 플러그인 설치 및 테스트 방법

### 1) 데스크톱 환경 직접 복사
1. 액티비티 바 하단 **[플러그인]** 탭(`Ctrl+Shift+P`)으로 이동합니다.
2. 상단 액션 바의 **[플러그인 폴더 열기]** 버튼을 클릭합니다.
3. 열린 폴더(`%APPDATA%\MigotoStudio\plugins\`) 아래에 플러그인 폴더(예: `my-plugin/`)를 생성하고 `plugin.json`과 `index.js`(다중 파일 플러그인인 경우 분할된 모든 모듈 파일들)를 배치합니다.
4. Migoto Studio를 새로고침하거나 플러그인 관리에서 새로 생성된 플러그인을 활성화합니다.

### 2) `.zip` 패키지로 설치
1. `plugin.json`과 `index.js`(다중 파일 플러그인인 경우 분할된 모든 모듈 파일들)가 루트에 위치하도록 `.zip` 파일로 압축합니다.
2. 플러그인 관리 상단의 **[플러그인 설치]** 버튼을 눌러 해당 `.zip` 파일을 선택하면 자동으로 압축이 풀려 설치 및 활성화됩니다. (데스크톱 및 웹 브라우저 환경 모두 지원)

---

## 9. AI 코딩 어시스턴트로 플러그인 신속 제작하기 (`docs/AGENTS.md`)

ChatGPT, Claude, Cursor, Copilot, Windsurf 등 외부 생성형 AI에게 Migoto Studio 플러그인 제작을 요청할 때는 본 저장소의 [docs/AGENTS.md](https://github.com/DPN-dpn/migoto-studio/blob/main/docs/AGENTS.md) 지침서를 시스템 프롬프트 또는 참조 문서로 제공하세요.

- 전체 소스코드를 읽히지 않아도 정확한 `PluginContext` API 명세와 선언형 UI 빌더 규칙을 준수하여 100% 동작하는 플러그인 코드를 단번에 생성할 수 있습니다.


