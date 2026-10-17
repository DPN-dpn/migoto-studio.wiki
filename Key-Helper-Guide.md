# 3DMigoto 키 입력 도우미 가이드 (Key Helper)

3DMigoto 모드에서 토글 키나 상태 전환 키를 지정할 때 가상 키 코드(`VK_*`)와 복잡한 수식키 문법(`no_modifiers`, `no_ctrl` 등)을 직관적인 UI로 쉽게 편집할 수 있는 도구입니다.

---

## 1. 키 도우미 실행 방법

키 입력 도우미는 에디터에서 편집 중인 `key = ` 라인과 긴밀하게 연동됩니다.

1. **우클릭 컨텍스트 메뉴**:
   - 에디터 내에서 `key = ` 구문이 포함된 줄(예: `key = no_modifiers VK_F1`) 위에 마우스 커서를 두고 우클릭합니다.
   - 컨텍스트 메뉴 상단에 나타나는 **[3DMigoto 키 바인딩 편집 (키 도우미)...]** 항목을 클릭합니다.
2. **단축키 (`Ctrl+Shift+K`)**:
   - `key = ` 구문 줄에 커서를 둔 상태에서 `Ctrl+Shift+K`를 누르면 즉시 실행됩니다.

> [!NOTE]
> `key = ` 구문이 아닌 일반 코드 라인에서는 컨텍스트 메뉴에 해당 항목이 나타나지 않으며, 오직 키 설정 줄에서만 동작하도록 안전하게 제어됩니다.

---

## 2. 모달 인터페이스 기능

### 1) 실시간 키보드/마우스 입력 감지
- 창이 열리면 최상단의 **[키를 직접 입력하세요]** 영역에 자동으로 포커스가 맞춰집니다.
- 키보드의 물리 키(예: `F1`, `Space`, `Tab`, `1`, `A` 등)를 누르면 실시간으로 3DMigoto 규격 가상 키(`VK_F1`, `VK_SPACE` 등)로 자동 감지 및 변환됩니다.
- 마우스 좌클릭(`VK_LBUTTON`), 우클릭(`VK_RBUTTON`), 휠 클릭(`VK_MBUTTON`), 사이드 버튼(`VK_XBUTTON1`, `VK_XBUTTON2`)도 클릭하여 바로 감지할 수 있습니다.

### 2) 3단계 수식키 조건 제어 (부정 조건 지원)
3DMigoto 엔진은 특정 수식키가 눌리지 않았음을 명시하는 부정 수식키(`no_ctrl`, `no_alt` 등) 문법을 지원합니다.
키 도우미에서는 4대 수식키(Ctrl, Alt, Shift, Win)에 대해 각각 3단계 세그먼트 버튼을 제공합니다:

- **`[무관]` (기본값)**: 해당 수식키의 눌림 여부를 따지지 않습니다.
- **`[+ 필수]` (초록색)**: 해당 키가 반드시 함께 눌려야 함을 의미합니다 (`ctrl`, `alt`, `shift`, `windows`).
- **`[- 부정]` (빨간색)**: 해당 키가 절대 눌려있지 않아야 함을 의미합니다 (`no_ctrl`, `no_alt`, `no_shift`, `no_windows`).

> [!TIP]
> **단독 키 바인딩 팁**:
> 모든 수식키를 `[무관]`으로 두면 3DMigoto 표준 규격에 따라 자동으로 앞에 `no_modifiers`가 부여되어, 의도치 않은 수식키 조합으로 인한 오작동을 방지합니다.

### 3) 가상 키 목록 검색 및 수동 선택
- 키보드에 없는 특수 키나 패드 키를 설정하고 싶다면 하단 가상 키 목록에서 카테고리별 탭(기능키, 영숫자, 넘패드, 탐색/편집, 마우스 등)을 선택하거나, 우측 검색창에 키 이름을 입력하여 바로 선택할 수 있습니다.

### 4) 실시간 코드 미리보기
- 설정한 키와 수식키 조합이 3DMigoto에서 인식되는 실제 구문 형태로 하단 미리보기에 실시간으로 표시됩니다.
  - 예시 1: `no_modifiers VK_F1`
  - 예시 2: `ctrl VK_SPACE`
  - 예시 3: `ctrl no_alt no_shift VK_F2`

---

## 3. 에디터에 적용하기

- **[에디터에 적용] 버튼 (`Enter`)**:
  - 컨텍스트 메뉴로 열었던 원래 라인의 기존 들여쓰기(공백 및 탭)와 `key = ` 접두사를 그대로 유지하면서, 키 바인딩 값 부분만 정밀하게 치환합니다.
- **[값만 복사] 버튼**:
  - 생성된 키 바인딩 문자열(예: `ctrl no_alt VK_F1`)만 클립보드에 복사하여 다른 곳에 붙여넣을 수 있습니다.
- **[닫기] / `Esc`**:
  - 변경 사항을 취소하고 창을 닫습니다.

---

## 4. 플러그인 개발자용 API (`context.ui.openKeyBindingModal`)

플러그인 개발자는 자체 위젯이나 폼에서 동일한 키 도우미 모달을 프로그래밍 방식으로 호출할 수 있습니다.

```typescript
// 1. 비동기 Promise 방식 호출
const selectedKey = await context.ui.openKeyBindingModal({
  title: '의상 토글 키 설정',
  initialKey: 'no_modifiers alt VK_F4',
});

if (selectedKey) {
  console.log('선택된 키:', selectedKey); // e.g. "ctrl no_alt VK_F4"
}

// 2. 키 파싱 및 조합 유틸리티 (context.ini)
const parsed = context.ini.parseKeyBinding('ctrl no_alt VK_F4');
// { vk: 'VK_F4', ctrl: 'require', alt: 'exclude', shift: 'none', win: 'none' }

const keyStr = context.ini.formatKeyBinding({
  vk: 'VK_F4',
  ctrl: 'require',
  alt: 'exclude',
}); // "ctrl no_alt VK_F4"

const keys = context.ini.getKeyList(); // 3DMigoto 지원 가상 키 전체 목록
```

또한 선언형 폼(`context.ui.openFormTab`)에서 `{ type: 'key' }` 필드를 선언하거나, UI 빌더에서 `context.ui.createKeyInput()` 위젯을 사용하면 실시간 [키 감지] 버튼과 함께 [키 도우미] 모달 버튼이 기본 포함됩니다.
