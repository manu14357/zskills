---
name: moltskin-localization-qa
description: Compare two approved locale views in Moltskin Browser for clipped action labels. Use when text fits in one language but may be truncated after translation.
category: testing
author: yushui2022
---

# Check translated controls for clipping

## When to use

A reviewer wants to know whether a longer translation still fits a button or link. Use [Moltskin Browser](https://github.com/yushui2022/Moltskin-Browser) with its local CLI and an existing test profile. The profile keeps the test locale and sign-in separate from other sessions.

## When to skip this check

Use a language review for translation quality. This measurement covers horizontal clipping on the control itself. It cannot establish whether a parent container covers a button or whether a line wrap looks correct. Skip pages outside the approved test scope.

## Instructions

1. Confirm the test URLs and the existing profile with the user or the test plan. Keep the role, page state, zoom and viewport width the same. Use existing locale-specific profiles if the product stores language in a cookie. Avoid changing account preferences.
2. Wait for the page to settle. Run the read-only measurement below for each language. Replace the example URL and profile with the approved test values. Adjust the readiness selector and root if the controls are outside `main`. Read only the numeric measurements and element types. Keep page text, cookies and user data out of logs.

Check the exact profile name in the desktop app before running the example. An unknown name may create a new profile. If `moltskin-browser run --help` lists `--no-create`, add that flag to stop on a misspelling. The PyPI 1.0.4 CLI uses the command shown below.

```bash
moltskin-browser run --profile "locale-qa" <<'PY'
open_or_reuse_tab("http://127.0.0.1:8080/de.html")
wait_for("main button", timeout=8)
result = js("""(() => {
  const root = document.querySelector('main')
  const controls = Array.from(root.querySelectorAll('button, a[href], [role="button"]'))
  const candidates = []
  controls.forEach((element, index) => {
    const style = getComputedStyle(element)
    const box = element.getBoundingClientRect()
    if (!box.width || !box.height || !element.clientWidth ||
        style.visibility !== 'visible' || style.opacity === '0') return
    if (!['hidden', 'clip'].includes(style.overflowX)) return
    const overflow = element.scrollWidth - element.clientWidth
    if (overflow > 1) {
      candidates.push({ index, tag: element.tagName,
                        width: element.clientWidth, excess: overflow })
    }
  })
  return { lang: document.documentElement.lang, viewport: innerWidth,
           fonts: document.fonts.status, candidates }
})()""")["result"]
log(result)
PY
```

3. Check that the documents show the intended languages and the same width. If the font status is still loading, repeat after fonts settle. A missing language attribute requires a visual check.
4. Inspect flagged controls in the rendered page. The zero-based index follows DOM order within each view. Match controls by their purpose because order can change across locales. Confirm whether an ellipsis is intentional and whether it hides an important distinction.
5. Report the tested languages, viewport, affected action, excess pixels and visual finding. List intentional truncation separately. An empty result means this check found no candidates within its scope.

## Example

A settings page shows “Save changes” in English and “Änderungen speichern” in German. In a sample layout at a 1920 px viewport, the English label fits. The German button has 132 px of usable width and its content exceeds that by 45 px. Inspect the button before reporting a defect. A useful follow-up is to retest after allowing the action row to wrap.
