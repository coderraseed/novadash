# NovaDash — Vue 3 + Tailwind CSS 4 SaaS Dashboard UI Kit

> 40 production-ready components. Copy. Paste. Ship faster.

[![Gumroad](https://img.shields.io/badge/Buy%20on-Gumroad-ff90e8?style=flat-square)](https://mdrasel2.gumroad.com/l/novadash)
[![Vue 3](https://img.shields.io/badge/Vue-3.x-42b883?style=flat-square&logo=vue.js)](https://vuejs.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4.x-38bdf8?style=flat-square&logo=tailwindcss)](https://tailwindcss.com)
[![Vite](https://img.shields.io/badge/Vite-5.x-646cff?style=flat-square&logo=vite)](https://vitejs.dev)

---

## ✨ What is NovaDash?

NovaDash is a premium Vue 3 SaaS dashboard UI kit with **40 fully reusable components**. Built with the latest tech stack — Vue 3 Composition API, Tailwind CSS 4, Vite 5, Pinia, and Vue Router 4.

Stop rebuilding the same dashboard components over and over. Copy, paste, and ship your SaaS faster.

---

## 📦 What's Included

### Layout (6)
- `AppShell` — Root layout wrapper
- `Sidebar` — Collapsible sidebar with slots
- `SidebarItem` — Nav item with icon, label, badge
- `TopNavbar` — Search, notifications, profile
- `ContentArea` — Scrollable main content zone
- `PageHeader` — Title + description + actions slot

### Navigation (4)
- `Tabs` — Line & pills variants with badge support
- `Breadcrumb` — Hierarchical navigation
- `Pagination` — Smart ellipsis, prev/next
- `DropdownMenu` — Click-triggered with dividers

### Data Display (6)
- `DataTable` — Sortable + paginated table
- `StatCard` — KPI card with trend indicator
- `Badge` — 6 variants + dot indicator
- `Avatar` — Image or initials, 5 sizes, status dot
- `ProgressBar` — 4 colors, 3 sizes
- `ListItem` — Leading/trailing slots

### Forms (8)
- `InputField` — Leading/trailing slots, error/hint
- `PasswordInput` — Show/hide + strength meter
- `SelectDropdown` — Custom styled native select
- `Checkbox` — Custom styled with description
- `RadioGroup` — Vertical/horizontal layout
- `ToggleSwitch` — 3 sizes, ARIA switch role
- `Textarea` — Resize-y with maxlength counter
- `FormValidationMessage` — error/success/warning

### Buttons & Actions (5)
- `Button` — primary / secondary / ghost / danger × sm/md/lg
- `IconButton` — Square icon-only, 3 variants
- `ButtonGroup` — Segmented control
- `LoadingButton` — Spinner state, all variants
- `ConfirmButton` — Two-click confirmation

### Feedback & Overlays (6)
- `Modal` — Teleport, backdrop blur, sm/md/lg/xl
- `Toast` — Auto-dismiss, pause on hover
- `Alert` — Inline, 4 types, dismissible
- `Tooltip` — 4 positions, hover/focus
- `LoadingSpinner` — 5 sizes, 3 colors
- `EmptyState` — Icon + title + description + CTA

### Cards & Layout UI (5)
- `Card` — padding/hover/bordered props
- `GridLayout` — Responsive grid wrapper
- `StatCardGroup` — Grid of stat cards
- `FeatureCard` — Featured variant with badge
- `ProfileCard` — Cover gradient, avatar, stats

---

## 🚀 Quick Start

```bash
# 1. Download from Gumroad
# https://mdrasel2.gumroad.com/l/novadash

# 2. Unzip and install
unzip novadash-v1.0.0.zip
cd novadash
npm install

# 3. Start dev server
npm run dev
```

Open `http://localhost:5173` to see the full demo dashboard.

---

## 🛠 Tech Stack

| Tool | Version |
|------|---------|
| Vue | 3.4+ |
| Vite | 5.x |
| Tailwind CSS | 4.x |
| Pinia | 2.x |
| Vue Router | 4.x |

---

## 📋 Usage Example

```vue
<script setup>
import { Button, InputField, Modal, Toast } from './components'
</script>

<template>
  <Button variant="primary" size="md" @click="open = true">
    Open Modal
  </Button>

  <Modal v-model="open" title="Create Project" size="md">
    <InputField label="Project Name" placeholder="My SaaS App" />
    <template #footer>
      <Button variant="primary">Save</Button>
    </template>
  </Modal>
</template>
```

---

## 📁 Folder Structure

```
src/
  components/
    layout/        # AppShell, Sidebar, TopNavbar...
    navigation/    # Tabs, Breadcrumb, Pagination...
    data-display/  # DataTable, StatCard, Badge...
    forms/         # InputField, PasswordInput...
    buttons/       # Button, IconButton, LoadingButton...
    feedback/      # Modal, Toast, Alert, Tooltip...
    cards/         # Card, ProfileCard, FeatureCard...
    index.js       # Barrel exports
  views/
    DashboardView.vue   # Full demo dashboard
    ComponentsView.vue  # Component showcase
  stores/
    app.js         # Pinia store
  router/
    index.js       # Vue Router setup
```

---

## 💰 Purchase

**NovaDash v1.0.0** is available for **$19** (one-time, unlimited projects).

👉 **[Buy on Gumroad](https://mdrasel2.gumroad.com/l/novadash)**

---

## 📄 License

Personal and commercial use allowed. Do not resell or redistribute the source files.

---

## 🙋 Support

Having issues? Contact me via Gumroad and I'll help you out promptly.
