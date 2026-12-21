# 💻 RemoteWork — 원격 근무용 업무처리 시스템

![C#](https://img.shields.io/badge/C%23-239120?style=flat) ![Windows Forms](https://img.shields.io/badge/UI-Windows%20Forms-0078D4?style=flat) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-232323?style=flat&logo=flask&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)

직원은 배정된 업무에 결과물을 제출하고 관리자는 제출 내용을 검토해 승인하거나 반려합니다. 데스크톱과 웹에서 업무 처리 과정을 확인할 수 있습니다.

> **결과물 제출·재제출, 관리자 검토, 업무 이력 조회**를 담당했습니다. 화면과 처리 로직을 중심으로 관련된 서버 코드도 함께 안내합니다.

## 📌 프로젝트 개요

반려된 업무를 다시 제출했을 때 어느 파일이 바뀌었는지 확인할 수 있도록 제출 회차를 나눴습니다. 직원은 이전 설명과 첨부파일을 확인할 수 있고 지정 관리자는 최신 회차를 검토합니다.

| 개발 기간 | 참여 형태 | 담당 범위 |
| --- | --- | --- |
| 2026.10.16 – 2026.10.28 | 5인 팀 프로젝트 | 결과물·검토·이력 |

## 🎥 시연

[**제출부터 검토까지 · 1분 2초**](https://github.com/KimChaeYeon12/RemoteWork/releases/download/presentation/RemoteWork-results.mp4)　·　[전체 영상 · 6분 45초](https://github.com/KimChaeYeon12/RemoteWork/releases/download/presentation/RemoteWork-full.mp4)　·　[발표 자료](https://github.com/KimChaeYeon12/RemoteWork/releases/download/presentation/RemoteWork.pptx)　·　[소스 코드](src/)

[![제출부터 검토까지 · 1분 2초 미리보기](docs/demo/preview.gif)](https://github.com/KimChaeYeon12/RemoteWork/releases/download/presentation/RemoteWork-results.mp4)

전체 영상의 직원 제출(04:23), 관리자 검토·이력(02:29), 웹 화면(06:30)을 업무 순서대로 편집했습니다. 결과 반려 화면은 실제 폼에 예시 데이터를 넣어 캡처했습니다.

## ⚙️ 주요 기능 — 전체 프로젝트

| 구분 | 기능 |
| --- | --- |
| 근태 | 근무 상태와 출퇴근 기록, 연차 신청 및 검토 |
| 업무 관리 | 업무 배정, 진행 상태 확인, 기한 연장 요청 |
| 결과물 | 결과 설명 작성, 파일 첨부, 회차별 재제출 |
| 검토와 이력 | 승인·반려, 변경 유형별 검색과 상세 내역 확인 |
| 협업 | 공지사항, 협업 요청, 대화와 파일 공유 |

## 👩‍💻 담당 역할 — 결과물·검토·이력

| 담당 영역 | 구현 내용 | 주요 코드 |
| --- | --- | --- |
| 제출 조건 | 진행 상태와 마감일을 확인하고 결과 설명 입력 여부를 검사합니다. | [SubmissionForm.cs](src/RemoteWork.WinForms/Features/Results/SubmissionForm.cs#L245) |
| 첨부파일 | 파일당 25MiB, 최대 10개로 제한하고 제출 전 크기와 수정 시각을 재검사합니다. | [SubmissionForm.cs](src/RemoteWork.WinForms/Features/Results/SubmissionForm.cs#L309) |
| 회차별 조회 | 이전 회차의 설명과 첨부파일을 표시하고 파일 다운로드를 처리합니다. | [ReviewsControl.cs](src/RemoteWork.WinForms/Features/Results/ReviewsControl.cs#L318) |
| 관리자 검토 | 검토 가능 여부를 확인하고 반려 사유가 비어 있으면 처리를 중단합니다. | [ReviewDecisionForm.cs](src/RemoteWork.WinForms/Features/Results/ReviewDecisionForm.cs#L117) |
| 업무 이력 | 업무와 변경 유형으로 필터링하고 처리자·시각·변경 내역을 표시합니다. | [HistoryControl.cs](src/RemoteWork.WinForms/Features/Results/HistoryControl.cs#L147) |
| 웹 화면 | 브라우저에서 결과 목록과 선택한 제출물의 상세 내용을 보여 줍니다. | [결과물 템플릿](src/RemoteWork.Server/remotework/templates/results/index.html#L1) |

## 🔄 시스템 구조

```mermaid
flowchart LR
    A[WinForms] --> C[Flask 서버]
    B[웹 브라우저] --> C
    C --> D[업무 및 제출 회차 관리]
    D --> E[(MySQL)]
    D --> F[첨부파일 관리]
```

## 📎 반려 후 재제출 과정

| 단계 | 처리 방식 |
| --- | --- |
| 1차 제출 | 담당자가 진행 중인 업무에 설명과 첨부파일을 등록합니다. |
| 반려 | 지정 관리자가 최신 제출 건을 검토합니다. 반려 사유가 비어 있으면 반려할 수 없습니다. |
| 2차 제출 | 새 회차를 만들고 이전 회차의 설명과 첨부파일을 보존합니다. |
| 승인 | 지정 관리자가 최신 회차의 결과물을 확인한 뒤 승인합니다. |

<details>
<summary>발표 자료에서 승인·반려 처리 과정 보기</summary>

![승인과 반려 처리 과정](docs/demo/decision.jpeg)

</details>

## 💡 핵심 구현

### 검토할 수 있는 회차와 조회할 수 있는 회차

직원과 관리자가 이전 파일을 다시 열어 볼 수 있도록 과거 회차를 보존합니다. [검토 권한 확인](src/RemoteWork.WinForms/Features/Results/ReviewsControl.cs#L376)에서는 선택한 제출 건이 최신인지, 현재 사용자가 검토할 수 있는지 확인합니다.

### 웹과 데스크톱의 연결

[웹 요청 처리](src/RemoteWork.Server/remotework/features/results_web.py)와 [결과물 API](src/RemoteWork.Server/remotework/features/results.py)를 통해 제출과 검토 요청을 처리합니다. [웹 이력 화면](src/RemoteWork.Server/remotework/templates/results/history.html)에서는 업무가 바뀐 순서를 확인할 수 있습니다.

## 🖥️ 기능별 화면

<details open>
<summary><strong>1. 결과물 제출과 재제출</strong></summary>

업무 상태와 마감일을 확인한 뒤 결과 설명과 파일을 제출할 수 있게 했습니다. 설명은 필수이며 첨부파일은 최대 10개, 파일당 최대 25MiB입니다. 제출 직전에 크기와 수정 시각을 다시 비교해 선택 후 바뀐 파일을 확인합니다.

| 결과 설명과 첨부파일 추가 | 제출 후 업무 상태 |
| :---: | :---: |
| ![결과 설명과 첨부파일 추가](docs/demo/attach.jpg) | ![제출 후 업무 상태](docs/demo/submit.jpg) |

| 발표 자료 · 재제출과 회차 관리 | 발표 자료 · 목록과 상세 조회 |
| :---: | :---: |
| ![발표 자료 · 재제출과 회차 관리](docs/demo/resubmit.jpeg) | ![발표 자료 · 목록과 상세 조회](docs/demo/result-list.jpeg) |

</details>

<details>
<summary><strong>2. 관리자 검토와 파일 조회</strong></summary>

지정된 관리자가 최신 제출 건을 승인하거나 반려할 수 있습니다. 반려할 때는 사유를 입력해야 합니다. 재제출 시 이전 회차의 설명과 파일을 보존하고 원하는 회차의 첨부파일을 내려받을 수 있게 했습니다.

| 검토 대상과 이전 제출 내역 | 관리자 승인 화면 |
| :---: | :---: |
| ![검토 대상과 이전 제출 내역](docs/demo/results.jpg) | ![관리자 승인 화면](docs/demo/review.jpg) |

| 반려 사유 입력 예시 | 승인 결과가 반영된 업무 화면 |
| :---: | :---: |
| ![반려 사유 입력 예시](docs/demo/rejection.png) | ![승인 결과가 반영된 업무 화면](docs/demo/approved.jpg) |

</details>

<details>
<summary><strong>3. 업무 이력과 웹 화면</strong></summary>

업무와 변경 유형을 기준으로 기록을 필터링하고 선택한 항목의 처리자, 처리 시각과 변경 내용을 표시합니다. 웹에서도 제출 기록과 결과 상세 정보를 조회할 수 있습니다.

| 변경 내역과 상세 정보 | 발표 자료 · 이력 조회 과정 |
| :---: | :---: |
| ![변경 내역과 상세 정보](docs/demo/history.jpg) | ![발표 자료 · 이력 조회 과정](docs/demo/changes.jpeg) |

| 웹 업무 상세 화면 | 웹 결과 상세 및 파일 다운로드 |
| :---: | :---: |
| ![웹 업무 상세 화면](docs/demo/web.jpg) | ![웹 결과 상세 및 파일 다운로드](docs/demo/web2.jpg) |

</details>

## 🛠️ 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 데스크톱 | C# · .NET 8 · Windows Forms |
| 웹과 서버 | Python · Flask · HTML · CSS · JavaScript |
| 데이터 관리 | MySQL · SQLAlchemy · PyMySQL |

## 📁 저장소 구조

```text
RemoteWork/
├── src/
│   ├── RemoteWork.sln
│   ├── RemoteWork.WinForms/Features/Results/   제출·검토·이력 화면
│   ├── RemoteWork.Server/remotework/
│   │   ├── features/                           서버 처리 로직
│   │   └── templates/results/                  웹 화면
│   ├── Devices/                                근태 장치 연동
│   └── Tests/                                  기능별 테스트
├── docs/demo/                  기능별 이미지와 시연 미리보기
└── README.md
```

## 🔧 빌드 및 실행

1. Windows에 .NET 8 SDK와 Python을 설치합니다. MySQL로 실행할 때는 [DB 초기화 안내](src/docs/SETUP.md)와 [환경 설정 예시](src/RemoteWork.Server/.env.example)를 참고합니다.
2. [팀 실행 안내](src/README.md)에 따라 데모 환경은 `src/Start-Demo.cmd`, MySQL 환경은 `src/Start-MySQL.cmd`로 시작합니다.
3. 서버가 실행된 상태에서 [RemoteWork.sln](src/RemoteWork.sln)을 열고 WinForms 클라이언트를 시작합니다.

담당자가 파일을 첨부해 제출한 후 지정 관리자가 반려 사유를 작성합니다. 수정한 파일을 재제출하고 이전 회차의 첨부파일을 내려받을 수 있는지, 최신 회차만 검토할 수 있는지 확인합니다.

[팀 프로젝트 원본 저장소](https://github.com/Esp3ra/2026-Moble-2nd-Team-Project)
