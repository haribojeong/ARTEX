> 이 문서는 [skills/playwright-cli/references/playwright-tests.md](../../../../../skills/playwright-cli/references/playwright-tests.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# Playwright 테스트 실행

Playwright 테스트를 실행하려면 `npx playwright test` 명령이나 패키지 관리자 스크립트를 사용합니다. 대화형 html 보고서가 열리지 않게 하려면 `PLAYWRIGHT_HTML_OPEN=never` 환경 변수를 사용합니다.

```bash
# Run all tests
PLAYWRIGHT_HTML_OPEN=never npx playwright test

# Run all tests through a custom npm script
PLAYWRIGHT_HTML_OPEN=never npm run special-test-command
```

# Playwright 테스트 디버깅

실패한 Playwright 테스트를 디버깅하려면 `--debug=cli` 옵션을 붙여 실행합니다. 이 명령은 테스트 시작 지점에서 실행을 일시 중지하고 디버깅 안내를 출력합니다.

**중요**: 명령을 백그라운드에서 실행하고 "Debugging Instructions"가 출력될 때까지 출력을 확인합니다. 작업을 마친 뒤에는 반드시 명령을 중지합니다.

세션 이름이 포함된 안내가 출력되면 `playwright-cli`로 해당 세션에 연결해 페이지를 살펴봅니다.

```bash
# Run the test
PLAYWRIGHT_HTML_OPEN=never npx playwright test --debug=cli
# ...
# ... debugging instructions for "tw-abcdef" session ...
# ...

# Attach to the test
playwright-cli attach tw-abcdef
```

수정 방법을 찾기 위해 페이지를 살펴보는 동안 테스트는 백그라운드에서 계속 실행해 둡니다.
테스트는 시작 지점에서 일시 중지되어 있으므로, 문제 발생 가능성이 가장 높은 위치까지 한 단계씩 실행하거나 해당 위치에서 일시 중지합니다.

`playwright-cli`로 수행하는 모든 동작에 대해 해당하는 Playwright TypeScript 코드가 생성됩니다.
이 코드는 출력에 표시되며 테스트에 그대로 복사할 수 있습니다. 대부분은 특정 locator나 expectation을 수정해야 하지만, 앱의 버그일 수도 있습니다. 상황에 맞게 판단합니다.

테스트를 수정한 뒤 백그라운드 테스트 실행을 중지합니다. 다시 실행해 테스트가 통과하는지 확인합니다.
