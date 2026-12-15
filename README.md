# GeoInTime Employer Portal: Frontend Case Study

![Angular](https://img.shields.io/badge/Angular-14-DD0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-4.7-3178C6?logo=typescript&logoColor=white)
![RxJS](https://img.shields.io/badge/RxJS-7-B7178C?logo=reactivex&logoColor=white)
![Angular Material](https://img.shields.io/badge/Angular%20Material-14-3F51B5?logo=angular&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)
![SCSS](https://img.shields.io/badge/SCSS-Design%20System-CC6699?logo=sass&logoColor=white)
![i18n](https://img.shields.io/badge/i18n-EN%20%2F%20AR%20(RTL)-0A7E8C)

> **Role:** Frontend Engineer at **Acuanix**
> **Period:** November 2025 to present
> **Product:** GeoInTime, a workforce management SaaS (employer web portal)

> ℹ️ The GeoInTime source code is proprietary and private. This repository describes my work there. It contains no company code: every snippet below was written for this page to illustrate a pattern.

---

## 📌 About the product

GeoInTime is a workforce management platform for companies with field and office staff. In the **Employer Portal**, employers, HR, accountants, heads of office and site supervisors manage:

- **Attendance and time:** clock-in/out, timesheets, lateness, absence, overtime, remote work, day-off policies
- **Scheduling:** fixed shifts (work plans), flexible work patterns, schedule calendar
- **Tasks and field operations:** task board, list and map views, a task wizard, checkpoints, evidence
- **Live tracking:** a real-time operational map of sites and employees, geofences, route history
- **Payroll:** payroll periods, allowances, deductions, payslips, salary adjustments, tax and social insurance (GOSI), encrypted payroll data
- **HR:** employees, teams, branches, offboarding and clearance, documents
- **Reports:** a Report Center with more than 15 operational, payroll and HR reports
- **Billing:** subscription plans and purchase proposals

The app is fully bilingual (**English / Arabic with RTL**) and has **light and dark themes**.

---

## 📊 Impact in numbers

| Metric | Value |
|---|---|
| Commits authored | **1,600+** |
| New features (`[add]`) | **430+** |
| Bug tickets resolved (`[bug]`) | **480+** |
| Fixes and enhancements (`[fix]`) | **460+** |
| Lines changed | **~415k added / ~195k removed** |
| Reports built | **15+** |
| Pages redesigned to the new design system | **30+** |

```
Commits per month (2025-11 → 2026-12)
2025-11 ▏ 20
2025-12 ▎ 32
2026-01 █ 114
2026-02 █ 96
2026-03 ▌ 57
2026-04 ▊ 83
2026-05 █ 96
2026-06 █▎ 125
2026-07 █ 103
2026-08 █ 107
2026-09 █ 94
2026-10 ██ 201
2026-11 ████ 395
2026-12 █ 103 (month in progress)
```

---

## 🚀 Key contributions

### 1. Design system and Release 0 redesign
I built a large part of the design system behind the product's Release 0 redesign, then moved the existing screens onto it **without changing behaviour** (same APIs, validators and permissions).

- A set of reusable **`ds-*` components**: data table, filter bar, active-filter chips, drawers, KPI cards, alerts and banners, empty states, icons, buttons
- **Design tokens** in SCSS (colour, spacing, radius, shadow, typography) exposed as CSS variables, so the **dark theme** is just a swap of token pairs
- **RTL first**: logical CSS properties throughout, so Arabic layouts need no extra rules
- **Responsive** at mobile, tablet and laptop sizes through shared breakpoint mixins
- **Skeleton loading** shaped like the content it replaces, instead of a full-screen loader
- A **shared form-field kit** (input, select, date, textarea) with central validation messages and cached lookup sources for dropdowns
- Shared **expand/collapse animations** and global toast and dialog services
- Redesigned pages include Home dashboards (Operations and HR KPI tiles), Teams, Branches, Offboarding, Timesheets, Daily time tracking, Fixed shifts, Work patterns, the Tasks board, Overtime and time-update requests, Payroll periods and rules, Manual deductions, Billing, Help Center (FAQs and support tickets) and the Approval inbox

### 2. Live operational map (real time)
- A live map of sites and employees with a KPI summary, Sites / Employees / Field tabs, and paged "Load more" lists
- **Real-time updates over STOMP/WebSocket**, plus a polling fallback
- Employee cards that show today's attendance, the tasks in progress and a **Route History** dialog (location stays, clock-in/out and the site geofence circle)
- The same map embedded in the Operations dashboard as a reusable component

### 3. Payroll, tax and social insurance
- **Payroll cycles** end to end: create, recalculate, a status stepper, an employee payroll preview, PDF export and a paged register
- Allowances, deduction rules (lateness, absence, unfinished work), manual deductions, bonuses and salary adjustments
- **Tax and social insurance** configuration, including insurance rules by nationality, GOSI sheet categories and an optional tax/insurance setting per employee
- **End-to-end encryption of payroll data** on the client
- **Payslips** and a **GOSI report** with the official calculated columns

### 4. Report Center and the report kit
I designed a **shared report kit** (API layer, base facade, page shell, filters, table, chart, Excel export, expandable rows) and built more than 15 reports on it:

- Attendance: Daily attendance, Monthly, Lateness and early leave, Overtime, Remote work usage
- Operations: Ops daily summary, Site performance, Geofence zone exits
- Tasks: Task completion and on-time rate, Overdue and aging, Evidence compliance
- Payroll: Payroll register, Payroll variance, Deductions summary, Labour and OT cost by site, GOSI
- HR: Offboarding and clearance, Document expiry, Requests register

### 5. Tasks and field operations
- The task module from scratch: a multi-step **task wizard drawer** (create, edit, duplicate), customer-address tasks, subtasks and checkpoints
- **Board, List and Map views** with KPI tiles, filters and an at-risk tracker
- A supervisor dashboard with late arrivals, KPIs, reassigning tasks and a site chat channel

### 6. HR, roles and workflows
- An **offboarding** module: initiation, clearance checklist, settlement, documents, approval workflow
- New roles (**Accountant**, **HR Admin**, **Site Supervisor**) with route-level permissions
- An **Approval inbox** that merges several request types into one view
- Lazy-loaded dropdowns, scroll to the first invalid field on save, and plan-based feature flags

### 7. Quality and engineering workflow
- Resolved **480+ bug tickets** with one focused commit per ticket
- Scoped **Karma/Jasmine** test suites per feature, with unit-tested mappers
- Wrote AI-assisted engineering workflows (Claude Code skills and agents) for redesigns, diff guards that catch functional drift, and automated UI audits across light/dark × EN/AR × 3 viewports

---

## 🏗️ Architecture highlights

- **Lazy-loaded feature modules** with route guards for roles, dirty forms and subscription plans
- A **feature `core/` pattern** for new screens: constants → model → mapper (pure, unit-tested) → service (HTTP only) → facade (state and actions) → OnPush components
- **Facade state with RxJS** (`BehaviorSubject` + selectors + `switchMap` loads), with no NgRx boilerplate
- A **central HTTP error handling** strategy, with backend messages taking priority over generic text
- **Session-cached lookup sources** for dropdown data, invalidated after any create, edit or delete

An illustrative facade (written for this page, not taken from the product):

```ts
@Injectable()
export class ItemsFacade {
  private readonly state$ = new BehaviorSubject<ItemsState>(initialState);
  private readonly load$ = new Subject<ItemsFilter>();

  readonly items$   = this.select(s => s.items);
  readonly loading$ = this.select(s => s.loading);

  constructor(private api: ItemsService) {
    this.load$.pipe(
      tap(() => this.patch({ loading: true })),
      switchMap(filter => this.api.list(filter).pipe(
        map(toItemsPage),
        catchError(() => of(emptyPage)),
      )),
    ).subscribe(page => this.patch({ items: page.items, total: page.total, loading: false }));
  }

  load(filter: ItemsFilter) { this.load$.next(filter); }

  private select<T>(fn: (s: ItemsState) => T) {
    return this.state$.pipe(map(fn), distinctUntilChanged());
  }
  private patch(p: Partial<ItemsState>) {
    this.state$.next({ ...this.state$.value, ...p });
  }
}
```

---

## 🧰 Tech stack

**Angular 14** · **TypeScript** · **RxJS 7** · **Angular Material** · **Bootstrap 5** · **SCSS design tokens** · **ngx-translate (EN/AR, RTL)** · **STOMP / WebSocket** · **Maps and geofencing** · **Karma / Jasmine** · **Git / Jira** · **Figma**

See [CONTRIBUTIONS.md](CONTRIBUTIONS.md) for a month-by-month timeline.
