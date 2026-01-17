# Docs Support Case Simulator

This repository simulates real-world technical support scenarios commonly encountered when working with MDX-based developer documentation platforms.

The goal of this project is to demonstrate how a support engineer investigates issues, identifies root causes, and communicates clear, actionable resolutions to customers.

---

## What This Project Demonstrates

- Debugging MDX documentation issues
- Inspecting GitHub repositories and configuration files
- Identifying root causes across content, components, and navigation
- Writing clear, professional, customer-facing support responses
- Working independently with minimal escalation

---

## Included Support Scenarios

### 1. Documentation Page Fails to Render
A documentation page fails due to invalid frontmatter syntax in an MDX file.

### 2. Sidebar Navigation Link Returns 404
A navigation configuration references a documentation path that does not exist in the repository.

### 3. Custom MDX Component Does Not Render Correctly
A custom MDX component is used without a required prop, causing rendering issues.

Each scenario includes a documented investigation process and a customer-ready response in `support-cases.md`.

---

## Repository Structure

docs-support-case-simulator/
├─ components/
│ └─ Callout.mdx
├─ docs/
│ ├─ getting-started.mdx
│ ├─ broken-page.mdx
│ └─ api-reference.mdx
├─ mintlify.config.ts
├─ support-cases.md
└─ README.md



---

## Audience

This project is intended for:
- Technical Support Engineers
- Developer Support Specialists
- Solutions Engineers
- Teams supporting developer documentation platforms

---

## Notes

The repository intentionally contains broken configurations and content in order to simulate real-world support cases.
