# 플러그인 시스템 및 개발 가이드

Migoto Studio는 다양한 모딩 도구와 에셋 뷰어를 안전하게 추가하고 확장할 수 있는 독립형 플러그인 시스템을 갖추고 있습니다.

---

## 📌 목차
- [1. 아키텍처 및 철학](#1-아키텍처-및-철학)
- [2. 기본 내장 플러그인 (공식 참조 예제)](#2-기본-내장-플러그인-공식-참조-예제)
- [3. 플러그인 패키지 구조 및 매니페스트 (`plugin.json`)](#3-플러그인-패키지-구조-및-매니페스트-pluginjson)
- [4. 플러그인 기본 작성법](#4-플러그인-기본-작성법)
- [5. 플러그인 공식 API 레퍼런스 안내](#5-플러그인-공식-api-레퍼런스-안내)
  - [🎨 고수준 UI 빌더 가이드 (`Plugin-UI-Builder`)](Plugin-UI-Builder)
  - [⚙️ 코어 엔진 API 레퍼런스 (`Plugin-API-Reference`)](Plugin-API-Reference)
- [6. 종합 작성 예제: 사이드바 유틸리티 도구](#6-종합-작성-예제-사이드바-유틸리티-도구)
- [7. 실전 응용 예제: 상단 메뉴와 선언형 폼 탭을 활용한 토글 키 마법사](#7-실전-응용-예제-상단-메뉴와-선언형-폼-탭을-활용한-토글-키-마법사)
- [8. 플러그인 설치 및 테스트 방법](#8-플러그인-설치-및-테스트-방법)
- [9. AI 코딩 어시스턴트로 플러그인 신속 제작하기](#9-ai-코딩-어시스턴트로-플러그인-신속-제작하기-docsagentsmd)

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
| **텍스처 라이브러리** | `default-plugins/texture-library/` | `1.3.0` | BC1~BC7, sRGB/Linear 감마 보정, 채널 필터링 지원 캔버스 뷰어 및 파일 선택기 | `context.editor.registerCustomViewer`, `context.ui.registerMenuItem`, `context.workspace.pickFile` |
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
  "main": "index.js",
  "dependencies": {
    "shared-math-lib": "^1.0.0",
    "remote-tool": "https://github.com/owner/remote-tool#>=2.0.0"
  }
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
- `location`: 플러그인의 주요 UI 배치 위치 설명 (예: `"좌측 사이드바 탭"`, `"상단 메뉴 바"`, `"에디터 린터"` 등, 선택 사항, 생략 시 기본값 `"좌측 사이드바 탭"`)
- `main`: 진입점 스크립트 파일명 (생략 시 `index.js`, `plugin.js`, `main.js` 순으로 자동 탐색)
- `dependencies`: 필요한 타 플러그인 종속성 목록 (선택 사항, `{ "플러그인ID": "버전제약식 또는 GitHub URL" }`)
  - Semver 버전 제약: `^1.0.0`, `~1.2.0`, `>=1.0.0`, `*`, `1.2.3` 등
  - GitHub URL 직접 지정: `https://github.com/owner/repo#>=1.0.0` 또는 `owner/repo` 지원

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

### 4) 플러그인 종속성 해결 및 API 공유 (Inter-Plugin Communication)
플러그인 간에 공통 로직을 라이브러리 형태로 분리하거나 다른 플러그인의 기능을 활용할 수 있습니다:

1. **위상 정렬 기반 순서 보장**: 매니페스트 `dependencies`에 명시된 플러그인이 항상 먼저 활성화됩니다.
2. **조건부 대기 및 자동 재로드**: 종속 플러그인이 미설치/비활성화/버전 불일치인 경우 활성화가 보류되며, 문제가 해결(종속 플러그인 설치 또는 활성화)되면 자동으로 활성화됩니다.
3. **공개 API 공유**:
```javascript
// [라이브러리 플러그인]: activate에서 객체를 리턴하거나 context.plugins.registerApi 사용
export default {
  activate(context) {
    return {
      computeHash: (str) => { /* ... */ },
    };
  }
};
```
```javascript
// [소비자 플러그인]: getPluginApi로 가져와 사용
export default {
  activate(context) {
    const mathLib = context.plugins.getPluginApi('math-lib');
    if (mathLib) {
      console.log(mathLib.computeHash('sample'));
    }
  }
};
```

---

## 5. 플러그인 공식 API 레퍼런스 안내

플러그인 `activate(context)` 함수로 전달되는 `context` 객체는 에디터, UI, 작업영역, 시스템 프로세스를 제어할 수 있는 풍부한 고수준 API를 제공합니다.  
문서가 방대해짐에 따라 개발자가 필요한 내용에 즉시 집중할 수 있도록 **UI 빌더 전용 가이드**와 **코어 엔진 API 레퍼런스**의 2개 하위 문서로 분할하여 제공합니다.

---

### 🎨 1) 고수준 UI 빌더 가이드 👉 [Plugin-UI-Builder 바로가기](Plugin-UI-Builder)

Migoto Studio 내장 디자인 시스템과 100% 일관된 UI를 구성하기 위한 선언적 UI 빌더(`context.ui`) 명세서입니다.

- **핵심 컴포넌트 표준 규격**:
  - 라벨을 포함한 최상위 DOM 요소 통일 표준: `.element` 속성 및 `.getElement()` 메서드 (컨테이너 `children`에 인스턴스 직접 전달 지원)
  - 표준 폼 유효성 검사 및 실시간 에러 피드백: `.setError(msg)`, `.clearError()`, `.hasError()`
- **주요 수록 내용**:
  - **입력 컨트롤**: `createInput`, `createNumberInput`, `createSelect`, `createCheckbox`, `createKeyInput` (⌨️ 실시간 키 캡처), `createSearchInput`, `createFilePicker` (파일 브라우저 대화상자)
  - **버튼 및 레이아웃**: `createButton`, `createButtonRow`, `createRow`, `createColumn`, `createGrid`, `createCard`, `createSplitView`, `createTabs`, `createScrollContainer`, `createCollapsible` (아코디언)
  - **고수준 뷰어 및 지표**: `createCodeEditor` (미니 Monaco/Ace 에디터), `createConsole` (실시간 로그 뷰어), `createStatBadge` (통계/상태 배지), `createDivider`
  - **모달 및 에디터 탭**: `showModal` (커스텀 대화상자), `openTab` (웹뷰/HTML 전용 탭), `openFormTab` (선언형 모드 설정 마법사 탭)
  - **시스템 통합**: `registerMenuItem` (상단 [플러그인] 메뉴바 등록 및 글로벌 단축키), `registerSidebarView` (사이드바 뷰 등록), `showToast` (알림 토스트)

> 자세한 시그니처와 매개변수, 코드 예제는 **[Plugin-UI-Builder](Plugin-UI-Builder)** 문서에서 확인하세요.

---

### ⚙️ 2) 코어 엔진 API 레퍼런스 👉 [Plugin-API-Reference 바로가기](Plugin-API-Reference)

INI 파일 분석/수정, Monaco 에디터 조작, 파일 시스템 I/O, 문법 진단 등 에디터 코어 엔진과의 상호작용 API 명세서입니다.

- **주요 수록 내용**:
  - **`context.ini`**: 주석과 포맷을 100% 보존하는 스마트 섹션 업서트(`upsertSection`), 병합(`merge`), 변수 추출(`getVariables`), 섹션 목록(`getSectionNames`), Raw 섹션 조작(`getSectionRaw`, `setSectionRaw`, `parseSectionLines`)
  - **`context.editor`**: Monaco 히스토리(`Ctrl+Z`)를 보존하는 `setText`, `insertText`, `replaceSelection`, 그리고 **인라인 Diff 제안 기능(`proposeChanges`)**
  - **`context.workspace`**: 작업영역 폴더/파일 읽기·쓰기(`readFile`, `writeFile`, `readDirectory`, `findFiles`), 작업 폴더 실시간 감지(`onDidChangeActiveFolder`), 사용자 파일 선택기(`pickFile`)
  - **`context.linter`**: XXMI/ZZMI 커스텀 문법 검사기 등록(`registerRule`), 허용 변수/리소스 등록(`registerAllowedVariable`, `registerAllowedResource`), 사후 진단 필터(`registerDiagnosticFilter`)
  - **`context.templates`**: 신규 파일 스니펫 및 템플릿 등록(`registerTemplate`)
  - **`context.storage`**: 플러그인별 독립 격리 Key-Value 영구 저장소(`get`, `set`, `delete`, `clear`)
  - **`context.system`**: 로컬 외부 CLI 프로세스 실행 (`exec`, `which`)
  - **`context.fetch`**: 웹 및 로컬 AI 모델(Ollama 등) 연동을 위한 네트워크 HTTP 요청

> 자세한 시그니처와 매개변수, 코드 예제는 **[Plugin-API-Reference](Plugin-API-Reference)** 문서에서 확인하세요.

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


