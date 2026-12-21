# Vibespace Changelog

모든 주요 변경 사항을 이 파일에 기록합니다.

---

## [2026-12-21] 2주 업데이트 기록

기간: 2026-12-06 ~ 2026-12-21 (커밋 1건)

- 새 기능 없이 동기화 버그 1건 수정
- 평면도 구역 사진을 올리거나 지운 직후 다른 기기·협업자 변경이 오면 사진이 사라지거나 되살아나던 문제 수정 (b1921b1)
- iOS 버전·빌드 변경 없음(1.0.1, 빌드 12) — 이번 수정과 지난 기간 미반영 변경은 다음 앱 업데이트 대상

자세한 내용: [releases/update-2026-12-21.md](releases/update-2026-12-21.md)

---

## [2026-12-05] 2주 업데이트 기록

기간: 2026-11-13 ~ 2026-12-05 (App Store 1.0 출시 이후 첫 기록)

- 일정 탭을 간트 중심으로 개편: 공종별 발주·시공 단계, 막대 끌어 일정 이동·기간 조절, 모바일 간트, 제품 배송 섹션
- 평면도를 3D 모델 기반 벽 치수 도면 + 벽 전개도(문·창·콘센트·스위치)로 개편
- 제품 탭: 리스트형 카테고리, 구매완료 금액·개수, 메모, 주문번호·배송일 기록, 동시 입력 저장 누락 수정
- 앱 용량 26MB → 3.3MB, 시작 시 외부 스크립트 지연 로드, iOS 1.0.1 (빌드 12) 준비

자세한 내용: [releases/update-2026-12-05.md](releases/update-2026-12-05.md)

---

## [2026-07-12] — 클라우드 병합 로직 구조적 리팩터링 (근본 원인 해결)

반복된 "협업자 데이터가 새로고침/실시간 업데이트 시 사라짐" 버그들의 근본 원인은 로컬↔클라우드
병합 로직이 최소 7곳(`_mergeLocalPreserve`, `_startCollabListener`, `_syncProjToCloud`,
`_syncStyleImagesToCloud`, `_syncFurnitureToCloud`, `_syncProcessesToCloud`, `_syncMeetingsToCloud`)에
각각 따로 중복 구현돼 있었던 것 — 필드 추가/규칙 변경 시 한두 곳씩 빠뜨려 같은 버그가 반복됨
(`styleRooms`가 `_syncProjToCloud`엔 아예 없었고, `_syncMeetingsToCloud`는 read-merge 없이
로컬을 통째로 덮어쓰기만 했음).

공용 병합 헬퍼 4개(`_mergeListById`, `_mergeStyleImagesObj`, `_mergeStyleRoomsArr`,
`_mergeProcessesArr`)를 도입하고 위 7개 함수 모두 이 헬퍼를 호출하도록 리팩터링. 이제 병합
규칙을 한 곳만 고치면 모든 sync 경로에 동시 적용됨. commit: `ff3f490`

---

## [자동 점검] 데이터 싱크 자동 점검 루틴 (`vibespace-sync-audit`) 실행 이력

매일 오전 실행되는 자동 점검 루틴이 처리·발견·수정한 내용 기록. 이슈 없으면 커밋 없이 통과.

### 2026-07-12 — 매일 점검으로 확장, 체크리스트 8종으로 재편
기존 주간(월요일) 점검을 매일 점검으로 전환하고, 이날 하루 동안 반복적으로 발견·수정됐던
공정(processes)/일정/체크리스트/공정기록, 협업자 권한(myRole), 저장 직후 새로고침 레이스
컨디션 항목을 체크리스트에 새로 추가 (CHECK-1~8, 상세는 `.claude/scheduled-tasks/vibespace-sync-audit/SKILL.md` 참고).
이 시점까지 이 세션에서 직접 발견해 수정한 이슈(공정기록·스타일이미지 클라우드 동기화 관련)는
별도 커밋들(`6c8dc0e`~`7a2c70f`)로 기록됨 — 자동 루틴이 아닌 대화 중 직접 디버깅으로 처리.

**루틴의 첫 매일-점검 실행 결과 (commit `6148fc5`)**:
- CHECK-2 새로고침(`_mergeLocalPreserve`) / CHECK-4 실시간 리스너(`_startCollabListener`) ⚠️ → 수정:
  두 경로 모두 `styleRooms`(커스텀 공간 목록) 병합 로직이 빠져 있어, 클라우드 값을 그대로
  덮어썼음 — 로컬에서 막 만든 커스텀 공간이 클라우드에 반영되기 전에 새로고침하거나 다른
  협업자 변경으로 리스너가 발동하면 사라질 수 있었음. `_syncStyleImagesToCloud`의 이름 기준
  합집합 병합 패턴을 두 경로에 동일 적용.
- CHECK-7 이미지 업로드 에러 처리 ⚠️ → 수정: `fpSave()`(도면 저장)가 Storage 업로드 실패 시
  다른 업로드 함수들과 달리 에러 토스트 없이 조용히 base64로 전환되던 부분에 토스트 추가.

### 2026-07-06 — 도면(floorplan) 협업자 sync 누락 수정
- **CHECK-9 도면 이미지 sync ⚠️ → ✅**: 도면 업로드/삭제/편집(`_fpSlotUpload`, `_fpSlotDelete`,
  `clearFloorplan`, `fpSave`)이 전부 범용 `save()`에만 의존했는데, `save()`는 오너일 때만
  `_syncProjToCloud`를 호출해 **편집자 권한 협업자가 도면을 수정해도 클라우드에 전혀 반영되지
  않는 버그**였음. 오너/편집자 모두 쓰기 가능한 `_syncFloorplanToCloud(proj)` 신규 추가.
  commit: `f3ce0cc`

### 2026-06-30 — 도면 멀티슬롯(floorplanEditedImages) sync 누락 수정
- **CHECK-1/2/3, CHECK-9 ⚠️ → ✅**: 단일 슬롯 `floorplanEditedImage`는 처리되고 있었으나,
  멀티슬롯 배열 `floorplanEditedImages`가 `_syncProjToCloud`(base64 미제거로 1MB 한도 초과 위험),
  `_startCollabListener`(실시간 리스너에서 배열 복원 누락으로 로컬 편집 도면 덮어써짐),
  `_mergeLocalPreserve`(앱 시작 시 슬롯별 merge 누락) 세 곳 모두에서 빠져 있었음. 세 곳 모두 수정.

### 이전 실행 (2026-06-26 ~ 2026-06-29)
반복적으로 도면 관련 read-merge-write 누락을 발견·수정. 상세 내역은 각 세션 로그 참고
(세션 검색: "Vibespace sync audit").

---

## [2026-03-27] — 카드 폴더블 리디자인 + 상세 스크린 + subDesc + 업체 UI + 캘린더 디폴트

### Added
- 공정 카드 폴더블 UX (READ-ONLY 방식 재설계)
  - 카드 기본 상태: 시공명 + 탐색 chevron(→) + 비용 요약 + 접기/펼기 버튼
  - 시공명 / chevron 클릭 → 상세 슬라이드업 스크린으로 이동
  - 펼쳐진 body: 일정·업체·상세내역 READ-ONLY 미리보기 (수정 불가)
  - `···` 버튼 → 접기/펼기 chevron(∨/∧)으로 교체
- 시공 상세 스크린 (`#screen-proc-detail`): 슬라이드업 애니메이션 (재적용)
  - 탭 구조: **시공 상세 내역** / **시공팁**
  - Back 버튼(←) → 카드 목록으로 복귀
  - `···` 메뉴 → 삭제하기 바텀시트
- DB 구조 확장: 상세내역에 `subDesc`(상세내용) 필드 추가
  - 상세내역 추가/수정 다이얼로그에 상세내용 입력 필드 추가
- 업체 선택 리스트 UI 구조 변경
  - 카드 좌측(선택 영역) / 우측(더보기 버튼) 수직 divider로 분리
  - `event.stopPropagation()`으로 더보기 클릭이 선택으로 전파되지 않도록 처리
- 일정 캘린더 디폴트 월 개선
  - 우선순위: 공사정보 `startDate` → 공정 최소 시작일 → 오늘

---

## [2026-03-26] — 시공 카드 접기/펼기 + 상세 슬라이드 스크린

### Added
- 공정 카드 접기/펼기 (Collapse/Expand) UX
  - 기본 접힌 상태: 공정명 + 비용 + 날짜 요약만 노출
  - 클릭 시 펼쳐서 전체 필드 확인 가능
  - 자세히 보기 → 슬라이드업 상세 페이지로 이동
- 시공 상세 스크린 (`#screen-proc-detail`): 아래에서 위로 슬라이드 애니메이션
  - 탭 구조: **시공 상세 내역** / **시공팁**
  - Back 버튼으로 카드 목록으로 복귀
  - `···` 메뉴: 삭제하기만 노출

---

## [2026-03-26] — 프로젝트 바텀시트 꽉참 수정

### Fixed
- 모바일 프로젝트 드롭다운 바텀시트가 좌우로 꽉 차지 않던 문제
  - 원인: base CSS `max-width:calc(100vw-32px)` 가 `width:100%!important` 를 override
  - 수정: `max-width:100%!important` + `box-sizing:border-box!important` 추가

---

## [2026-03-25] — 시공일정 선택 UI + 캘린더 개선

### Changed
- 다이얼로그 제목 동적 표시: "철거 시공일정 선택" 형식
- 시작일/종료일 센터 정렬, 화살표 컬러 `#333333`
- 달력 셀 높이 42 → 50px (세로 간격 확보)
- 날짜 원(circle)과 공정 점(dot) 분리 (`margin-top:3px`)
- 다른 공정 버블: 패딩 +2px, 날짜 `YY.MM.DD` 형식, 컬러 `#555555`

---

## [2026-03-25] — 업체 상세 슬라이드업 스크린 + 선택 UX

### Added
- 업체 상세 페이지: overlay → position:fixed 슬라이드업 스크린으로 교체
- Back 버튼 (← 아래로 슬라이드다운)
- 업체 카드: 카드 클릭=선택(하이라이트), 꺽쇠 버튼=상세 페이지 (동작 분리)
- 선택완료 버튼 복원 (카드 선택 시 활성화)

### Changed
- 전체일정 시공명 폰트 16 → 15px
- `height:100svh` 제거 → `100vh` 유지 (화면 클리핑 수정)

---

## [2026-03-24] — 공사계획 PDF 캘린더 컬러 + 테이블 미니멀화

### Added
- PDF 내보내기: 캘린더 셀에 공정 컬러 인라인 적용 (배경 tint + 텍스트 + top stroke)
- `print-color-adjust: exact` 전체 추가 (인쇄 시 컬러 유지)

### Changed
- info table: 그리드 → 미니멀 key:value 라인 구조
- detail table: 전체 테두리 → 하단 라인만 (복사 용이)

---

## [2026-03-24] — 업체 DB xlsx 업로드 + 시공 타입 확장

### Added
- SheetJS(xlsx 0.18.5) CDN 추가
- xlsx 업로드: 모든 시트 탭 합산 처리 (멀티시트 지원)
- 시공 타입 4종 신규 추가: 싱크, 마루, 필름, 동의서 및 보양 (c12–c15)

### Fixed
- xlsx 업로드 시 `(row[idx] || "").trim is not a function` 오류 수정
- Firestore batch write 오류 수정

---

## [2026-03-23] — 업체 카드/상세 리디자인 + 플로팅 버튼

### Added
- 업체 리스트 카드: 업체명, 한줄 소개, 지역(map icon), 화살표(→)
- 업체 상세 바텀시트: 문의하기(SMS) 플로팅 버튼
- Beta 뱃지: 화이트 배경 + 블루 스트로크
- 랜딩페이지 문구 변경: "극J들의 행복한 인테리어 여정"

### Fixed
- 모바일 스크롤 시 플로팅 버튼 사라지는 문제

---

## [2026-03-22] — 구글 시트 → Firestore 업체 DB 동기화

### Added
- 어드민: CSV/TSV 파일 업로드로 업체 DB 일괄 업데이트
- 기존 DB 전체 교체 옵션 (기본값: 체크)
- 한국어/영어 컬럼명 자동 매핑

### Fixed
- CORS 오류로 인한 직접 fetch 실패 → 파일 업로드 방식으로 전환

---

## [2026-03-21] — 캘린더 한국 공휴일 + 신규 공정 4종

### Added
- 캘린더 한국 공휴일 표시 (`KOREAN_HOLIDAYS` 상수 + `.cal-holiday-name`)
- 공정 4종 추가: 실측(c8), 도면설계(c9), 입주청소(c10), 이삿짐정리(c11)
- 캘린더 날짜 셀 상단 2px 공정 컬러 stroke

### Changed
- 시공팁: 팝업 → 슬라이드업 페이지 구조 (`#screen-tip`)
- 캘린더 시공명 16px, 상세내역 14px

---

## [2026-03-20] — 모바일 메뉴 바텀시트 오버레이

### Fixed
- 모바일에서 메뉴가 `.screen { transform }` stacking context 뒤에 보이는 문제
- 해결: `.overlay` 시스템으로 `.screen` 외부에서 렌더링
- z-index 9000 적용

---
