# 원격 근무용 업무처리 시스템 | RemoteWork

원격 근무자가 배정받은 업무를 제출하고 관리자가 검토 결과를 남기는 시스템입니다. 근태와 업무 처리 이력도 확인할 수 있습니다.

- **개발 기간** 2026.10.16 ~ 2026.10.28
- **참여 형태** 5인 팀 프로젝트
- **사용 기술** C# · .NET 8 · WinForms · Python · Flask · HTML · CSS · MySQL

[소스 코드](src/)　·　[발표 자료 다운로드 ⤓](https://github.com/KimChaeYeon12/RemoteWork/releases/download/presentation/RemoteWork.pptx)

반려된 업무를 다시 제출하면 이전 설명과 첨부파일은 어떻게 될까요? 제출할 때마다 회차를 구분해 담당자와 관리자가 수정 전후의 결과를 확인할 수 있게 했습니다.

![결과물 제출과 재제출 화면 및 처리 과정](preview.jpeg)

## 담당 기능

데스크톱과 웹에서 업무 결과물을 제출하고 검토하는 기능과 회차별 이력 조회를 구현했습니다.

## 반려 후 재제출 과정

| 단계 | 처리 방식 |
| --- | --- |
| 1차 제출 | 담당자가 진행 중인 업무에 설명과 첨부파일을 등록합니다. |
| 반려 | 지정 관리자가 최신 제출 건을 검토합니다. 반려 사유가 비어 있으면 반려할 수 없습니다. |
| 2차 제출 | 새 회차를 만들고 이전 회차의 설명과 첨부파일을 보존합니다. |
| 승인 | 지정 관리자가 최신 회차의 결과물을 확인한 뒤 승인합니다. |

업무별로 변경 이력을 조회하고 변경 유형에 따라 필터링할 수 있습니다. 상세 화면에서 처리자와 처리 시각을 확인하고 회차별 첨부파일을 내려받을 수 있습니다.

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
