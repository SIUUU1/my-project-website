# 포트폴리오 — 나를 소개하는 웹페이지

외부 라이브러리 없이 **HTML · CSS · JavaScript**만으로 처음부터 만든 반응형 포트폴리오 웹사이트입니다.

## 🔗 링크

| 구분 | URL |
| --- | --- |
| 배포 사이트 (GitHub Pages) | https://siuuu1.github.io/my-project-website/ |
| GitHub 저장소 | https://github.com/SIUUU1/my-project-website |

## 🧩 페이지 구성

| 섹션 | 내용 |
| --- | --- |
| Header | 로고 · 앵커 네비게이션 · 다크 모드 토글 · 햄버거 버튼 |
| Hero | 인사말 + 타이핑 효과, CTA 버튼(프로젝트 보기 / GitHub) |
| About | 자기소개, 프로필 이미지, 핵심 수치 |
| Skills | Backend · Frontend · Database · Infra/DevOps · AI/Data · 협업 도구 |
| Experience | 경력 · 교육 타임라인 (최신순) |
| Projects | 주요 프로젝트 카드(최신순) + **GitHub API 저장소 카드**(최신순, 언어 필터, 더 보기) |
| Certifications | 자격증 · 면허 |
| Contact | 문의 폼 (유효성 검사 + 실제 메일 전송) |
| Footer | 저작권, 소셜 링크(GitHub · 이메일) |

## 🛠 사용 기술

- **HTML5**: 시맨틱 마크업 (`header`, `nav`, `main`, `section`, `article`, `footer`)
- **CSS3**: CSS 변수(`:root`, `[data-theme="dark"]`), Flexbox, Grid(`auto-fit` + `minmax`), 모바일 퍼스트 반응형, `transition`
- **JavaScript (ES6+)**: DOM 조작, 이벤트, `fetch` + `async/await`, Intersection Observer, `matchMedia`, localStorage
- **GitHub REST API**: `https://api.github.com/users/SIUUU1/repos`
- **Web3Forms API**: 문의 폼 실제 메일 전송 (보너스)
- **Font Awesome · Google Fonts**: 아이콘, 웹 폰트 (미션에서 허용된 외부 리소스)

## 📁 폴더 구조

```
my-project-website/
├── index.html              # 메인 페이지
├── css/
│   └── style.css           # CSS 변수 · 다크 모드 변수 · 레이아웃 · 반응형
├── js/
│   └── main.js             # DOM · 이벤트 · 상태 관리 · API 연동 · 폼 검증/전송
├── images/
│   ├── profile_image.png   # 프로필 이미지
│   ├── favicon.svg         
│   └── screenshots/        # README용 스크린샷
└── README.md
```

- `style.css`는 `<head>`에서, `main.js`는 **`defer`** 속성으로 연결해 HTML 파싱을 막지 않습니다.

## ✅ 요구사항 구현 현황

### 필수

| 요구사항 | 구현 내용 |
| --- | --- |
| 시맨틱 마크업 | `header` / `nav` / `main` / `section` / `footer`, 카드는 `article`로 렌더링 |
| 앵커 네비게이션 | 모든 섹션으로 이동하는 `#id` 링크 |
| 접근성 | 이미지 `alt`, `<label for>` ↔ `input id` 매칭, 아이콘 버튼 `aria-label` |
| CSS 변수 | `:root`에 색상·폰트·간격 정의, `[data-theme="dark"]`에 다크 모드 변수 별도 정의 |
| Flexbox | 네비게이션(로고 왼쪽 · 메뉴 오른쪽), 버튼 그룹, 태그 목록 |
| Grid | 저장소 카드 `repeat(auto-fit, minmax(280px, 1fr))`, 기술 스택·자격 카드, About 레이아웃 |
| 반응형 | 모바일 퍼스트, 브레이크포인트 **768px**(태블릿) · **1024px**(데스크톱), 모바일에서 햄버거 메뉴 |
| 시각 효과 | 버튼·카드 `hover` + `transition`, 카드 `box-shadow` |
| JS 코드 스타일 | `const`/`let`만 사용, `onclick` 대신 `addEventListener`, 인라인 `style` 없음 |
| 이벤트 | `click` · `submit` · `scroll` · `input` (+ `blur`, `change`) |
| 햄버거 메뉴 | `classList.toggle('active')`로 열기/닫기, 메뉴 링크 클릭 시 자동 닫힘 |
| 부드러운 스크롤 | `scrollIntoView({ behavior: "smooth" })` + CSS `scroll-behavior` |
| 스크롤 탑 버튼 | 300px 이상 스크롤 시 노출, 클릭 시 맨 위로 이동 |
| 네비 스타일 변경 | 60px 이상 스크롤 시 헤더 배경·그림자 적용 |
| 다크 모드 + 상태 유지 | 토글 시 `data-theme` 변경, localStorage 저장으로 새로고침 후 유지 |
| 스크롤 애니메이션 | Intersection Observer (`threshold: 0.2`), 한 번 나타나면 관찰 해제 |
| 폼 UX | 이름·이메일·메시지 필수값 검증, 이메일 형식 검증, **입력 즉시(실시간) 피드백**, 필드 바로 아래 에러 메시지, `event.preventDefault()`, 성공 메시지 |
| ES6+ | 화살표 함수, 템플릿 리터럴로 카드 HTML 생성, 구조분해 할당, `map` / `filter` / `forEach` |
| 비동기 · API | `fetch` + `async/await` + `try/catch`로 GitHub API 호출, 로딩 / 성공 / 에러(+다시 시도) / 빈 상태 UI |
| 레이트 리밋 | 403 응답 시 한도 초과 안내와 함께 에러 상태 UI 표시 |

### 보너스

| 보너스 과제 | 구현 내용 |
| --- | --- |
| 1. 프로젝트 필터링 | 저장소 언어 목록을 `Set`으로 추출해 필터 버튼 생성, `array.filter()`로 목록 갱신 |
| 2. 타이핑 효과 | Hero 문구를 한 글자씩 타이핑 → 지우기 → 다음 문구 반복 |
| 3. 폼 실제 전송 | **Web3Forms** API로 실제 이메일 전송 (Formspree와 같은 방식의 폼 전송 서비스) |
| 4. 시스템 다크 모드 감지 | `matchMedia("(prefers-color-scheme: dark)")`로 감지, OS 설정 변경 시 **실시간 반영** |

### 추가 구현

- **즉각적인 피드백**: 제출할 때뿐 아니라 `input`(입력하는 즉시) · `blur`(입력칸 이탈) 시점에도 해당 필드를 검증해, 필수값 누락·이메일 형식 오류를 바로 알려주고 고치는 순간 바로 사라집니다
  - 필수값 누락은 입력 중에도 곧바로 표시하고, 이메일 형식 오류는 첫 `blur`/제출 이후부터 실시간 표시 — 두 글자 쳤을 뿐인데 "형식이 아닙니다"가 뜨는 것을 막기 위함
- **전송 UX**: 전송 중 버튼 비활성화(중복 제출 방지), 성공 시 **토스트 알림(10초 후 자동 닫힘)**, 실패 시 폼 아래 에러 안내
- **스팸 방지**: 화면에 보이지 않는 honeypot 필드(`botcheck`)
- **최신순 정렬**: 주요 프로젝트는 `sortKey`, GitHub 저장소는 생성일(`created_at`) 기준 내림차순
- **저장소 더 보기**: 처음 6개만 보여주고 **더 보기 (보이는 개수 / 전체 개수)** 버튼을 누를 때마다 6개씩 추가, 모두 펼치면 **접기**로 바뀜
  - 6개는 그리드가 1열·2열·3열 어느 화면에서도 마지막 줄이 꽉 차는 개수
  - 언어 필터를 바꾸면 다시 처음 6개부터 표시, 필터 결과가 6개 이하이면 버튼을 숨김
  - 키보드(Enter·Space)로 누르면 새로 나타난 첫 카드로 포커스 이동 (마우스 클릭 시에는 포커스 테두리가 남지 않도록 이동하지 않음)
- **접근성**: `prefers-reduced-motion` 설정 시 애니메이션 최소화

## ⚙️ 동작 기준값

미션에서 "자유 변경 가능하나 README에 명시"하도록 한 값들입니다. `js/main.js`의 `CONFIG` 객체에서 관리합니다.

| 항목 | 기준값 |
| --- | --- |
| 스크롤 탑 버튼 노출 | 스크롤 **300px** 이상 |
| 네비게이션 배경 변경 | 스크롤 **60px** 이상 |
| 스크롤 애니메이션 (Intersection Observer `threshold`) | **0.2** |
| 메일 전송 성공 토스트 자동 닫힘 | **10초** |
| GitHub 저장소 카드 한 번에 표시 (더 보기 단위) | **6개** |

## 🔄 "상태 → 렌더링" 흐름

| # | 사용자 이벤트 | 상태 변경 | 화면 업데이트 |
| --- | --- | --- | --- |
| 1 | 다크 모드 토글 클릭 / OS 테마 변경 | 테마 상태(`data-theme`) + localStorage | 전체 색상 변수 교체, 토글 아이콘(달 ↔ 해) 변경 |
| 2 | 폼 입력 · 입력칸 이탈 · 제출 | `formState.errors` / `formState.touched` | 에러 메시지 즉시 표시/숨김, 입력칸 테두리 강조, `aria-invalid` 갱신 |
| 3 | 폼 전송 | 전송 중 / 성공 / 실패 | 버튼 비활성화 → 토스트 또는 에러 메시지 |
| 4 | 페이지 로드 → GitHub API 호출 | 로딩 / 성공 / 에러 / 빈 상태 | 스피너 → 저장소 카드 / 에러 + 다시 시도 / 빈 상태 메시지 |
| 5 | 언어 필터 버튼 클릭 | `projectState.activeLang` (+ `visibleCount` 초기화) | 활성 버튼 표시, 저장소 목록 다시 렌더링 |
| 6 | 더 보기 / 접기 버튼 클릭 | `projectState.visibleCount` | 저장소 카드 6개씩 추가 표시 / 처음 6개로 되돌리고 섹션 시작으로 스크롤, 버튼 문구 갱신 |

## 🚀 로컬 실행

1. 저장소를 클론하고 VS Code로 엽니다.
2. **Live Server** 확장을 설치한 뒤 `index.html`에서 우클릭 → **Open with Live Server**를 선택합니다.

## ⚠️ 주의사항

- **GitHub API 레이트 리밋**: 인증 없이 호출하면 IP당 **시간당 60회**로 제한됩니다. 초과 시 403 응답과 함께 에러 상태 UI와 **다시 시도** 버튼이 표시되니, 짧은 시간 내 반복 새로고침은 피해 주세요.
- **Web3Forms 액세스 키**: 프론트엔드에 노출되는 것을 전제로 한 공개용 키이며, 메일은 키를 발급받은 주소로만 전송됩니다.
