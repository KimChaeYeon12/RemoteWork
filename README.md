# 원격 근무용 업무처리 시스템 | RemoteWork

원격 근무자가 배정받은 업무를 제출하고 관리자가 검토 결과를 남기는 시스템입니다. 근태와 업무 처리 이력도 확인할 수 있습니다.

- **개발 기간** 2026.10.16 ~ 2026.10.28
- **참여 형태** 5인 팀 프로젝트
- **사용 기술** C# · .NET 8 · WinForms · Python · Flask · HTML · CSS · MySQL

**담당 역할**　데스크톱과 웹에서 업무 결과물을 제출하고 검토하는 기능을 맡았습니다. 같은 업무를 다시 제출해도 이전 회차의 설명과 첨부파일을 확인할 수 있도록 구현했습니다.

[**제출부터 검토까지 · 1분 2초**](https://github.com/KimChaeYeon12/RemoteWork/releases/download/presentation/RemoteWork-results.mp4)　·　[전체 영상 · 6분 45초](https://github.com/KimChaeYeon12/RemoteWork/releases/download/presentation/RemoteWork-full.mp4)　·　[발표 자료](https://github.com/KimChaeYeon12/RemoteWork/releases/download/presentation/RemoteWork.pptx)　·　[소스 코드](src/)

[![제출부터 검토까지 · 1분 2초 미리보기](docs/demo/preview.gif)](https://github.com/KimChaeYeon12/RemoteWork/releases/download/presentation/RemoteWork-results.mp4)

전체 영상의 직원 제출(04:23), 관리자 검토·이력(02:29), 웹 화면(06:30)을 업무 순서대로 편집했습니다. 결과 반려 화면은 실제 폼에 예시 데이터를 넣어 캡처했습니다.

## 기능별 화면

### 1. 결과물 제출과 재제출

업무 상태와 마감일을 확인한 뒤 결과 설명과 파일을 제출할 수 있게 했습니다. 설명은 필수이며 첨부파일은 최대 10개, 파일당 최대 25MiB입니다. 제출 직전에 크기와 수정 시각을 다시 비교해 선택 후 바뀐 파일을 확인합니다.

| 결과 설명과 첨부파일 추가 | 제출 후 업무 상태 |
| :---: | :---: |
| ![결과 설명과 첨부파일 추가](docs/demo/attach.jpg) | ![제출 후 업무 상태](docs/demo/submit.jpg) |

| 발표 자료 · 재제출과 회차 관리 | 발표 자료 · 목록과 상세 조회 |
| :---: | :---: |
| ![발표 자료 · 재제출과 회차 관리](docs/demo/resubmit.jpeg) | ![발표 자료 · 목록과 상세 조회](docs/demo/result-list.jpeg) |

### 2. 관리자 검토와 파일 조회

지정된 관리자가 최신 제출 건을 승인하거나 반려할 수 있습니다. 반려할 때는 사유를 입력해야 합니다. 재제출 시 이전 회차의 설명과 파일을 보존하고 원하는 회차의 첨부파일을 내려받을 수 있게 했습니다.

| 검토 대상과 이전 제출 내역 | 관리자 승인 화면 |
| :---: | :---: |
| ![검토 대상과 이전 제출 내역](docs/demo/results.jpg) | ![관리자 승인 화면](docs/demo/review.jpg) |

| 반려 사유 입력 예시 | 승인 결과가 반영된 업무 화면 |
| :---: | :---: |
| ![반려 사유 입력 예시](docs/demo/rejection.png) | ![승인 결과가 반영된 업무 화면](docs/demo/approved.jpg) |

### 3. 업무 이력과 웹 화면

업무와 변경 유형을 기준으로 기록을 필터링하고 선택한 항목의 처리자, 처리 시각과 변경 내용을 표시합니다. 웹에서도 제출 기록과 결과 상세 정보를 조회할 수 있습니다.

| 변경 내역과 상세 정보 | 발표 자료 · 이력 조회 과정 |
| :---: | :---: |
| ![변경 내역과 상세 정보](docs/demo/history.jpg) | ![발표 자료 · 이력 조회 과정](docs/demo/changes.jpeg) |

| 웹 업무 상세 화면 | 웹 결과 상세 및 파일 다운로드 |
| :---: | :---: |
| ![웹 업무 상세 화면](docs/demo/web.jpg) | ![웹 결과 상세 및 파일 다운로드](docs/demo/web2.jpg) |

## 반려 후 재제출 과정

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

## 코드 살펴보기

- [제출 화면](src/RemoteWork.WinForms/Features/Results/SubmissionForm.cs)에서 결과 설명과 첨부파일을 입력합니다.
- [검토 화면](src/RemoteWork.WinForms/Features/Results/ReviewsControl.cs)과 [결정 창](src/RemoteWork.WinForms/Features/Results/ReviewDecisionForm.cs)에서 승인과 반려 사유 입력을 처리합니다.
- [이력 화면](src/RemoteWork.WinForms/Features/Results/HistoryControl.cs)에서 업무별 처리 기록을 조회합니다.
- 서버에서 처리하는 흐름은 [결과물 API](src/RemoteWork.Server/remotework/features/results.py)와 [웹 요청 처리](src/RemoteWork.Server/remotework/features/results_web.py)에서 확인할 수 있습니다.

## 실행과 확인

1. Windows에 .NET 8 SDK와 Python을 설치합니다. MySQL로 실행할 때는 [DB 초기화 안내](src/docs/SETUP.md)와 [환경 설정 예시](src/RemoteWork.Server/.env.example)를 참고합니다.
2. [팀 실행 안내](src/README.md)에 따라 데모 환경은 `src/Start-Demo.cmd`, MySQL 환경은 `src/Start-MySQL.cmd`로 시작합니다.
3. 서버가 실행된 상태에서 [RemoteWork.sln](src/RemoteWork.sln)을 열고 WinForms 클라이언트를 시작합니다.

담당자가 파일을 첨부해 제출한 후 지정 관리자가 반려 사유를 작성합니다. 수정한 파일을 재제출하고 이전 회차의 첨부파일을 내려받을 수 있는지, 최신 회차만 검토할 수 있는지 확인합니다.

[팀 프로젝트 원본 저장소](https://github.com/Esp3ra/2026-Moble-2nd-Team-Project)
