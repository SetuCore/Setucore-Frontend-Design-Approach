# Setucore-Frontend-Design-Approach

# Central Panel — Design Specifications V1.0

Status: Visual direction approved. Editable Figma designs and detailed screens remain pending.

## 1. Design principles

| Property | Decision |
|---|---|
| Design style | Soft Slate Enterprise UI |
| Theme | Semi-dark, muted slate |
| Accent | Muted indigo |
| Typography | Inter |
| Icons | Lucide |
| Layout | Sidebar + Header + Workspace |
| Components | Rounded, minimal, structured |
| Animations | GSAP |
| Responsive | Desktop, tablet, mobile |
| Language | English |

## 2. Design tokens

```css
:root {
  --color-sidebar: #303640;
  --color-background: #D8DDE4;
  --color-surface: #EDF0F4;
  --color-border: #CBD1DA;
  --color-primary: #6864B8;
  --color-primary-hover: #5652A4;
  --color-primary-soft: #DCDCED;
  --color-secondary: #A9A4CC;
  --color-text-primary: #252B36;
  --color-text-secondary: #667181;
  --color-success: #32856F;
  --color-warning: #C38B39;
  --color-danger: #BF5B65;
  --font-family: "Inter", sans-serif;
  --font-xs: 12px;
  --font-sm: 13px;
  --font-base: 14px;
  --font-md: 16px;
  --font-lg: 18px;
  --font-xl: 24px;
  --font-2xl: 32px;
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 24px;
  --space-6: 32px;
  --radius-sm: 6px;
  --radius-md: 10px;
  --radius-lg: 14px;
  --radius-xl: 16px;
  --sidebar-width: 240px;
  --sidebar-collapsed-width: 76px;
  --header-height: 72px;
  --drawer-width: 320px;
  --content-padding: 24px;
  --duration-fast: 150ms;
  --duration-normal: 250ms;
  --duration-slow: 400ms;
  --shadow-sm: 0 2px 6px #252B360A;
  --shadow-md: 0 4px 16px #252B3610;
  --shadow-lg: 0 8px 32px #252B361A;
}
```

## 3. Navigation

- Workspace: Overview, Institutions, Subscriptions, Modules.
- Administration: Platform Users, Roles & Permissions, Analytics, Support, Activity Logs.
- Preferences: Settings.
- Account: Platform Admin / Super Administrator, profile, preferences, logout.

## 4. Page inventory

| Module | Screens | Count |
|---|---|---:|
| Overview | Dashboard | 1 |
| Institutions | Directory, onboarding, details, edit, configuration | 5 |
| Subscriptions | Overview, plans, plan editor, transactions | 4 |
| Modules | Catalogue, details, allocation | 3 |
| Platform Users | Directory, create user, user details | 3 |
| Roles & Permissions | Directory, editor, permission matrix | 3 |
| Analytics | Platform, institution, revenue | 3 |
| Support | Ticket directory, ticket details | 2 |
| Activity Logs | Activity and audit records | 1 |
| Settings | General, security, appearance, notifications | 4 |
| Account | Administrator profile | 1 |
| Total | | 30 |

## 5. Shared UI kit

Primary, secondary, destructive and disabled buttons; text fields and selects; status indicators (active, pending, suspended, inactive); KPI cards; progress indicators; data tables; modals, drawers, dropdowns, tooltips, breadcrumbs, pagination, tabs, accordions, skeleton loaders, toast notifications, confirmation dialogs, error and empty states.

## 6. Development rules

- JavaScript only, React functional components, GSAP for coordinated animation.
- Centralized CSS variables and component-level styles.
- Separate mock data and mock services from UI; replace services with real APIs later.
- Working frontend interactions, minimal dependencies, no hardcoded business rules in components.
- Keyboard accessibility and reduced-motion support.
- Simulated frontend authentication and permissions are not production security.
- No backend or database integration in this phase.

## 7. Five milestones

1. UI/UX design: visual direction approved; detailed Figma screens pending.
2. Frontend foundation: project initialization, folder architecture, global styling, routing, reusable components, responsive sidebar/header, GSAP transitions.
3. Institution and subscription management.
4. Platform administration and operations.
5. Mock integration, functional testing, accessibility and polish.

## 8. Limitations and decisions

The palette, navigation and initial 30-screen inventory were proposed during this conversation and the visual direction was approved. Actual editable Figma file and all detailed screens are not yet created. Contrast and responsiveness need implementation-stage validation. This document preserves the preceding design specification in Markdown; no stored SetuCore information was retrieved.
