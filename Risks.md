# Risks and Mitigations

## Current High-Priority Risks

### 1. Parsing Transcript and Acceptance Letter is Broken
**Description:**
The transcript and acceptance letter parsing functionality is currently non-functional. This is a critical issue because it directly affects timeline feature.

**Impact:**
High – Users can't upload transcript/acceptance letter to setup their timeline easily

**Mitigation:**
- Prioritized as a main focus for **Sprint 2**.

**Related GitHub Tasks:**
- [#46](../../issues/47)
- [#47](../../issues/47)

---

### 2. Course Data scraping is fragmented
**Description:**  
Course data was previously collected through multiple independent Python scraping scripts (one per degree). This led to maintenance issues and inconsistent updates.

**Impact:**
Medium – Hard to maintain

**Mitigation:**
- Consolidated the multiple scraping scripts into **a single unified script** capable of handling all degrees.
- Improvements made progressively during **Sprints 2, 3, and 4**.

**Related GitHub Tasks:**
- [#51](../../issues/51)
- [#152](../../issues/152)
- [#153](../../issues/153)

---

### 3. High Code Complexity in Frontend (Timeline Page)
**Description:**
The timeline page had a very high level of code complexity, with over 2000 lines in a single file. This made the component difficult to maintain, extend, and debug.

**Impact:**  
High – Increases the risk of introducing bugs and slows down feature development.

**Mitigation:**
- The timeline component was refactored into smaller, reusable subcomponents.
- Improved code readability and maintainability through modularization and better state management.
- Code review process strengthened to prevent future buildup of complexity.

**Related GitHub Pull Request:**  
- [#105](../../pull/105)
