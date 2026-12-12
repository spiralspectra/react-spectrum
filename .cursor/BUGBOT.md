# Review rules

- In `packages/react-aria` and `packages/react-aria-components`, any change to `aria-*` output must include a test in the matching `test/` folder. A missing test is a blocking bug.
- `aria-labelledby` and `aria-describedby` must reference an id that is rendered in the document. A dangling reference is a blocking bug.
- An `aria-label` or `aria-labelledby` passed by the app must win over a fallback name.
- Do not edit generated files. Do not run `yarn chromatic` or `yarn chromatic:forced-colors`.
