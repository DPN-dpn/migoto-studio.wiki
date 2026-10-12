# 플러그인 시스템 및 개발 가이드

Migoto Studio는 다양한 모딩 확장 기능을 안전하게 추가할 수 있는 독립형 플러그인 시스템을 갖추고 있습니다.

---

## 1. 아키텍처 및 철학

- **코어 탈종속화 (Decoupled Core)**:
  - 코어 에디터는 플러그인에 종속되지 않습니다. 모든 플러그인을 비활성화하더라도 파일 탐색기, 문법 분석기, 템플릿 패널 등 핵심 기능은 100% 온전하게 작동합니다.
- **Web Worker 샌드박스 격리**:
  - 외부 플러그인은 격리된 Web Worker 환경에서 실행되어 메인 UI 스레드와 분리되며, 앱의 안정성을 해치지 않습니다.

---

## 2. 기본 내장 플러그인

Migoto Studio에는 기본적으로 3가지 유용한 모딩 도구가 사전 탑재되어 있습니다:

| 플러그인 | 설명 |
| :--- | :--- |
| **Python Runner** | 모드 변환 스크립트, 버텍스 버퍼 추출 도구 등 모딩에 자주 사용되는 파이썬 자동화 스크립트를 에디터 내부에서 바로 실행합니다. |
| **DDS / Image Viewer** | 게임 내 3D 텍스처 파일인 DirectDraw Surface(`.dds`) 및 일반 이미지(`.png`, `.jpg`)를 에디터 내에서 실시간으로 디코딩하고 시각화합니다. |
| **AI Assistant** | 모드 INI 구조 분석, 에러 수정 제안, 토글 구문 생성 등을 지원하는 AI 보조 도구입니다. |

---

## 3. 플러그인 관리자 활용 (`Ctrl+Shift+P`)

액티비티 바의 **[플러그인]** 탭을 클릭하여 설치된 플러그인을 관리할 수 있습니다:

- **활성화 / 비활성화 토글**: 스위치를 클릭하여 불필요한 플러그인을 즉시 끌 수 있습니다.
- **툴바 순서 조절**: 플러그인 카드의 상하 스텝퍼 버튼(`▲` / `▼`)을 눌러 액티비티 바에서 표시되는 아이콘 순서를 자유롭게 조정할 수 있습니다.
- **외부 플러그인 설치**: 상단 [플러그인 설치] 버튼을 눌러 `.zip` 형식으로 패키징된 커스텀 플러그인을 추가할 수 있습니다.

---

## 4. 커스텀 플러그인 개발 명세

자신만의 플러그인을 제작하여 배포할 수 있습니다. 플러그인은 `.zip` 아카이브 내에 `manifest.json`과 실행 스크립트를 포함해야 합니다.

### 1) manifest.json 기본 구조
```json
{
  "id": "my-custom-mod-tool",
  "name": "My Custom Mod Tool",
  "version": "1.0.0",
  "description": "3DMigoto 모드 보조 도구 플러그인",
  "author": "ModderName",
  "entry": "dist/index.js",
  "icon": "icon.svg",
  "contributes": {
    "views": [
      {
        "id": "custom-panel",
        "title": "커스텀 도구",
        "icon": "tools"
      }
    ]
  }
}
```

### 2) 메시지 통신 인터페이스
플러그인은 메인 스레드와 표준 `postMessage` 규격으로 통신합니다:

```javascript
// 플러그인 진입 스크립트 예시 (Worker)
self.onmessage = (event) => {
  const { type, payload } = event.data;
  if (type === 'INIT') {
    self.postMessage({
      type: 'LOG',
      payload: '플러그인이 성공적으로 초기화되었습니다.'
    });
  }
};
```
