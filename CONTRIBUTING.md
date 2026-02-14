# Contributing

Thank you for your interest in contributing. This document clarifies **two different ways** you can contribute.

---

## 1. Contribute to the SnappyCart **library** (idncod/snappycart)

This repository is a **demo application** that *uses* the [SnappyCart](https://github.com/idncod/snappycart) library. The **library** itself lives here:

**https://github.com/idncod/snappycart**

To contribute to the **library** (fixes, new cart features, docs, packaging):

### Step 1: Fork and clone the library

```bash
# Fork https://github.com/idncod/snappycart on GitHub, then:
git clone https://github.com/YOUR_USERNAME/snappycart.git
cd snappycart
```

### Step 2: Add upstream and create a branch

```bash
git remote add upstream https://github.com/idncod/snappycart.git
git fetch upstream
git checkout -b fix/your-feature upstream/master
```

### Step 3: Make your changes

- Work in the **library** repo’s `src/` (and docs if needed).
- The library is a **Vite + React** project; run `npm run dev` and `npm run build` there.
- Follow the library’s [Contributing section](https://github.com/idncod/snappycart#contributing) and [Good First Issues](https://github.com/idncod/snappycart/labels/good%20first%20issue).

**Example first contribution:** [Issue #6 – Expose `styles.css` for Next.js](https://github.com/idncod/snappycart/issues/6) (package exports so Next.js can import `snappycart/styles.css`).

### Step 4: Push and open a Pull Request

```bash
git add .
git commit -m "Description of your change"
git push origin fix/your-feature
```

Then on GitHub: open a **Pull Request** from `YOUR_USERNAME/snappycart` → `idncod/snappycart` (base: `master`).

---

## 2. Contribute to this **demo app** (SnappyCart Demo)

To improve *this* Next.js demo (UI, checkout, security, UK localization, etc.):

1. **Fork this repository** (the demo app repo you’re viewing).
2. Create a branch: `git checkout -b feature/your-improvement`.
3. Make your changes in this codebase (e.g. `app/`, `components/`, `utils/`).
4. Commit and push: `git push origin feature/your-improvement`.
5. Open a **Pull Request** against this repo’s `main` branch.

---

## Summary

| Goal                         | Repository to use        | What you change      |
|-----------------------------|--------------------------|----------------------|
| Improve the **cart library** | [idncod/snappycart](https://github.com/idncod/snappycart) | Library `src/`, docs, package.json |
| Improve **this demo app**   | This repo (demo)         | `app/`, components, utils |

If you want to contribute to the **library**, use the library repo and open a PR there. If you want to improve **this demo**, use this repo and open a PR here.
