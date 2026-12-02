# math4sooa 배포 상태와 절차

- 기존 URL: https://math4sooa.vercel.app/ (수학 앱이 루트에 직접 열림; 별도 홈 수학 메뉴 없음)
- 프로젝트: qtwows-projects/math4sooa
- Project ID: prj_9O0z0Q972g4Fq0No0s4ZRMiaZsfb
- 원래 사이트는 CLI 배포, Git 저장소 연결 없음. 사용자가 이후 이 저장소에 연결했다고 알림.
- 기존 Flask 예제 사이트도 이 저장소와 연결된 화면이 확인되어 루트 main.py, endpoints, pyproject.toml 및 공용 public 파일을 변경하지 않음.
- 수학 앱과 전용 배포 설정은 math4sooa/ 폴더 안에만 위치. 이전 곱셈 index.html/app.js/style.css는 backup/math4sooa-multiplication 브랜치에 보존.
- Vercel 관리 API는 프로젝트 이름·고유 ID 조회 모두 404. 따라서 Root Directory 변경 및 배포 성공은 아직 확인하지 못함.

## Vercel에서 필요한 설정

기존 **math4sooa 프로젝트**의 Settings에서 Root Directory를 `math4sooa`로, Framework Preset은 `Other`로 지정한다. 정적 파일 앱이므로 Build Command는 비워 두고 Output Directory는 `.` (프로젝트 UI의 기본 정적 출력 설정)로 설정한다. main 브랜치 최신 커밋을 Redeploy한다. 다른 Flask 프로젝트 설정은 바꾸지 않는다. 기존 도메인은 그대로 둔다.

## 검증

`node tests/fractions.mjs`: 핵심 일정 규칙, 경계, 중복 제출, KST 및 생성 문항 검증.

`python -m http.server 8765 --directory math4sooa` 후 `python tests/browser.py`: Playwright 브라우저 설치 필요. 실제 클릭으로 3회차, 모바일 숫자 빈칸, 새로고침, 당일 새 세트 금지를 검사하는 스크립트. 현재 환경에서는 Chromium 실행 파일 부재 및 설치 다운로드 403으로 **미실행/미통과**.

배포 후 `/`, `app.js`, `engine.mjs`, `style.css` 정상 응답, 첫 화면 제목, 실제 모바일 입력 및 3회차를 다시 확인해야 한다. 기존 곱셈 파일이 새 코드로 교체됐는지 확인한다.

## 저장 범위

한 아이가 동일 기기·동일 브라우저·동일 도메인으로 사용하는 localStorage. 로그인·서버 DB·기기간 동기화 없음. 기존 곱셈 기록 키는 삭제하지 않으며 분수 전용 키 `math4sooa.fractions.v1` 사용. 새 앱에서는 곱셈 데이터나 에셋을 로드하지 않음. 저장 실패 시 학습 진행을 중단하고 안내하여 기록 손실을 숨기지 않음.

## 실제 엔진 시뮬레이션

1회차 quantity를 틀리고, 2회차 같은 유형을 다시 틀린 경우 3회차 quantity가 3문제. 각 회차 총 10문제, 서술형 2개. 실제 생성 목록은 simulation.json 참고. 이는 브라우저 실화면 3회차 통과와 구별한다.
