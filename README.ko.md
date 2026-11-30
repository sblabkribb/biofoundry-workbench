# Biofoundry Workbench

**실험을 계획하고, 팀의 기록을 다시 쓰고, 결과의 근거를 연구노트에 남깁니다.**

[English](README.md) · **한국어** · [Windows 다운로드](https://github.com/sblabkribb/biofoundry-workbench/releases/latest) · [단계별 영상 보기](https://sblabkribb.github.io/biofoundry-workbench/ko/)

## 시작하기

Windows x64 앱을 설치하고 보관함을 엽니다. labnoteO 보관함이 있으면 **기존 폴더 열기**, 연습할 폴더가 필요하면 **새 보관함 만들기**를 선택합니다. 보관함을 열면 노트 작성과 참고 자료 선택을 시작할 수 있습니다.

### AI 계정 연결하기

Workbench v0.1.5에서는 앱에 모델 API 키를 입력할 필요 없이 ChatGPT 또는 Google 계정으로 대화할 수 있습니다.

1. **설정 › 연동 › 외부 에이전트**에서 쓸 에이전트를 켭니다. **설치** 버튼이 표시되면 설치합니다. Codex와 Claude Code 연동에는 Node.js 22 이상이 필요합니다.
2. 아래 표에 따라 계정을 연결하고 Workbench에서 **연결 확인**을 누릅니다.
3. 대화 입력창의 **Workbench (기본)** 메뉴에서 에이전트를 선택합니다. 옆의 모델 메뉴에서 해당 에이전트가 제공하는 모델을 고를 수 있습니다.

| Workbench에 표시되는 이름 | 연결 방법 |
| --- | --- |
| **Codex (ChatGPT)** | 필요하면 Codex CLI를 설치한 뒤 터미널에서 `codex login`을 실행해 ChatGPT 계정으로 로그인합니다. 사용량은 계정의 Codex 한도를 따릅니다. [Codex CLI 안내](https://developers.openai.com/codex/cli/) |
| **Antigravity (Gemini)** | Google의 Antigravity CLI를 설치하고 터미널에서 `agy acp --login`을 실행해 Google 계정으로 로그인합니다. 새로 설치한 CLI를 앱에서 찾지 못하면 Workbench를 다시 시작합니다. [Google 로그인 안내](https://antigravity.google/docs/ide/extensions/acp/#authentication) |
| **Claude Code** | Workbench를 실행하기 전에 Windows 환경 변수 `ANTHROPIC_API_KEY`를 설정합니다. Claude 구독 로그인은 Anthropic이 승인한 연동에 한해 사용할 수 있습니다. |

**Workbench (기본)**으로 API 키를 사용하는 경우 **설정 › 연동 › AI 제공자**에서 키를 등록합니다.

## 따라 하기 · 플레이트 판독 검토 인수인계

동료가 남긴 플레이트 판독 기록을 검토한다고 가정합니다. 인수인계용 실험을 만들고 Workflow와 Unit Operation을 추가한 뒤, 샘플과 이전 대화의 결정 사항, 웹 보고서의 근거를 한 프로젝트에 모읍니다. Workbench 실험 노트 장면에는 예시 보관함과 합성 기록을 사용했습니다.

BF Workflow, PartBank, RAPID는 Workbench 안에서 공식 서비스를 열어 촬영했습니다. 사이트 화면에 나오는 메뉴는 한국어 자막으로 안내합니다.

https://github.com/user-attachments/assets/c7b91e5c-e3b9-41a7-9ab1-8ba5cd3a02bc

[전체 안내 영상 MP4](docs/media/walkthrough/ko/walkthrough.mp4) · [장면별로 보기](https://sblabkribb.github.io/biofoundry-workbench/ko/)

[프로젝트 시작](#1-프로젝트와-실험-만들기) · [workflow 만들기](#2-workflow와-unit-operation-만들기) · [PartBank 찾기](#3-partbank에서-참조-항목-찾기) · [랩샘플 사용](#4-랩샘플을-노트에서-사용하기) · [이전 대화 재사용](#5-다른-workflow의-대화-다시-쓰기) · [선택한 텍스트 첨부](#6-랩노트와-대화에서-선택한-부분-첨부하기) · [브라우저에서 첨부](#7-브라우저에서-고른-결과를-대화에-첨부하기) · [BioModel Portal](#8-biomodel-portal-연결-확인) · [RAPID](#9-기존-rapid-실행을-노트에-인용하기)

### 1. 프로젝트와 실험 만들기

사이드바에서 **새 프로젝트**를 만듭니다. 프로젝트를 펼치고 **새 실험**을 누르면 실험의 README 노트가 오른쪽에 열립니다. **이 프로젝트에서 새 대화**로 프로젝트에 속한 채팅을 시작할 수 있습니다.

https://github.com/user-attachments/assets/d8238762-e8f2-4c66-8e19-39bb25a24922

[MP4 보기](docs/media/walkthrough/ko/01-project.mp4)

### 2. Workflow와 Unit Operation 만들기

실험 노트에서 **Workflow 추가**를 누릅니다. 카탈로그에서 항목을 고르고 이름을 붙인 뒤, 열린 Workflow에서 **UO 추가**를 눌러 실제로 기록할 단계를 만듭니다. 영상에서는 기존 장비 보고서를 검토하는 단계를 추가합니다.

팀의 템플릿을 가져오려면 **설정 › 연동 › 연구 서비스 › bfworkflow**에서 서버나 데스크톱 앱을 고르고 API 키를 저장합니다. **Ctrl+P → bfworkflow 카탈로그 동기화하기**로 변경 사항을 확인합니다. 기존 노트는 **bfworkflow 설계에서 노트 만들기 → bfworkflow에 저장된 노트 쓰기**로 실험에 가져올 수 있습니다. [bfworkflow 열기](https://workflow.kbiofoundry.kr/)

**브라우저에서 유닛 오퍼레이션 찾기.** 오른쪽 패널에서 **새 브라우저 탭**을 열고 **bfworkflow** 바로 가기를 선택합니다. 대시보드에서 **Unit Operations 보기**를 누르고 이름이나 ID로 찾습니다. 영상에서는 `Liquid Handling`을 검색합니다. [BF Workflow 열기](https://workflow.kbiofoundry.kr/)

https://github.com/user-attachments/assets/9c95463b-f7f8-4621-90ce-d4bb4fdc3758

[MP4 보기](docs/media/walkthrough/ko/02-workflow.mp4)

### 3. PartBank에서 참조 항목 찾기

**보관함에 샘플 등록하기.** **설정 › 연동 › 연구 서비스 › partbank**에서 주소와 API 키를 저장하고 **검색에 쓸 연결**을 고릅니다. **샘플 › partbank**에서 항목을 찾아 **샘플로 가져오기**를 누릅니다. API 키는 PartBank의 **Profile › API Keys**에서 발급합니다. [PartBank 열기](https://partbank.kbiofoundry.kr/)

**원본 정보를 대화에 붙이기.** Workbench의 **새 브라우저 탭**에서 **PartBank**를 엽니다. 영상에서는 **Registry Overview** 제목을 드래그하고 브라우저 도구 모음의 **선택한 텍스트 첨부**를 누릅니다. 특정 항목을 참조하려면 원본을 열고 KID를 선택합니다. Workbench가 KID를 인식하면 **노트에 넣기 › 샘플 참조로 넣기 (PartBank)**로 남길 수 있습니다. [PartBank 열기](https://partbank.kbiofoundry.kr/registry/overview)

https://github.com/user-attachments/assets/c104d248-9eb6-4f9a-883b-8522e116d166

[MP4 보기](docs/media/walkthrough/ko/03-partbank.mp4)

### 4. 랩샘플을 노트에서 사용하기

Workflow 노트를 열어 둔 상태에서 샘플을 등록하고 **삽입**을 누릅니다. 나중에 다시 쓰려면 **샘플**에서 해당 항목을 우클릭하고 **참조 삽입**을 선택합니다. 노트에는 샘플 ID와 별칭이 함께 남습니다.

https://github.com/user-attachments/assets/56d5de8d-161d-4af8-a601-dd4932fd51ed

[MP4 보기](docs/media/walkthrough/ko/04-sample.mp4)

### 5. 다른 Workflow의 대화 다시 쓰기

새 프로젝트 대화에서 **@**를 입력하거나 **+**를 누릅니다. **대화**에서 이전 대화를 골라 붙입니다. 관련 Workflow나 Unit Operation도 함께 첨부할 수 있습니다. 메시지를 보내기 전에 입력창 아래에서 첨부 항목을 확인합니다.

https://github.com/user-attachments/assets/77c641fb-3e28-463f-a910-8a93fc4af592

[MP4 보기](docs/media/walkthrough/ko/05-reuse.mp4)

### 6. 랩노트와 대화에서 선택한 부분 첨부하기

노트에서 필요한 문단만 드래그한 뒤 **선택한 텍스트 첨부**를 누릅니다. 대화 메시지에서도 같은 방법으로 문장을 고릅니다. 입력창에 두 선택이 모두 붙으면 그 부분을 중심으로 질문할 수 있습니다.

https://github.com/user-attachments/assets/259f869d-2d2d-48aa-bae3-05de0910316a

[MP4 보기](docs/media/walkthrough/ko/06-selection.mp4)

### 7. 브라우저에서 고른 결과를 대화에 첨부하기

Workbench의 브라우저 탭에서 보고서를 엽니다. 문장을 선택하고 **선택한 텍스트 첨부**를 누르거나, **Ctrl+Shift+S**로 요소나 영역을 고릅니다. 출처를 노트에 남길 때는 **노트에 넣기**를 선택합니다.

https://github.com/user-attachments/assets/814d82c3-b7a4-485c-9ebe-88be67e4cc29

[MP4 보기](docs/media/walkthrough/ko/07-browser.mp4)

### 8. BioModel Portal 연결 확인

**설정 › 연동 › 외부 MCP 서버 › BioModel Portal**에서 KBF 로그인 토큰을 **토큰 저장**으로 등록하고 **연결 확인**을 누릅니다. 연결된 서버와 계정으로 접근 가능한 도구 수가 표시됩니다. 모델 목록은 포털에 로그인해 확인합니다. [BioModel Portal 열기](https://biomodel.kbiofoundry.kr/)

https://github.com/user-attachments/assets/d69627d9-fa85-49a7-abe0-abe7a8d5ebc7

[MP4 보기](docs/media/walkthrough/ko/08-biomodel.mp4)

### 9. 기존 RAPID 실행을 노트에 인용하기

Workbench 브라우저에서 **RAPID**를 열고 **모니터**를 눌러 실행 선택 메뉴와 상태 표시를 확인합니다. 검토하는 실행을 인용할 때는 해당 기록을 열고 ID를 선택합니다. Workbench가 ID를 인식하면 **노트에 넣기 › RAPID 실행 넣기**로 ID와 출처를 남깁니다. RAPID MCP 연결은 **설정 › 연동 › 외부 MCP 서버 › RAPID**에서 키를 저장한 뒤 **연결 확인**을 누릅니다. [RAPID 열기](https://rapid.kbiofoundry.kr/)

https://github.com/user-attachments/assets/37e7368d-cad1-465f-b3ec-b27fdd2e2d9f

[MP4 보기](docs/media/walkthrough/ko/09-rapid.mp4)

## 자주 쓰는 기능

| 하고 싶은 일 | Workbench에서 |
| --- | --- |
| AI 연결 방식 바꾸기 | [AI 계정 연결하기](#ai-계정-연결하기)를 참고합니다. |
| 대화 옆에 노트 띄우기 | 오른쪽 탭에서 노트를 보거나 탭의 분리 버튼으로 별도 창에 엽니다. |
| 에이전트가 제안한 편집 검토하기 | 승인 카드의 변경 내용부터 확인합니다. 추가 정보는 대화의 양식 카드에 채웁니다. |
| 바탕화면 펫 쓰기 | **설정 › 어시스턴트 › 어시스턴트 보이기**에서 켭니다. v0.1.5의 펫은 현재 대화의 AI 연결과 모델을 사용합니다. |
| 업데이트 적용하기 | 앱이 백그라운드에서 내려받으면 상태 표시줄의 **업데이트**를 누릅니다. |

## 출처

[labnoteO Desktop](https://github.com/sblabkribb/labnoteo-desktop)을 기반으로 만들었습니다. [저작권 고지](NOTICE) · [서드파티 고지](THIRD_PARTY_NOTICES.md)
