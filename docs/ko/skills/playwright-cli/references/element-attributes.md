> 이 문서는 [skills/playwright-cli/references/element-attributes.md](../../../../../skills/playwright-cli/references/element-attributes.md)의 한글 번역본입니다. 기준 커밋은 `b897785b`이며, 내용이 다르면 영어 원문이 우선합니다.

# 요소 속성 확인

스냅샷에 요소의 `id`, `class`, `data-*` 속성이나 다른 DOM 속성이 표시되지 않으면 `eval`로 확인합니다.

## 예시

```bash
playwright-cli snapshot
# snapshot shows a button as e7 but doesn't reveal its id or data attributes

# get the element's id
playwright-cli eval "el => el.id" e7

# get all CSS classes
playwright-cli eval "el => el.className" e7

# get a specific attribute
playwright-cli eval "el => el.getAttribute('data-testid')" e7
playwright-cli eval "el => el.getAttribute('aria-label')" e7

# get a computed style property
playwright-cli eval "el => getComputedStyle(el).display" e7
```
