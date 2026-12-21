<div align="center">

# RemoteWork

### 원격 근무용 업무처리 시스템

<img alt="C#" src="https://img.shields.io/badge/C%23-239120?style=flat-square"> <img alt="Windows Forms" src="https://img.shields.io/badge/UI-Windows%20Forms-0078D4?style=flat-square"> <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square"> <img alt="Flask" src="https://img.shields.io/badge/Flask-232323?style=flat-square"> <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square">

[**제출부터 검토까지 · 1분 2초**](https://github.com/KimChaeYeon12/RemoteWork/releases/download/presentation/RemoteWork-results.mp4) · [전체 영상 · 6분 45초](https://github.com/KimChaeYeon12/RemoteWork/releases/download/presentation/RemoteWork-full.mp4) · [발표 자료](https://github.com/KimChaeYeon12/RemoteWork/releases/download/presentation/RemoteWork.pptx) · [소스 코드](RemoteWork/src/)

</div>

## 프로젝트 개요

직원이 업무 결과를 제출하면 지정된 관리자가 검토한 뒤 승인하거나 반려합니다. 반려된 업무를 다시 제출하면 새 회차가 생깁니다. 이전에 제출한 파일과 반려 사유는 해당 회차에서 다시 볼 수 있습니다.

결과물 제출과 검토 화면, 업무 이력 조회를 맡았습니다. 이전 회차의 파일은 열어 보되 승인과 반려는 최신 제출 건에서만 가능하도록 구분했습니다.

| 항목 | 내용 |
| --- | --- |
| 프로젝트명 | 원격 근무용 업무처리 시스템 |
| 개발 기간 | 2026.10.16 ~ 2026.10.28 |
| 개발 인원 | 5명 |
| 사용자 | 업무 담당자, 검토 관리자 |
| 담당 업무 | 결과물 제출과 재제출, 관리자 검토, 첨부파일 조회, 업무 이력 검색 |

## 개발 환경 / 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 개발 언어 | C#, Python, JavaScript, SQL |
| 개발 도구 | Visual Studio, Visual Studio Code |
| 데스크톱 | .NET 8, Windows Forms |
| 웹 화면 | HTML, CSS, JavaScript, Jinja |
| 서버 | Flask 3.1.3, Waitress 3.0.2 |
| 데이터베이스 | MySQL, SQLAlchemy 2.0.54, PyMySQL 1.1.3 |

## 시연 영상

[![제출부터 검토까지 · 1분 2초 미리보기](RemoteWork/docs/demo/preview.gif)](https://github.com/KimChaeYeon12/RemoteWork/releases/download/presentation/RemoteWork-results.mp4)

전체 영상의 직원 제출(04:23), 관리자 검토·이력(02:29), 웹 화면(06:30)을 업무 순서대로 편집했습니다. 결과 반려 화면은 실제 폼에 예시 데이터를 넣어 캡처했습니다.

## 주요 기능

| 구분 | 기능 |
| --- | --- |
| 근태 | 근무 상태와 출퇴근 기록, 연차 신청 및 검토 |
| 업무 관리 | 업무 배정, 진행 상태 확인, 기한 연장 요청 |
| 결과물 | 결과 설명 작성, 파일 첨부, 회차별 재제출 |
| 검토와 이력 | 승인·반려, 변경 유형별 검색과 상세 내역 확인 |
| 협업 | 공지사항, 협업 요청, 대화와 파일 공유 |

## 담당 기능

| 담당 영역 | 구현 내용 | 주요 코드 |
| --- | --- | --- |
| 제출 조건 | 진행 상태와 마감일을 확인하고 결과 설명 입력 여부를 검사합니다. | [마감일](RemoteWork/src/RemoteWork.WinForms/Features/Results/SubmissionForm.cs#L245) · [입력 검사](RemoteWork/src/RemoteWork.WinForms/Features/Results/SubmissionForm.cs#L385) |
| 첨부파일 | 파일당 25 MiB, 최대 10개로 제한하고 제출 전 크기와 수정 시각을 재검사합니다. | [SubmissionForm.cs](RemoteWork/src/RemoteWork.WinForms/Features/Results/SubmissionForm.cs#L309) |
| 회차별 조회 | 이전 회차의 설명과 첨부파일을 표시하고 파일 다운로드를 처리합니다. | [ReviewsControl.cs](RemoteWork/src/RemoteWork.WinForms/Features/Results/ReviewsControl.cs#L318) |
| 관리자 검토 | 검토 가능 여부를 확인하고 반려 사유가 비어 있으면 처리를 중단합니다. | [ReviewDecisionForm.cs](RemoteWork/src/RemoteWork.WinForms/Features/Results/ReviewDecisionForm.cs#L117) |
| 업무 이력 | 업무와 변경 유형으로 필터링하고 처리자·시각·변경 내역을 표시합니다. | [HistoryControl.cs](RemoteWork/src/RemoteWork.WinForms/Features/Results/HistoryControl.cs#L147) |
| 웹 화면 | 브라우저에서 결과 목록과 선택한 제출물의 상세 내용을 보여 줍니다. | [결과물 템플릿](RemoteWork/src/RemoteWork.Server/remotework/templates/results/index.html#L1) |

## 시스템 구성

```mermaid
flowchart LR
    A[WinForms] --> C[Flask 서버]
    B[웹 브라우저] --> C
    C --> D[업무 및 제출 회차 관리]
    D --> E[(MySQL)]
    D --> F[첨부파일 관리]
```

## 반려 후 재제출 과정

| 단계 | 처리 방식 |
| --- | --- |
| 1차 제출 | 담당자가 진행 중인 업무에 설명과 첨부파일을 등록합니다. |
| 반려 | 지정 관리자가 최신 제출 건을 검토합니다. 반려 사유가 비어 있으면 반려할 수 없습니다. |
| 2차 제출 | 새 회차를 만들고 이전 회차의 설명과 첨부파일을 보존합니다. |
| 승인 | 지정 관리자가 최신 회차의 결과물을 확인한 뒤 승인합니다. |

<details>
<summary>발표 자료에서 승인·반려 처리 과정 보기</summary>

![승인과 반려 처리 과정](RemoteWork/docs/demo/decision.jpeg)

</details>

## 기능별 화면

<details open>
<summary><strong>1. 결과물 제출과 재제출</strong></summary>

결과 설명은 필수입니다. 파일은 한 번에 최대 10개까지 첨부할 수 있고 파일당 용량은 25 MiB로 제한합니다.

| 결과 설명과 첨부파일 추가 | 제출 후 업무 상태 |
| :---: | :---: |
| ![결과 설명과 첨부파일 추가](RemoteWork/docs/demo/attach.jpg) | ![제출 후 업무 상태](RemoteWork/docs/demo/submit.jpg) |

| 발표 자료 · 재제출과 회차 관리 | 발표 자료 · 목록과 상세 조회 |
| :---: | :---: |
| ![발표 자료 · 재제출과 회차 관리](RemoteWork/docs/demo/resubmit.jpeg) | ![발표 자료 · 목록과 상세 조회](RemoteWork/docs/demo/result-list.jpeg) |

</details>

<details>
<summary><strong>2. 관리자 검토와 파일 조회</strong></summary>

회차별 설명과 첨부파일을 확인하고 최신 제출 건을 승인하거나 반려하는 화면입니다.

| 검토 대상과 이전 제출 내역 | 관리자 승인 화면 |
| :---: | :---: |
| ![검토 대상과 이전 제출 내역](RemoteWork/docs/demo/results.jpg) | ![관리자 승인 화면](RemoteWork/docs/demo/review.jpg) |

| 반려 사유 입력 예시 | 승인 결과가 반영된 업무 화면 |
| :---: | :---: |
| ![반려 사유 입력 예시](RemoteWork/docs/demo/rejection.png) | ![승인 결과가 반영된 업무 화면](RemoteWork/docs/demo/approved.jpg) |

</details>

<details>
<summary><strong>3. 업무 이력과 웹 화면</strong></summary>

데스크톱의 업무 변경 내역과 웹에서 같은 업무의 제출물을 조회하는 화면입니다.

| 변경 내역과 상세 정보 | 발표 자료 · 이력 조회 과정 |
| :---: | :---: |
| ![변경 내역과 상세 정보](RemoteWork/docs/demo/history.jpg) | ![발표 자료 · 이력 조회 과정](RemoteWork/docs/demo/changes.jpeg) |

| 웹 업무 상세 화면 | 웹 결과 상세 및 파일 다운로드 |
| :---: | :---: |
| ![웹 업무 상세 화면](RemoteWork/docs/demo/web.jpg) | ![웹 결과 상세 및 파일 다운로드](RemoteWork/docs/demo/web2.jpg) |

</details>

## 프로젝트 구조

아래 경로는 [`RemoteWork/`](RemoteWork/) 폴더를 기준으로 합니다.

| 경로 | 설명 |
| --- | --- |
| [`src/RemoteWork.sln`](RemoteWork/src/RemoteWork.sln) | 데스크톱 솔루션 |
| [`src/RemoteWork.WinForms/Features/Results/`](RemoteWork/src/RemoteWork.WinForms/Features/Results/) | 결과물 제출, 회차별 조회, 검토, 이력 화면 |
| [`src/RemoteWork.Server/remotework/features/results.py`](RemoteWork/src/RemoteWork.Server/remotework/features/results.py) | 결과물 제출 및 검토 API |
| [`src/RemoteWork.Server/remotework/features/results_web.py`](RemoteWork/src/RemoteWork.Server/remotework/features/results_web.py) | 웹 화면의 결과물 요청 처리 |
| [`src/RemoteWork.Server/remotework/templates/results/`](RemoteWork/src/RemoteWork.Server/remotework/templates/results/) | 결과 목록, 상세 화면과 업무 이력 템플릿 |
| [`src/RemoteWork.Server/requirements.txt`](RemoteWork/src/RemoteWork.Server/requirements.txt) | 서버 패키지와 버전 |
| [`src/Devices/`](RemoteWork/src/Devices/) | 근태 장치 연동 |
| [`src/Tests/`](RemoteWork/src/Tests/) | 기능별 테스트 |
| [`src/docs/SETUP.md`](RemoteWork/src/docs/SETUP.md) | 서버 환경과 데이터베이스 설정 문서 |
| [`docs/demo/`](RemoteWork/docs/demo/) | 기능별 화면과 시연 영상 미리보기 |

[팀 프로젝트 원본 저장소](https://github.com/Esp3ra/2026-Moble-2nd-Team-Project)

## 주요 코드 구성

### 첨부한 파일이 바뀌었을 때

[ReadAttachment](RemoteWork/src/RemoteWork.WinForms/Features/Results/SubmissionForm.cs#L309)는 파일을 선택한 시점의 크기와 마지막 수정 시각을 기록합니다. [ValidateInputs](RemoteWork/src/RemoteWork.WinForms/Features/Results/SubmissionForm.cs#L385)는 제출 직전에 파일을 다시 읽습니다. 둘 중 하나라도 달라졌다면 제출을 멈추고 해당 파일을 다시 첨부하도록 안내합니다.

### 이전 회차 조회와 최신 회차 검토

[ShowSelectedVersion](RemoteWork/src/RemoteWork.WinForms/Features/Results/ReviewsControl.cs#L318)은 선택한 회차의 설명과 첨부파일을 불러옵니다. [CanReviewSelected](RemoteWork/src/RemoteWork.WinForms/Features/Results/ReviewsControl.cs#L376)는 검토 권한과 업무 상태를 확인하고 선택한 제출 번호를 최신 제출 번호와 비교합니다. 본인이 제출한 결과물은 직접 검토할 수 없습니다.

예를 들어 1차 제출물이 반려된 뒤 수정본을 올리면 1차 파일은 계속 내려받을 수 있습니다. 승인과 반려는 2차 제출물에서 처리합니다. [반려 사유 검사](RemoteWork/src/RemoteWork.WinForms/Features/Results/ReviewDecisionForm.cs#L136)에서 공백만 입력한 경우도 걸러냅니다.

### 업무 이력 조회

[ApplyFilter](RemoteWork/src/RemoteWork.WinForms/Features/Results/HistoryControl.cs#L147)는 업무와 변경 유형을 기준으로 기록을 추립니다. 항목을 선택하면 처리자와 처리 시각, 변경 내용을 확인할 수 있습니다. 웹에서는 [업무 이력 화면](RemoteWork/src/RemoteWork.Server/remotework/templates/results/history.html)에서 기록을 조회합니다.
