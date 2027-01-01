# Software Bill of Materials (SBOM)
## DIBH Training System v1.0.0

**Document type:** SBOM (소프트웨어 구성 명세서)  
**Standard reference:** MFDS 의료기기 사이버보안 허가·심사 가이드라인 안내서-0995-05  
**Prepared:** 2026-04-28  
**Product:** DIBH 훈련 시스템 (Software as a Medical Device, SaMD)

**Generation tool:** [`@cyclonedx/cyclonedx-npm`](https://github.com/CycloneDX/cyclonedx-node-npm) (CycloneDX 1.6, JSON) — run via `npm run sbom`, which reads `package-lock.json` and writes the full machine-readable component list (including transitive dependencies) to `docs/submission/sbom.cdx.json`. This human-readable document summarizes the direct/first-party dependencies from that machine-readable SBOM; regenerate `sbom.cdx.json` before each release with `npm run sbom`. The versions below are the ones locked in `package-lock.json`.

---

## 1. Product Overview

| Item | Details |
|---|---|
| Product name | DIBH Training System |
| Version | 1.0.0 |
| Type | SaMD — Browser-based offline web application |
| Runtime | Modern web browser (Chrome 120+, Edge 120+) |
| Platform | Windows 10/11 |
| No backend server | All processing is client-side only |

---

## 2. Runtime Dependencies

These libraries are bundled into the production build and shipped to end users.

| Package | Version | License | Purpose | Known CVEs |
|---|---|---|---|---|
| react | 18.3.1 | MIT | UI framework | None known |
| react-dom | 18.3.1 | MIT | DOM rendering | None known |
| react-router-dom | 7.12.0 | MIT | Client-side routing | None known |
| @tanstack/react-query | 5.90.16 | MIT | Data fetching / cache | None known |
| react-hook-form | 7.71.0 | MIT | Form state management | None known |
| zod | 3.25.76 | MIT | Schema validation | None known |
| sql.js | 1.14.1 | MIT | WebAssembly SQLite (offline DB) | None known |
| date-fns | 3.6.0 | MIT | Date formatting | None known |
| recharts | 2.15.4 | MIT | Waveform charts | None known |
| framer-motion | 12.25.0 | MIT | UI animations | None known |
| lucide-react | 0.475.0 | ISC | SVG icons | None known |
| sonner | 2.0.7 | MIT | Toast notifications | None known |
| tailwind-merge | 3.4.0 | MIT | CSS class merging | None known |
| tailwindcss-animate | 1.0.7 | MIT | CSS animations | None known |
| clsx | 2.1.1 | MIT | Conditional CSS classes | None known |
| class-variance-authority | 0.7.1 | Apache-2.0 | UI variant management | None known |
| next-themes | 0.4.6 | MIT | Theme management | None known |
| react-day-picker | 8.10.1 | MIT | Calendar picker | None known |
| embla-carousel-react | 8.6.0 | MIT | Carousel component | None known |
| input-otp | 1.4.2 | MIT | OTP input component | None known |
| react-resizable-panels | 2.1.9 | MIT | Resizable layout panels | None known |
| vaul | 1.1.2 | MIT | Drawer/sheet component | None known |
| cmdk | 1.1.1 | MIT | Command palette | None known |
| @hookform/resolvers | 4.1.3 | MIT | Zod adapter for react-hook-form | None known |
| @capacitor/core | 8.5.3 | MIT | Bridge between the web app and Android | None known |
| @capacitor/android | 8.5.3 | MIT | Android app runtime | None known |
| @capacitor/filesystem | 8.1.2 | MIT | Backup and export files on Android | None known |
| pretendard | 1.3.9 | OFL-1.1 | Korean UI typeface, bundled as a font file | None known |

### Radix UI Primitives (all MIT licensed)

| Package | Version |
|---|---|
| @radix-ui/react-accordion | 1.2.12 |
| @radix-ui/react-alert-dialog | 1.1.15 |
| @radix-ui/react-aspect-ratio | 1.1.8 |
| @radix-ui/react-avatar | 1.1.11 |
| @radix-ui/react-checkbox | 1.3.3 |
| @radix-ui/react-collapsible | 1.1.12 |
| @radix-ui/react-context-menu | 2.2.16 |
| @radix-ui/react-dialog | 1.1.15 |
| @radix-ui/react-dropdown-menu | 2.1.16 |
| @radix-ui/react-hover-card | 1.1.15 |
| @radix-ui/react-label | 2.1.8 |
| @radix-ui/react-menubar | 1.1.16 |
| @radix-ui/react-navigation-menu | 1.2.14 |
| @radix-ui/react-popover | 1.1.15 |
| @radix-ui/react-progress | 1.1.8 |
| @radix-ui/react-radio-group | 1.3.8 |
| @radix-ui/react-scroll-area | 1.2.10 |
| @radix-ui/react-select | 2.2.6 |
| @radix-ui/react-separator | 1.1.8 |
| @radix-ui/react-slider | 1.3.6 |
| @radix-ui/react-slot | 1.2.4 |
| @radix-ui/react-switch | 1.2.6 |
| @radix-ui/react-tabs | 1.1.13 |
| @radix-ui/react-toggle | 1.1.10 |
| @radix-ui/react-toggle-group | 1.1.11 |
| @radix-ui/react-tooltip | 1.2.8 |

---

## 3. Build-time / Development Dependencies

These are used only during development and are not shipped to end users.

| Package | Version | License | Purpose |
|---|---|---|---|
| vite | 6.4.1 | MIT | Build tool & dev server |
| @vitejs/plugin-react | 4.7.0 | MIT | React JSX transform for Vite |
| vitest | 3.2.4 | MIT | Unit test framework |
| tailwindcss | 3.4.19 | MIT | CSS utility framework (build-time) |
| postcss | 8.5.6 | MIT | CSS post-processor |
| autoprefixer | 10.4.23 | MIT | CSS vendor prefix automation |
| eslint | 9.39.2 | MIT | Static code analysis |
| eslint-plugin-react | 7.37.5 | MIT | React-specific lint rules |
| eslint-plugin-react-hooks | 5.2.0 | MIT | React hooks lint rules |
| eslint-plugin-react-refresh | 0.4.26 | MIT | HMR lint rules |
| @eslint/js | 9.39.2 | MIT | ESLint JS config |
| globals | 15.15.0 | MIT | Global variable definitions for ESLint |
| @types/react | 18.3.27 | MIT | TypeScript types for React |
| @types/react-dom | 18.3.7 | MIT | TypeScript types for ReactDOM |
| @types/node | 22.19.5 | MIT | TypeScript types for Node.js |
| @flydotio/dockerfile | 0.7.10 | MIT | Dockerfile generator |
| @capacitor/cli | 8.5.3 | MIT | Android build tooling (`cap sync`) |
| @capacitor/assets | 3.0.5 | MIT | App icon and splash screen generation |
| typescript | 6.0.3 | Apache-2.0 | Reads `capacitor.config.ts` for the Android build |
| @cyclonedx/cyclonedx-npm | 6.0.0 | Apache-2.0 | SBOM generation (this document's machine-readable counterpart, `sbom.cdx.json`) |

---

## 4. External Runtime Resources

None. The application loads nothing from external servers at runtime.

| Font | How it is provided |
|---|---|
| Pretendard | Bundled from the npm package `pretendard` (Section 2) |
| Space Grotesk | Used only if it is already installed on the device (`local()` in `src/index.css`); otherwise the next font in the list is used |

---

## 5. Browser-Native APIs Used (No Library)

| API | Purpose | Security relevance |
|---|---|---|
| Web Crypto API (`crypto.subtle`) | AES-256-GCM encryption, PBKDF2 key derivation, SHA-256 hashing | Core security primitive — DC-01, DC-03, IA-04, SI-04 |
| IndexedDB | SQLite WASM persistence (via sql.js) | Offline file BLOB storage |
| localStorage | Patient records, audit log, install key, user accounts | Primary data store |
| sessionStorage | Active session token | Session management (IA-01, UC) |

---

## 6. CVE Monitoring

**Last checked:** 2026-04-28  
**Source:** npm audit, GitHub advisory database

```
npm audit --production
```

No high or critical vulnerabilities found in **runtime** (shipped) dependencies as of the date above. sql.js (WebAssembly SQLite) and react/react-dom are the highest-risk runtime packages due to their size and complexity. Monitor:

> **Note:** `npm audit` flags a transitive high-severity advisory in `libxmljs2` (pulled in by `@cyclonedx/cyclonedx-npm` → `@cyclonedx/cyclonedx-library`). This is a build-time-only dependency used solely to run `npm run sbom` on a developer machine — it is never bundled or shipped to end users, so it does not affect the deployed medical device software. Tracked for an upstream fix.

- https://github.com/sql-js/sql.js/security/advisories
- https://github.com/facebook/react/security/advisories
- https://github.com/TanStack/query/security/advisories

**Update policy:** Review SBOM and run `npm audit` before each new release. Apply security patches within 30 days of disclosure for high/critical CVEs.

---

## 7. License Summary

Direct dependencies, runtime and build-time.

| License | Count | Packages |
|---|---|---|
| MIT | 69 | All Radix UI and Capacitor packages, React, sql.js, date-fns, recharts, Vite, etc. |
| Apache-2.0 | 3 | class-variance-authority, @cyclonedx/cyclonedx-npm, typescript |
| ISC | 1 | lucide-react |
| OFL-1.1 | 1 | pretendard |

All licenses are permissive and compatible with commercial medical software distribution.
