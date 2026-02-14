# Pull request to idncod/snappycart (main repo)

**Nothing was ever committed to the main repo’s `master`.** You don’t have push access there; only the owner (idncod) does. All work was done on your fork.

---

## Open this link to create the PR (you must be signed in to GitHub)

**Link:**  
https://github.com/idncod/snappycart/compare/master...alam-cloud:snappycart:docs/styles-section?expand=1

1. Open the link (signed in as **alam-cloud**).
2. Click the green **“Create pull request”** button.
3. Use the title and description below.

---

## PR title

```
docs: add Styles section with snappycart/styles.css import for Next.js
```

## PR description (paste into the PR body)

```markdown
## Summary
Adds a **Styles** section to the README so Next.js (and other bundler) users know how to import the cart drawer CSS.

Closes #6 (documentation part; package exports already expose `snappycart/styles.css`).

## Changes
- **README.md**: New "Styles" section after Quick Start showing:
  - Import once in app entry: `import "snappycart/styles.css";`
  - Note that it works with Next.js (Turbopack and Webpack), Vite, and other bundlers.

## Checklist
- [x] README includes a short "Styles" section with the correct import
- [x] Conventional commit message
```

---

After you click **“Create pull request”**, the PR will be **from** your fork (**alam-cloud/snappycart**, branch `docs/styles-section`) **into** the main repo (**idncod/snappycart**, branch `master`). The owner will review and merge; nothing is committed to their `master` until they do.
