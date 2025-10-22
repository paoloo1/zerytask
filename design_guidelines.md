# ZeryTask Design Guidelines

## Design Approach
**Reference-Based**: Drawing inspiration from modern fintech platforms (Coinbase, Robinhood) and productivity apps (Linear, Notion) with a dark-first revenue-tracking aesthetic.

**Core Principles**:
- Trust through clarity: Financial data must be instantly readable
- Gamification through visual feedback: Celebrate earnings and progress
- Efficient task flow: Minimize friction between viewing and completing tasks
- Premium dark aesthetic: Professional yet engaging

## Color Palette

**Dark Mode (Primary)**:
- Background Base: 220 15% 8%
- Surface: 220 15% 12%
- Surface Elevated: 220 15% 16%
- Primary Brand: 160 85% 45% (teal/green - earnings association)
- Accent Success: 145 70% 50% (reward confirmations)
- Text Primary: 220 10% 95%
- Text Secondary: 220 10% 65%
- Border Subtle: 220 15% 20%
- Warning (withdrawals): 35 90% 55%

**Semantic Colors**:
- Earnings Positive: 145 70% 50%
- Pending Status: 45 95% 60%
- Completed: 160 85% 45%

## Typography

**Font System**:
- Primary: Inter (Google Fonts) - body text, UI elements
- Display: Space Grotesk (Google Fonts) - headings, monetary values

**Scale**:
- Hero Display: text-6xl font-bold (balance displays)
- Page Headings: text-3xl font-semibold
- Section Titles: text-xl font-semibold
- Body: text-base font-medium
- Captions: text-sm text-secondary
- Micro (task rewards): text-xs font-semibold

## Layout System

**Spacing Units**: Consistent use of 4, 6, 8, 12, 16 (p-4, gap-6, m-8, py-12, space-y-16)

**Container Strategy**:
- Dashboard: max-w-7xl mx-auto
- Task Cards: Grid with gap-6
- Forms: max-w-md centered
- Admin Panel: Full-width with sidebar

**Responsive Breakpoints**:
- Mobile: Single column, stacked navigation
- Tablet (md:): Two-column task grids
- Desktop (lg:): Three-column layouts, persistent sidebar

## Component Library

**Navigation**:
- Top navbar: Sticky with glass-morphism effect (backdrop-blur-xl bg-surface/80)
- Logo: "ZeryTask" with gradient text effect
- Language switcher: Flag icons + dropdown
- User menu: Avatar with balance preview

**Dashboard Cards**:
- Balance Card: Large, prominent with animated counter, gradient border
- Quick Stats: Grid of metric cards (total earned, tasks completed, pending)
- Ad Placement: Clearly labeled "Sponsored" with subtle border
- Gradient overlays on card edges for depth

**Task Cards**:
- Compact card design with hover lift effect
- Left accent bar indicating task type (color-coded)
- Reward badge: Prominent price display with green highlight
- Status indicators: Icon + text (available, in-progress, completed)
- Action button: Gradient background (teal to cyan)

**Buttons**:
- Primary: Gradient background (160 85% 45% to 180 80% 50%), rounded-lg, font-semibold
- Secondary: Border with subtle glow, transparent bg
- Danger: Solid red for critical actions
- States: Hover scale(1.02), active state with inner shadow

**Forms**:
- Dark input fields: bg-surface border-subtle focus:border-primary
- Floating labels for modern feel
- Validation: Inline messages with icons
- Submit buttons: Full-width gradient on auth pages

**Data Display**:
- Transaction list: Timeline-style with icons
- Earnings counter: Animated incremental display
- Progress bars: Gradient fills showing withdrawal progress
- Empty states: Illustrations with encouraging copy

**Admin Panel**:
- Sidebar navigation: Fixed left, icons + labels
- Data tables: Striped rows, sortable headers
- Action buttons: Icon buttons with tooltips
- Form modals: Centered overlays with backdrop blur

**Withdrawal Page**:
- Threshold indicator: Visual progress bar to 8$
- Method cards: Grid of payment options with icons
- Amount input: Large, centered with real-time conversion
- Confirmation modal: Two-step verification UI

**Referral Section**:
- Shareable link: Copy button with success animation
- Referral stats: Cards showing invites and earnings
- Leaderboard: Optional gamification element

## Images

**Hero Section** (Landing/Home):
- Large hero image showing diverse people earning money online
- Overlay: Dark gradient (top-to-bottom) for text readability
- Position: Full-width, 70vh on desktop, 50vh mobile
- Style: Authentic photography (not stock-looking), modern workspace aesthetic

**Dashboard**:
- No hero image - utility first
- Small illustrative icons for empty states
- Sponsor ad images within designated ad cards

**Task Cards**:
- Small thumbnail icons representing task types (32x32px)
- Use Heroicons for task category indicators

**Trust Indicators**:
- Payment method logos (PayPal, crypto, etc.) in withdrawal section
- No unnecessary decorative images - focus on data clarity

## Animations

**Micro-interactions Only**:
- Balance counter: Count-up animation on page load
- Task completion: Confetti burst + sound effect (optional)
- Button hover: Subtle scale transform (1.02)
- Card hover: Elevation shadow increase
- Loading states: Skeleton screens, not spinners
- Page transitions: Fade between routes (200ms)

**Prohibited**: Auto-playing carousels, parallax effects, excessive scroll animations

## Special Features

**Gamification Elements**:
- Streak counter: Days active with fire icon
- Achievement badges: Unlock at milestones
- Level system: Visual indicator in navbar
- Celebratory modals: On first withdrawal, referral bonuses

**Bilingual Support**:
- Language toggle: Prominent in navbar (FR/EN flags)
- All text: Wrapped in translation keys
- Currency: Auto-format based on locale
- RTL support: Not required for FR/EN

**Trust & Security**:
- Security badges: "Secure payments" footer icons
- SSL indicator: Lock icon in forms
- Transparent fee display: Clear breakdown before withdrawal

This design system prioritizes clarity, trust, and efficient task completion while maintaining an engaging, modern dark aesthetic that motivates users to earn and return daily.