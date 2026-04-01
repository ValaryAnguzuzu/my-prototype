# WildcatLedger MVP Vision

## App name
WildcatLedger

## Core idea
WildcatLedger is a lightweight budget-tracking and transaction-organizing app for Northwestern student organizations.

It is especially useful for clubs like **ColorStack**, where officers need a quick way to:
- see how much money is currently in the account
- notice fast increases after fundraisers or deposits
- notice decreases after purchases or reimbursements
- log transactions cleanly
- know what is missing before submitting paperwork or reconciling

This app is **not** meant to replace SOFO or university systems.
It is a club-side tool that helps officers stay organized and financially aware.
The app reflects how Northwestern clubs manage multiple budget lines (ASG, Operating, Gifts, Debit Card), while still keeping the experience simple.

---

## Main user
A student org treasurer or finance officer.

Secondary users:
- president
- other officers helping with spending or reimbursement tracking

---

## Main problem
Right now, club finance can feel scattered:
- money comes in from fundraisers, grants, or transfers
- money goes out through reimbursements, direct purchases, debit card use, or other transactions
- clubs are often responsible for keeping their own ledger
- officers may lose track of where the balance changed
- important requirements like receipts or signatures may be missing
- funds are split across multiple budget lines, making it harder to track where money is actually available

The MVP should solve the simplest and most painful version of this problem:
**help officers track account movement and incomplete transactions in one place.**

---

## MVP goal
Build the smallest useful prototype that demonstrates these things clearly:

1. **Balance awareness**
   - Users can immediately see the current account balance.
   - Users can quickly see recent increases and decreases.

2. **Transaction logging**
   - Users can add both incoming and outgoing money entries.

3. **Basic workflow awareness**
   - Users can see transaction status:
     - Draft
     - Ready
     - Submitted

4. **Missing requirements awareness**
   - Users can tell what is incomplete, such as:
     - missing receipt
     - missing signature

5. **Simple dashboard experience**
   - The app should feel easy to scan and demo.

6. **Budget line awareness**
   - Users can see balances across different budget lines (ASG, Operating, Gifts, Debit Card).
   - Users can understand how money is distributed across these categories.

---

## Most important product principle
### Make account movement obvious
One of the most valuable things is being able to see quick increases and decreases in the account after using money or adding money from fundraisers.

### Reflect real budget structure without adding complexity
The app should acknowledge that funds are split across budget lines, but present this in a clean and intuitive way rather than exposing full financial system complexity.

This means the MVP must strongly emphasize:
- positive vs negative transaction amounts
- current balance
- recent activity
- inflow vs outflow summaries


---

## MVP features

At the top of the app, show summary cards for each budget line:
- ASG balance
- Operating balance
- Gifts balance
- Debit Card balance (if applicable)

Each card should display:
- current balance

Clicking a card filters the transactions to that budget line.

Also include an overall summary:
- total balance across all lines
- total inflow
- total outflow
- number of flagged or incomplete transactions

These numbers should be calculated from mock transaction data.

---

### 2. Recent account activity / ledger feed
Show a clear list of recent transactions.

Each transaction should make these obvious:
- whether money went **in** or **out**
- the amount
- the title or purpose
- the date
- the running financial story of the account

Examples:
- +$250 Fundraiser deposit
- -$48.76 Reimbursement for supplies
- -$120 Event food purchase
- +$100 ASG funding deposit

This should be one of the visually strongest parts of the app.

---

### 3. Add transaction form
The user should be able to add a new transaction directly in the app.

Fields:
- Title / description
- Amount
- Direction
  - Inflow
  - Outflow
- Transaction type
  - Reimbursement
  - Fundraiser deposit
  - Debit card purchase
  - Transfer
  - Direct payment
  - Other
- Funding source
  - SOFO
  - ASG
  - Gift
  - Fundraiser
  - Transfer
- Budget line
  - ASG
  - Operating
  - Gifts
  - Debit Card
- Person responsible / who paid
- Date
- Status
  - Draft
  - Ready
  - Submitted
- Receipt present
  - Yes / No
- Signature present
  - Yes / No
- Optional notes

For the prototype, receipt upload can be represented as a simple boolean or placeholder control, not a real upload system.

---

### 4. Transactions list or table
Display all transactions in a structured list/table

Each row/card should show:
- title
- amount
- direction
- transaction type
- funding source
- person
- date
- status
- whether it is flagged
- budget line (ASG / Operating / Gifts / Debit Card)

This list should be easy to scan in a demo.

---

### 5. Missing requirements checker
The app should automatically flag transactions that are incomplete.

Examples:
- Missing receipt
- Missing signature
- Draft status
- Other required info missing

A flagged transaction should be visually distinguishable.

---

### 6. Status tracking
Each transaction should move through a simple status flow:
- Draft
- Ready
- Submitted

The interface should clearly show the current status with badges or pills.

---

### 7. Quick filtering
If feasible, include simple filters such as:
- All
- Inflow
- Outflow
- Flagged
- Submitted


This is a nice MVP enhancement, but still small enough to fit the prototype.

---

### Budget line interaction

Users can:
- assign each transaction to a budget line
- view balances per line
- filter transactions by selecting a budget line card

This helps mirror real club finance while keeping the interface simple.

## Example user stories

### User story 1
As a treasurer, I want to see the current balance immediately so I know where the club stands financially.

### User story 2
As a treasurer, I want to log a fundraiser deposit so that the account increase is reflected right away.

### User story 3
As a treasurer, I want to log an expense and mark whether it has a receipt and signature so I know if it is actually ready.

### User story 4
As an officer, I want to quickly identify incomplete transactions so I can fix them before reconciliation.

### User story 5
As a club leader, I want to see recent increases and decreases in one place so I can understand the account story at a glance.

---

## UI vision
The prototype should feel like a modern student dashboard:
- clean layout
- soft card-based sections
- readable typography
- easy spacing
- simple but polished visual hierarchy

Recommended layout:
- Top header with app name and short subtitle
- Row of summary cards
- Recent activity / balance movement section
- Add transaction form
- Transactions table/list with flags and statuses

---

## Optional for MVP but nice to have
- authentication
- backend/database
- Firebase integration
- real Northwestern system integrations
- real receipt uploads
- multi-user permissions
- export to PDF
- advanced reconciliation engine
- quarterly reporting workflows
- approval workflows beyond simple status labels

---

## Future features after MVP
Possible next-phase ideas:
- debit card checkout and reconciliation tracking
- quarter-end readiness dashboard
- required-field checklist based on transaction type
- advisor / ASG signature rules
- exportable ledger
- Firebase persistence
- user roles

---

## Success criteria for this prototype
The prototype is successful if, during a demo, someone can say:

- “I immediately understand the point of this app.”
- “I can clearly see money going in and out.”
- “I can add a transaction easily.”
- “I can tell what is incomplete.”
- “This feels like a useful tool for a student org.”

---

# Testing notes
- Define unit tests for creating and updating expenses (amount, category, owner, receipt upload).
- Define unit tests for budget calculations (total budget, spent, remaining).
- Define unit tests for detecting “At Risk” conditions (projected overspend, threshold warnings).
- Define unit tests for reimbursement state transitions (pending → approved → completed).
- Define unit tests for filtering expenses by category, funding source (SOFO, SG, gifts), and status.
- Define unit tests for user permissions (treasurer vs member actions).
- Define unit tests for real-time updates when multiple users modify the ledger.
- Define unit tests for receipt attachment and validation (file type, size).
- Define unit tests for reconciliation readiness (all expenses categorized, no missing fields).
- Define unit tests for error handling (duplicate entries, invalid amounts, missing data).

---

## Copilot build instruction
Use this document as the product source of truth.
Generate a React + TypeScript single-page prototype that prioritizes:
- visible balance changes
- transaction logging
- incomplete-transaction flags
- a polished dashboard UI
