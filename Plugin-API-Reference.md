# 플러그인 코어 API 레퍼런스 (Plugin Core API Reference)

Migoto Studio 플러그인의 `activate(context)` 함수로 전달되는 `PluginContext`는 에디터 텍스트 제어, INI 구조 파싱 및 보존, 파일 입출력, 린터 확장, 시스템 프로세스 실행 등 코어 엔진과 상호작용할 수 있는 강력한 API들을 제공합니다.

---

## 📌 목차
1. [INI 구조 파싱 및 스마트 조작 API (`context.ini`)](#1-ini-구조-파싱-및-스마트-조작-api-contextini)
2. [에디터 제어 및 실시간 반응 API (`context.editor`)](#2-에디터-제어-및-실시간-반응-api-contexteditor)
3. [작업영역 및 파일 입출력 API (`context.workspace`)](#3-작업영역-및-파일-입출력-api-contextworkspace)
4. [린터 및 문법 검사 확장 API (`context.linter`)](#4-린터-및-문법-검사-확장-api-contextlinter)
5. [코드 템플릿 및 스니펫 등록 API (`context.templates`)](#5-코드-템플릿-및-스니펫-등록-api-contexttemplates)
6. [플러그인 독립 영속 스토리지 (`context.storage`)](#6-플러그인-독립-영속-스토리지-contextstorage)
7. [시스템 프로세스 실행 API (`context.system` - 데스크톱 전용)](#7-시스템-프로세스-실행-api-contextsystem---데스크톱-전용)
8. [네트워크 통신 API (`context.fetch`)](#8-네트워크-통신-api-contextfetch)
9. [콘솔 로깅 API (`context.logger`)](#9-콘솔-로깅-api-contextlogger)
10. [3D 모델 및 텍스처 슬롯 매칭 API (`context.slots`)](#10-3d-모델-및-텍스처-슬롯-매칭-api-contextslots)
11. [플러그인 생명주기 및 상태 관리 API (`context.plugins`)](#11-플러그인-생명주기-및-상태-관리-api-contextplugins)

---

## 1. INI 구조 파싱 및 스마트 조작 API (`context.ini`)

3DMigoto/XXMI 문법 체계에 특화된 INI 파서와 섹션 조작 도구입니다. 기존 주석과 코드 배치를 최대한 훼손하지 않고 안전하게 수정할 수 있습니다.

#### (1) `context.ini.parse(text?: string): IniDocument`
- 현재 활성 에디터 내용 또는 전달된 문자열을 파싱하여 구조화된 INI 문서를 반환합니다.
- 반환 객체: `{ preamble, sections, variables }`

#### (2) `context.ini.classifySection(name: string): string`
- 섹션 이름을 분석하여 3DMigoto 및 XXMI 전용 섹션 타입으로 자동 분류합니다.
- 반환값: `'Constants'` | `'KeyToggle'` | `'TextureOverride'` | `'CommandList'` | `'Resource'` | `'Custom'` 등

#### (3) `context.ini.merge(targetText: string, sourceText: string, options?): IniMergeResult`
- 두 INI 텍스트 간의 섹션과 변수를 스마트하게 병합합니다.

#### (4) `context.ini.formatSection(name: string, properties: Record<string, string>, options?): string`
- 속성 맵을 깔끔한 3DMigoto 표준 섹션 텍스트 블록으로 포맷팅합니다.

#### (5) `context.ini.upsertSection(contentOrName, sectionOrKeyValues, maybeKeyValues?)`
- 섹션이 기존 문서에 이미 존재하면 **기존 위치에서 속성값만 제자리 갱신**하고, 없으면 문서 끝에 새로 추가합니다.

#### (6) `context.ini.deleteSection(contentOrName, sectionName?)`
- 문서 내에서 특정 섹션을 깨끗하게 삭제하고 남은 텍스트를 반환합니다.

#### (7) `context.ini.formatKeyToggle(options)`
- 토글 키 정의 객체를 받아 3DMigoto 표준 `[KeyToggle...]` 섹션 문자열로 포맷팅합니다:
```typescript
const block = context.ini.formatKeyToggle({
  name: 'KeyToggleOutfit',
  key: 'no_modifiers VK_F4',
  type: 'cycle',
  variables: { '$outfit': '0, 1' },
});
```

#### (8) `context.ini.getSections(content?: string): string[]`
- 문서에 포함된 모든 섹션 이름 배열을 순서대로 반환합니다.

#### (9) `context.ini.getVariables(content?: string): Record<string, string>`
- `[Constants]` 섹션 등에 선언된 모든 전역 변수 목록을 추출합니다.

#### (10) `context.ini.extractSymbols(text?: string): IniSymbolsResult`
- 변수, 리소스, CommandList 목록을 고속으로 추출하여 자동완성 및 검증에 활용할 수 있는 심볼 세트를 반환합니다.

#### (11) 단축키 파싱 및 조합 유틸리티
- **`context.ini.parseKeyBinding(text: string): KeyBindingComponents`**: `alt no_ctrl VK_F4` 형태의 문자열을 수식키와 가상 키로 분해
- **`context.ini.formatKeyBinding(options): string`**: 분해된 컴포넌트를 3DMigoto 키 구문으로 합성
- **`context.ini.getKeyList(): VkKeyItem[]`**: 3DMigoto가 지원하는 모든 가상 키(`VK_*`) 목록 조회
- **`context.ini.formatDisplayKey(rawKey?: string, fallback?: string): string`**: 부정 플래그(`no_*`)를 제거하고 `Alt + F4` 형태의 읽기 쉬운 배지 표기 텍스트로 변환

#### (12) 중복 키 및 주석 보존 원본 섹션 조작 (Raw Section API)
`drawindexed = auto` 같은 다중 동일 키나 `if-endif` 조건문, 주석 배치를 100% 보존해야 하는 경우 원본 블록 조작 API를 사용합니다:
- **`context.ini.getSectionRaw(iniTextOrSectionName, sectionName?): string | null`**: 섹션 원본 블록 텍스트 추출
- **`context.ini.setSectionRaw(iniTextOrSectionName, sectionNameOrNewBlock, maybeNewBlock?): string`**: 원본 섹션 블록을 제자리 치환
- **`context.ini.parseSectionLines(iniOrBlockText, sectionName?): IniSectionLine[] | null`**: 섹션 내부를 주석/속성/조건문 라인 단위 구조체 배열로 정밀 분해

---

## 2. 에디터 제어 및 실시간 반응 API (`context.editor`)

- `getText()`: 현재 활성 탭 문서 전체 텍스트 반환
- `getSelectedText()`: 현재 드래그 선택된 텍스트 반환
- `setText(text)`: 에디터 전체 내용을 새 텍스트로 치환 (**Monaco `Ctrl+Z` 실행 취소 이력 완벽 보존**)
- `getLine(lineNumber)`: 특정 행 번호(1-indexed)의 텍스트 반환
- `getLineCount()`: 전체 줄 수 반환
- `insertText(text)`: 커서 위치에 텍스트 삽입
- `replaceSelection(text)`: 선택 영역을 새 텍스트로 교체
- `getCursor()`: 현재 커서 위치 `{ lineNumber, column }` 반환
- `setCursor(line, col)`: 커서 이동 및 해당 행으로 스크롤
- `onDidChangeText(listener)`: 문서 내용 변경 이벤트 구독 (언로드 시 자동 해제)
- `registerContextMenuAction(action)`: 에디터 우클릭 컨텍스트 메뉴 항목 등록
- `registerCustomViewer(options)`: 특정 확장자(예: `.buf`, `.ib`, `.dds`)를 위한 커스텀 인터랙티브 뷰어 등록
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

## 3. 작업영역 및 파일 입출력 API (`context.workspace`)

- `getCurrentFile()`: 현재 편집 중인 파일 정보 `{ name, path, location }` 또는 `null` 반환
- `getCurrentFolder()`: 현재 열려 있는 프로젝트/모드 루트 폴더 경로 반환
- `openFile(pathOrName)`: 지정된 경로의 파일을 에디터에서 열기
- `saveCurrentFile()`: 현재 열려 있는 파일을 디스크에 즉시 저장
- `readTextFile(path)`: 대상 텍스트 파일 내용을 읽어 반환 (`Promise<string>`)
- `writeTextFile(path, text)`: 대상 경로에 텍스트 파일 내용을 저장하거나 새로 생성 (`Promise<void>`)
- `readBinaryFile(path)`: 대상 바이너리 파일 바이트 배열을 읽어 반환 (`Promise<Uint8Array>`)
- `writeBinaryFile(path, bytes)`: 바이너리 파일(이미지, 3D 버퍼 등)을 저장하거나 새로 생성 (`Promise<void>`)
- `readDirectory(dirPath?)`: 특정 폴더 또는 작업영역 전체의 디렉터리 항목 목록(`DirEntry[]`)을 트리로 읽어옵니다.
  - 기본적으로 최대 8단계(`maxDepth: 8`)까지 하위 디렉터리 및 파일을 `children` 트리로 한 번에 재귀 수집하여 반환합니다.
  - 항목 객체는 `isDir`과 `isDirectory` 속성을 모두 제공하여 하위 호환성을 완벽하게 보장합니다.
- `findFiles(globPattern, options?)`: glob 패턴(예: `'**/*.ini'`, `'textures/**/*.dds'`, `'*.buf'`)을 기준으로 대상 워크스페이스 내 파일 경로 목록(`string[]`)을 고속으로 검색하여 반환합니다.
  - `options.cwd?: string`: 탐색 기준 루트 디렉터리 (생략 시 현재 활성 모드 폴더)
  - `options.maxResults?: number`: 반환할 최대 결과 파일 개수
- `pickFile(options?)`: 사용자가 시스템 파일 대화창에서 파일을 선택할 수 있도록 트리거합니다 (`Promise<string | null>`).
- `showInFolder(path)`: 운영체제 파일 탐색기에서 해당 파일의 위치를 강조 표시하여 엽니다.
- `createBackup(file, label?)`: 안전을 위해 현재 파일의 사본 백업을 생성합니다.
- `onDidChangeActiveFile(listener)`: 활성 에디터 파일이 변경되거나 열릴 때 호출되는 리스너 등록 (해제 함수 반환)
- `onDidChangeActiveFolder(listener)`: 모드 작업 폴더가 열리거나 닫힐 때 호출되는 리스너 등록 (열렸을 때 절대 경로 `string`, 닫혔을 때 `null` 전달, 해제 함수 반환)
- `onDidSaveFile(listener)`: 파일 저장이 완료되었을 때 호출되는 리스너 등록 (저장된 파일 `{ path, name }` 전달, 해제 함수 반환)
- `onDidCloseTab(listener)`: 에디터 탭이 닫혔을 때 호출되는 리스너 등록 (닫힌 탭 `{ tabId, filePath, title }` 전달, 해제 함수 반환)
- `onDidClearMemory(listener)`: 모드 폴더 닫기/변경 또는 작업 영역 초기화로 메모리가 제거될 때 호출되는 리스너 등록 (플러그인 자체 캐시 정리용, `reason`: `'folder_closed'` | `'folder_changed'` | `'reset'`, 해제 함수 반환)
- `getOpenTabs()`: 현재 열려 있는 모든 에디터/뷰어 탭 목록(`DocumentTab[]`) 반환
- `focusTab(tabId)`: 특정 탭으로 화면 전환
- `closeTab(tabId)`: 특정 탭 닫기

---

## 4. 린터 및 문법 검사 확장 API (`context.linter`)

Migoto Studio의 실시간 INI 구문 분석기에 외부 플러그인의 전용 검증 규칙을 주입하거나 사후 보정할 수 있습니다.

#### (1) `context.linter.registerRule(rule)`
새로운 실시간 린트 진단 규칙을 등록합니다:
```typescript
context.linter.registerRule({
  id: 'require-author-comment',
  name: '작성자 주석 검사',
  description: '모드 파일 상단에 작성자 주석이 있는지 검사합니다.',
  check(model) {
    const text = model.getValue();
    if (!text.includes('; Author:')) {
      return [{
        message: '파일 최상단에 ; Author: 주석을 권장합니다.',
        severity: 'info',
        lineNumber: 1,
        column: 1,
      }];
    }
    return [];
  }
});
```

#### (2) `context.linter.registerDiagnosticFilter(filter)`
다른 플러그인이나 코어가 생성한 에러/경고 마커 중 특정 조건(예: ZZMI 전용 문법, 반투명 TTL 구문)에 부합하는 항목을 가로채어 사후 억제하거나 경고 수준을 낮춥니다:
```typescript
context.linter.registerDiagnosticFilter((diagnostic, model) => {
  // TTL 투명도 라이브러리 리소스인 경우 미선언 경고를 무시하고 정상 처리
  if (diagnostic.message.includes('Resource\\TTL\\')) {
    return null; // 필터링하여 에러 제거
  }
  return diagnostic;
});
```

#### (3) 화이트리스트 등록
- **`registerAllowedResource(resourceName)`**: 특정 리소스 이름을 린터의 미선언 리소스 검사에서 예외 처리
- **`registerAllowedVariable(varName)`**: 특정 변수명을 미선언 변수 검사에서 예외 처리

---

## 5. 코드 템플릿 및 스니펫 등록 API (`context.templates`)

사이드바 템플릿 패널에 플러그인 전용 모드 코드 스니펫을 동적으로 추가합니다.
```typescript
context.templates.registerTemplate({
  id: 'custom-outline-pass',
  name: '외곽선 렌더 패스',
  category: '셰이더',
  description: '외곽선 효과를 추가하는 CommandList 템플릿입니다.',
  code: `[CommandListOutlinePass]\nrun = CustomShader\\Outline\n`,
});
```

---

## 6. 플러그인 독립 영속 스토리지 (`context.storage`)

플러그인 ID별로 격리된 영구 설정 저장 공간(`localStorage`)을 제공합니다.
```typescript
// 설정값 조회 (기본값 지원)
const apiKey = context.storage.get('apiKey', '');
const userConfig = context.storage.get('config', { mode: 'fast' });

// 설정값 저장
context.storage.set('apiKey', 'sk-...');
context.storage.set('config', { mode: 'precise' });

// 설정값 삭제
context.storage.remove('tempData');
```

---

## 7. 시스템 프로세스 실행 API (`context.system` - 데스크톱 전용)

데스크톱 환경(Windows Tauri)에서 외부 파이썬 스크립트나 CLI 유틸리티를 비동기 실행합니다.
```typescript
const result = await context.system.exec(
  'python',
  ['script.py', '--verbose'],
  context.workspace.getCurrentFolder(), // 작업 디렉터리 (선택)
  '표준 입력 텍스트\n' // stdin (선택)
);

console.log('종료 코드:', result.exitCode);
console.log('출력 내용:', result.stdout);
```

---

## 8. 네트워크 통신 API (`context.fetch`)

외부 REST API, GitHub 릴리스, LLM 서버 등과 비동기 HTTP 통신을 수행합니다. 브라우저 표준 `fetch` 규격과 동일합니다.
```typescript
const response = await context.fetch('https://api.github.com/repos/owner/repo/releases/latest');
const data = await response.json();
```

---

## 9. 콘솔 로깅 API (`context.logger`)

플러그인 실행 중 발생하는 동작 상태, 정보, 경고, 디버그 데이터, 오류 메시지를 에디터 하단의 **[출력 콘솔]**(`Ctrl+\``) 창에 실시간 출력합니다.  
각 로그에는 자동으로 해당 플러그인의 식별 태그(`[Plugin: 플러그인명]`)가 부착되며, 타임스탬프와 레벨별 색상 필터링, 객체 펼쳐보기, 클립보드 복사 기능을 지원합니다.

```typescript
// 1. 일반 정보 로그
context.logger.info('INI 모드 분석 완료', { sectionCount: 12 });

// 2. 경고 로그
context.logger.warn('일부 텍스처 해시 파일이 누락되었습니다.', missingList);

// 3. 에러 로그 (스택 트레이스 및 객체 지원)
try {
  runTask();
} catch (err) {
  context.logger.error('스크립트 실행 중 예외 발생:', err);
}

// 4. 디버그 로그
context.logger.debug('파싱 내부 파라미터:', intermediateData);
```

> **단축키 안내**: 에디터 상단 메뉴 **[보기] -> [콘솔창 보기]**, 단축키 **`Ctrl+\``**, 또는 하단 상태바의 **[콘솔]** 버튼을 통해 콘솔창을 언제든지 열고 닫을 수 있습니다.

---

## 10. 3D 모델 및 텍스처 슬롯 매칭 API (`context.slots`)

모드 폴더 내 INI 파일들을 스캔하여 3D 모델 부위(Head, Body, Dress, Hair, Face, Weapon 등)와 바인딩된 텍스처 슬롯(Diffuse, Normal, LightMap 등)을 추적하고 상호작용합니다.

#### (1) `context.slots.getSlots(): ModelSlot[]`
현재 분석/매칭된 모든 부위의 모델 및 텍스처 슬롯 목록을 반환합니다.

#### (2) `context.slots.getSlot(part: string): ModelSlot | undefined`
모드에서 동적으로 파악된 부위명(예: `'BodyA'`, `'BodyB'`, `'Tail'`, `'SharkBlade'` 등)이나 임의의 부위명 문자열로 대소문자 구분 없이 모델 슬롯 정보를 조회합니다. (사전 등록 부위뿐 아니라 모더가 명명한 모든 부위 지원)

#### (3) `context.slots.onDidChangeSlots(listener): () => void`
슬롯 매칭 결과가 갱신(수동 변경 또는 파일 저장 등)되었을 때 호출되는 리스너를 등록합니다. (플러그인 언로드 시 자동 해제)

#### (4) `context.slots.refreshSlots(): Promise<ModelSlot[]>`
모드 폴더와 열린 INI 파일들을 즉시 재분석하여 최신 슬롯 목록을 갱신합니다.

#### (5) `context.slots.setPartMapping(sectionName: string, part: string): void`
특정 섹션을 특정 부위로 수동 매칭합니다. (사용자 UI의 수동 매칭과 동일하게 반영)

#### (6) `context.slots.registerTextureSlotResolver(resolver): () => void`
게임/런처별 특수 텍스처 구문(예: ZZMI SlotFix, TTL 등)을 해석하기 위한 커스텀 슬롯 리졸버를 등록합니다.

#### (7) `context.slots.setTextureSlot(sectionName: string, slotId: string, textureFile: string, slotType?: string): void`
특정 모델 섹션에 매칭된 텍스처 슬롯의 파일명을 수동 지정/수정하거나 새 슬롯을 추가합니다.

#### (8) `context.slots.removeTextureSlot(sectionName: string, slotId: string): void`
특정 모델 섹션의 텍스처 슬롯을 수동 삭제합니다.

#### (9) `context.slots.getDetectedTextureFiles(): string[]`
INI 파일들 전역에서 감지된 텍스처/이미지 파일명 목록을 반환합니다.

```typescript
// 예: Diffuse 텍스처 파일명을 직접 수동 지정
context.slots.setTextureSlot('TextureOverrideJaneTail', 'Diffuse', 'Jane_Tail_D.dds', 'diffuse');

// 예: 불필요한 슬롯 제거
context.slots.removeTextureSlot('TextureOverrideJaneTail', 'UnusedSlot');
```

---

## 11. 플러그인 생명주기 및 상태 관리 API (`context.plugins`)

설치된 플러그인들의 상태를 파악하고, 플러그인의 활성화/비활성화/설치/삭제 이벤트를 실시간으로 감지합니다.

#### (1) `context.plugins.getPlugins(): PluginInfo[]`
현재 설치된 모든 플러그인 목록과 각 플러그인의 활성화 여부(`enabled`), 빌트인 여부(`isBuiltin`)를 반환합니다.

#### (2) `context.plugins.isEnabled(pluginId: string): boolean`
특정 플러그인의 현재 활성화 여부를 확인합니다.

#### (3) `context.plugins.onDidChangePlugins(listener): () => void`
플러그인이 **활성화(`activated`)**, **비활성화(`deactivated`)**, **설치(`installed`)**, **삭제(`uninstalled`)**될 때 발생하는 이벤트를 수신합니다.

#### (4) `context.plugins.installFromGitHub(url: string): Promise<boolean>`
GitHub 저장소 링크(예: `https://github.com/owner/repo` 또는 `owner/repo`)로부터 플러그인을 다운로드하여 자동 설치합니다. 최신 Release ZIP 또는 기본 브랜치 아카이브를 추출하여 설치합니다.

#### (5) `context.plugins.checkUpdates(): Promise<void>`
GitHub 출처가 등록된 모든 플러그인의 최신 릴리스 버전을 비동기로 확인하고 업데이트 가능 상태를 갱신합니다.

#### (6) `context.plugins.getGitHubSource(pluginId: string): PluginGitHubSource | undefined`
특정 플러그인의 등록된 GitHub 출처 정보를 조회합니다.

#### (7) `context.plugins.registerApi(api: any): void`
현재 플러그인의 공개 API를 등록하여 다른 플러그인이 사용할 수 있도록 공유합니다. (`activate(context)`에서 반환한 객체도 자동 등록됩니다.)

#### (8) `context.plugins.getPluginApi<T>(pluginId: string): T | undefined`
다른 플러그인이 공개한 API 객체를 조회합니다. 대상 플러그인이 미활성화 또는 미등록 상태이면 `undefined`를 반환합니다.

#### (9) `context.plugins.hasPluginApi(pluginId: string): boolean`
특정 플러그인의 공개 API 등록 여부를 확인합니다.

#### (10) `context.plugins.checkDependencies(pluginId: string): DependencyCheckResult[]`
특정 플러그인에 선언된 종속성(`dependencies`) 목록의 상태(정상, 누락, 비활성화, 버전 불일치)를 검사합니다.

#### (11) `context.plugins.installDependency(dependencyId: string, spec?: string): Promise<boolean>`
필요한 종속성 플러그인을 원격 GitHub 저장소 또는 매니페스트 스펙으로부터 비동기로 설치합니다.

```typescript
// 예: 공개 API 등록
context.plugins.registerApi({
  doTransform: (data) => transform(data),
});

// 예: 다른 플러그인의 API 호출
const transformer = context.plugins.getPluginApi('transformer-lib');
if (transformer) {
  transformer.doTransform(mesh);
}

// 예: 종속성 상태 확인
const depStatus = context.plugins.checkDependencies('my-tool');
```

---

## 🔗 관련 문서
- 📖 [플러그인 시스템 전체 가이드 (Plugin-System)](Plugin-System)
- 🎨 [고수준 UI 빌더 가이드 (Plugin-UI-Builder)](Plugin-UI-Builder)
- 🤖 [외부 AI 플러그인 제작 지침서 (docs/AGENTS.md)](https://github.com/DPN-dpn/migoto-studio/blob/main/docs/AGENTS.md)



