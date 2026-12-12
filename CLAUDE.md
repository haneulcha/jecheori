# jecheori (제철달력)

이번 달 제철인 과일·채소 중 가격이 내려온 것들을 알려주는 작은 모바일 웹앱.
이커머스가 아니라, 장보기 갈 때 옆에 두는 계절 달력에 가깝다.

## 스택

TanStack Start (React 19) + Vite + Vitest. 공개 달력은 라우트 로더가 CI 커밋 JSON을
읽어 `buildAppView`로 조립하고 **정적 프리렌더**한다(정적 호스트 서빙). 서버·계정·개인화는
다음 사이클(현재 없음). node ≥ 22 필요.

## 문서

- 마이그레이션: `docs/superpowers/specs/2026-07-11-tanstack-start-migration-design.md`,
  `docs/superpowers/plans/2026-07-11-tanstack-start-migration.md`
- 카드·가격 설계: `docs/superpowers/specs/2026-07-10-card-info-and-price-display-design.md`
- 도메인·아키텍처 용어: `CONTEXT.md`
- 비주얼 디자인: `DESIGN.md` (팔레트·타이포·컨셉 — UI 작업 전 필독)
- 제품 동작(무엇이 언제·왜 보이나, 가격 수집 정책): `docs/제품-동작-지도.md`
- 확장 아이디어 백로그(실현 가능성·제약): `docs/아이디어-백로그.md`

## 명령어

- `npm run dev` — 개발 서버
- `npm run generate-routes` — 라우트 트리 생성 (`src/routeTree.gen.ts`, 빌드시 자동)
- `npm test` — Vitest 전체 (순수 로직 + 컴포넌트 RTL)
- `npm run storybook` — 뷰 상태 탐색기 (데이터→UI 인과를 노브로 확인, 스펙: `docs/superpowers/specs/2026-07-14-storybook-view-states-design.md`)
- `npm run build` — 프리렌더 정적 빌드 (`dist/client/`)
- `npm run fetch:prices` — KAMIS 가격 수집 (env: `KAMIS_CERT_KEY`, `KAMIS_CERT_ID`)
- `npm run fetch:coming-prices` — 다가오는 제철용 작년 같은 시기 가격 씨앗 수집 (env: `KAMIS_CERT_KEY`, `KAMIS_CERT_ID`)
- `npm run fetch:nutrition` — 식약처 영양성분DB 수집 (env: `DATA_GO_KR_KEY`)
- `npm run fetch:recipes` — 식약처 조리식품 레시피DB 수집 (env: `FOODSAFETY_API_KEY`)
- `npm run report:coverage` — 제철 프로필 ↔ 가격 스냅샷 매칭 리포트
- `npm run subset:fonts` — 본문(Wanted Sans)·손글씨 폰트 콘텐츠 서브셋 재생성
  (produce.json·문구 변경 시. 사전요구: python3 + fonttools + brotli)
- `node scripts/normalize-produce-images.mjs <원본 PNG 폴더> [출력 폴더]` — 품목 도판 후처리
  (1024 투명 PNG → 헤일로 정리 → 점유율 80% 정규화 → 288 WebP, 기본 출력 `public/assets/produce/`).
  **1회성 로컬 작업, CI 없음** — 도판은 영양·레시피와 같은 씨앗형이다.
  스펙: `docs/superpowers/specs/2026-08-22-produce-image-assets-design.md`
- `npm run build:lambda` — 가격 수집 Lambda 번들 생성 (esbuild → `dist/lambda/index.js`).
  이어 `cd dist/lambda && zip -r ../lambda-fetch-prices.zip . && cd -`로 압축 → Lambda 업로드 (아래 "배포").

## 아키텍처 경계 (변경 시 여기만 바뀌게)

- **`src/picks.ts`** — 선정·매칭·정렬 (순수, "무엇을 고르나")
- **`src/card.ts`** — 픽 → `CardView` 파생 (개당값·스파크 좌표·등락 판별 유니온; "어떻게 표시하나")
- **`src/app.ts`** — `buildAppView`: 원시데이터+시계 → `AppView` 조립 (순수)
- **`src/components/`** — `AppView`/`CardView` → JSX. 표시만, 비즈니스 로직 없음
- **`src/routes/`** — 라우트·로더 (JSON 로드 + 프리렌더). 자세한 심(seam)은 `CONTEXT.md`.
- **`src/global.css`** — Tailwind 레이어 import(Preflight 미사용) + `@theme static` 토큰 + 자체 리셋·`[data-season]`·`@view-transition`

## 스타일 경계 (하이브리드)

스타일은 세 곳에 산다: `global.css`(토큰·리셋·전역) / `*.module.css`(시그니처) / JSX 유틸리티(나머지).
**모듈에 남기는 기준 셋** — 하나라도 걸리면 모듈:

1. JSX가 모르는 상태 (`nth-child`, `::details-content`, `::marker`)
2. 선언보다 근거가 중요해 주석이 붙었는데, **JSX에 그 주석을 놓을 자리가 없는 것** (자리가 있으면
   주석만 옮기고 선언은 유틸리티로 간다 — `NutritionLine`·`RecipeChips`·`SearchBar`가 이렇게 갔다)
3. 스케일 밖 기하 (`calc(100% / 24)`, `0.3rem`)

이 기준은 이번 사이클엔 **선언 단위가 아니라 파일 단위**로 적용했다 — 잔류 11개 모듈은 파일
전체가 위 셋 중 하나에 걸려 남은 것이고, 그 안의 평범한 선언(예: `App.module.css`의 `.surveyed`는
`Livestock.tsx`가 유틸리티로 쓰는 `text-muted text-xs tracking-label m-0`과 바이트 단위로 같다)까지
개별로 걸러내진 않았다. 잔류 11개는 **그랜드파더링**됐고, 선언 단위로 더 슬림화하는 건 스펙이
명시한 별도의 이후 사이클이다.

부수 규칙: **임의값(`p-[…]`) 금지**(토큰 추가하거나 모듈에 남긴다) · **동적 클래스는 완전 리터럴만**
(`text-${dir}`는 아무 CSS도 생성 안 함) · **한 요소의 같은 속성을 모듈과 유틸리티 양쪽에서 안 건드림**
(레이어 밖 모듈이 `@layer utilities`를 항상 이긴다) · **레이어 밖인 건 모듈만이 아니다** — 유틸리티가
실제로 가장 자주 마주치는 상대는 `global.css`의 언레이어드 규칙(`:focus-visible`·`body`·`header h1`·
`footer p` 등)이다. 레이어 밖 CSS는 특정도와 무관하게 모든 레이어를 이기므로, 유틸리티가 꼭 그
규칙을 이겨야 할 때는 트레일링 `!`(예: `focus-visible:outline-offset-0!`)가 정식 탈출구다 — 왜
이겨야 하는지 주석을 남기고, 꼭 필요한 값 하나에만 쓴다 · **`hover:` 유틸리티는
`@media (hover: hover)`로 감싸져 생성된다** — 예전 무조건부 `:hover`와 달리 터치에서 "끈적이는"
hover(탭 후에도 hover 상태 유지)가 안 걸린다. 모듈의 `:hover`(예: `RecipeMemo.module.css`의
`.nav:hover { opacity: 1 }`)를 유틸리티로 옮길 땐 터치 피드백을 잃지 않는지 확인한다 ·
**`@theme inline` 금지**(계절 팔레트가 죽는다).

## 규칙

- 사용자 문구는 한국어, 담백한 톤. 이커머스 화법 금지 ("사세요" ✕, "담기 좋아요" ○).
- 공개 페이지는 경량·무추적·런타임 외부요청 없음. 가격은 CI 커밋 JSON, KAMIS 호출은 CI에서만.
  (로그인·개인화는 다음 사이클 도입 예정 — 그때 이 규칙 재개정.)
- KAMIS 키는 코드·저장소에 절대 넣지 않는다 (CI 시크릿 `KAMIS_CERT_KEY`/`KAMIS_CERT_ID`).
- 식약처 키도 코드·저장소에 절대 넣지 않는다 (CI 시크릿 `DATA_GO_KR_KEY`).
- 식품안전나라(레시피) 키도 코드·저장소에 절대 넣지 않는다 (env `FOODSAFETY_API_KEY`).
  레시피·영양은 **씨앗형**(거의 안 변함) — 상시 CI 없이 확장 시 로컬에서 1회 수집해 커밋.
  가격만 매일 변해 상주 크론이 필요하다. **KAMIS가 해외/데이터센터 IP를 406으로 막아
  GitHub Actions 러너로는 못 돈다** → 서울 리전 **AWS Lambda**(ap-northeast-2)가 수집해
  GitHub Contents API로 `prices.json`을 직접 커밋한다. 번들·재배포·EventBridge·수동 invoke 게이트는
  **"배포 > 가격 수집 Lambda"** 참고 (`scripts/lambda/index.mjs`, `docs/aws-lambda.md`).
  다가오는-가격(작년 이맘때)도 씨앗형 — 상시 CI 없이 로컬 1회 수집해 커밋.
- KAMIS 매칭은 품목 코드가 아니라 `item_name` 문자열로 한다 (스펙 참고).
- 식약처 영양 매칭도 품목 코드가 아니라 `foodName` 문자열로 한다 (`produce.json`의 `foodDb`).
- 레시피 매칭은 품목 코드가 아니라 `RCP_NM` 문자열로 한다 (`produce.json`의 `recipeRef.names`).
- 순수 로직은 `picks/card/app`에, 표시는 `components`에. 컴포넌트는 사용자 텍스트를 직접
  이스케이프하지 않는다 (React 자동 이스케이프).

## UI/UX 결정

**룩/UX 결정은 어물쩍 넘기지 않는다.** 화면·인터랙션의 "어떻게 보이고 움직일지"를 정할 때:

1. 해당 렌즈 스킬을 **먼저 연다** (`DESIGN.md` 필독 전제):
   - **인터랙션·모션·제스처** (드로워/시트/차양, 스와이프, 스프링, 드래그, `reduced-motion`, 재질) → **`apple-design`**
   - **일반 UI/UX 품질·리뷰·폴리시** (시각 위계, 정보구조, 인지부하, 접근성, 상태/빈화면, UX 카피, 반응형, 안티패턴) → **`impeccable`**
   - **미감·비주얼 방향** (타이포·색·정체성, 템플릿 티 안 나게) → **`frontend-design`**
2. **2~3개 시안**을 **`playground`**(인터랙티브 HTML) 또는 **`artifact-design`**(호스팅 목업)으로 만들어
   빌드 전에 **사인오프**를 받는다. (좌우탭→풀드로워→차양 재작업이 이 단계 생략에서 나왔다.)
3. 확정 후에야 `brainstorming`→스펙, `writing-plans`→플랜. 구현 중에도 그 스킬 렌즈 + 브라우저 실측 유지.

## 데이터·정책 결정

**외부 데이터 소스의 범위·기본값·필터는 어물쩍 정하지 않는다.** UI 결정은 시안으로 사인오프를
받으면서, 정작 "무엇이 언제 왜 보이나"를 좌우하는 데이터 정책은 코드 짜다 한 줄로 조용히
굳는 비대칭이 있었다 (전국 평균·상품 등급·부류 3개 범위 등을 사용자가 뒤늦게 알게 된 원인).

외부 API를 붙이거나 데이터 파이프라인을 만들 때, 아래에 해당하는 선택은 **코드 짜기 전에 한 줄로
표면화하고 확인받는다** (스펙에 적고, 애매하면 물어본다). 코드는 "무엇을 하는지"는 보여줘도
"무엇을 **안** 하는지"(빠진 카테고리·안 쓴 컬럼·거른 등급)는 안 보여주기 때문이다:

- **범위 필터** — 어떤 카테고리/품목/지역을 받고 무엇을 뺐나 (예: KAMIS 부류 100·200·400만).
- **기본값·모수 선택** — 전국 평균 vs 지역, 소매 vs 도매, 상품 등급 우선, 기준선으로 고른 컬럼.
- **결측·폴백 규칙** — 없는 값을 null로 둘지 다른 값으로 메울지, 며칠까지 소급할지, 실패 시 동작.
- **표시에 영향 주는 임계** — "오래됨" 기준일, "비슷" 임계 % 등.

이 결정들은 대개 화면에 **부재로** 나타나(빠진 게 안 보인다) 나중에 놀라움이 된다. 표면화 =
그 부재를 사용자가 볼 기회를 만드는 것. 판단이 서면 **`docs/제품-동작-지도.md`의 수집 정책·지렛대
지도**와 필요시 **`docs/아이디어-백로그.md`**를 함께 갱신한다.

## 검증·테스트 (완료 게이트)

작업을 "완료"로 부르기 전 아래를 통과시킨다. 이 규칙들은 실제로 반복해 새어나간 이슈에서 나왔다.

- **게이트 = `npm test` **와** `npx tsc --noEmit` 둘 다.** Vitest는 타입체크를 하지 않아,
  테스트 픽스처의 타입에러(예: 잘못된 리터럴)가 `npm test`만으론 통과한다. 반드시 `tsc`도 돌린다.
- **UI·CSS·인터랙션 변경은 브라우저로 실측한다.** 단위테스트·코드리뷰는 렌더된 화면·모션·레이어·
  터치타깃을 못 본다(예: `grid-template-rows:0fr`가 패딩 때문에 0으로 안 접힘 → 닫아도 남는 박스;
  옆면/오버레이가 본문을 덮음; 하드 리로드로 전환 끊김). 개발서버(`npm run dev`)를 띄워 실제로
  열고/닫고/넘겨본 뒤 완료로 부른다. 사용자향 시각 변경이면 스크린샷으로 사인오프.
- **시각/인터랙션 방향은 빌드 전에 확정한다.** 좌우탭→풀드로워→차양처럼 완제품을 만든 뒤 뒤집히면
  풀 재작업이다. 방향이 갈리면 가벼운 HTML/브라우저 프로토타입으로 "느낌"부터 정하고 구현한다.

### 테스트 관례

- **순수 로직 테스트는 `tests/`**에 두고 `'../src/…'`로 임포트한다(예: `tests/picks.test.ts`).
  `src/*.test.ts`에 만들지 않는다 — 중복·혼선.
- **컴포넌트 테스트는 `src/components/*.test.tsx`** + 상단 `// @vitest-environment jsdom`.
- **`<Link>` 등 라우터 컨텍스트가 필요한 컴포넌트**는 `src/test-utils.tsx`의 `renderWithRouter`로 렌더.
- **테스트 픽스처도 유효한 타입값**을 쓴다 — `KamisRef.categoryCode`는 `'100' | '200' | '400'`
  (`src/types.ts`). 임의값(`'0'` 등)은 `tsc`에서 깨진다.
- `src/routeTree.gen.ts`는 gitignore(빌드시 자동 생성) — 커밋 대상 아님.

## 배포

### 공개 사이트 (정적)

`npm run build` → `dist/client/` 정적 산출물을 정적 호스트에 서빙 (`deploy.yml`).

- **루트 서빙**(Cloudflare Pages 등): 기본값 `base: '/'`. 추가 설정 없음.
- **하위경로**(GitHub Pages 프로젝트 사이트 `/jecheori/`): `BASE_PATH=/jecheori/`로 빌드.
  `vite.config.ts`의 `base`와 `router.tsx`의 `basepath: import.meta.env.BASE_URL`이
  자산 URL·라우팅을 하위경로로 다시 쓴다. **브라우저 실측 검증됨**(자산 200·렌더·하이드레이션).

### 가격 수집 Lambda (서울 리전, 상주 크론)

가격만 매일 변해 상주 수집이 필요하고, KAMIS가 해외/데이터센터 IP를 406으로 막아
GitHub Actions로는 못 돈다 → 서울 리전 **AWS Lambda**(ap-northeast-2)가 수집해 GitHub
Contents API로 `prices.json`을 직접 커밋한다. **EventBridge Scheduler** cron이 트리거하고,
침묵 실패는 CloudWatch 알람(Errors + Invocations<1/24h)으로 감지한다. 상세: `docs/aws-lambda.md`.

번들·업로드:

```bash
npm run build:lambda                                   # esbuild → dist/lambda/index.js (+package.json)
cd dist/lambda && zip -r ../lambda-fetch-prices.zip . && cd -   # → dist/lambda-fetch-prices.zip
```

Lambda 콘솔 **Upload from → .zip file**로 올린다. 진입점 `scripts/lambda/index.mjs`는
`fetch-prices.mjs`(→ `parse-kamis.mjs`)를 import하고 esbuild가 통째로 번들하므로,
**`CATEGORY_CODES`·단위 파서 등 수집 코드 변경은 이 번들에만 담긴다.**

- ⚠️ **수집 범위·단위를 바꾸면(부류 추가·`parseUnit` 단위 추가) 반드시 번들을 재배포한다.**
  안 하면 크론은 **옛 번들**로 계속 돌아 새 부류를 안 받거나(예: 500 미수집), 옛 코드가 새 부류의
  모르는 단위(예: `구`·`L`)에 `parseUnit` throw로 **전체 수집이 중단**된다. 코드·저장소가 새 부류를
  가리켜도 러닝 번들이 옛것이면 화면엔 무가격으로만 나타난다 — 수산물·축산물 확장에서 반복해 샌 지점.
- **게이트**: EventBridge에 맡기기 전 **수동 invoke로 200 + 기대 엔트리(새 부류·새 단위 파싱 통과)를
  눈으로 확인**한다. AWS 서울도 데이터센터 IP라 ASN 차단이면 406일 수 있어 이 확인이 필수 관문이다.
