# Portfolio (Single Page)

간단하고 모던한 포트폴리오 싱글 페이지입니다. 반응형 레이아웃, 부드러운 스크롤, 섹션별 애니메이션, 타이핑 효과, 스킬 바 애니메이션, 접근성 고려(키보드/외부 클릭 메뉴 닫기) 등이 포함되어 있습니다.

## 미리보기
- 로컬에서 `index.html`을 브라우저로 열면 바로 확인할 수 있습니다.

## 기술 스택
- **HTML5/CSS3/JavaScript (Vanilla)**
- 외부 빌드/런타임 의존성 없음

## 폴더/파일 구조
```
./
├─ index.html   # 마크업(섹션 구성: Hero, About, Skills, Experience, Projects, Contact)
├─ style.css    # 전체 스타일, 반응형, 애니메이션, 스킬 바 등
└─ script.js    # 네비게이션, 스크롤/타이핑/인터섹션 옵저버, 폼 유효성 검증
```

## 주요 기능
- **고정 헤더 & 네비게이션**: 햄버거 메뉴(모바일), 스무스 스크롤, 현재 섹션 활성화 표시
- **Hero 타이핑 효과**: 멀티 텍스트 순환(삭제/타이핑), 커서 깜박임, 섬광(shimmer) 효과
- **스크롤 애니메이션**: 타임라인/프로젝트 카드/스킬 카테고리 페이드 인·상단 슬라이드
- **스킬 바 애니메이션**: Intersection Observer로 뷰포트 진입 시 진행 바 채움
- **컨택트 폼 유효성 검증**: 필수 입력/이메일 형식 체크(데모로 alert 처리)
- **접근성/사용성**: ESC/외부 클릭 시 모바일 메뉴 닫기, 리사이즈 대응
- **성능 유틸**: `debounce/throttle`, 스크롤 핸들러 최적화 샘플

## 섹션 구성( index.html )
- `#home` Hero: 이름/소개/타이핑 텍스트/CTA 버튼/프로필 이미지
- `#about` About Me: 소개 문구 + 간단 지표(경력/프로젝트/만족도)
- `#skills` Skills: 카테고리별 스킬과 진행 바(`.skill-progress`의 `data-width`로 제어)
- `#experience` Experience: 타임라인 UI(양방향 레이아웃, 반응형 단일 컬럼 전환)
- `#projects` Projects: 카드형 프로젝트 리스트(기술 태그/액션 버튼)
- `#contact` Contact: 연락처/소셜 링크 + 폼(이름/이메일/제목/메시지)

## 스타일 하이라이트( style.css )
- 고정 헤더/블러 배경/그라디언트 Hero
- `.typing-text` 그라디언트 텍스트 + `@keyframes shimmer`
- 타임라인 수직 라인/마커, 카드 호버 상승, 반응형(768px/480px 브레이크포인트)
- 스킬 진행 바 애니메이션: `@keyframes fillBar` + `.skill-progress.animate`

## 스크립트 하이라이트( script.js )
- 네비 토글: `.hamburger` 클릭 → `.nav-menu.active` 토글
- 스무스 스크롤: 헤더 높이 보정 후 `window.scrollTo({ behavior: 'smooth' })`
  - 현재 CSS의 `html { scroll-behavior: smooth; }`와 중복될 수 있으나, 헤더 오프셋 보정을 위해 JS 스크롤 유지
- 스크롤 헤더 스타일 변화: shadow/배경 투명도 변화
- 섹션 관찰: Intersection Observer로 스킬 바 채움(`data-width` 사용)
- 현재 섹션 하이라이트: 스크롤 위치에 따라 해당 `.nav-link.active` 적용
- 폼 검증: 공란/이메일 정규식 체크 후 성공 메시지(alert) + `reset()`
- 타이핑 효과: 단일(`typeWriter`) + 다중(`multiTypeWriter`)
- 스크롤 애니메이션: 초기 투명/이동 → 가시 영역 진입 시 보이기
- 유틸리티: `utils.debounce`, `utils.throttle` 및 스크롤 핸들러 샘플

## 실행 방법
1. 이 저장소를 다운로드(또는 클론)합니다.
2. 파일을 수정 없이 바로 **더블클릭으로 `index.html` 실행**하거나, 간단한 정적 서버로 띄웁니다.
   - 파이썬(옵션): `python -m http.server 8000`
   - 노드(옵션): `npx serve .`
3. 브라우저에서 `http://localhost:8000` 접속(정적 서버 사용 시)

## 커스터마이즈 가이드
- 이름/텍스트: `index.html`의 Hero/소개/프로젝트/연락처 텍스트 수정
- 타이핑 문구: Hero의 `.typing-text`에 설정된 `data-texts` JSON 배열 수정
- 스킬 수준: `index.html` 내 각 `.skill-progress`의 `data-width` 값 변경
- 색/테마: `style.css`의 색상 변수·그라디언트·그림자 값 수정
- 스크롤 트리거 여유: `script.js`의 `observerOptions.threshold/rootMargin` 조절

## 주의사항/알려진 점
- 헤더 오프셋 보정을 위한 JS 스크롤과 CSS `scroll-behavior`가 함께 적용되어 있습니다. 페이지 전체 스크롤 일관성이 필요하면 한 가지로 통일하세요(JS에서 오프셋 계산 유지 권장).
- 컨택트 폼은 데모용으로만 동작합니다(서버 전송 없음). 실제 전송은 백엔드/API 연결 또는 서비스(EmailJS 등) 연동이 필요합니다.

## 브라우저 지원
- 현대 브라우저(크롬/엣지/사파리/파이어폭스) 최신 버전 권장
- Intersection Observer 미지원 환경에서는 스킬 애니메이션이 동작하지 않을 수 있습니다.

## 라이선스
프로젝트 목적에 맞게 자유롭게 수정/사용하세요. 별도 라이선스가 필요하면 이 섹션을 업데이트하십시오.
