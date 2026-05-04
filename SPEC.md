# PocketFinance — პირადი ფინანსების ტრეკერი

## 1. Concept & Vision

**PocketFinance** — ეს არის პირადი ფინანსური dashboard, რომელიც გრძნობს როგორც "საკუთარი ბანკის აპლიკაცია". თანხის ჩაწერა 3 წამში, ვიზუალური feedback-ით. ინტერფეისი გრძნობა პრემიუმ ფინანსურ ინსტრუმენტს — არა ჩვეულებრივი spreadsheet-ის გრძნობა, არამედ ნამდვილი dashboard.

მუქი თემა პრიმარულად, თუმცა theme toggle-ით ღია რეჟიმიც.

---

## 2. Design Language

**Aesthetic direction**: Premium fintech dark — შთაგონებული მობილური ბანკინგის აპლიკაციებით (Revolut, N26). Dark navy backgrounds, gold/amber accents for money, sharp green/red for income/expense.

**Color palette**:
```
--bg-primary:    #0B0F19   (deep navy)
--bg-secondary:  #111827   (card surfaces)
--bg-tertiary:   #1A2235   (elevated surfaces)
--bg-input:      #1E2A3F
--text-primary:  #F0F4FC
--text-secondary:#8B9BB4
--text-dim:      #4A5568
--accent-gold:   #F0A500   (money, primary actions)
--accent-green: #22C55E   (income, positive)
--accent-red:   #EF4444   (expense, negative)
--accent-blue:  #60A5FA   (info, recurring)
--border:        #1E2D45
--scrollbar:     #2A3A55
```

**Typography**:
- Display/Numbers: `Space Grotesk` — bold, geometric, financial feel
- Body/Labels: `DM Sans` — clean, modern readability
- Monospace (amounts): `JetBrains Mono`

**Motion**:
- Amount input: scale-in micro-animation on focus
- Transaction add: slide-in from top + green flash for income, red for expense
- Chart segments: staggered draw animation on load
- Balance counter: counting animation on value change

---

## 3. Layout & Structure

```
┌─────────────────────────────────────────┐
│  Header: Logo + Balance + Theme Toggle   │
├─────────────────────────────────────────┤
│  Quick Add Bar: [Amount] [Category ▼] [+│
├─────────────────────────────────────────┤
│  Dashboard (3-column grid on desktop)  │
│  ┌─────────┬─────────┬─────────┐       │
│  │ Pie     │ Line    │ Stats   │       │
│  │ Chart   │ Chart   │ Panel   │       │
│  └─────────┴─────────┴─────────┘       │
├─────────────────────────────────────────┤
│  Transactions List (sortable, filterable│
│  - Recurring section (collapsible)      │
│  - Recent transactions                  │
└─────────────────────────────────────────┘
```

**Responsive**: Single column on mobile. Dashboard cards stack vertically. Quick add bar stays at top.

---

## 4. Features & Interactions

### Quick Add (3-second entry)
- Amount field (auto-focused, numeric keyboard on mobile)
- Category dropdown (icon + label)
- +/- toggle (income/expense, default: expense)
- Enter = save instantly, with visual feedback
- Auto-clear after add, ready for next entry

### Categories (default)
| Icon | Name (KA) | Name (EN) |
|------|-----------|-----------|
| 🍔 | საკვები | Food |
| 🚕 | ტრანსპორტი | Transport |
| 🎬 | გართობა | Entertainment |
| 🛒 | შოპინგი | Shopping |
| 💊 | ჯანმრთელობა | Health |
| 📚 | განათლება | Education |
| 🏠 | საცხოვრებელი | Housing |
| ⚡ | კომუნალური | Utilities |
| 📱 | საკომუნიკაციო | Communications |
| ➕ | სხვა | Other |

Custom categories: user can add via modal

### Dashboard
- **Pie chart**: expenses by category (current month)
- **Line chart**: daily spending trend (last 30 days)
- **Stats panel**: total income, total expense, net balance, top category

### Recurring Transactions
- Monthly fixed expenses: rent, Netflix, internet, phone
- Auto-generates entries for current month
- Shows next expected date
- Mark as paid / skip

### Monthly Comparison
- Compare current month to previous month
- "15% more spent on Food this month"
- Badge system: 🟢 saving, 🔴 overspending

### Currency
- Toggle: GEL / USD / EUR
- Exchange rates hardcoded (no API needed)
- All stored in GEL internally

### Backup
- Export JSON: full data download
- Export CSV: for Excel
- Import JSON: restore from backup

### Data Storage
- IndexedDB for persistence
- All transactions stored locally
- No server, no cloud

---

## 5. Component Inventory

### Quick Add Bar
- Sticky at top
- Glass morphism card style
- Amount: large font, gold color, monospace
- Category: icon dropdown, pill style
- +/- button: green/red toggle
- States: default, focused, processing

### Transaction Row
- Date (relative: "today", "yesterday", "May 12")
- Category icon + label
- Description (optional)
- Amount (green + / red -)
- Swipe to delete (mobile), hover delete button (desktop)

### Dashboard Card
- Rounded corners, subtle border
- Title bar with label
- Chart fills card body
- Loading skeleton while rendering

### Recurring Item
- Icon + label + amount
- Frequency badge
- Last paid / Next due
- Toggle: active/inactive
- Edit button

### Category Badge
- Pill shape, icon + name
- Color-coded per category
- Click to filter transactions

### Modal (Add/Edit Transaction, Add Category)
- Centered overlay, backdrop blur
- Smooth scale-in animation
- Form fields with floating labels
- Cancel / Save buttons

---

## 6. Technical Approach

**Stack**: Single HTML file, vanilla JS, CSS Grid, Chart.js 4.x (CDN), IndexedDB

**Data model**:
```javascript
// Transaction
{
  id: string,           // uuid
  amount: number,       // always GEL
  type: 'income' | 'expense',
  category: string,    // category id
  description: string,
  date: string,        // ISO date
  recurring: boolean,
  recurringId: string | null
}

// Recurring
{
  id: string,
  label: string,
  amount: number,
  category: string,
  frequency: 'monthly',
  nextDue: string,     // ISO date
  active: boolean
}

// Category (user-added)
{
  id: string,
  name: string,
  icon: string,         // emoji
  color: string         // hex
}
```

**IndexedDB stores**:
- `transactions` — all transaction records
- `recurring` — recurring items
- `categories` — user categories (extends defaults)
- `settings` — currency, theme

**Chart.js config**:
- Pie: Doughnut chart, custom legend
- Line: Smooth bezier, gradient fill, no points (too cluttered)
- Colors from CSS variables injected into chart config
