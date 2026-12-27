<img src="assets/downy-idle.svg" width="88" alt="노트를 품은 아기 오리 Downy">

# Downy

Windows 화면 구석의 아기 오리를 누르면 인폼노트에서 지난 조치와 근거 문장을 찾습니다. 설비 DOWN 알림이 오면 같은 화면에서 로그 후보와 유사 사례를 확인합니다.

**사내 개발용 Goal 프롬프트와 디자인 원본**을 담은 저장소입니다. 현재 배포용 앱은 포함하지 않습니다.

## Downy V4 화면 체험

**[Downy-V4.html 열기](Downy-V4.html)** → 오른쪽 위 **Download raw file** 버튼으로 저장한 뒤 브라우저에서 여세요. 아이콘과 가상 기록이 내장되어 있어 HTML 한 파일만 있으면 됩니다. 사내 시스템에 연결하지 않습니다.

상단의 **알림 재생**을 눌러 미니 알림에서 상세 화면으로 이동하세요. 조치 항목을 누르면 원문이 펼쳐집니다. `Ctrl + K`로 검색하고, `…` 메뉴에서 다른 에러와 로그 연결 실패를 시험할 수 있습니다.

![Downy 미니 알림](assets/Downy-V4-alert.png)

![Downy V4 상세 화면](assets/Downy-V4.png)

## 15단계 자동 실행

**[Goal 입력문 열기](GOAL.md)** · [파일 없이 복사할 전체 Goal](GOAL-15-FULL.md) · [전체 자료 ZIP](https://github.com/chjw980-sys/downy/archive/refs/heads/main.zip)

1. 저장소 전체를 승인된 사내 작업 폴더에 풀고 README가 있는 폴더를 엽니다.
2. GOAL.md의 코드 블록 하나를 Goal 모드에 붙여 넣습니다.
3. STEP 00부터 14까지 원본을 하나씩 읽고 검증을 통과하면 다음 번호로 진행합니다. 중단되면 같은 Goal을 다시 넣어 `docs/down-agent/STATE.md`에서 이어갑니다.

[15단계 통합 원본](prompts/DOWN-Agent.md) · [수동 실행용 개별 파일](prompts/DOWN-Agent/README.md) · [별도 UI 우선 Goal](GOAL-UI-FIRST.md)

자동 실행에는 첫 번째 Goal 입력문만 사용합니다. 기존 UI 우선 Goal은 순서가 다른 별도 버전입니다.

[STEP 12 · UI/UX 개선](prompts/DOWN-Agent/STEP_12.md)에서 실제 화면을 검토하고 수정 전후를 비교합니다.

## 핵심 사용 흐름

1. 오리를 누르고 EDM 또는 허용된 메모장 사본을 연결합니다.
2. 에러를 검색해 과거 조치와 결과를 보고 해당 원문 줄을 엽니다.
3. 검색 상태를 유지한 채 돌아와 갱신된 기록을 확인합니다.
4. DOWN 알림을 받으면 같은 창에서 로그 후보와 과거 사례를 확인합니다.

| 대기 | 검색 중 | 사례 발견 | 추가 확인 | 연결 끊김 |
|:---:|:---:|:---:|:---:|:---:|
| ![노트를 든 오리](assets/downy-idle.svg) | ![돋보기](assets/downy-search.svg) | ![체크](assets/downy-found.svg) | ![물음표](assets/downy-review.svg) | ![가로선](assets/downy-offline.svg) |

[화면 설계와 아이콘](DESIGN.md) · [합성 인폼노트와 인수 시험](ACCEPTANCE.md) · [트레이 아이콘](assets/downy-tray.svg)

이 공개 저장소에는 합성 예시만 둡니다. 사내 구현본, 인폼노트, 장비 설정, 접속 정보, 캡처는 승인된 사내 환경에 보관하세요.
