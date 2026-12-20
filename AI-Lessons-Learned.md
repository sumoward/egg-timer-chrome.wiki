# AI Lessons Learned — Egg, exactly — Chrome

## Optional alert effects must not block the timer

[Devin Review on PR #1](https://github.com/sumoward/egg-timer-chrome/pull/1) found that a rejected `notifications.clear` could block idle get/start/reset. The agent made cleanup best-effort and added a denial regression. Review also found duplicate completion windows on Chrome 120. Using `runtime.getContexts` let the worker focus an existing timer window without reading tab URLs.

## Packaging CI needed a second locale

[PR #2](https://github.com/sumoward/egg-timer-chrome/pull/2) reproduced a `UnicodeDecodeError` when the scripts read the UTF-8 manifest under CP932. Store scripts now specify UTF-8. CI checks both packaging and validation with `LC_ALL=C`, Python UTF-8 mode off, and locale coercion off.

The real Chrome recording verified a full cook and bath, but mock browser APIs remain necessary for deterministic denial tests. Neither the recording nor mocks establish native notification-center policy or spoken screen-reader output.
