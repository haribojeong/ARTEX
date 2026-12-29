> 이 문서는 [skills/playwright-cli/references/test-generation.md](../../../../../skills/playwright-cli/references/test-generation.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# 테스트 생성(계획 → 생성 → 복구)

`playwright-cli`로 Playwright 테스트를 작성하고 유지 관리하는 전체 워크플로입니다. `playwright-cli`의 모든 동작은 이에 해당하는 Playwright TypeScript 코드를 출력하며, 생성된 코드는 모든 테스트의 기초 자료가 됩니다. 아래 절은 각각 독립적으로 사용할 수 있습니다.

- **생성 방식** — 나머지 과정의 바탕이 되는 핵심 원리입니다. 동작이 TypeScript 코드로 바뀌는 방식과 검증 구문을 추가하는 방법을 설명합니다.
- **계획** — 앱을 탐색하고 테스트할 내용을 설명하는 명세 파일을 작성합니다.
- **생성** — 명세를 Playwright 테스트 파일로 만듭니다. 명세가 모호하거나 오래되었다면 갱신합니다.
- **복구** — 실패한 테스트의 원인을 진단하고 코드를 수정한 뒤 명세를 실제 동작에 맞춥니다.

계획, 생성, 복구는 모두 같은 원리를 사용합니다. 백그라운드에서 `npx playwright test --debug=cli`를 실행한 다음 `playwright-cli attach tw-XXXX`로 일시 중지된 페이지를 대화식으로 조작합니다. 디버그 및 연결 방식은 [playwright-tests.md](playwright-tests.md)를 참고하세요.

---

<a id="0-how-generation-works"></a>

## 0. 생성 방식

`playwright-cli`로 수행하는 모든 동작은 이에 해당하는 Playwright TypeScript 코드를 생성합니다. 이 코드는 출력에 표시되며 테스트 파일에 그대로 복사할 수 있습니다.

```bash
# Start a session
playwright-cli open https://example.com/login

# Take a snapshot to see elements
playwright-cli snapshot
# Output shows: e1 [textbox "Email"], e2 [textbox "Password"], e3 [button "Sign In"]

# Fill form fields - generates code automatically
playwright-cli fill e1 "user@example.com"
# Ran Playwright code:
# await page.getByRole('textbox', { name: 'Email' }).fill('user@example.com');

playwright-cli fill e2 "password123"
# Ran Playwright code:
# await page.getByRole('textbox', { name: 'Password' }).fill('password123');

playwright-cli click e3
# Ran Playwright code:
# await page.getByRole('button', { name: 'Sign In' }).click();
```

### 테스트 파일 만들기

생성된 코드를 모아 Playwright 테스트로 만듭니다.

```typescript
import { test, expect } from '@playwright/test';

test('login flow', async ({ page }) => {
  // Generated code from playwright-cli session:
  await page.goto('https://example.com/login');
  await page.getByRole('textbox', { name: 'Email' }).fill('user@example.com');
  await page.getByRole('textbox', { name: 'Password' }).fill('password123');
  await page.getByRole('button', { name: 'Sign In' }).click();

  // Add assertions
  await expect(page).toHaveURL(/.*dashboard/);
});
```

### 의미 기반 로케이터 사용하기

생성된 코드는 가능하면 역할 기반 로케이터를 사용합니다. 이 방식은 변경에도 더 잘 견딥니다.

```typescript
// Generated (good - semantic)
await page.getByRole('button', { name: 'Submit' }).click();

// Avoid (fragile - CSS selectors)
await page.locator('#submit-btn').click();
```

### 기록하기 전에 탐색하기

동작을 기록하기 전에 스냅샷을 찍어 페이지 구조를 파악합니다.

```bash
playwright-cli open https://example.com
playwright-cli snapshot
# Review the element structure
playwright-cli click e5
```

### 검증 구문 직접 추가하기

생성된 코드는 동작을 기록하지만 검증 구문은 기록하지 않습니다. 권장 매처 중 하나를 사용해 테스트에 기대 조건을 추가합니다.

- `toBeVisible()` — 요소가 렌더링되어 화면에 보입니다.
- `toHaveText(text)` — 요소의 텍스트 내용이 일치합니다.
- `toHaveValue(value) / toBeEmpty()` — 입력 또는 선택 값이 일치합니다.
- `toBeChecked() / toBeUnchecked()` — 체크박스 상태가 일치합니다.
- `toMatchAriaSnapshot(snapshot)` — 페이지 또는 로케이터가 부분 접근성 스냅샷과 일치합니다.

`playwright-cli generate-locator <target>`로 검증 구문에 사용할 로케이터 표현식을 만들고, 스냅샷 및 eval 명령으로 예상값을 확인합니다.

텍스트 내용을 검증할 때는 생성된 로케이터에 해당 요소 자체의 텍스트가 포함되지 않았는지 확인합니다. 텍스트를 검증할 때는 대개 `getByTestId()`나 `getByLabel()`이 적합합니다. 로케이터가 텍스트를 기준으로 요소를 찾는다면 `toBeVisible()`을 사용하는 편이 좋습니다.

일치 여부를 검사할 스냅샷에 모든 정보를 담을 필요는 없습니다. 검증에 필요한 내용만 기록합니다. 값이 일정하지 않다면 정규 표현식을 사용할 수 있습니다.

```bash
# Get a stable locator for an element ref to use in the assertion
playwright-cli --raw generate-locator e5
# getByRole('button', { name: 'Submit' })

# Capture expected text content for toHaveText
playwright-cli --raw eval "el => el.textContent" e5

# Capture expected input value for toHaveValue/toBeEmpty
playwright-cli --raw eval "el => el.value" e5

# Capture expected aria snapshot for toMatchAriaSnapshot/toBeChecked
# (whole page, or use a ref to scope to a region)
playwright-cli --raw snapshot
playwright-cli --raw snapshot e5
```

```typescript
// Generated action
await page.getByRole('button', { name: 'Submit' }).click();

// Manual assertions using the outputs above:
await expect(page.getByRole('alert', { name: 'Success' })).toBeVisible();
await expect(page.getByTestId('main-header')).toHaveText('Welcome, user');
await expect(page.getByRole('textbox', { name: 'Email' })).toHaveValue('user@example.com');
await expect(page.getByRole('checkbox', { name: 'Enable notifications' })).toBeChecked();

// toMatchAriaSnapshot on the whole page, finds a matching region
await expect(page).toMatchAriaSnapshot(`
  - heading "Welcome, user"
  - link /\\d+ new messages?/
  - button "Sign out"
`);

// toMatchAriaSnapshot scoped to a region
await expect(page.getByRole('navigation')).toMatchAriaSnapshot(`
  - link "Home"
  - link /\\d+ new messages?/
  - link "Profile"
`);
```

---

## 1. 계획

목표: 테스트할 시나리오를 열거한 명세 파일(예: `specs/<feature>.plan.md`)을 만듭니다. 명세는 **항상** 파일로 작성합니다.

### 1.1 사전 조건: 작업 공간

다른 작업에 앞서 작업 공간에 Playwright가 설치되어 있는지 확인합니다.

```bash
# Either of these confirms a workspace:
test -f playwright.config.ts || test -f playwright.config.js
npx --no-install playwright --version
```

Playwright가 설치되어 있지 않다면 ARTEX에 포함된 버전의 테스트 러너를 추가합니다. 이 이미지에는 해당 버전의 Chromium이 이미 설치되어 있습니다. 그런 다음 `testDir: './tests'`를 설정한 최소한의 `playwright.config.ts`를 작성합니다.

```bash
npm init -y
npm install --ignore-scripts --save-dev --save-exact @playwright/test@1.65.1
```

### 1.2 사전 준비: 시드 테스트

**시드 테스트**는 모든 시나리오가 시작하는 상태로 페이지를 만드는 최소한의 테스트입니다. 앱으로 이동하고, 필요한 로그인을 수행하고, 기능 플래그를 설정하는 등의 작업이 포함됩니다. 시나리오는 시드가 끝난 *뒤*의 새로운 상태에서 시작한다고 가정합니다. `--debug=cli`는 이 테스트 *안에서* 일시 중지하므로, 모든 계획 및 생성 세션은 시드에서 시작합니다.

최소한의 시드:

```ts
// tests/seed.spec.ts
import { test } from '@playwright/test';

test('seed', async ({ page }) => {
  await page.goto('https://example.com/');
});
```

권장 방식 — 시나리오 테스트가 재사용할 수 있도록 페이지 이동을 픽스처로 옮깁니다.

```ts
// tests/fixtures.ts
import { test as baseTest } from '@playwright/test';
export { expect } from '@playwright/test';

export const test = baseTest.extend({
  page: async ({ page }, use) => {
    await page.goto('https://example.com/');
    await use(page);
  },
});
```

```ts
// tests/seed.spec.ts
import { test } from './fixtures';

test('seed', async ({ page }) => {
  // Fixture already navigates. This empty body tells agents where to start.
});
```

시드가 없다면 최소한 앱으로 이동하는 시드를 만듭니다.

### 1.3 앱 탐색

백그라운드에서 시드로 앱을 실행한 다음 세션에 연결합니다.

```bash
PLAYWRIGHT_HTML_OPEN=never npx playwright test tests/seed.spec.ts --debug=cli
# wait for "Debugging Instructions" and the session name tw-XXXX
playwright-cli attach tw-XXXX
```

시드가 실행되도록 재개한 다음 앱을 살펴봅니다.

```bash
playwright-cli resume                   # resume so that seed test runs fully
playwright-cli snapshot                 # inventory of interactive elements
playwright-cli click e5                 # follow a flow
playwright-cli eval "location.href"     # read URL / state
playwright-cli show --annotate          # ask the user to point at something
```

다음 항목을 파악합니다.

- 상호작용할 수 있는 화면 요소(양식, 버튼, 목록, 필터, 모달).
- 주요 사용자 여정의 처음부터 끝까지.
- 경계 사례: 빈 상태, 유효성 검사 오류, 매우 긴 입력, 경계값.
- 상태 유지: 새로고침, 로컬/세션 스토리지, URL 프래그먼트.
- 페이지 이동: URL을 바꾸는 컨트롤과 뒤로/앞으로 가기 동작.

**중요**: playwright-cli로 앱 URL을 직접 열지 마세요. 테스트에서 수행하는 사용자 정의 설정을 반영할 수 있도록 항상 테스트를 통해 접속하세요.
**중요**: 탐색을 마치면 백그라운드 테스트를 중지하세요.

### 1.4 명세 파일 작성

`specs/<feature>.plan.md`에 저장합니다. 다음 구조를 사용합니다.

```markdown
# <Feature> Test Plan

## Application Overview

<One paragraph describing what the feature does and why it matters.>

## Test Scenarios

### 1. <Group Name>

**Seed:** `tests/seed.spec.ts`

#### 1.1. <kebab-case-scenario-name>

**File:** `tests/<group>/<kebab-case-scenario-name>.spec.ts`

**Steps:**
  1. <Concrete user step>
    - expect: <observable outcome>
    - expect: <another observable outcome>
  2. <Next step>
    - expect: <outcome>

#### 1.2. <next-scenario>
...

### 2. <Next Group>

**Seed:** `tests/seed.spec.ts`
...
```

작성 지침:

- 각 시나리오는 독립적이며 시드가 만든 새로운 상태에서 시작합니다. 시나리오를 이어서 실행하지 마세요.
- 시나리오 이름은 kebab-case로 작성하고 테스트 파일 이름과 일치시킵니다(`should-add-single-todo` → `should-add-single-todo.spec.ts`).
- 정상 흐름, 경계 사례, 유효성 검사, 실패 흐름, 상태 유지를 다룹니다.
- 단계는 API 수준("`fill` 호출")이 아니라 사용자 수준("입력란에 'Buy milk' 입력")으로 작성합니다.
- 관찰할 수 있는 결과를 `- expect:` 목록 항목에 넣습니다. 생성 과정에서 각 항목이 단언문이 됩니다.

---

## 2. 생성

목표: 명세 파일을 바탕으로 Playwright 테스트 파일을 만듭니다. 명세가 실제 앱과 달라졌다면 선택적으로 수정합니다.

### 2.1 입력

- **명세 파일**. 예: `specs/basic-operations.plan.md`.
- **대상**: 단일 시나리오(예: `1.2`), 그룹 전체(`1`), 또는 모두.
- **시드 파일**: 시나리오가 속한 그룹의 `**Seed:**` 줄에서 확인합니다.

### 2.2 시나리오 하나 생성

대상 시나리오마다 순서대로 진행합니다. 시나리오가 시드 세션을 공유하므로 병렬로 진행하지 않습니다.

```bash
PLAYWRIGHT_HTML_OPEN=never npx playwright test <seed-file> --debug=cli   # background
playwright-cli attach tw-XXXX
# resume
```

playwright-cli로 앱 URL을 직접 열지 **마세요**. 테스트에서 수행하는 사용자 정의 설정을 반영할 수 있도록 항상 테스트를 통해 접속하세요.

`playwright-cli`로 시나리오의 `Steps:`를 하나씩 진행합니다. 명세를 계획으로, 실행 중인 앱을 실제 동작의 기준으로 삼습니다. 단계가 모호하거나("버튼 클릭" — 어떤 버튼인가요?), 더 이상 존재하지 않는 요소를 가리키거나, 앱의 실제 동작과 모순된다면 판단에 따라 명세를 앱의 실제 동작에 맞게 수정한 뒤 계속 진행합니다. 생성 도중 명세를 수정하는 것은 예상된 작업입니다.

각 동작은 이에 해당하는 Playwright TypeScript를 출력합니다([생성 방식](#0-how-generation-works) 참조).

```bash
playwright-cli snapshot                         # find refs
playwright-cli fill e3 "John Doe"               # -> page.getByRole('textbox', {...}).fill(...)
playwright-cli press Enter
playwright-cli click e7
```

각 `- expect:` 목록 항목에 명시적인 단언문을 추가합니다. 자세한 내용은 [생성 방식](#0-how-generation-works)을 참조하세요.

생성된 코드를 모아 명세에 지정된 경로에 테스트 파일을 작성합니다.

```ts
// spec: specs/basic-operations.plan.md
// seed: tests/seed.spec.ts
import { test, expect } from './fixtures';   // or '@playwright/test' if no fixtures file

test.describe('Signing in and out', () => {
  test('should sign in', async ({ page }) => {
    // 1. Navigate to the application
    // (handled by the seed fixture)

    // 2. Type 'John Doe' into the username field
    await page.getByRole('textbox', { name: 'username' }).fill('John Doe');

    // 3. Type password
    await page.getByRole('textbox', { name: 'password' }).fill('TestPassword');

    // 4. Press Enter to submit
    await page.getByRole('textbox', { name: 'password' }).press('Enter');

    await expect(page.getByRole('heading')).toContainText('Welcome, John Doe!');
  });
});
```

규칙:

- **파일 하나에 테스트 하나만 작성합니다.** 파일 경로, describe 이름, 테스트 이름은 명세에서 순서 번호만 빼고 그대로 가져옵니다.
- 번호가 붙은 각 단계의 동작 앞에 `// N. <step text>` 주석을 넣습니다.
- describe 그룹 이름은 명세에서 `1.` 같은 순서 번호만 빼고 그대로 사용합니다.
- 프로젝트에 `./fixtures`가 있으면 여기에서 가져오고, 없으면 `@playwright/test`에서 가져옵니다.
- **중요**: 다음 시나리오로 넘어가기 전에 CLI 세션을 닫고 백그라운드 테스트를 중지합니다.

### 2.3 여러 시나리오 생성

대상 시나리오마다 2.2를 한 번씩 반복하고, 매번 다음 시나리오를 시작하기 전에 시드를 다시 시작해 모든 테스트가 깨끗한 페이지에서 시작하도록 합니다. 생성되는 세션 이름이 각각 고유하므로 병렬로 실행해도 안전합니다. 다만 각 테스트 실행이 종료되었는지 확인합니다.

### 2.4 생성된 테스트 실행

생성이 끝나면 새 테스트를 한 번 실행합니다.

```bash
PLAYWRIGHT_HTML_OPEN=never npx playwright test tests/<group>/<scenario>.spec.ts
```

실패한 테스트가 있으면 3절로 진행합니다.

---

## 3. 복구

목표: 실패한 테스트를 수정하고, 앱의 의도한 동작이 바뀌었다면 명세도 업데이트합니다.

### 3.1 실패한 테스트 찾기

```bash
PLAYWRIGHT_HTML_OPEN=never npx playwright test
```

실패한 `<file>:<line>` 항목을 기록하고 하나씩 처리합니다. 수정 작업을 병렬로 진행하지 마세요. 공유 상태와 단일 CLI 세션 때문에 문제가 생기기 쉽습니다.

### 3.2 실패 항목 하나 디버깅

실패한 테스트 하나를 백그라운드에서 디버그 모드로 실행한 뒤 세션에 연결합니다.

```bash
PLAYWRIGHT_HTML_OPEN=never npx playwright test tests/<group>/<scenario>.spec.ts:<line> --debug=cli
# wait for "Debugging Instructions" and the tw-XXXX session name
playwright-cli attach tw-XXXX
```

테스트는 시작 지점에서 일시 정지되어 있습니다. 실패한 동작이나 검증의 바로 앞까지 단계별로 진행하거나 실행한 뒤 원인을 진단합니다.

```bash
playwright-cli snapshot                # did the element change / move / rename?
playwright-cli console                 # app-side errors?
playwright-cli requests                # failed request? wrong payload?
playwright-cli show --annotate         # ask the user to point somewhere
```

흔한 원인으로는 셀렉터 변경, 새 래퍼 요소, 레이블 또는 ARIA 이름 변경, 타이밍 문제(전환 효과, 비동기 로딩), 앱에서 바뀐 검증 대상 문구, 실행 사이에 남은 테스트 데이터가 있습니다.

수정한 상호작용을 `playwright-cli`로 미리 실행해 봅니다. 출력에 생성된 코드를 테스트에 다시 붙여 넣습니다.

### 3.3 수정 적용

테스트 파일을 편집해 로케이터, 검증, 단계 순서 또는 입력값을 수정된 동작에 맞춥니다. 백그라운드 디버그 실행을 종료하고 해당 테스트만 다시 실행해 통과하는지 확인합니다.

수정을 위해 훅을 건너뛰거나 대기 시간을 추가하지 마세요. `networkidle`은 사용하지 마세요.

### 3.4 명세와 대조

테스트 파일의 `// spec:` 헤더가 가리키는 명세를 열고 해당 테스트와 일치하는 시나리오를 찾습니다.

- **수정이 순전히 기술적인 경우**(로케이터 변경, 더 적절한 검증 방식)이고 명세에 적힌 사용자 수준의 동작이 여전히 앱과 일치한다면 → 명세는 그대로 둡니다.
- **수정으로 사용자가 보는 단계, 입력값, 순서 또는 예상 결과가 바뀌었고** 명세에 해당 내용이 적혀 있다면 → 명세를 실제 동작에 맞게 업데이트합니다. 시나리오 ID와 파일 경로는 유지하고 단계 / 예상 결과 줄만 바꿉니다.
- **앱의 변경이 의도된 것인지**(명세가 오래됨) **회귀 문제인지**(테스트가 맞고 앱이 잘못됨) **불분명하다면** → **멈추고 사용자에게 묻습니다**. 다음을 제공합니다.
  - 시나리오 ID(예: `2.3`)
  - 더 이상 일치하지 않는 명세 줄
  - 관찰한 앱 동작(스냅샷 일부를 인용하거나 구체적인 결과 제시)

사용자가 답한 후에만 명세를 업데이트하거나(의도된 변경), 버그를 다루는 테스트로 등록하거나 표시합니다(회귀 문제).

### 3.5 반복과 중단

- 실패한 항목을 하나씩 수정하고, 매번 다시 실행합니다.
- 충분히 조사한 결과 테스트는 맞고 앱이 잘못되었다고 확신하며 *사용자도 버그임을 확인했다면*, 사용자의 결정이나 이슈 링크를 가리키는 주석과 함께 테스트를 `test.fixme(...)`로 표시합니다. 알리지 않고 건너뛰지 마세요.

---

## 관련 문서

| 필요한 내용 | 참조 |
|---|---|
| `--debug=cli` / 연결 방법 | [playwright-tests.md](playwright-tests.md) |
| 탐색/생성 중 요청 모킹 | [request-mocking.md](request-mocking.md) |
| CLI 브라우저 세션 관리 | [session-management.md](session-management.md) |
