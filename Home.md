# Migoto Studio 공식 위키

**Migoto Studio**는 3DMigoto 및 XXMI 기반 게임 모딩 환경을 위해 설계된 특화형 INI 코드 에디터입니다.
일반 텍스트 편집기나 범용 코드 에디터에서 다루기 번거로운 모드 INI 문법 검증, 키 바인딩 설정, 텍스처 미리보기, 스크립트 실행, 차이점 비교(Diff) 기능을 통합하여 모더의 작업 생산성을 극대화합니다.

---

## 주요 핵심 기능

- **3DMigoto 전용 문법 분석 및 린터**
  - 섹션 헤더, 조건 분기(`if`, `else`, `endif`), 변수(`$var`), 리소스 슬롯 및 바인딩 구문 실시간 파싱
  - 미닫힌 섹션, 중복 섹션, 구문 불일치, 정의되지 않은 참조 및 미사용 리소스/변수 등 모드 오류를 사전에 감지하는 실시간 진단 제공
- **지능형 자동완성 (IntelliSense)**
  - 문서 내 선언된 변수, 리소스, CommandList 자동 추적 및 추천
  - DXGI 포맷(`format = DXGI_FORMAT_*`), 3DMigoto 전용 키워드 및 내장 템플릿 코드 스니펫 자동완성
- **3DMigoto 키 입력 도우미 (Key Helper)**
  - 에디터 내 `key = ` 구문에서 마우스 우클릭 시 컨텍스트 메뉴로 즉시 호출 (`Ctrl+Shift+K`)
  - 키보드/마우스 입력 자동 감지 및 가상 키(`VK_*`) 매핑
  - 3DMigoto 수식키 부정 조건(`no_ctrl`, `no_alt`, `no_shift`, `no_windows`, `no_modifiers`) 3단계 세그먼트 토글 제어
- **내장 파일 비교 (Diff) 뷰어**
  - 디스크 원본 파일, 클립보드 복사본, 직접 입력 텍스트와 현재 편집 내용 간 실시간 비교 (`Ctrl+Shift+D`)
  - Monaco Diff Editor 기반 변경 사항 시각화 및 원클릭 덮어쓰기/적용
- **전체 모드 폴더 탐색 및 작업자 신뢰 (Workspace Trust)**
  - 단일 모드 폴더뿐만 아니라 수십~수백 개의 모드가 모인 상위 전체 폴더도 탐색기 트리로 직접 열람 가능
  - 디렉터리 접근 권한 오류 방지 및 안전한 작업 환경을 보장하는 작업자 신뢰 확인 모달 및 화이트리스트 관리
- **독립적이고 안전한 플러그인 생태계**
  - 코어 에디터와 플러그인 간 완전한 탈종속화 구조
  - Python 스크립트 실행기, DDS/PNG 텍스처 뷰어, AI 분석 보조 도구 등 기본 탑재 및 사용자 플러그인(ZIP) 확장 지원

---

## 설치 및 실행 방법

### 1. Windows 데스크톱 앱 (권장)
최신 정식 버전은 [GitHub Releases](https://github.com/DPN-dpn/migoto-studio/releases)에서 다운로드할 수 있습니다.

- **설치형 패키지 (`Migoto-Studio-Setup-<version>.exe`)**: 시작 메뉴 바로가기 및 바탕화면 아이콘 등록, 자동 업데이트 알림 지원
- **포터블 압축 파일 (`Migoto-Studio-Portable-<version>.zip`)**: 별도 설치 과정 없이 압축 해제 후 `Migoto Studio.exe` 즉시 실행 가능

### 2. 웹 브라우저 (PWA)
설치 없이 웹 브라우저에서 바로 사용하거나 PWA(프로그레시브 웹 앱)로 로컬에 설치하여 오프라인에서도 사용할 수 있습니다.
- 브라우저 상단 주소창의 설치 아이콘 또는 타이틀바 우측의 [앱 설치] 버튼을 통해 독립 데스크톱 창 형태로 설치 가능합니다.

---

## 위키 문서 목차

- [사용자 가이드 (User Guide)](User-Guide)
  - UI 레이아웃, 파일 및 폴더 열기, 문자 인코딩, 문법 린터, 템플릿 패널, 환경 설정 (Settings)
- [키 입력 도우미 가이드](Key-Helper-Guide)
  - 키 도우미 사용법, 수식키 부정 조건 설정, 에디터 직접 반영
- [파일 비교(Diff) 뷰어 가이드](Diff-Viewer-Guide)
  - 디스크 파일 / 클립보드 / 텍스트 비교, 차이점 분석 및 적용
- [작업자 신뢰(Trust) 및 폴더 관리](Workspace-Trust)
  - 루트 모드 폴더 열기, 보안 신뢰 모달, 권한 문제 해결
- [플러그인 시스템 및 개발 가이드](Plugin-System)
  - 내장 플러그인 안내, 매니페스트(`plugin.json`), 모듈형 작성법 및 패키징
  - [고수준 UI 빌더 가이드 (Plugin-UI-Builder)](Plugin-UI-Builder): 폼 컨트롤, 레이아웃, 대화상자/마법사 탭, 메뉴바 등록
  - [코어 엔진 API 레퍼런스 (Plugin-API-Reference)](Plugin-API-Reference): INI 스마트 파싱/업서트, Monaco 에디터 및 인라인 Diff, 파일 I/O, 문법 린터
- [단축키 모음 (Shortcuts)](Keyboard-Shortcuts)
  - 전체 생산성 단축키 일람
