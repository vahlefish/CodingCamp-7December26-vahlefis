# Design Document

## Overview

The Expenses & Budget Visualizer is a single-page web application built with vanilla JavaScript, HTML, and CSS. The application follows a component-based architecture where the DOM serves as the view layer, JavaScript manages state and business logic, and Local Storage provides persistence. The design emphasizes simplicity, with all functionality contained in a single HTML file, one JavaScript module, and one CSS file.

## Key Design Decisions

### Client-Side Only Architecture
All logic runs in the browser with no backend dependencies. This simplifies deployment (can be served as static files) and ensures data privacy since all information stays on the user's device.

### Local Storage for Persistence
Browser Local Storage provides automatic persistence without requiring database setup. Data is stored as JSON strings with two main keys: `transactions` (array) and `budgets` (object).

### Event-Driven Updates
UI updates are triggered by events (add transaction, delete transaction, update budget). Each event handler updates both the DOM and Local Storage, ensuring consistency.

### Flexible Chart Library
The design supports any JavaScript charting library (Chart.js, D3.js, ApexCharts, etc.) that can render pie charts. The chart rendering logic is isolated in a dedicated function to allow easy library substitution.

## Architecture

```mermaid
graph TB
    subgraph "Browser Environment"
        HTML[HTML Structure<br/>index.html]
        CSS[Styles<br/>css/style.css]
        JS[Application Logic<br/>js/app.js]
        LS[(Local Storage<br/>transactions & budgets)]
        
        subgraph "JavaScript Modules"
            STATE[State Manager]
            TRANS[Transaction Manager]
            BUDGET[Budget Manager]
            CHART[Chart Renderer]
            UI[UI Controller]
        end
        
        HTML --> UI
        CSS --> HTML
        JS --> STATE
        STATE --> TRANS
        STATE --> BUDGET
        TRANS --> UI
        BUDGET --> UI
        UI --> CHART
        STATE <--> LS
    end
    
    USER((User)) --> HTML
```

### Component Breakdown

1. **State Manager**: Centralizes data management, handles Local Storage read/write operations
2. **Transaction Manager**: Business logic for adding, deleting, and calculating transaction totals
3. **Budget Manager**: Manages budget limits and calculates remaining budgets
4. **Chart Renderer**: Abstracts chart library integration for pie chart visualization
5. **UI Controller**: Handles DOM manipulation and event binding

## Data Models

### Transaction Object
```javascript
{
  id: string,              // Unique identifier (UUID or timestamp-based)
  itemName: string,        // Name of the expense item
  amount: number,          // Cost in currency units (e.g., dollars)
  category: string,        // One of: "Food", "Transport", "Fun"
  date: string            // ISO 8601 date string (YYYY-MM-DD)
}
```

### Budget Object
```javascript
{
  Food: number,           // Budget limit for Food category
  Transport: number,      // Budget limit for Transport category
  Fun: number            // Budget limit for Fun category
}
```

### Local Storage Schema
```javascript
// Key: "transactions"
// Value: JSON string of Transaction array
[
  { id: "1", itemName: "Groceries", amount: 45.50, category: "Food", date: "2026-12-10" },
  { id: "2", itemName: "Bus fare", amount: 5.00, category: "Transport", date: "2026-12-10" }
]

// Key: "budgets"
// Value: JSON string of Budget object
{
  "Food": 500,
  "Transport": 200,
  "Fun": 150
}
```

## Components and Interfaces

The application is composed of five main JavaScript modules that work together to provide expense tracking functionality:

### Component Overview

| Component | Responsibilities | Key Interfaces |
|-----------|-----------------|----------------|
| State Manager | Data persistence and state management | `initializeState()`, `getTransactions()`, `getBudgets()`, `saveTransactions()`, `saveBudgets()` |
| Transaction Manager | Transaction CRUD and calculations | `addTransaction()`, `deleteTransaction()`, `validateTransaction()`, `calculateTotalBalance()`, `calculateCategorySpending()` |
| Budget Manager | Budget management and tracking | `updateBudget()`, `validateBudget()`, `calculateRemainingBudgets()`, `isBudgetExceeded()` |
| Chart Renderer | Visualization rendering | `initializeChart()`, `updateChart()`, `calculatePercentages()`, `renderEmptyState()` |
| UI Controller | DOM manipulation and events | `bindEvents()`, `renderTransactionList()`, `updateTotalBalanceDisplay()`, `renderBudgetSection()`, `clearForm()` |

### Inter-Component Communication

```mermaid
sequenceDiagram
    participant User
    participant UI as UI Controller
    participant Trans as Transaction Manager
    participant State as State Manager
    participant Chart as Chart Renderer
    
    User->>UI: Submit transaction form
    UI->>Trans: validateTransaction()
    Trans-->>UI: validation result
    UI->>Trans: addTransaction()
    Trans->>State: saveTransactions()
    State->>State: Write to Local Storage
    Trans-->>UI: success
    UI->>UI: renderTransactionList()
    UI->>UI: updateTotalBalanceDisplay()
    UI->>Chart: updateChart()
    Chart-->>UI: render complete
    UI->>UI: clearForm()
```

## Component Details

### State Manager

**Responsibilities:**
- Load data from Local Storage on application start
- Save data to Local Storage when changes occur
- Provide getter methods for current state
- Emit change events to trigger UI updates

**Key Functions:**
- `initializeState()`: Load existing data or initialize with empty arrays/objects
- `getTransactions()`: Return all transactions
- `getBudgets()`: Return budget limits
- `saveTransactions(transactions)`: Persist transactions to Local Storage
- `saveBudgets(budgets)`: Persist budgets to Local Storage

**Validates Requirements:** 7.1, 7.2, 7.6, 7.7

### Transaction Manager

**Responsibilities:**
- Validate transaction input
- Add new transactions
- Delete existing transactions
- Calculate total balance
- Calculate spending per category

**Key Functions:**
- `validateTransaction(itemName, amount, category, date)`: Ensure all fields are filled and amount is numeric
- `addTransaction(itemName, amount, category, date)`: Create transaction object with unique ID, save to state, trigger UI update
- `deleteTransaction(id)`: Remove transaction from state, trigger UI update
- `calculateTotalBalance(transactions)`: Sum all transaction amounts
- `calculateCategorySpending(transactions)`: Return object with spending totals per category

**Validates Requirements:** 1.1, 1.2, 1.3, 1.4, 1.7, 2.4, 2.5, 5.2, 5.3, 5.4

### Budget Manager

**Responsibilities:**
- Validate budget input
- Update budget limits
- Calculate remaining budgets
- Determine budget status (within limit, over limit)

**Key Functions:**
- `validateBudget(amount)`: Ensure budget value is numeric and non-negative
- `updateBudget(category, limit)`: Save budget limit for category, trigger UI update
- `calculateRemainingBudgets(budgets, categorySpending)`: Return object with remaining budget per category
- `isBudgetExceeded(category, spending, limit)`: Return boolean indicating if spending exceeds limit

**Validates Requirements:** 3.1, 3.2, 3.3, 3.6, 4.1, 4.2, 4.3, 4.4, 4.5

### Chart Renderer

**Responsibilities:**
- Initialize chart library
- Render pie chart with category data
- Update chart when data changes
- Handle empty state

**Key Functions:**
- `initializeChart(canvasElement)`: Set up chart library instance
- `updateChart(categorySpending)`: Render/update pie chart with new data
- `calculatePercentages(categorySpending)`: Convert spending to percentages
- `renderEmptyState()`: Display placeholder when no transactions exist

**Chart Configuration:**
- Type: Pie chart
- Labels: Category names (Food, Transport, Fun)
- Data: Spending amounts or percentages
- Colors: Distinct colors for each category (e.g., Food: green, Transport: blue, Fun: orange)
- Legend: Display with category names

**Validates Requirements:** 6.1, 6.2, 6.3, 6.4, 6.5, 6.6

### UI Controller

**Responsibilities:**
- Bind event listeners to form inputs and buttons
- Render transaction list
- Update total balance display
- Render budget interface
- Display budget warnings
- Coordinate updates across all UI sections

**Key Functions:**
- `bindEvents()`: Attach event listeners for form submission, delete buttons, budget inputs
- `renderTransactionList(transactions)`: Generate and display transaction items with delete buttons
- `updateTotalBalanceDisplay(total)`: Update total balance in header
- `renderBudgetSection(budgets, remaining, categorySpending)`: Display budget limits, spent amounts, and remaining budgets
- `showBudgetWarning(category)`: Apply visual warning styles when budget exceeded
- `clearForm()`: Reset input form fields

**UI Layout Structure:**
```
┌─────────────────────────────────────┐
│          TOTAL BALANCE: $XXX        │
├─────────────────────────────────────┤
│  INPUT FORM                         │
│  [Item Name] [Amount] [Category] ▼  │
│  [Date] [Add Transaction Button]    │
├──────────────────┬──────────────────┤
│  TRANSACTION     │  BUDGET TRACKER  │
│  LIST            │                  │
│  ┌────────────┐  │  Food: $X / $Y   │
│  │ Item - $XX │  │  🔴 Over budget  │
│  │ [Delete]   │  │                  │
│  └────────────┘  │  Transport: ...  │
│  ┌────────────┐  │  Fun: ...        │
│  │ Item - $XX │  │                  │
│  │ [Delete]   │  │  [Edit Budgets]  │
│  └────────────┘  │                  │
│  ...             │                  │
├──────────────────┴──────────────────┤
│      PIE CHART                      │
│      Spending by Category           │
└─────────────────────────────────────┘
```

**Validates Requirements:** 1.3, 1.5, 2.1, 2.2, 2.3, 2.6, 3.4, 3.5, 4.3, 5.1, 10.1, 10.2, 10.3, 10.4

## User Interface Design

### Visual Hierarchy
1. **Primary Level**: Total Balance (large, prominent display at top)
2. **Secondary Level**: Input Form (clear call-to-action area)
3. **Tertiary Level**: Transaction List and Budget Tracker (side-by-side content areas)
4. **Quaternary Level**: Pie Chart (visual summary at bottom)

### Color Scheme
- **Background**: Light neutral (e.g., #f5f5f5 or white)
- **Text**: Dark gray (#333)
- **Accents**: 
  - Food category: Green (#4CAF50)
  - Transport category: Blue (#2196F3)
  - Fun category: Orange (#FF9800)
- **Warning**: Red (#f44336) for budget overages
- **Buttons**: Primary action color (e.g., #2196F3)

### Typography
- **Headings**: Sans-serif, bold, larger sizes (e.g., 24px for page title, 18px for sections)
- **Body Text**: Sans-serif, regular weight, readable size (16px)
- **Numbers**: Monospace font for amounts to aid scanning

### Responsive Considerations
- Desktop: Side-by-side layout for transaction list and budget tracker
- Tablet/Mobile: Stack sections vertically, full-width components
- Minimum touch target size: 44px for buttons

**Validates Requirements:** 10.1, 10.2, 10.3, 10.4

## File Structure

```
expenses-budget-visualizer/
├── index.html              # Main HTML file with structure
├── css/
│   └── style.css          # All styling rules
└── js/
    └── app.js             # All application logic
```

**Validates Requirements:** 9.1, 9.2

## Error Handling

### Form Validation Errors
- **Empty Fields**: Display inline error message: "All fields are required"
- **Invalid Amount**: Display error message: "Amount must be a valid number"
- **Invalid Date**: Display error message: "Please select a valid date"

### Local Storage Errors
- **Quota Exceeded**: Display warning message, suggest deleting old transactions
- **Storage Access Denied**: Display message: "Unable to save data. Please check browser settings."
- **Parse Errors**: Log error, initialize with empty state, notify user of data corruption

### Chart Rendering Errors
- **Library Load Failure**: Display text-based category summary as fallback
- **Invalid Data**: Display empty state message

**Validates Requirements:** 1.2

## Performance Optimization

### DOM Manipulation
- Use document fragments for batch rendering of transaction lists
- Debounce budget input updates (500ms delay) to reduce Storage writes
- Event delegation for transaction delete buttons (single listener on parent)

### Data Processing
- Cache calculated values (total balance, category spending) until data changes
- Lazy-load chart library only when page loads
- Use efficient array methods (reduce, filter) for calculations

### Storage Optimization
- Limit transaction history to 1000 items (oldest deleted automatically)
- Compress data if approaching Local Storage limits (5-10MB depending on browser)

**Validates Requirements:** 10.5, 10.6, 10.7

## Browser Compatibility

### Target Browsers
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

### Polyfills/Fallbacks
- None required for Local Storage (supported in all target browsers)
- Chart library should handle canvas rendering differences

### Testing Strategy
- Manual testing on each target browser
- Responsive design testing on common viewport sizes
- Local Storage limit testing with large datasets

**Validates Requirements:** 8.6

## Security Considerations

### Data Privacy
- All data stored locally, never transmitted
- No third-party analytics or tracking
- Clear localStorage on user request (via browser settings)

### Input Sanitization
- Escape HTML in transaction item names to prevent XSS
- Validate numeric inputs to prevent NaN or Infinity values
- Limit input field lengths (e.g., 100 chars for item name)

## Testing Strategy

### Unit Testing
Given the vanilla JavaScript constraint and simplicity requirement, formal unit tests are optional. However, key functions should be manually tested:

- Transaction validation logic
- Balance calculation accuracy
- Budget remaining calculations
- Category spending aggregation

### Integration Testing
- End-to-end user flows:
  1. Add transaction → verify list update, balance update, chart update, storage update
  2. Delete transaction → verify removal from list, balance recalculation, chart update
  3. Update budget → verify storage, remaining budget calculation
  4. Reload page → verify data persistence

### Manual Testing Checklist
- [ ] Add transactions with all three categories
- [ ] Verify total balance calculation
- [ ] Delete transactions and verify updates
- [ ] Set budgets for each category
- [ ] Exceed a budget and verify warning appears
- [ ] Reload page and verify data persists
- [ ] Clear browser storage and verify app initializes empty
- [ ] Test with 100+ transactions for performance
- [ ] Test responsive layout on different screen sizes
- [ ] Test in Chrome, Firefox, Safari, Edge

**Validates Requirements:** All requirements through comprehensive testing

## Implementation Notes

### Chart Library Selection
Recommended options:
1. **Chart.js**: Lightweight, easy to use, good documentation
2. **ApexCharts**: Modern, interactive, good defaults
3. **Recharts**: If using React in future (currently vanilla JS)

For vanilla JS with minimal setup, Chart.js is recommended.

### Date Handling
Use native JavaScript `Date` object and HTML5 date input. Format dates as YYYY-MM-DD for storage and display in locale-appropriate format when rendering.

### ID Generation
Use timestamp + random number for transaction IDs: `Date.now() + '-' + Math.random().toString(36).substr(2, 9)`

### Code Organization in app.js
Structure the single JavaScript file with clear sections:
1. Constants and configuration
2. State management
3. Local Storage utilities
4. Transaction management
5. Budget management
6. UI rendering functions
7. Event handlers
8. Chart initialization
9. Application initialization (DOMContentLoaded)

**Validates Requirements:** 8.1, 8.2, 8.3, 8.4, 8.5, 9.3

## Correctness Properties

The following properties define invariants and behavioral contracts that should hold true across all application states. These properties are suitable for property-based testing using a library like fast-check for JavaScript.

### Property 1: Total Balance Consistency

For any sequence of transaction additions and deletions, the displayed Total Balance SHALL always equal the sum of all transaction amounts in the current state.

**Invariant**: `totalBalance = sum(transactions.map(t => t.amount))`

**Test Strategy**: Generate random sequences of add/delete operations, verify balance equals sum after each operation.

**Validates: Requirements 1.4, 2.5, 5.2, 5.3, 5.4**

### Property 2: Transaction List Synchronization

The number of transactions displayed in the Transaction List SHALL always equal the number of transactions stored in the application state.

**Invariant**: `displayedTransactions.length = storedTransactions.length`

**Test Strategy**: Generate random transaction additions and deletions, verify display count matches stored count.

**Validates: Requirements 1.3, 2.1, 2.4**

### Property 3: Category Spending Aggregation

For any category, the calculated spending SHALL equal the sum of all transaction amounts with that category.

**Invariant**: `categorySpending[category] = sum(transactions.filter(t => t.category === category).map(t => t.amount))`

**Test Strategy**: Generate random transactions across categories, verify category totals are correctly aggregated.

**Validates: Requirements 4.1, 6.2**

### Property 4: Remaining Budget Calculation

For any category, the remaining budget SHALL equal the budget limit minus the category spending, regardless of whether positive or negative.

**Invariant**: `remainingBudget[category] = budgetLimit[category] - categorySpending[category]`

**Test Strategy**: Generate random budgets and transactions, verify remaining calculation is correct for all categories.

**Validates: Requirements 3.5, 4.2, 4.4, 4.5**

### Property 5: Budget Warning Consistency

A visual warning indicator SHALL be displayed for a category if and only if the category spending exceeds the budget limit.

**Invariant**: `hasWarning(category) ⟺ categorySpending[category] > budgetLimit[category]`

**Test Strategy**: Generate transactions that push spending above and below limits, verify warning presence matches the condition.

**Validates: Requirements 4.3**

### Property 6: Local Storage Persistence

After any transaction addition, deletion, or budget update, the data in Local Storage SHALL exactly match the current application state.

**Invariant**: `JSON.parse(localStorage.getItem('transactions')) = currentTransactions` AND `JSON.parse(localStorage.getItem('budgets')) = currentBudgets`

**Test Strategy**: Perform random state changes, verify Local Storage content matches state after each change.

**Validates: Requirements 3.3, 3.6, 7.1, 7.2, 7.3, 7.4, 7.5**

### Property 7: State Restoration Idempotency

Loading data from Local Storage and then immediately saving it SHALL produce identical Local Storage content.

**Invariant**: `save(load(localStorage)) = localStorage`

**Test Strategy**: Generate random stored states, load and immediately save, verify content unchanged.

**Validates: Requirements 7.6, 7.7**

### Property 8: Form Clearing After Submission

After any successful transaction submission, all input form fields SHALL be empty strings or default values.

**Invariant**: After `addTransaction()` succeeds: `itemName.value = ""` AND `amount.value = ""` AND `date.value = ""`

**Test Strategy**: Submit valid transactions, verify all form fields are cleared.

**Validates: Requirements 1.7**

### Property 9: Chart Data Synchronization

The data displayed in the Visual Chart SHALL always reflect the current spending distribution by category from all transactions.

**Invariant**: `chartData[category] = categorySpending[category]` for all categories

**Test Strategy**: Generate transaction sequences, verify chart data updates to match current spending after each change.

**Validates: Requirements 1.5, 2.6, 6.3, 6.4**

### Property 10: Input Validation Rejection

Any transaction submission with one or more empty fields SHALL be rejected and SHALL NOT modify the transaction list or Total Balance.

**Invariant**: If `itemName = ""` OR `amount = ""` OR `category = ""` OR `date = ""`, then `transactions_after = transactions_before` AND `totalBalance_after = totalBalance_before`

**Test Strategy**: Generate transactions with randomly missing fields, verify state remains unchanged after submission attempts.

**Validates: Requirements 1.2**

### Implementation Plan for Property-Based Testing

**Library**: fast-check (JavaScript property-based testing library)

**Test Configuration**:
- Minimum 100 iterations per property
- Use shrinking to find minimal failing cases
- Seed tests for reproducibility

**Generators Needed**:
- `arbitraryTransaction()`: Generate valid transaction objects
- `arbitraryPartialTransaction()`: Generate transactions with missing fields
- `arbitraryCategory()`: Generate one of "Food", "Transport", "Fun"
- `arbitraryAmount()`: Generate positive numbers (0.01 to 10000)
- `arbitraryDate()`: Generate valid ISO date strings
- `arbitraryTransactionSequence()`: Generate arrays of transactions
- `arbitraryBudget()`: Generate budget objects with positive limits

**Additional Testing Strategies**:

**Example-Based Tests** (for specific UI elements and structure):
- Verify Input Form has all required fields (1.1, 3.1)
- Verify category dropdown has exactly three options (1.6)
- Verify each transaction has a delete button (2.3)
- Verify transaction items display all four fields (2.2)
- Verify Total Balance positioned at top (5.1)
- Verify pie chart element exists (6.1)
- Verify chart has category labels (6.5)

**Edge Case Tests**:
- Empty state: No transactions, verify empty chart display (6.6)
- Zero amount transactions
- Very large amounts (test number formatting)
- Maximum Local Storage capacity
- Date boundary cases (past dates, future dates)
- Budget limit of zero
- Multiple transactions on same date

**Integration Tests**:
- Full user flow: add transaction → verify all updates → delete transaction → verify all updates
- Page reload: add data → reload → verify persistence
- Budget exceeded flow: set low budget → add transactions → verify warning appears
