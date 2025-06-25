## Overview

The `force-ui` component library is designed **exclusively for internal use at Brainstorm Force**. All UI templates built using this library should align with our internal standards for quality, accessibility, consistency, and design fidelity.

Templates are developed and maintained using **Storybook** for isolated component rendering and documentation.

---

## 🧰 Development Guidelines

Follow these essential practices when creating or updating templates with `force-ui` components:

### 1. 📸 Pull Request Requirements

* **Add a Screenshot or screencast**
  Include a screenshot or screencast with voice of the rendered template in your Pull Request to help reviewers quickly understand the visual result.

![CleanShot 2025-06-25 at 12 52 25@2x](https://github.com/user-attachments/assets/1a9a1ca0-f1a7-44ee-8766-4c41a8efe2d0)


* **Link to Figma Mockup**
  Always provide a link to the related design in **Figma** to ensure visual alignment and design consistency.

![CleanShot 2025-06-25 at 12 54 51@2x](https://github.com/user-attachments/assets/445acb2d-56e9-453b-98a6-87662978fe69)


---

### 2. 📁 Structure and Naming

- **Use Relevant Title and Directory Path**  
  Organize templates using **clear and consistent grouping**, especially by feature or use-case.  
  This improves discoverability and helps organize different variants under the same group.

#### ✅ Good Example:
```

title: "Templates/Pricing/OttoKit Pricing"

```

![CleanShot 2025-06-25 at 12 56 33@2x](https://github.com/user-attachments/assets/afc9f8b9-0445-48a3-a23f-59b491a58573)


#### ❌ Bad Examples:
```

title: "Templates/Ottokit Pricing"

------

title: "Templates/Pricing"

```

---

### 3. ✅ Code Quality Standards

* **Fix Lint Issues**
  Ensure the code passes all lint checks (`eslint`, `prettier`, etc.) before pushing changes.

* **Fix Accessibility Issues**
  Run accessibility tests (e.g., via `axe-core`, Storybook a11y addon) and resolve any failures to meet a11y compliance.

* **Avoid `any` Type**
  Do not use the `any` TypeScript type. Instead:

  * Use a specific interface or type when known.
  * For unknown objects, use:

    ```ts
    Record<string, unknown>
    ```

#### How to check for accessibility issues?

* **CLI command:**
  - First run `npm run storybook`
  - Now run `npm run test`
  - You will get details on what issues need to be addressed.
* **Visual tools:**
  - Open the story.
  - Select the story from he sidebar.
  - Open the Accessibility tab -> Violations / Incomplete

![CleanShot 2025-06-25 at 13 32 16@2x](https://github.com/user-attachments/assets/f57c8075-9955-4841-85d5-5c9c5499eec4)


---

### 4. 🎨 Styling Conventions

* **Use the `cn` Utility for Classnames**
  When applying conditional class names, use the `cn()` function (usually a wrapper around `clsx` or `classnames`):

  ```ts
  cn('base-class', condition && 'conditional-class')
  ```

* **Follow Theme Color Class Names**
  Use predefined theme-based Tailwind class names (`text-primary`, `bg-accent`, etc.). Avoid introducing custom class names unless absolutely necessary.

---

## ✅ Checklist Before Finalizing

Use this checklist before submitting your PR:

* [ ] Screenshot added in PR
* [ ] Figma design linked
* [ ] Lint issues resolved
* [ ] Accessibility tested
* [ ] No `any` used
* [ ] Templates are responsive
* [ ] Conditional class names use `cn()`
* [ ] Follows theme color usage
* [ ] Clear and relevant file paths


---

## 📦 Notes

* All templates are expected to be responsive and tested across breakpoints.
* Contributions to `force-ui` itself (components, styles, utilities) should follow the **force-ui contribution guidelines** (refer to internal Confluence or GitHub doc if available).
* This document may evolve as standards mature. Keep an eye out for updates.