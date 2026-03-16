# Snapcheck Design System

A comprehensive design system for a premium property inspection and real estate operations platform. 47 interactive phone panels across 4 user roles.

---

## 📋 Overview

**Total Panels:** 47  
**Device:** iPhone 14 (390×844px)  
**Framework:** HTML/CSS with CSS Variables  
**Design Tokens:** Complete color, typography, spacing, and shadow system

---

## 🎨 Design Tokens

### Color Palette

#### Brand Colors
- **Primary Black:** `#000000` (`var(--brand-primary)`)
- **Accent Green:** `#B9FF66` (`var(--brand-accent)`) - Snapcheck signature color
- **Secondary Blue:** `#007AFF` (`var(--brand-secondary)`) - Apple-inspired
- **Success Green:** `#34C759` (`var(--brand-success)`)
- **Danger Red:** `#FF3B30` (`var(--brand-danger)`)

#### Neutrals (Gray Scale)
- `--gray-25: #FBFBFD` (Barely visible)
- `--gray-50: #F5F5F7` (Light backgrounds)
- `--gray-100: #E5E5EA` (Dividers, borders)
- `--gray-200: #D1D1D6`
- `--gray-300: #C7C7CC`
- `--gray-400: #AEAEB2` (Placeholder text)
- `--gray-500: #8E8E93` (Secondary text)
- `--gray-600: #636366` (Muted text)
- `--gray-700: #48484A`
- `--gray-800: #3A3A3C`
- `--gray-900: #1C1C1E` (Near black)

#### Semantic Colors
- `--bg-main: white` (Main background)
- `--bg-secondary: gray-50` (Secondary backgrounds)
- `--text-main: black` (Primary text)
- `--text-muted: gray-600` (Secondary text)
- `--border: gray-100` (Border color)

### Spacing Scale

All spacing uses 4px base unit:

```
--s-1:  4px
--s-2:  8px
--s-3:  12px
--s-4:  16px
--s-5:  20px
--s-6:  24px
--s-8:  32px
--s-10: 40px
--s-12: 48px
--s-16: 64px
```

### Border Radius

- `--r-sm: 8px` (Small elements)
- `--r-md: 12px` (Medium elements)
- `--r-lg: 16px` (Cards, inputs)
- `--r-xl: 24px` (Large cards)
- `--r-2xl: 32px` (Extra large)
- `--r-full: 9999px` (Circles, pills)

### Shadows

Premium, soft shadow system:

```
--shadow-sm:  0 2px 8px rgba(0, 0, 0, 0.04)
--shadow-md:  0 4px 16px rgba(0, 0, 0, 0.06)
--shadow-lg:  0 8px 32px rgba(0, 0, 0, 0.08)
--shadow-xl:  0 12px 48px rgba(0, 0, 0, 0.12)
```

### Typography

**Font Family:** Inter (400, 500, 600, 700, 800) + Space Mono (700)

#### Heading Styles
- **h1:** 34px, 800 weight, -0.02em letter-spacing
- **h2:** 28px, 700 weight, -0.01em letter-spacing
- **h3:** 22px, 700 weight
- **h4:** 18px, 600 weight
- **h5:** 13px, 800 weight, uppercase, 0.05em letter-spacing

#### Body Text
- **p:** 16px, `var(--text-muted)` color

### Transitions

- `--trans: all 0.3s cubic-bezier(0.4, 0, 0.2, 1)` (Standard easing)

---

## 🧩 Component Library

### Buttons

#### `.btn` - Base Button
- Width: 100% (full-width)
- Height: 58px
- Border-radius: `var(--r-full)` (pill-shaped)
- Font: 17px, 700 weight

**Variants:**

**`.btn-black`** - Primary action
- Background: black
- Color: white
- Shadow: var(--shadow-md)
- Active: scale(0.98), background #222

**`.btn-accent`** - Accent action
- Background: var(--brand-accent) (lime green)
- Color: black
- Shadow: 0 8px 20px rgba(185, 255, 102, 0.2)
- Active: scale(0.98), opacity 0.9

**`.btn-outline`** - Secondary action
- Background: transparent
- Border: 1.5px solid var(--gray-100)
- Color: black
- Active: background var(--gray-50)

---

### Cards

#### `.card` - Standard Card
```css
background: white
padding: var(--s-5)
border-radius: var(--r-xl)
border: 1px solid var(--gray-50)
box-shadow: var(--shadow-md)
transition: var(--trans)
```

#### `.task-card` - Task/Item Card
- Flex layout with image + content
- Padding: var(--s-4)
- Active state: scale(0.98), no shadow
- Used in: Task Dashboard, Unit Details

#### `.metric-card` - Metric Display Card
- Vertical flex layout
- Padding: var(--s-6)
- Active state: scale(0.96), no shadow
- Used in: Manager Dashboard, Owner Dashboard

#### `.notification-card` - Notification/Alert Card
- Horizontal flex with indicator + content
- Padding: var(--s-5)
- Gap: var(--s-4)
- Used in: Alert lists, task assignments

#### `.chat-item` - Chat Message Card
- Avatar + message preview + unread badge
- Padding: var(--s-4)
- Active state: scale(0.98)
- Used in: Chat List, Messages

---

### Forms & Inputs

#### Input Group
```html
<div class="input-group">
    <label class="input-label">Label Text</label>
    <input type="text" class="input-field" placeholder="...">
</div>
```

**`.input-field`**
- Height: 56px
- Background: var(--gray-50)
- Border-radius: var(--r-lg)
- Padding: 0 var(--s-5)
- Focus: white background, brand-secondary border, blue glow

**`.input-label`**
- Font-size: 12px
- Font-weight: 700
- Color: var(--gray-500)
- Margin-bottom: var(--s-2)
- Margin-left: var(--s-1)

#### Search Box
```html
<div class="search-box">
    <svg><!-- search icon --></svg>
    <span>Search...</span>
</div>
```

---

### Status & Badges

#### `.status-pill` - Status Badge
- Display: inline-flex
- Padding: 4px 10px
- Border-radius: var(--r-full)
- Font-size: 10px, 700 weight, uppercase

**Variants:**
- `.status-urgent` - Red background, danger text
- `.status-ready` - Green background, success text
- `.status-default` - Gray background, muted text

#### `.badge-premium` - Premium Badge
- Padding: 4px 10px
- Background: var(--gray-50)
- Color: var(--gray-600)
- Font: 11px, 700 weight

#### `.critical-indicator` - Critical Alert Dot
- Size: 12×12px
- Color: var(--brand-danger)
- Shadow: danger glow

---

### Toggles & Controls

#### `.ios-toggle` - iOS-style Toggle Switch
- Size: 51×31px
- Border-radius: var(--r-full)
- Base: var(--gray-100)
- Active: var(--brand-success)
- Knob animation on toggle

---

### Avatars

#### `.avatar-elite` - User Avatar
- Size: 56×56px
- Border-radius: 18px
- Background: var(--gray-50)
- Font: 18px, 700 weight
- Position: relative (for badges)

#### `.online-ring` - Online Status Indicator
- Size: 14×14px
- Position: absolute, bottom-right
- Color: var(--brand-success)
- Border: 3px white

#### `.unread-indicator` - Unread Count Badge
- Size: 22×22px
- Background: var(--brand-secondary)
- Color: white
- Font: 10px, 800 weight
- Border-radius: 50%

---

### Layouts

#### Flexbox Utilities
```css
.stack-v { display: flex; flex-direction: column; }
.stack-h { display: flex; flex-direction: row; }
.flex-1 { flex: 1; }
```

#### Gap Classes
```css
.gap-1 { gap: var(--s-1); }
.gap-2 { gap: var(--s-2); }
.gap-3 { gap: var(--s-3); }
.gap-4 { gap: var(--s-4); }
.gap-6 { gap: var(--s-6); }
```

#### Containers
- `.p-container` - Padding container (24px sides)
- `.p-canvas` - Full canvas (flex, scrollable)
- `.dashboard-scroll` - Dashboard scroll area
- `.settings-canvas` - Settings scroll area

---

### Special Components

#### FAB - Floating Action Button
```html
<a href="#" class="fab">+</a>
```
- Size: 64×64px
- Position: absolute, bottom-right
- Color: black background, white icon
- Shadow: var(--shadow-xl)

#### AR/Camera Components
- `.camera-viewport-elite` - Full-screen background image
- `.hud-canvas` - AR overlay canvas
- `.spatial-reticle` - Target reticle (260×260px)
- `.shutter-outer-elite` - Camera button outer ring (88×88px)
- `.shutter-inner-elite` - Camera button inner (68×68px)

#### Navigation Dots
```html
<div class="dot-navigation">
    <div class="dot active"></div>
    <div class="dot"></div>
</div>
```

---

## 📱 Panel Organization

### Section 1: Auth & Onboarding (9 panels)
- Onboarding 1-4 (carousel with dot navigation)
- Welcome screen
- Login / Signup / Forgot Password
- Role Selection

**Files:** `panel_1_0_*.html`, `panel_1_1_*.html`, `panel_1_2_*.html`, `panel_1_3_*.html`

### Section A: Inspector Workflow (7 panels)
- Task Dashboard (task list with FAB)
- Unit Detail
- AR Alignment (camera interface with reticle)
- AR Ghost View
- Discrepancy Flagging
- Inspection Summary
- Loading State

**Files:** `panel_A_*.html`

### Section B: Manager Hub (11 panels)
- Manager Dashboard (metrics grid + alerts)
- Review Center
- Ghost Comparison
- Discrepancy Management
- Escalation Hub
- Crew Assignment
- Escalation History
- Task Assignment
- Pending Approval
- Escalation Status
- Portfolio Sections

**Files:** `panel_B_*.html`

### Section C: Owner Dashboard (9 panels)
- Owner Dashboard
- Portfolio Health (multiple variants)
- ROI Financials
- Asset Lifecycle
- Maintenance Feed
- Property Insight
- Recovery ROI
- Performance Node

**Files:** `panel_C_*.html`

### Section E: System & Status (3 panels)
- Low Light Mode
- Syncing Status
- Connection Warning

**Files:** `panel_E_*.html`

### Utilities (8 panels)
- Sidebars (4 role-specific variants)
- Settings (toggles & options)
- Chat List
- Chat View
- Loading States

---

## 🔧 How to Use with Builder.io & Figma

### Step 1: Import Existing Panels
Each panel HTML file is self-contained and can be imported directly into Figma using Builder.io's plugin.

**File Structure:**
```
/reconstructions/snapcheck/
├── index.html              (Design system overview)
├── styles.css              (Global design tokens)
├── components.css          (Consolidated component styles)
├── panel_*.html            (Individual panels)
└── DESIGN_SYSTEM.md        (This file)
```

### Step 2: Create Figma Components
Use the Builder.io Figma plugin to:

1. **Create Base Components** from each panel type:
   - Button variants (black, accent, outline)
   - Card types (task, metric, notification, chat)
   - Input fields with label
   - Status badges
   - Avatars with online status

2. **Create Main Screens** using components:
   - Each HTML panel becomes a Figma frame
   - Replace inline styles with component swaps
   - Add constraints for responsive behavior

3. **Link to Code**:
   - Use Builder.io's plugin to sync designs ↔ code
   - Each component can update both Figma and HTML simultaneously

### Step 3: Publish to Design System
- Create a shared Figma library
- Export components as variants (light/dark, states, sizes)
- Document usage in Figma's annotation panel

### Step 4: Continuous Sync
- Changes in Figma → Auto-update code
- Code changes → Sync back to Figma
- Version control through Git

---

## 🎯 Key Design Principles

1. **Premium Mobile-First** - Apple-inspired UI with Uber-like boldness
2. **Consistent Spacing** - All margins/padding use 4px scale
3. **Soft Shadows** - Layered depth without harshness
4. **High Contrast Typography** - Large, bold headings for clarity
5. **Accessible States** - Clear active/hover/disabled states
6. **Animation Ready** - Smooth transitions using cubic-bezier
7. **Role-Based Customization** - Different UIs per user type

---

## 📐 Device Specifications

**iPhone 14 Frame:**
- Width: 390px
- Height: 844px
- Border-radius: 54px
- Device shadow: `0 0 0 12px #1c1c1e, 0 30px 60px rgba(0,0,0,0.5)`

**Safe Area:**
- Status bar: 48px (top)
- Padding: 24px (sides)
- Bottom margin: 40-48px (for buttons)

---

## 🚀 Quick Start

1. **View all panels:** Open `index.html` in browser
2. **Edit CSS:** Update `styles.css` for global changes
3. **Add components:** Use classes from `components.css`
4. **Import to Figma:** Use Builder.io Figma plugin
5. **Sync changes:** Use Builder.io's bidirectional sync

---

## 📚 File Reference

- `styles.css` - Global tokens and base styles
- `components.css` - Reusable component library
- `index.html` - Design system showcase
- `panel_*.html` - Individual screen files
- `DESIGN_SYSTEM.md` - This documentation

---

## 💡 Tips for Figma Integration

✅ **Do:**
- Create a "Snapcheck Design System" file as source of truth
- Use Figma components for all UI elements
- Keep padding/spacing consistent with CSS variables
- Export color styles to sync with Figma colors

❌ **Don't:**
- Hardcode colors instead of using tokens
- Create one-off components instead of variants
- Forget to update both Figma and code
- Mix different naming conventions

---

**Last Updated:** 2025  
**Version:** 1.0  
**Status:** Ready for Builder.io Integration
