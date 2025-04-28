# 4. 프론트엔드 개발 표준 및 구조 설계

## [노션링크](https://www.notion.so/4-1e0f8dcb0cd380ada25cd4c8c94aff21?pvs=4)

## 1. 개요

### 목적

프론트엔드 개발 시 일관성 있는 구조와 코드 품질을 유 지하기 위한 개발 표준 정의

## 2. 기술 스택 및 프레임워크

| **항목** | **기술** |
| --- | --- |
| 언어 | Typescript (v5.4.5) |
| 프레임워크 | Reacct (v19.0.0) |
| 상태관리 | Zustand (v5.0.3) |
| 폼 관리 | React Hook Form & Zod |
| 데이터 패칭 | Tanstack Query (v5.74.3) |
| 스타일링 | TailwindCSS (v4.1.4) |
| UI 컴포넌트 | Shadcn/ui |
| 빌드  | Vite (v6.3.2) |
| 패키지 관리  | pnpm (v10.8.1) |

## 3. 프로젝트 폴더 구조

```jsx
src/
├── app/                          # 최상위 Provider 설정 (QueryClient, Theme 등)
│
├── pages/                        # 라우팅 최상위 단위
│
├── features/                     # 도메인/기능 단위 모듈화
│   └── vote/
│       ├── VotePage.tsx
│       ├── components/           # 도메인 내 컴포넌트
│       ├── hooks/                # 도메인 전용 커스텀 훅
│       ├── stores/               # 도메인 내 zustand store
│       └── utils/                # 도메인 내 전용 유틸
│
├── components/                   # 재사용 가능한 UI 컴포넌트
│   ├── ui/                       # Button, Input, Modal 등
│   └── layout/                   # Header, Footer, PageWrapper 등
│
├── api/                          # API 요청 흐름 중심 관리
│   ├── user/                     # API 자원별 관리
│		│   ├── queries.ts            # useQuery, useMutation 정의
│		│   ├── models.ts             # API Request/Response 타입 정의
│		│		└── service.ts            # API 실제 서비스 동작 호출
│   └── index.ts                  # API 엔트리 통합 export
│
├── stores/                       # 전역 상태 관리 (zustand)
│
├── hooks/                        # 전역 커스텀 훅 (공용 유틸용)
│
├── styles/                       # Tailwind + 글로벌 CSS
│   ├── index.css
│   └── tailwind.css
│
├── lib/                          # 공통 유틸 / 설정 / 클라이언트
│   ├── axios.ts                  # axios 인스턴스
│   ├── queryClient.ts            # React Query 설정
│
├── mocks/                        # MSW 설정
│   ├── handlers/
│   │   └── userHandlers.ts
│   ├── browser.ts
│   └── server.ts
│
└── __tests__/                    # 전역 테스트
    ├── unit/                     # 함수/스토어 단위
    ├── integration/              # API/상태 통합
    └── setup/                    # test 환경 setup (msw, vitest 등)
```

## 4. 반응형 디자인 전략

- 기준 단위: Moblie
    - 웹에서도 모바일 사이즈로 고정하며, 중앙 정렬
- 미디어 쿼리 단위: Tailwind Breakpoints `sm, md, lg, xl, 2xl`
- 레이아웃 대응: `flex, grid`  기반 레이아웃
- 디바이스 테스트 기준: 360px ~ 1980px 대응
- 단위: rem/em 단위로 통일

## 5. 코드 컨벤션

### 기본 규칙

- 언어: TypeScript 필수 사용
- 주석:
    - 데이터 호출과 관련 로직 설명 작성
    - 수정 날짜를 함께 표기 (YY-MM-DD 형식)
    - 컴포넌트 내부 파생 컴포넌트가 존재할 경우 작성
        - ex) Card.tsx 내부 Card.tsx, CardSkeleton.tsx와 같은 유사 컴포넌트를 주석으로 설명 작성
- Lint: ESLint 사용
- Format: Prettier 사용

### 네이밍 규칙

| 항목 | 케이스 규칙 |
| --- | --- |
| 폴더명, 파일명, 변수 및 함수명, 서버 응답 데이터 | camelCase |
| 컴포넌트명 | PascalCase |
| 상수 | UPPER_SNAKE_CASE |

### Type

| 항목 | 설명 |
| --- | --- |
| inerface | 객체 형태, 확장이 가능한 타입 |
| type | 유니온 타입, 기본 타입의 별칭 |

### Prettier

| 옵션 | 값 | 설명 |
| --- | --- | --- |
| trailingComma | ‘all’ | 모두 `,` 포함 |
| tabWidth | 2  | 탭 사이즈는 2 |
| semi | false | 세미콜론은 제거 |
| singleQuote | true | `""` 업이 `''`  사용 |
| bracketSpacing | true | `{}` 내부 공백 사용 |
| jsxBracketSameLine | false | `</>` 는 줄바꿈 |
| printWidth | 100 | 한줄에 최대 100자 |

### ESLint

| 항목 | 설정 내용 |
| --- | --- |
| 기본 설정 | `eslint:recommended` , `plugin:react/recommended` ,  `plugin:@typescript-eslint/recommended` , `plugin:prettier/recommended`, `prettier`  |
| 글로벌 환경 | `borwser` , `node` |
| 무시 폴더 | `node_modules/*` , `dist/` , `.vte/`  |
| 주요 플러그인 | `@typescript-eslint`, `prettier`  |
| 파일 대상 | `**/*.{js, jsx, ts, tsx}` |
| 주요 커스텀 룰 | 하단 참고 |
- 주요 커스텀 룰
    
    
    | 규칙 | 설정 | 설명 |
    | --- | --- | --- |
    | `prettier/perttier`  | `error` ,  `{ endOfLine: 'auto'`   | Prettier 설정 강제 |
    | `react/jsx-filename-extension`  | `['wran', { extensions: ['.tsx'] }]`  | JSX 확장자는 `.tsx` 만 허용 |
    | `react/function-compoeont-definition`  | `arrow-function`  | 모든 컴포넌트를 화살표 함수로 작성 권장, 강제는 아님 |
    | `@typescript-eslint/no-unused-vars` | `['warn', { argsIgnorePattern: '^_' }]` | 사용하지 않는 인자 경고, `_`는 무시 |
    | `@typescript-eslint/explicit-function-return-type` | `'off'` | 함수 리턴 타입 명시는 선택 |
    | `eqeqeq` | `'error'` | 항상 `===` 사용 |
    | `prefer-const` | `'error'` | 변경 없는 변수는 `const` 사용 |
    | `import/order` | `'warn'` | import 순서 정렬 및 줄바꿈 필수 |
    | `react-hooks/rules-of-hooks` | `'error'` | 훅 사용 규칙 준수 필수 |
    | `react-hooks/exhaustive-deps` | `'warn'` | 의존성 누락 경고 |

### 자동화

- husky + line-staged로 커밋 전 lint/formt 자동화 실행

### 깃 기본 브랜치 전략

| 브랜치 | 설명 |
| --- | --- |
| main | 최종 배포 product 브랜치 |
| dev | 기능 병합 및 테스트 브랜치 |

### 작업 브랜치 네이밍 규칙

| 브랜치 타입  | 네이밍 패턴 | 설명 |
| --- | --- | --- |
| 기능 추가 | feature/#이슈번호 | 기능 추가 및 개발 |
| 리펙토링 | refactor/#이슈번호 | 코드 개선 및 단순 수정 |
| 버그 수정 | bugfix/#이슈번호 | develop 환경에서 발견된 버그 & 상대적으로 중요도가 낮은 버그.
수정 후 , `dev` 로 merge된다. |
| prd 버그 수정 | hotfix/#이슈번호 | product에서 발견된 심각한 버그, 수정 즉시, `main` 으로 merge되어 재배포를 진행한다. |

### 커밋 메세지

| 커밋 유형 | 설명 |
| --- | --- |
| feat | 새로운 기능 추가 |
| fix | 기능의 변경 및 버그 수정 |
| stlye | 기능에 영향이 없는 스타일 변화 |
| refactor | 기능의 변화 없이 코드 구조 개선 |
| test | 테스트 코드 추가 및 수정 |
| chore | 설정 파일 변경, 빌드 설정, 패키지 업데이트 등 |
| docs | README, 주석 등 문서 작성 |
| remove | 불필요한 파일, 코드 삭제 |
| rename | 파일 또는 변수명 변경 |

### PR 컨벤션

| 항목 | 규칙 |
| --- | --- |
| PR 제목 | [커밋 유형] 간단한 요약
ex) `[feat] 카드 컴포넌트 개발`  |
| 브랜치 규칙 | `dev`
- hotfix를 제외한 모든 브랜치는 `dev` 로 병합되어 테스트된 후, `main` 으로 이동해야한다.

`main` 
- 심각한 오류 혹은 수정 사항이 있는 경우에만 `hotfix` 를 만들어 수정 후 병합한다. |
| Reviewer | 피드백을 요청할 1인 선정
ex) `kevin`  |

### PR 템플릿

```tsx
## 🔥 작업 개요
- 어떤 작업을 했는지 요약

## 🛠️ 작업 상세
- 주요 작업 내용 목록

## 🧪 테스트
- [ ] 직접 테스트 완료
- [ ] UI 확인 완료
- [ ] 에러 로그 확인 완료

## 📌 관련 이슈
- #이슈번호

## 💬 기타 논의 사항
- 없음

### ✅ 셀프 체크리스트
- [ ] PR 제목은 형식에 맞게 작성했나요?
- [ ] 이슈는 close 됬나요?
- [ ] Reviewers, Label을 등록 했나요?
- [ ] 불필요한 코드는 제거 했나요?
```

## 6. 브라우저 지원 범위

### Desktop

- Chrome `95+`
- Edge `95+`
- Firefox `100+`
- Safari `13+`

### Mobile

- iOS Safari `13+`
- Android Chrome `95+`

### 전략

- 빠른 MVP 출시 기간에 맞춰

## 7. Polyfill 전략

- 기본적으로 최신 브라우저를 타겟으로 합니다.
- 사용 기술 `fetch, Promise` 에 대한 브라우저 지원이 부족한 경우에만 선택적 `Polyfill` 을 적용합니다.
    - Vite Plugin `vite-plugin-legacy` 를 사용해 필요한 경우에만 Polyfill을 자동 삽입할 예정입니다.
    - 미지원 브라우저에서 발생 가능한 치명적인 오류만 대응하고, 기능 축소는 별도로 지원하지 않습니다.
    - https://techblog.woowahan.com/17710/

## 8. SEO 전략

- Meta 태그 최적화 : title, description, og:title, og:description 등을 페이지 별로 설정합니다.
- Semantic 태그 최적화: `section, article, nav, main, footer`  등의 태그를 적절히 사용해 검색엔지이 구조를 명확히 이해할 수 있도록 합니다.
- Performance 최적화: LCP, CLS, FID등 Core Web Vitals 지표를 lighthouse 기준 90점 이상으로 관리합니다.
    - `WebPageTest` 를 통해서 다양한 환경, 위치에서의 접근을 테스트해 퍼포먼스를 최적화할 예정입니다.
- sitmap, robots.txt제공 : 검색 엔진 크롤링 최적화를 위해 구체적으로 제공합니다.

## 9. 테스트 전략

- 코드 스타일 검사
    - 코드 일관성을 유지하기 위해 `eslint`, `prettier`를 사용하여 코드 스타일을 검사합니다.
    - PR 요청 시 자동으로 실행되며, 포맷 검사 통과 후 단위 테스트가 진행됩니다.
- 단위 테스트
    - 컴포넌트 단위 기능이 정상 동작하는지 검증합니다.
    - `Vitest`를 사용하여 테스트를 작성하고, PR 요청 시 자동으로 실행됩니다.
    - 파일은 동일 폴더 내 `.test.ts` 로 생성합니다.
    - 테스트 통과 후에만 병합이 가능합니다.
- Storybook 기반 컴포넌트 개발
    - 컴포넌트 별 스토리를 작성하여 디자인, 인터랙션을 독립적으로 확인하고 QA를 진행합니다.
    - 파일은 동일 폴더 내 `.stories.ts` 로 생성합니다.
    - 이 과정에서 단위테스트와 통합테스트를 함께 진행합니다.
        - 단위테스가 성공하면, `Interaction Test` 중심 테스트를 storybook으로 진행합니다.
    - 추후 테스트 자동화(E2E) 시 스토리를 활용하여 시나리오 기반 테스트로 확장할 수 있도록 준비합니다.
- E2E 테스트
    - 초기 MVP 출시 일정상 E2E 테스트는 진행하지 않습니다.
    - v2 출시 이후 `Playwright` 와 `stoybook` 을 연계한 E2E테스트 도입 예정입니다.
- 커버리지 목표
    - 단위 테스트 코드 커버리지는 70% 이상을 목표로 합니다.
- CI 환경 테스트
    - GitHub Actions를 사용하여 PR마다 코드 스타일 검사, 단위 테스트, 빌드 검증을 자동으로 수행합니다.
    - 테스트 실패 또는 빌드 실패 시 병합이 차단됩니다.
