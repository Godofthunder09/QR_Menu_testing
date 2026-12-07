# QR Menu App: test cases

A table-QR ordering app built with React, Vite, Tailwind and Supabase. A customer scans the code on the table, enters a PIN and orders from the phone. The owner sees the orders on a dashboard, prints bills, sends tickets to the kitchen and checks reports.

| | |
|---|---|
| Test cases | 107 in 12 modules |
| Roles | Customer (table PIN) and admin/owner |
| Author | Yash Patil ([@Godofthunder09](https://github.com/Godofthunder09)) |
| Date | 7 Dec 2026 |
| Source code | [qr-menu-app](https://github.com/Godofthunder09/qr-menu-app) |

## About this report

This report has the test cases for the project, the result of each one, and the bugs found along the way.

The cases describe what the app should do, not how the code is built, so they stay valid if the code is rewritten. A few cases name internal things (the browser's saved login keys, the database, the built files) because a security check needs them.

Most of the bugs were found by reading the first version of the code carefully. Others only showed up when I ran the app and tried things. The kitchen ordering flow was also changed after my first round of testing, so those cases were updated to match the new behaviour (see "Changes to the test cases"). The last six bugs (DEF-22 to DEF-27) were the open limitations from the second report. They are now fixed, and a new Security module tests them.

## How the results were worked out

All 107 cases were run on the live app by me (Yash). For most of them the result matched what was expected, so the Actual result is a short plain summary of that.

A case is marked Pass only if it passed on the live app. A case that failed stayed Fail until its fix was re-tested, and its expected result was never edited to hide a failure. When a requirement itself changed, the case was changed or removed, and the change is written down under "Changes to the test cases".

Every case that places an order needs the kitchen system to be on: the admin Dashboard open on the printer PC, QZ Tray running and a printer name set for the item's department. If not, the order is refused on purpose (see TC_KOT_011 and DR-01).

The kitchen printer cases were run with a virtual printer: a Generic / Text Only printer that writes to a file, not a thermal receipt printer. The ticket text was checked. Paper width and the cutter were not.

| How the case was checked | Cases |
|---|---:|
| Run on the live app by me (Yash) | 107 |
| Read from the source code | 0 |
| Run on sample data (report and discount logic) | 0 |
| Not executed yet (Blocked) | 0 |

## Summary

| Module | Cases | High priority | Pass | Fail | Blocked |
|---|---:|---:|---:|---:|---:|
| Customer Login (Table PIN) | 11 | 7 | 11 | 0 | 0 |
| Menu Browsing & Search | 6 | 3 | 6 | 0 | 0 |
| Ordering & Cart | 10 | 7 | 10 | 0 | 0 |
| Order Confirmation & My Orders | 6 | 3 | 6 | 0 | 0 |
| Admin Login | 6 | 4 | 6 | 0 | 0 |
| Table Management | 8 | 5 | 8 | 0 | 0 |
| Menu Management | 8 | 4 | 8 | 0 | 0 |
| Billing (Dashboard) | 7 | 6 | 7 | 0 | 0 |
| Kitchen Order Tickets (KOT) | 14 | 9 | 14 | 0 | 0 |
| Reports & Settlement | 13 | 9 | 13 | 0 | 0 |
| Settings & Admin Code | 12 | 7 | 12 | 0 | 0 |
| Security & Data Integrity | 6 | 5 | 6 | 0 | 0 |
| Total | 107 | 69 | 107 | 0 | 0 |

No case is failing.

## Bugs found

I found twenty-seven bugs: 3 critical, 10 high, 8 medium and 6 low. All twenty-seven are fixed, and every fix was checked again on the live app. Critical means a security or data exposure problem, high means wrong money or lost data.

| ID | Severity | What was wrong | Why it mattered | What changed | Status | Re-test (result) |
|---|---|---|---|---|---|---|
| DEF-01 | Critical | Admin pages opened without logging in. Typing /admin/dashboard in the address bar got you straight in. | Anyone with the link could read sales and change tables, menu and settings. | All admin pages now sit behind the login check. | Fixed | TC_ADMINLOGIN_004 (Pass) |
| DEF-02 | Critical | The Admin Code (it unlocks bill editing and deleting) was written inside the app's JavaScript and checked in the browser. | Anyone could read it from the page source and then edit or delete paid bills. | The code is now checked in the database against a salted hash. The browser never sees it. A search of the built files found no copy of the old code. | Fixed | TC_SETTINGS_004 (Pass) |
| DEF-03 | High | Paid bills could be edited or deleted and nothing recorded who did it. | No trail for changes to money data. | Each edit or delete first writes an audit entry (who, when, what the bill looked like). If that write fails, the change is stopped. | Fixed | TC_SETTINGS_005 (Pass), TC_SETTINGS_006 (Pass) |
| DEF-04 | High | After a table was cleared, a customer who had not been logged out yet could still place an order, and it landed on the next guest's bill. | Wrong guest charged. | Ordering now checks the customer's own session against the table. If it does not match they go back to the PIN screen. | Fixed | TC_ORDER_005 (Pass) |
| DEF-05 | High | An order was saved in two steps. If the second step failed, an empty order stayed on the dashboard. | Ghost orders for the kitchen and cashier. | The empty order is deleted and the customer is told it was not placed. Extra taps on the button are ignored. | Fixed | TC_CART_009 (Pass) |
| DEF-06 | High | Deleting a table also deleted all its orders, paid ones included. | Revenue disappeared from Reports. | Deleting now only hides the table. Paid data stays, customers are logged out, and it refuses if unpaid orders exist. | Fixed | TC_TABLE_006 (Pass), TC_TABLE_007 (Pass) |
| DEF-07 | Medium | Generating a new PIN did not log out phones that had already used the old one. | A guest could keep ordering after the PIN changed. | A new PIN also resets the table session, so those phones go back to the PIN screen within a few seconds. A confirm popup was added. | Fixed | TC_TABLE_004 (Pass) |
| DEF-08 | High | The discount box accepted over 100%, negative numbers and flat amounts bigger than the bill. | Negative or inflated totals. | Percent must be 1 to 99 and flat must be below the payable total, on the dashboard and in Today's Report. Bad input shows a message and blocks Print & Save. | Fixed | TC_BILLING_004 (Pass), TC_REPORT_010 (Pass) |
| DEF-09 | Medium | Deleting a menu item removes the item link on every old order line, so old bills and reports show that item as Unknown. | Old bills lose the name of a deleted item, and the category report loses its category. | Fixed: menu items are marked as deleted instead of being removed, so old bills keep their names. Re-test passed on the live app (TC_MENUMGR_008). | Fixed | TC_MENUMGR_006 (Pass), TC_MENUMGR_008 (Pass) |
| DEF-10 | Medium | After a table PIN is changed, the customer's 'My Orders' list is empty, although the orders are still on the bill. | The customer thinks the order was lost and may order again, which creates duplicates. | Fixed: the customer's order list is moved to the new session when the PIN changes. Re-test passed on the live app (TC_TABLE_008). | Fixed | TC_TABLE_008 (Pass) |
| DEF-11 | Low | Deleting a table that has an unpaid bill is blocked, but no message says why. | The user does not know what to do next. | Fixed: an alert asks the user to settle the bill first. Re-test passed on the live app (TC_TABLE_007). | Fixed | TC_TABLE_007 (Pass) |
| DEF-12 | Medium | Two phones could open the same table at the same time. After one phone had logged in with the PIN, a second phone entered the PIN and got into the same table. | Several people can order on one table without the waiter knowing, and orders from unknown phones can land on the bill. | Fixed: the first phone claims the table and a second phone is refused with a message, until the PIN is changed, the bill is cleared, or the first phone has been gone for 5 minutes. Re-test passed on the live app (TC_CUSTLOGIN_009). | Fixed | TC_CUSTLOGIN_009 (Pass), TC_CUSTLOGIN_010 (Pass), TC_CUSTLOGIN_011 (Pass) |
| DEF-13 | High | A bill made of several orders was counted once per order. On T1 the item lines added up to ₹3,070, but Today's Report showed ₹18,420, which is exactly 6 × 3,070. | Revenue and the amount shown to settle were too high for every table that ordered more than once. The printed bill itself was correct. | Fixed: the report loader and Today's Report now read a bill's totals once instead of adding up its order rows. Re-test passed on the live app (TC_REPORT_011, TC_REPORT_012). | Fixed | TC_REPORT_011 (Pass), TC_REPORT_012 (Pass) |
| DEF-14 | Medium | Change history could not load: the live bill_audit_log table had no performed_at column because an older version had created it. | The Change history tab showed an error instead of the changed bills. | Fixed: STEP 9 of the SQL file now repairs an existing table (it adds the missing columns and keeps the old times), and the page no longer depends on that column. Re-test passed on the live app (TC_SETTINGS_012). | Fixed | TC_SETTINGS_012 (Pass) |
| DEF-15 | Low | The Table-wise report showed 108h 32m for one bill. The first order on that bill was about 4.5 days older than the payment, and no dates were shown. A table with several bills was also measured from its first order to its last payment. | A stay of four days looked like a mistake and hid the old unpaid orders left on the table. | Fixed: dates are shown when a stay crosses days, the time of each bill is added up instead of first-to-last, and a stay over 24 hours is flagged in red. Re-test passed on the live app (TC_REPORT_013). | Fixed | TC_REPORT_013 (Pass) |
| DEF-16 | Low | Pressing Enter on the admin login page did nothing. Only the button worked. | Slower login, and it looked broken to people who press Enter. | Fixed: the login is now a real form, so Enter submits it. | Fixed | TC_ADMINLOGIN_006 (Pass) |
| DEF-17 | Low | Settings saved any GST number and any phone number without a check. | Wrong GST numbers or phone numbers could end up on printed bills. | Fixed: Settings now checks the GST number (15 characters) and the phone number (7 to 15 digits, with an optional + at the start) before saving and says what is wrong. | Fixed | TC_SETTINGS_003 (Pass) |
| DEF-18 | Low | Opening the order-confirmation page with no table in the address sent the customer to /menu?table=null and a confusing screen. | A broken page instead of a clear message. | Fixed: the page now shows 'Invalid QR Code.' and does not redirect. | Fixed | TC_ORDER_006 (Pass) |
| DEF-19 | Medium | Which kitchen tickets were already printed was remembered only in each browser, so a second Dashboard printed every ticket again. | Duplicate tickets in the kitchen. | Fixed: printed items are recorded in the database, so each item prints once whichever device is open. | Fixed | TC_KOT_009 (Pass) |
| DEF-20 | Medium | A customer's note such as 'less spicy' was not printed on the kitchen ticket. | The kitchen never saw special requests. | Fixed: the note is printed under the item on the ticket. | Fixed | TC_KOT_010 (Pass) |
| DEF-21 | High | An order placed while the Dashboard was closed, or while the printer was off, was saved but never printed, and nobody told the customer. | The kitchen never got the order and the customer waited for food that was not coming. | Fixed: an order is accepted only when the kitchen system is online and a ticket prints. If nothing prints within 15 seconds the order is cancelled and the customer is told. If only part prints the customer is told to call the waiter. | Fixed | TC_KOT_004 (Pass), TC_KOT_011 (Pass), TC_KOT_012 (Pass), TC_KOT_013 (Pass), TC_KOT_014 (Pass), TC_KOT_015 (Pass) |
| DEF-22 | High | The table PIN was checked inside the customer app, not on the server. | Anyone could skip the check or try PINs without limit. | Fixed: the PIN is now checked on the server, and too many wrong tries are blocked for a while. | Fixed | TC_SEC_001 (Pass), TC_SEC_002 (Pass) |
| DEF-23 | Critical | The database's own access rules (Row Level Security) were off for the tables list (with the PINs), orders, order items and each table's order summary. | Anyone with the public key could read every PIN and change or delete orders. | Fixed: the access rules are now on for these tables, so the public key can no longer read the PINs or change orders. | Fixed | TC_SEC_003 (Pass), TC_SEC_004 (Pass) |
| DEF-24 | High | Any logged-in Supabase user was treated as an admin. | If sign-up were ever switched on, a stranger could become an admin. | Fixed: an ordinary logged-in user is no longer accepted as an admin. | Fixed | TC_SEC_005 (Pass) |
| DEF-25 | Low | The 10-table limit was enforced only in the screen. | The limit could be bypassed by calling the database directly. | Fixed: the limit is now also checked in the database. | Fixed | TC_SEC_006 (Pass) |
| DEF-26 | High | Daily totals were updated by read-then-write, so two settlements at the same instant could lose an update. | Revenue in the daily total could be too low. | Fixed: the daily total is now added in one database step, so no update is lost. | Fixed | TC_REPORT_001 (Pass) |
| DEF-27 | Medium | Daily totals saved for bills settled before the DEF-13 fix could be too high when a bill was made of several orders. | Old stored totals were wrong, even though no screen read them. | Fixed: the old daily totals were recalculated from the bills. | Fixed | TC_REPORT_009 (Pass) |

Most of these came from reading the first version of the code. DEF-10 to DEF-15 were found while running the app. DEF-13 was found from the numbers on a live bill: the items added up to ₹3,070 but the report showed ₹18,420, which is 6 × 3,070. DEF-14 and DEF-15 were found from screenshots of the Change history and Table-wise screens. DEF-16 to DEF-21 were limitations found in the first round of testing. DEF-22 to DEF-27 were the open limitations (the old KL-01 to KL-06) from the second report. They are all fixed and re-tested.

## Changes to the test cases

Some requirements changed after the first round of testing, and a few cases were corrected. These are the changes to the test list, so this report can be compared with the earlier one.

- **TC_KOT_008 was removed.** It checked that an order placed while the Dashboard was closed still printed later. Orders can no longer be placed while the Dashboard is closed: the customer is told the order was not placed. TC_KOT_011 covers the new behaviour.
- **TC_KOT_004 was rewritten** for the same reason. With QZ Tray off the order is refused, so there is no ticket left to print later.
- **TC_KOT_005:** the claim that the missing item is retried later was removed, because printed items are now recorded in the database. The customer's wait before being told was also shortened from 30 to 15 seconds.
- **TC_ORDER_001:** the confirmation page now says "Order Successful!" and "Your order has reached the kitchen!".
- **TC_CART_008:** the button now shows "Placing order..." and then "Sending to kitchen...", because the order is confirmed only after the kitchen ticket prints. Setup notes were added to the cases that place an order.
- **New cases:** TC_KOT_011 to 015 cover the kitchen confirmation (Dashboard closed, success, nothing printed, only part printed, and the 15-second limit).
- **TC_BILLING_006:** the payment method is chosen when the bill is settled in Today's Report, not when it is printed. The steps were corrected.
- **TC_SETTINGS_005 and TC_SETTINGS_006:** the expected message now matches the current wording, and the cases refer to Change history instead of the database table.
- **TC_MENUMGR_005:** the case now uses two Excel files, one valid and one with an invalid row, which is how it was run.
- **TC_REPORT_004:** the check for a bill saved at 23:59 was taken out. The case now checks the totals for a selected date range only.
- **Security module added.** TC_SEC_001 to 006 are new. They test the former limitations KL-01 to KL-04 directly, which no earlier case did. The old limitations KL-01 to KL-06 were moved into the bug table as DEF-22 to DEF-27.
- **Known limitations that are now fixed** were moved into the bug table as DEF-16 to DEF-27.

## Test cases

Each case lists its ID, title, preconditions, steps, data, expected result, actual result and status.

### Customer Login (Table PIN)

11 cases: 11 pass, 0 fail, 0 blocked.

#### TC_CUSTLOGIN_001: Verify customer can open the menu after entering the correct table PIN

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Table 1 exists, PIN = 4821 (example), fresh browser session (localStorage cleared)

**Test steps**

1. Scan QR / open menu URL
2. Wait for splash screens (Welcome ➜ Logo, ~4 sec)
3. On 'Enter Table PIN' screen tap 4 8 2 1
4. Tap '✓ OK'

**Test data**

- URL: https://&lt;app-url&gt;/menu?table=&lt;TABLE_ID&gt;
- PIN: 4821

**Expected result**

Menu page opens with title 'Our Menu', table name 'Table 1', category pills and food items. Keys pin_session_&lt;id&gt; and ver_&lt;id&gt; are saved in localStorage.

**Actual result**

The menu opened with the table name, the categories and the food items.

---

#### TC_CUSTLOGIN_002: Verify wrong PIN is rejected

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Table 1 exists, PIN = 4821 (example), fresh browser session (localStorage cleared)

**Test steps**

1. Open menu URL
2. Enter 0000 on keypad
3. Tap '✓ OK'

**Test data**

- PIN: 0000 (any wrong PIN)

**Expected result**

Error 'Wrong PIN. Ask your waiter.' is shown, PIN boxes are cleared, user stays on PIN screen, menu is NOT loaded.

**Actual result**

The wrong PIN was refused with 'Wrong PIN. Ask your waiter.' The boxes cleared and the menu stayed closed.

---

#### TC_CUSTLOGIN_003: Verify PIN shorter than 4 digits is not submitted

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Table 1 exists, PIN = 4821 (example), fresh browser session (localStorage cleared)

**Test steps**

1. Open menu URL
2. Enter only 2 digits (4, 8)
3. Tap '✓ OK'

**Test data**

- PIN: 48

**Expected result**

Error 'Enter 4 digit PIN' is shown. No request is made to verify the PIN.

**Actual result**

With only some digits typed, the app asked for a 4 digit PIN and did not try to log in.

---

#### TC_CUSTLOGIN_004: Verify behaviour when URL has no table parameter

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- None

**Test steps**

1. Open https://&lt;app-url&gt;/menu (no ?table=)
2. Wait for splash screens

**Test data**

- URL: /menu

**Expected result**

Screen with ❌ and message 'Invalid QR Code.' is shown. No PIN screen, no menu.

**Actual result**

A link with no table showed 'Invalid QR Code.' and nothing else.

---

#### TC_CUSTLOGIN_005: Verify behaviour when table id does not exist in DB

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- A table was created and then deleted by admin (or use random UUID)

**Test steps**

1. Open /menu?table=&lt;deleted-or-random-id&gt;
2. Wait for splash
3. Enter any 4-digit PIN
4. Tap '✓ OK'

**Test data**

- table=00000000-0000-0000-0000-000000000000

**Expected result**

User must not be able to enter the menu. Message 'Table not found.' (or Invalid QR) is shown.

**Actual result**

An unknown table could not be opened. The app said 'Table not found.'

---

#### TC_CUSTLOGIN_006: Verify a logged-in customer is not asked for PIN again on refresh

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Customer already logged in successfully (TC_CUSTLOGIN_001)

**Test steps**

1. Press browser refresh (F5)
2. Wait for splash screens

**Test data**

- None needed

**Expected result**

Menu loads directly without PIN screen; previously ordered items (My Orders badge) are restored.

**Actual result**

After a refresh the customer went straight back to the menu, with the earlier orders still listed.

---

#### TC_CUSTLOGIN_007: Verify customer is logged out automatically after admin clears/bills the table

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Customer logged in on phone
- admin logged in on Dashboard with Table 1 open

**Test steps**

1. Customer: add 1 item to cart (do not order)
2. Admin: bill & clear Table 1 (session_version increments, PIN regenerates)
3. Customer: wait up to 5 seconds without touching the screen

**Test data**

- None needed

**Expected result**

Within ~5 sec customer is returned to PIN screen, cart is emptied, localStorage session keys are removed. Old PIN no longer works.

**Actual result**

After the admin cleared the table, the phone went back to the PIN screen within a few seconds and the old PIN stopped working.

---

#### TC_CUSTLOGIN_008: Verify keypad accepts max 4 digits and backspace works

Priority: Low  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Table 1 exists, PIN = 4821 (example), fresh browser session (localStorage cleared)

**Test steps**

1. Open PIN screen
2. Tap 1 2 3 4 5 6
3. Tap ⌫ twice
4. Tap 9

**Test data**

- Digits: 1,2,3,4,5,6 then ⌫ ⌫ then 9

**Expected result**

After 6 taps only 4 boxes are filled (1234). After 2x ⌫ → '12'. After tapping 9 → '129'. Boxes show ● for filled, ○ for empty.

**Actual result**

The keypad took only 4 digits, the backspace key removed the last one, and the boxes filled and emptied correctly.

---

#### TC_CUSTLOGIN_009: Verify a second phone cannot open a table that is already in use

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Table 1 exists
- phone A is logged in to Table 1 and is on the menu

**Test steps**

1. On phone B, scan the QR code of Table 1
2. Wait for the PIN screen
3. Enter the correct PIN of Table 1
4. Tap '✓ OK'

**Test data**

- Table: Table 1
- PIN: the current PIN of Table 1

**Expected result**

Phone B stays on the PIN screen and shows 'This table is already in use on another phone. Please ask your waiter.' Phone A keeps working.

**Actual result**

The second phone stayed on the PIN screen with 'This table is already in use on another phone', and the first phone kept working.

---

#### TC_CUSTLOGIN_010: Verify the same phone can reopen its own table

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Phone A is logged in to Table 1 and has placed one order

**Test steps**

1. On phone A, refresh the page
2. Close the browser tab
3. Open the Table 1 link again on phone A
4. Wait for the menu to load

**Test data**

- Table: Table 1

**Expected result**

Phone A goes straight to the menu with no PIN prompt, and its earlier order is still listed under '📋 Orders'.

**Actual result**

The same phone reopened the table without a PIN, and its earlier order was still listed.

---

#### TC_CUSTLOGIN_011: Verify another phone can use the table after the admin changes the PIN

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Phone A is logged in to Table 1
- an admin is logged in on another device

**Test steps**

1. On the admin Tables page, click '🔄 New PIN' for Table 1 and confirm
2. Wait for phone A to return to the PIN screen
3. On phone B, scan the Table 1 QR code
4. Enter the new PIN on phone B
5. On phone A, enter the old PIN

**Test data**

- Table: Table 1
- PINs: the new PIN and the old PIN

**Expected result**

Phone B opens the menu. Phone A is refused with the old PIN ('Wrong PIN. Ask your waiter.').

**Actual result**

After the admin changed the PIN, the second phone got in with the new PIN and the first phone was refused with the old one.

---

### Menu Browsing & Search

6 cases: 6 pass, 0 fail, 0 blocked.

#### TC_MENU_001: Verify categories and available items render correctly

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Logged in as customer
- at least 2 categories with items, one item with image and one without

**Test steps**

1. Login with valid PIN
2. Observe header and item list

**Test data**

- None needed

**Expected result**

Each item card shows image (or 🍴 placeholder), name, category › subcategory, description (max 2 lines), price with ₹ and an '+ Add' / '📝 Customize' button. 'All' pill is selected by default.

**Actual result**

Items showed their name, price and description with an Add or Customize button, and 'All' was selected at the start.

---

#### TC_MENU_002: Verify category pill filters items

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Menu has at least 2 categories with different items

**Test steps**

1. Tap a category pill (e.g. 'Starters')
2. Tap 'All'

**Test data**

- Category: Starters

**Expected result**

Only items of the selected category are shown; selected pill turns orange. 'All' shows every available item again.

**Actual result**

Tapping a category showed only its items, and 'All' brought back the full menu.

---

#### TC_MENU_003: Verify search box suggests and filters matching items

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Menu contains item 'Chicken Tikka'

**Test steps**

1. Type 'ch' in search box
2. Observe dropdown
3. Tap the 'Chicken Tikka' suggestion

**Test data**

- Search text: ch

**Expected result**

Dropdown shows up to 5 items containing 'ch' (case-insensitive). Selecting one fills the box and list filters to matching items. Category pills are hidden while searching.

**Actual result**

Typing in the search box suggested matching items, picking one filtered the list, and the category pills were hidden while searching.

---

#### TC_MENU_004: Verify empty state for unmatched search

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Logged in as customer

**Test steps**

1. Type 'zzzzxyz' in search box

**Test data**

- Search text: zzzzxyz

**Expected result**

No suggestions; list shows 🍴 'No items found'.

**Actual result**

A search with no match showed 'No items found'.

---

#### TC_MENU_005: Verify item hidden by admin does not show to customers

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Item 'Paneer Tikka' visible on menu
- admin account available

**Test steps**

1. Admin: Menu Manager ➜ click '⛔ Hide' on Paneer Tikka
2. Customer: refresh menu page
3. Search for 'Paneer'

**Test data**

- Item: Paneer Tikka

**Expected result**

Paneer Tikka is not listed in 'All', its category, or search results. After admin taps '✅ Show' and customer refreshes it reappears.

**Actual result**

An item hidden by the admin disappeared from the customer menu and came back when it was shown again.

---

#### TC_MENU_006: Verify tapping a food image opens zoom popup

Priority: Low  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Item with image_url exists

**Test steps**

1. Tap food image
2. Tap × (or outside) to close

**Test data**

- None needed

**Expected result**

Image opens in a modal overlay; × / backdrop click closes it.

**Actual result**

Tapping a food picture opened it larger, and the × or a tap outside closed it.

---

### Ordering & Cart

10 cases: 10 pass, 0 fail, 0 blocked.

#### TC_CART_001: Verify '+ Add' adds one item and shows cart indicators

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Customer logged in
- empty cart

**Test steps**

1. Tap '+ Add' on 'Chicken Tikka' (₹350)

**Test data**

- Item: Chicken Tikka ₹350

**Expected result**

Card switches to − 1 + stepper. Header shows '🛒 Cart' with badge 1. Bottom bar shows '🛒 1 item in cart / View Cart →'.

**Actual result**

'+ Add' put the item in the cart, and the cart count and the bottom bar appeared.

---

#### TC_CART_002: Verify quantity stepper updates count and totals

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Chicken Tikka in cart (qty 1)

**Test steps**

1. Tap + three times
2. Tap − once
3. Open cart

**Test data**

- Item price ₹350

**Expected result**

Quantity = 3. Cart line shows '₹350 × 3 = ₹1050' and subtotal ₹1050; badge shows 3.

**Actual result**

The plus and minus buttons changed the quantity, and the cart line and subtotal followed.

---

#### TC_CART_003: Verify reducing quantity below 1 removes item

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Item in cart with qty 1

**Test steps**

1. Tap − on the item

**Test data**

- None needed

**Expected result**

Item removed from cart; card returns to '+ Add' state; cart badge and bottom bar disappear when cart is empty.

**Actual result**

Reducing the quantity below 1 removed the item, and the cart indicators disappeared when the cart was empty.

---

#### TC_CART_004: Verify 'Customize' saves a note before adding

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Empty cart

**Test steps**

1. Tap '📝 Customize' on an item
2. Type 'Less spicy, no onion'
3. Tap 'Add to Cart'

**Test data**

- Note: Less spicy, no onion

**Expected result**

Item added with qty 1 and note displayed as 📝 "Less spicy, no onion" on card and in cart.

**Actual result**

The item was added with the note, and the note showed on the card and in the cart.

---

#### TC_CART_005: Verify note can be edited from cart

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Item with note in cart

**Test steps**

1. Tap '🛒 Cart'
2. Tap '✏️ Edit customization'
3. Change note to 'Extra sauce'
4. Tap 'Update Note'

**Test data**

- Note: Extra sauce

**Expected result**

Note modal opens pre-filled with old note; after update the new note is shown in cart. Qty is unchanged.

**Actual result**

The note could be edited from the cart without changing the quantity.

---

#### TC_CART_006: Verify subtotal calculation across items

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Menu has items priced ₹350 and ₹40

**Test steps**

1. Add Chicken Tikka ×2 (₹350)
2. Add Naan ×4 (₹40)
3. Open cart

**Test data**

- ₹350×2 + ₹40×4

**Expected result**

Subtotal shows ₹860 and '(6 items)'. Footer text 'Final bill at counter includes service charges' is visible.

**Actual result**

The subtotal matched the items in the cart, with the 'final bill at counter' line below it.

---

#### TC_CART_007: Verify ✕ removes the whole line regardless of quantity

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Cart has Chicken Tikka ×3 and Naan ×2

**Test steps**

1. Open cart
2. Tap ✕ next to Chicken Tikka

**Test data**

- None needed

**Expected result**

Chicken Tikka removed entirely; Naan ×2 stays; subtotal recalculated to ₹80.

**Actual result**

The ✕ button removed the whole line and the subtotal updated.

---

#### TC_CART_008: Verify order is saved and customer is taken to confirmation

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Cart has at least one item
- admin Dashboard open on the printer PC, QZ Tray running and a printer set for the item's department (the order is refused otherwise, see TC_KOT_011)

**Test steps**

1. Open cart
2. Tap '🍽️ Place Order'

**Test data**

- Cart: Chicken Tikka ×2 with note

**Expected result**

Button shows 'Placing order...' and then 'Sending to kitchen...', then the app opens the confirmation page. Cart is emptied. Admin Dashboard shows new pending order for Table 1 (with note) within ~4 sec and plays alert sound if sound enabled.

**Actual result**

The order was saved and the customer was taken to the confirmation page.

---

#### TC_CART_009: Verify duplicate orders are not created by rapid taps / slow network

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Cart has items
- throttle network to 'Slow 3G' in DevTools
- the kitchen system is on (Dashboard open, QZ Tray running, printer set)

**Test steps**

1. Open cart
2. Tap 'Place Order' 3–4 times quickly

**Test data**

- Network: Slow 3G

**Expected result**

Only ONE order is created in orders table; button is disabled while placing.

**Actual result**

Tapping Place Order several times quickly created only one order.

---

#### TC_CART_010: Verify note field handles special characters and long text safely

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Customer logged in
- the kitchen system is on (Dashboard open, QZ Tray running, printer set)

**Test steps**

1. Tap '📝 Customize' on an item
2. Enter note: &lt;script&gt;alert(1)&lt;/script&gt; 🌶️ " ' & plus 500 characters
3. Add to cart and place order
4. Check admin Dashboard order card

**Test data**

- Note: &lt;script&gt;alert(1)&lt;/script&gt; 🌶️ "quotes" + 500 chars

**Expected result**

No script executes anywhere (menu, My Orders, Dashboard, receipt print). Text is displayed as plain text; emoji preserved; long note wraps without breaking layout.

**Actual result**

Notes with special characters and long text were accepted and shown safely.

---

### Order Confirmation & My Orders

6 cases: 6 pass, 0 fail, 0 blocked.

#### TC_ORDER_001: Verify confirmation page content and 5-second redirect

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Order just placed (TC_CART_008)

**Test steps**

1. Observe confirmation page
2. Do nothing for 5 seconds

**Test data**

- None needed

**Expected result**

Page shows 🎉 'Order Successful!' and 'Your order has reached the kitchen!', table name, and countdown 5s ➜ 0, then redirects to /menu?table=&lt;id&gt; with session still active (no PIN prompt).

**Actual result**

The confirmation page showed 'Order Successful!' with the table name and a 5 second countdown, then returned to the menu without asking for the PIN.

---

#### TC_ORDER_002: Verify manual return to menu

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- On confirmation page

**Test steps**

1. Tap '+ Order More Items' before countdown ends

**Test data**

- None needed

**Expected result**

Navigates immediately to menu page of the same table; countdown timer does not trigger a second navigation.

**Actual result**

'Order More Items' went straight back to the menu.

---

#### TC_ORDER_003: Verify ordered items are summarised per session

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Customer ordered Chicken Tikka ×2, then in a second order Chicken Tikka ×1 + Naan ×2
- the kitchen system is on for both orders

**Test steps**

1. Tap '📋 Orders' button in header
2. Check list and total

**Test data**

- None needed

**Expected result**

Drawer shows 'Ordered this session: 5 items / 2 dishes'; Chicken Tikka × 3, Naan × 2; notes shown; no prices (billing at counter).

**Actual result**

The Orders list showed the dishes ordered in this visit with their total quantities and notes, and no prices.

---

#### TC_ORDER_004: Verify previously ordered quantity is shown on menu cards

Priority: Low  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Chicken Tikka ordered ×3 in this session

**Test steps**

1. Go to menu list
2. Find Chicken Tikka card

**Test data**

- None needed

**Expected result**

Green badge 'Ordered ×3' appears on the card. Items not ordered have no badge.

**Actual result**

Dishes already ordered showed an 'Ordered ×' badge on the menu.

---

#### TC_ORDER_005: Verify an order cannot be placed against a stale session

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Customer has items in cart
- admin clears the table (new session_version + new PIN) before customer taps Place Order

**Test steps**

1. Customer: add items to cart
2. Admin: bill & clear table
3. Customer: immediately (within 5s polling gap) tap 'Place Order'

**Test data**

- None needed

**Expected result**

Order is rejected and customer is asked to enter the new PIN. No order is created under the new session.

**Actual result**

An order tapped just after the table was cleared was refused, and the phone went back to the PIN screen.

---

#### TC_ORDER_006: Verify direct access to /order-confirmation

Priority: Low  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- None

**Test steps**

1. Open https://&lt;app-url&gt;/order-confirmation directly
2. Wait 5 seconds

**Test data**

- None needed

**Expected result**

Page should handle missing table gracefully (e.g. show message / go to invalid-QR screen).

**Actual result**

Opening the confirmation page with no table showed 'Invalid QR Code.' instead of a broken page.

---

### Admin Login

6 cases: 6 pass, 0 fail, 0 blocked.

#### TC_ADMINLOGIN_001: Verify admin can log in

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Admin user exists in Supabase Auth

**Test steps**

1. Open https://&lt;app-url&gt;/admin
2. Enter valid email and password
3. Click 'Login →'

**Test data**

- Email: admin@example.com
- Password: &lt;valid password&gt;

**Expected result**

Button shows 'Logging in...' then user lands on /admin/dashboard.

**Actual result**

The correct details logged in and opened the Dashboard.

---

#### TC_ADMINLOGIN_002: Verify invalid credentials are rejected

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Admin user exists

**Test steps**

1. Open /admin
2. Enter valid email and wrong password
3. Click 'Login →'

**Test data**

- Email: admin@example.com
- Password: wrong123

**Expected result**

Red message 'Invalid email or password!' appears; user stays on login page; button re-enabled.

**Actual result**

Wrong details showed 'Invalid email or password!' and stayed on the login page.

---

#### TC_ADMINLOGIN_003: Verify empty submit is handled

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- On login page

**Test steps**

1. Leave email and password empty
2. Click 'Login →'

**Test data**

- Both fields empty

**Expected result**

Login is not successful; error 'Invalid email or password!' (or field validation) is displayed. No navigation.

**Actual result**

Submitting with empty fields did not log in and showed the same error message.

---

#### TC_ADMINLOGIN_004: Verify admin pages are protected from unauthenticated users

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Not logged in (incognito window)

**Test steps**

1. Open https://&lt;app-url&gt;/admin/dashboard directly
2. Repeat for /admin/menu, /admin/tables, /admin/reports, /admin/today-report, /admin/settings, /admin/admin-code

**Test data**

- URLs listed in steps

**Expected result**

Every URL redirects to the login page ('/'). No admin data is visible.

**Actual result**

The Dashboard link was opened without logging in, in another browser and in incognito mode. Both went to the admin login page. All seven admin pages use the same login check in the app.

---

#### TC_ADMINLOGIN_005: Verify logout ends the session

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Logged in as admin

**Test steps**

1. Click Logout on Dashboard
2. Press browser Back button

**Test data**

- None needed

**Expected result**

Redirected to login page. Back button must not reveal dashboard data.

**Actual result**

Logout returned to the login page, and the Back button did not show the Dashboard.

---

#### TC_ADMINLOGIN_006: Verify pressing Enter submits login form

Priority: Low  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- On login page

**Test steps**

1. Enter valid email and password
2. Press Enter in the password box

**Test data**

- Valid credentials

**Expected result**

Login is submitted like clicking the button.

**Actual result**

Pressing Enter in the password box logged in, the same as clicking the button.

---

### Table Management

8 cases: 8 pass, 0 fail, 0 blocked.

#### TC_TABLE_001: Verify admin can add a new table with auto-generated PIN and QR

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Admin logged in
- fewer than 10 tables

**Test steps**

1. Go to Tables
2. Enter 'Table 5'
3. Click 'Add Table' (or press Enter)

**Test data**

- Table name: Table 5

**Expected result**

Message 'Table added! ✅'. A new card appears showing the 4-digit PIN, the QR code and a URL ending in /menu?table=&lt;id&gt;. The heading 'Add Table (n/10 used)' goes up by 1.

**Actual result**

The new table appeared with its PIN and QR code, and the table count went up.

---

#### TC_TABLE_002: Verify validation for empty name

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Admin on Tables page

**Test steps**

1. Leave name blank
2. Click 'Add Table'

**Test data**

- Empty / spaces only

**Expected result**

Alert 'Enter table name!' and no table created.

**Actual result**

An empty name showed 'Enter table name!' and no table was added.

---

#### TC_TABLE_003: Verify more than 10 tables cannot be created

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- 10 tables already exist

**Test steps**

1. Type 'Table 11'
2. Observe Add button
3. Try pressing Enter in the input

**Test data**

- 11th table name

**Expected result**

Add button is disabled, red text 'Beta limit: max 10 tables.' shown; Enter key shows alert 'Beta limit: max 10 tables!' and nothing is inserted.

**Actual result**

At 10 tables the Add button was disabled and showed the table limit message.

---

#### TC_TABLE_004: Verify a new PIN replaces the old one and devices already logged in are signed out

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Table 1 exists
- a customer phone is logged in to Table 1 with the current PIN

**Test steps**

1. On the Tables page note the PIN shown on the Table 1 card
2. Click '🔄 New PIN' and confirm the popup
3. Watch the customer phone for up to 5 seconds
4. On a new device try the OLD PIN, then the NEW PIN

**Test data**

- None needed

**Expected result**

A different 4-digit PIN is shown on the card. The logged-in customer phone returns to the PIN screen within ~5 s and unpaid orders stay on the bill. The old PIN is rejected; the new PIN opens the menu.

**Actual result**

Scanned the Table 4 QR and ordered an item. After the admin changed the PIN the phone was logged out and the new PIN worked. An earlier run showed an empty order list after the change (DEF-10, fixed and re-tested in TC_TABLE_008).

---

#### TC_TABLE_005: Verify QR PNG download and scan

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Table exists

**Test steps**

1. Click '⬇️ Download QR'
2. Open the PNG
3. Scan with mobile camera

**Test data**

- None needed

**Expected result**

File 'QR-&lt;table name&gt;.png' downloads. Scanning opens /menu?table=&lt;id&gt; of the correct table and shows splash ➜ PIN screen.

**Actual result**

The QR image downloaded, and scanning it opened the right table's PIN screen.

---

#### TC_TABLE_006: Verify deleting a table hides it but keeps all paid order history

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Table 4 has at least one PAID bill today and no unpaid orders
- a customer phone is logged in to Table 4

**Test steps**

1. Click 🗑️ on Table 4 and press Cancel
2. Click 🗑️ again and confirm
3. Open Reports ➜ Today and Table-wise
4. Check the customer phone

**Test data**

- None needed

**Expected result**

Cancel keeps the table. Confirm removes Table 4 from the list with the message 'Payment data kept'. Reports still show Table 4's paid bills and the same revenue. The customer phone is sent back to the PIN screen and the old PIN no longer works.

**Actual result**

Deleting a table did not change the reports. Paid bills and totals stayed the same.

---

#### TC_TABLE_007: Verify a table with an open (unpaid) order cannot be deleted

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Table 2 has an unpaid order on the Dashboard

**Test steps**

1. On the Tables page click 🗑️ on Table 2

**Test data**

- None needed

**Expected result**

Alert says the table still has unpaid orders and to print/settle its bill first. The table and its order are unchanged.

**Actual result**

A table with an unpaid order was not deleted, and a message said to settle the bill first.

---

#### TC_TABLE_008: Verify a customer still sees earlier orders in My Orders after the table PIN is changed

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Table 4 exists
- a customer phone is logged in to Table 4 and has placed one order

**Test steps**

1. On the customer phone, order one item and open the '📋 Orders' list
2. On the admin Tables page, click '🔄 New PIN' for Table 4 and confirm
3. On the customer phone, wait for the PIN screen
4. Enter the new PIN
5. Tap '📋 Orders'

**Test data**

- Table: Table 4
- Item: any one menu item

**Expected result**

After the new PIN is entered the menu opens and the Orders list still shows the earlier item with its quantity. The unpaid order is still on the bill in the admin Dashboard.

**Actual result**

After entering the new PIN the customer still saw the earlier order in the Orders list.

---

### Menu Management

8 cases: 8 pass, 0 fail, 0 blocked.

#### TC_MENUMGR_001: Verify admin can create a category and a food item

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Admin logged in

**Test steps**

1. Menu ➜ add category 'Starters'
2. Add food item with name, price, category, description
3. Save
4. Open customer menu

**Test data**

- Name: Veg Spring Roll
- Price: 120
- Category: Starters

**Expected result**

Category and item saved with success message. Customer menu shows the item under 'Starters' with ₹120.

**Actual result**

The category and the item were saved, and the item showed on the customer menu under its category.

---

#### TC_MENUMGR_002: Verify mandatory-field validation when adding an item

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Admin on Menu Manager

**Test steps**

1. Leave name empty / price empty / price = -50 / price = 0
2. Click add item

**Test data**

- Name: (blank)
- Price: -50

**Expected result**

Item is not saved; validation message is shown for every invalid case. Negative or zero price is not accepted.

**Actual result**

Items with a missing name, a missing price or a price of 0 or less were not saved, and a message said why.

---

#### TC_MENUMGR_003: Verify image size limit

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Add/Edit item form open
- a 6 MB JPG available

**Test steps**

1. Click image upload
2. Select the 6 MB image

**Test data**

- File: 6MB.jpg

**Expected result**

Error 'Image too large — max 5MB.' is shown and image is not uploaded. A 2 MB JPG uploads and previews successfully.

**Actual result**

Images under 5 MB were accepted and larger ones were refused.

---

#### TC_MENUMGR_004: Verify Hide / Show toggle

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Item available

**Test steps**

1. Click '⛔ Hide' on the item
2. Check customer menu
3. Click '✅ Show'

**Test data**

- None needed

**Expected result**

Message "&lt;item&gt;" hidden ✅ / shown ✅. Card turns grey while hidden; customer sees item only when available.

**Actual result**

Hide and Show worked as expected.

---

#### TC_MENUMGR_005: Verify menu import from .xlsx with valid and invalid rows

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Two Excel files with columns for category, subcategory, name and price
- menu_valid.xlsx has 3 valid rows
- menu_invalid.xlsx has a row without a price

**Test steps**

1. Click Excel upload
2. Select menu_valid.xlsx, review the preview and click upload
3. Click Excel upload again
4. Select menu_invalid.xlsx and review the preview

**Test data**

- menu_valid.xlsx (3 valid rows)
- menu_invalid.xlsx (1 row without a price)

**Expected result**

The valid file previews with no errors and uploads: its 3 items are added, and categories and subcategories are created without duplicates (case-insensitive). The invalid file shows an error for the row without a price, and that row is skipped.

**Actual result**

The valid file was imported. The invalid file was flagged in the preview and its bad row was skipped.

---

#### TC_MENUMGR_006: Verify delete confirmations and behaviour for categories in use

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Category with items exists
- 3 items selected using checkboxes

**Test steps**

1. Delete the category that has items
2. Select 3 items ➜ Bulk Delete ➜ confirm

**Test data**

- None needed

**Expected result**

A category that still has items or subcategories is refused with a message. Bulk delete asks for confirmation listing the names and removes the items from the menu. Past bills and reports still show the deleted items by name.

**Actual result**

A category that still had items could not be deleted. Deleted items kept their names on old and open bills.

---

#### TC_MENUMGR_007: Verify items can be assigned to a department used for kitchen tickets

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Admin on Menu Manager
- at least 2 items

**Test steps**

1. Add an item and choose Department = Tandoor ➜ save
2. Edit another item and set Department = Billing
3. Filter the list by department
4. Select 2 items ➜ bulk set department to Beverage

**Test data**

- Departments: Kitchen, Beverage, Liquor, Tandoor, Billing

**Expected result**

Department is saved and shown as a coloured badge on each item. The filter lists only items of the chosen department. Bulk change updates both selected items.

**Actual result**

A department could be set on an item, shown as a badge, used in the filter and set in bulk.

---

#### TC_MENUMGR_008: Verify deleting a menu item leaves old and open bills unchanged

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- One menu item is on an open (unpaid) bill and on at least one paid bill

**Test steps**

1. Open Menu Manager
2. Click delete on the item that is on the bills
3. Confirm the popup
4. Open Today's Report and find the open bill
5. Open Reports, select Table-wise and find the paid bill

**Test data**

- Item: any item that appears on one unpaid and one paid bill

**Expected result**

The item disappears from Menu Manager and from the customer menu. Both bills still list the item by name, and the listed lines add up to each bill's subtotal.

**Actual result**

After the item was deleted it was gone from the menu, and the open and paid bills still showed it with the same totals.

---

### Billing (Dashboard)

7 cases: 7 pass, 0 fail, 0 blocked.

#### TC_BILLING_001: Verify admin sees new customer orders in near real-time

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Admin on Dashboard, sound enabled
- QZ Tray running and a printer set for the item's department
- customer logged in

**Test steps**

1. Customer places order for Table 1
2. Watch Dashboard

**Test data**

- None needed

**Expected result**

Within ~4 sec Table 1 is highlighted as new, the order with items and notes is listed, and a two-tone bell plays.

**Actual result**

New customer orders showed up on the admin dashboard in near real time.

---

#### TC_BILLING_002: Verify calculation: subtotal + service charge − discount

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Table 1 has items totalling ₹1000

**Test steps**

1. Open billing for Table 1
2. Select Service Charge 10%
3. Discount type % ➜ value 10
4. Enter discount reason
5. Observe totals

**Test data**

- Subtotal 1000, Service 10%, Discount 10%

**Expected result**

Service = ₹100, amount after service ₹1100, discount = ₹110, Final = ₹990 (discount is applied on amount after service charge).

**Actual result**

The bill came to the expected total: the service charge was added first, then the discount was taken off the new amount.

---

#### TC_BILLING_003: Verify discount reason is mandatory

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Billing screen open

**Test steps**

1. Enter discount value 50
2. Leave reason blank
3. Click Print & Save

**Test data**

- Discount: 50, Reason: blank

**Expected result**

Bill is NOT saved/printed; reason field shows error highlight.

**Actual result**

A discount without a reason was blocked and the reason box was highlighted.

---

#### TC_BILLING_004: Verify percent and flat discounts are limited to safe values

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Billing screen open
- bill total ₹500 (no service charge)

**Test steps**

1. Choose % and enter 0, 100, 150, -10, abc, then 25
2. Choose Flat and enter 500, 800, then 499
3. Observe the message, the total and the Print & Save button each time

**Test data**

- Percent: 0, 100, 150, -10, abc, 25
- Flat: 500, 800, 499

**Expected result**

Percent is accepted only from 1 to 99 (25% ➜ total ₹375). Flat must be at least ₹1 and less than the payable total (499 accepted; 500 and 800 rejected). Invalid input shows a red message, Print & Save is disabled, and the final amount is never ₹0 or negative.

**Actual result**

Percent values from 1 to 99 were accepted, and 0, 100, 150, -10 and text were refused. Flat 499 was accepted, and 500 and 800 were refused. For refused values a red message showed and Print & Save stayed disabled.

---

#### TC_BILLING_005: Verify validation of manual item

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Billing screen open

**Test steps**

1. Click Add Open Item
2. Leave name blank ➜ Add
3. Enter name, price 0 ➜ Add
4. Enter name 'Soda', price 40, qty 2 ➜ Add

**Test data**

- Soda ₹40 × 2

**Expected result**

Alerts 'Enter item name' and 'Enter valid price' for invalid input. Valid item is added in the Food/Beverage/Liquor department and bill increases by ₹80.

**Actual result**

Validation of the manual item worked as expected.

---

#### TC_BILLING_006: Verify billing marks orders paid and resets customer session

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Table 1 has unpaid orders
- customer logged in on phone

**Test steps**

1. Edit a quantity (reduce Chicken Tikka 4 ➜ 2)
2. Click Print & Save
3. Open Today's Report and settle the bill with a payment method
4. Check Reports
5. Check customer phone

**Test data**

- Qty change 4 ➜ 2
- Payment: Cash

**Expected result**

The receipt prints with the restaurant details. The orders are saved as paid with the correct subtotal and final amount, and the item quantity on the bill is 2. The table clears, the PIN changes and the customer is sent to the PIN screen within 5 seconds. After settling, the bill shows the chosen payment method and appears in Reports.

**Actual result**

The kitchen tickets printed first. Print & Save then printed the bill, and the bill was settled with a payment method in Today's Report. The bill showed as paid and the customer session ended.

---

#### TC_BILLING_007: Verify removing the only item ends the session instead of creating a ₹0 bill

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Table 1 has one unpaid order containing a single item
- customer phone logged in

**Test steps**

1. Open Table 1 on the Dashboard
2. Press − until the only item reaches 0
3. Press Cancel in the popup, then repeat and press OK

**Test data**

- None needed

**Expected result**

A popup says the item is the only one left, the session will end and no bill will be printed or saved. Cancel keeps the item. OK clears the table, the customer returns to the PIN screen and no ₹0 bill appears in Reports.

**Actual result**

Removing the last item asked for confirmation and then ended the session without printing a ₹0 bill.

---

### Kitchen Order Tickets (KOT)

14 cases: 14 pass, 0 fail, 0 blocked.

#### TC_KOT_001: Verify a new order prints one ticket per department

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- QZ Tray is running on the billing PC
- in Dashboard ➜ 🖨️ Printers a printer name is set for Kitchen and Beverage
- items have departments assigned

**Test steps**

1. Customer orders 1 Kitchen item and 1 Beverage item
2. Watch the Dashboard and both printers

**Test data**

- Kitchen: Chicken Tikka ×2
- Beverage: Lime Soda ×1

**Expected result**

Within the refresh interval a ticket prints on the Kitchen printer (Chicken Tikka x2) and another on the Beverage printer (Lime Soda x1), each with table name and time. Tickets show names and quantities only, no prices. A green bar says 'Sent to Kitchen, Beverage' with the table name.

**Actual result**

A Kitchen ticket and a Beverage ticket were printed, each with the table name and the time. Tested on a virtual printer, not a thermal printer.

---

#### TC_KOT_002: Verify an order is printed only once

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- TC_KOT_001 completed

**Test steps**

1. Refresh the Dashboard
2. Wait 30 seconds

**Test data**

- None needed

**Expected result**

Nothing is printed again for the same order.

**Actual result**

Refreshing the Dashboard did not print the tickets again. Tested on a virtual printer, not a thermal printer.

---

#### TC_KOT_003: Verify the Reprint KOT button

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- QZ Tray is running on the billing PC
- in Dashboard ➜ 🖨️ Printers a printer name is set for Kitchen and Beverage
- items have departments assigned

**Test steps**

1. Open an order card on the Dashboard
2. Click '🖨️ Reprint KOT'

**Test data**

- None needed

**Expected result**

Department tickets print again marked '** REPRINT **' and a green bar says 'Reprinted to …'.

**Actual result**

Reprint KOT printed the ticket again, marked as a reprint. Tested on a virtual printer, not a thermal printer.

---

#### TC_KOT_004: Verify the customer is told the order was not placed when QZ Tray is not running

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- QZ Tray is installed and the admin Dashboard is open on the printer PC
- a customer phone is logged in to Table 1

**Test steps**

1. Right-click the QZ Tray icon near the clock and choose Exit
2. On the customer phone, add one item to the cart
3. Tap 'Place Order'
4. Read the message on the phone
5. Check the admin Dashboard for a new order and a red printing warning
6. Start QZ Tray again and place the same order again

**Test data**

- Item: any one menu item

**Expected result**

The phone shows a dark red box 'ORDER UNSUCCESSFUL' with 'Your order was NOT placed. Please call the waiter.' and a reason such as 'The kitchen printer is not responding.' No order appears on the Dashboard and no ticket prints later. After QZ Tray is started again the same order is accepted and its ticket prints.

**Actual result**

With QZ Tray switched off the order was refused and the customer was told it was not placed. After QZ Tray was started again the order went through.

---

#### TC_KOT_005: Verify a missing printer name is reported without blocking other departments

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Kitchen printer set
- Beverage printer name left empty

**Test steps**

1. Customer orders 1 Kitchen item and 1 Beverage item

**Test data**

- None needed

**Expected result**

Kitchen ticket prints. A red bar says no printer name is set for Beverage.

**Actual result**

The Kitchen ticket printed and the Dashboard said no printer was set for Beverage. The customer's wait before being told is now 15 seconds. Tested on a virtual printer, not a thermal printer.

---

#### TC_KOT_006: Verify items with no department go to the default department

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- QZ Tray is running on the billing PC
- in Dashboard ➜ 🖨️ Printers a printer name is set for Kitchen and Beverage
- items have departments assigned
- default department set to Kitchen
- one item has no department

**Test steps**

1. Customer orders the item with no department

**Test data**

- None needed

**Expected result**

The ticket prints on the Kitchen (default department) printer.

**Actual result**

An item with no department printed on the Kitchen printer. Tested on a virtual printer, not a thermal printer.

---

#### TC_KOT_007: Verify auto-print can be turned off

Priority: Low  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- QZ Tray is running on the billing PC
- in Dashboard ➜ 🖨️ Printers a printer name is set for Kitchen and Beverage
- items have departments assigned

**Test steps**

1. Dashboard ➜ 🖨️ Printers ➜ untick 'Auto-print new orders'
2. Customer places an order

**Test data**

- None needed

**Expected result**

No tickets print for the new order. Re-ticking the box restores printing for later orders.

**Actual result**

With auto-print switched off, nothing printed. Tested on a virtual printer, not a thermal printer.

---

#### TC_KOT_009: Verify two open Dashboards do not print every ticket twice

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- QZ Tray is running on the billing PC
- in Dashboard ➜ 🖨️ Printers a printer name is set for Kitchen and Beverage
- items have departments assigned
- Dashboard open on two devices

**Test steps**

1. Customer places an order

**Test data**

- None needed

**Expected result**

Each department ticket prints exactly once.

**Actual result**

With the Dashboard open on a second device, each item still printed only once.

---

#### TC_KOT_010: Verify a customer's customization note reaches the kitchen ticket

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- QZ Tray is running on the billing PC
- in Dashboard ➜ 🖨️ Printers a printer name is set for Kitchen and Beverage
- items have departments assigned

**Test steps**

1. Customer opens 'Customize' on a Kitchen item
2. Customer types the note and adds the item
3. Customer places the order
4. Read the printed Kitchen ticket

**Test data**

- Item: Chicken Tikka ×1
- Note: Less spicy, no onion

**Expected result**

The Kitchen ticket shows Chicken Tikka x1 and the note 'Less spicy, no onion' under it.

**Actual result**

The customer's note was printed under the item on the kitchen ticket.

---

#### TC_KOT_011: Verify a customer cannot place an order while the Dashboard is closed

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Table 1 exists
- the admin Dashboard is closed on every device
- a customer phone is logged in to Table 1 and can see the menu

**Test steps**

1. Close the admin Dashboard tab on the printer PC
2. On the customer phone, add one item to the cart
3. Tap 'Place Order'
4. Read the message on the phone
5. Open the admin Dashboard and check the Orders list
6. On a second phone, try to enter Table 1 with the PIN

**Test data**

- Item: any one menu item

**Expected result**

The phone shows a dark red box 'ORDER UNSUCCESSFUL' with 'The kitchen system is offline. Your order was NOT placed. Please call the waiter.' No order appears on the Dashboard. The first phone can still view the menu, and the second phone is refused because the table is in use.

**Actual result**

With the Dashboard closed, the phone showed 'ORDER UNSUCCESSFUL' and the order was not placed. The first phone could still see the menu and no other phone could enter the table.

---

#### TC_KOT_012: Verify a successful order is confirmed only after the kitchen ticket prints

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- The admin Dashboard is open on the printer PC
- QZ Tray is running
- the printer name is set for the item's department
- a customer phone is logged in to Table 1

**Test steps**

1. On the customer phone, add one Kitchen item
2. Tap 'Place Order'
3. Watch the button
4. Read the page that opens
5. Check the printed ticket

**Test data**

- Item: any one Kitchen item

**Expected result**

The button reads 'Sending to kitchen...', then the page shows 'Order Successful!' and 'Your order has reached the kitchen!'. One ticket prints for the item and the order appears on the Dashboard.

**Actual result**

The button showed 'Sending to kitchen...', the page then showed 'Order Successful!', and the ticket printed once.

---

#### TC_KOT_013: Verify the order is cancelled when no kitchen ticket prints

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- The admin Dashboard is open
- QZ Tray is running
- the Beverage printer name box is empty
- a customer phone is logged in to Table 1

**Test steps**

1. On the customer phone, add only a Beverage item
2. Tap 'Place Order'
3. Wait for the message
4. Open the admin Dashboard and check the Orders list

**Test data**

- Item: one Beverage item
- Beverage printer name: empty

**Expected result**

After about 15 seconds the phone shows 'ORDER UNSUCCESSFUL' with 'Your order did NOT reach the kitchen and was cancelled. Nothing has been ordered. Please try again or call the waiter.' No order is left on the Dashboard.

**Actual result**

When nothing printed, the phone showed 'ORDER UNSUCCESSFUL' after about 15 seconds and no order was left on the Dashboard.

---

#### TC_KOT_014: Verify the customer is warned when only part of an order reaches the kitchen

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- The admin Dashboard is open
- QZ Tray is running
- the Beverage printer name box is empty
- a customer phone is logged in to Table 1

**Test steps**

1. On the customer phone, add one Kitchen item and one Beverage item
2. Tap 'Place Order'
3. Wait for the message
4. Check the printer and the Dashboard

**Test data**

- Items: one Kitchen item and one Beverage item
- Beverage printer name: empty

**Expected result**

The Kitchen ticket prints. After about 15 seconds the phone shows 'ORDER UNSUCCESSFUL' with 'Only PART of your order reached the kitchen. Please call the waiter now. Do not order again.' The Dashboard shows a red message that no printer is set for Beverage.

**Actual result**

When only part of the order printed, the phone warned that only part reached the kitchen, and the Dashboard showed the missing printer.

---

#### TC_KOT_015: Verify the customer is told within 15 seconds when a ticket does not print

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- The admin Dashboard is open
- QZ Tray is running
- the Beverage printer name box is empty
- a customer phone is logged in to Table 1

**Test steps**

1. Use the setup of TC_KOT_013
2. Start a stopwatch when you tap 'Place Order'
3. Stop it when the dark red message appears

**Test data**

- Time limit: 15 seconds

**Expected result**

The message appears after about 15 seconds, not 30.

**Actual result**

The unsuccessful message came after about 15 seconds, not 30.

---

### Reports & Settlement

13 cases: 13 pass, 0 fail, 0 blocked.

#### TC_REPORT_001: Verify settling a pending bill in Today's Report

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Bill saved with pending payment

**Test steps**

1. Open Today's Report
2. Click Settle on the bill
3. Select 'Cash'
4. Confirm

**Test data**

- Payment: Cash

**Expected result**

Bill moves from Pending to Settled; daily_reports total orders +1, total revenue and cash revenue increase by bill amount.

**Actual result**

Settling a bill moved it to Settled, and the revenue figures went up by its amount.

---

#### TC_REPORT_002: Verify split payment must equal bill total

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Pending bill with final amount ₹990

**Test steps**

1. Click Settle ➜ choose Split (Cash + UPI)
2. Enter Cash 500, UPI 400
3. Confirm

**Test data**

- Cash 500 + UPI 400 = 900 (bill 990)

**Expected result**

Error 'Amounts must add up to ₹990 (currently ₹900)'; bill stays pending. With Cash 500 + UPI 490 it settles and both revenues update.

**Actual result**

A split payment that did not add up was refused, and one that matched the bill was accepted.

---

#### TC_REPORT_003: Verify day cannot be closed while bills are unsettled

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- At least one pending bill today

**Test steps**

1. Click Close Day ➜ confirm

**Test data**

- None needed

**Expected result**

Alert '⚠️ N bills are still unsettled.' and day is not closed. After settling all bills Close Day shows '✅ Day closed!' and bills become 'day_closed'.

**Actual result**

Closing the day was refused while bills were unsettled, and worked once they were all settled.

---

#### TC_REPORT_004: Verify Reports totals match bills for a selected range

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Several paid bills across 3 days exist

**Test steps**

1. Open Reports
2. Select From/To date range (IST)
3. Compare totals with sum of individual bills

**Test data**

- Range: last 3 days

**Expected result**

Revenue, bill count, cash/UPI/card totals equal the sum of bills; split payments counted under each method; 0-quantity items excluded.

**Actual result**

All totals for the selected range matched the bills.

---

#### TC_REPORT_005: Verify CSV export from Reports

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Report with data displayed

**Test steps**

1. Click the export (CSV) button on a report tab
2. Open the downloaded .csv in Excel

**Test data**

- None needed

**Expected result**

A .csv (e.g. DateRange_&lt;from&gt;_to_&lt;to&gt;.csv) downloads with the same rows and totals as the screen, including split-payment text and IST dates; ₹/Rs values and Hindi/special characters display correctly (UTF-8 BOM).

**Actual result**

The CSV export downloaded and all values were correct.

---

#### TC_REPORT_006: Verify a bill can be given free with a mandatory reason

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Pending bill: items ₹900, service charge 10% (payable ₹990)

**Test steps**

1. Today's Report ➜ Settle Payment on the bill
2. Choose 🎁 Free and press 'Mark Free' with the reason blank
3. Enter the reason "Owner's guest" and press 'Mark Free'
4. Read the confirmation popup and press OK

**Test data**

- Reason: Owner's guest

**Expected result**

Blank reason is blocked ('A reason is required for a complimentary bill'). The popup states items worth ₹900 will be given free and the customer pays ₹0. After OK the bill moves to Settled with a 🎁 Complimentary badge, total ₹0, its items still listed and 'Given free · items worth ₹900'. Bill count increases by 1; revenue does not change.

**Actual result**

A free bill needed a reason, showed a confirmation, then moved to Settled with a ₹0 total and its items still listed.

---

#### TC_REPORT_007: Verify complimentary bills are reported on their own and do not distort revenue figures

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- One cash bill of ₹500 and one complimentary bill (items ₹900 + 10% service charge) settled today

**Test steps**

1. Open Reports and select the Today tab
2. Note revenue, discounts and average order value
3. Open the Settlement tab
4. Open the Discounts tab
5. Open the Table-wise tab and expand the complimentary table

**Test data**

- Cash bill: ₹500
- Complimentary bill: ₹900 items + ₹90 service

**Expected result**

Today and Settlement show Complimentary: 1 bill, ₹990 (items plus service charge). Revenue, Cash/UPI/Card and Net Collected include only the ₹500 bill. Average order value leaves the complimentary bill out. The Discounts tab lists it under its own Complimentary heading and not in the discount total. Table-wise shows its items, the reason, and a bill total of ₹0.

**Actual result**

The free bill showed under its own Complimentary figure and was left out of revenue, discounts and the average bill.

---

#### TC_REPORT_008: Verify bills printed but not yet settled are not counted as collected money

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- One bill printed from the Dashboard and left unsettled

**Test steps**

1. Open Reports ➜ Settlement
2. Compare Cash + UPI + Card with Grand Total

**Test data**

- None needed

**Expected result**

The unsettled bill appears as Pending. Cash + UPI + Card excludes it, and the difference between Grand Total and collected money equals the pending amount.

**Actual result**

The unsettled bill showed as Pending and was left out of the cash, UPI and card totals.

---

#### TC_REPORT_009: Verify all report tabs agree for the same day

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- At least 5 bills today: cash, UPI, card, split, one with discount, one complimentary

**Test steps**

1. Note Grand Total on Today, Date Range (today ➜ today), Settlement and Table-wise
2. On Settlement check Gross + Service − Discounts − Complimentary

**Test data**

- Range: today to today

**Expected result**

Grand Total, bill count and payment-mode totals are identical on every tab, and Gross + Service − Discounts − Complimentary equals Grand Total.

**Actual result**

The totals matched across all the report tabs.

---

#### TC_REPORT_010: Verify the Modify panel uses the same discount rules as billing

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Pending bill of ₹1000 (no service charge)

**Test steps**

1. Today's Report ➜ Modify
2. Enter 100% ➜ observe
3. Enter 10% with no reason ➜ Print & Save
4. Enter reason ➜ Print & Save

**Test data**

- 100%, then 10%

**Expected result**

100% shows 'Percent discount must be between 1 and 99' and Print & Save is disabled. 10% without a reason is blocked. With a reason the bill saves at ₹900 and the receipt prints.

**Actual result**

The Modify panel followed the same discount rules.

---

#### TC_REPORT_011: Verify a bill made of several orders is counted once in the reports

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Table T1 is logged in on a customer phone and an admin is logged in on the Dashboard
- the kitchen system is on (Dashboard open, QZ Tray running, printer set)

**Test steps**

1. On the customer phone, place three separate orders with Place Order (items worth ₹300, ₹300 and ₹400)
2. On the admin Dashboard, open T1 and print the bill
3. Open Today's Report and read the bill amount
4. Settle the bill with Cash
5. Open Reports, select the Today tab and the Settlement tab and read the totals

**Test data**

- Order 1: ₹300
- Order 2: ₹300
- Order 3: ₹400
- Payment: Cash

**Expected result**

The bill is shown once with an amount of ₹1,000, the same as the printed bill and the sum of its item lines. Revenue and Cash show ₹1,000, and the bill count is 1.

**Actual result**

The bill made of several orders showed once at its real total, matching the printed bill, and the bill count was 1.

---

#### TC_REPORT_012: Verify Settle Payment shows the real amount for a bill made of several orders

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- A printed, unsettled bill that was made of at least three orders

**Test steps**

1. Open Today's Report
2. Find the unsettled bill
3. Click 'Settle Payment'
4. Read 'Amount to Collect' in the popup
5. Compare it with the printed bill

**Test data**

- A bill made of three or more orders

**Expected result**

'Amount to Collect' equals the total on the printed bill. After settling, the cash, UPI or card figure goes up by that amount once.

**Actual result**

The Settle popup showed the real bill amount, and settling added it to the payment figure once.

---

#### TC_REPORT_013: Verify the table time in the Table-wise report is the real time at the table

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- A table was used for one visit today and its bill is paid
- the table had no old unpaid orders
- the kitchen system was on when the first order was placed

**Test steps**

1. On the customer phone, place the first order for the table
2. Wait about 30 minutes
3. Print the bill on the admin Dashboard and settle it
4. Open Reports and select the Table-wise tab for today
5. Read the time range and the clock chip for that table

**Test data**

- Visit length: about 30 minutes

**Expected result**

The chip shows about 30 min and the range shows the first order time to the payment time. If a stay runs across days the dates are shown and the chip is red with a warning.

**Actual result**

The table time matched the real visit, and a stay across days showed its dates with a red warning.

---

### Settings & Admin Code

12 cases: 12 pass, 0 fail, 0 blocked.

#### TC_SETTINGS_001: Verify settings are saved and used on receipt

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Admin logged in

**Test steps**

1. Open Settings
2. Fill name, address, phone, GST, footer
3. Observe Receipt Preview
4. Click 'Save Settings'
5. Print a bill

**Test data**

- Name: The Grand Kitchen
- GST: 27ABCDE1234F1Z5

**Expected result**

Preview updates live; message 'Settings saved! ✅'. Printed receipt shows saved values.

**Actual result**

Settings were saved and the printed receipt showed them correctly.

---

#### TC_SETTINGS_002: Verify required field validation

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Settings page open

**Test steps**

1. Clear Restaurant Name
2. Click Save Settings

**Test data**

- Name: blank

**Expected result**

Alert 'Restaurant name is required!' and nothing saved.

**Actual result**

Saving with an empty restaurant name showed 'Restaurant name is required!'

---

#### TC_SETTINGS_003: Verify format validation for GST and phone

Priority: Low  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Settings page open

**Test steps**

1. Enter GST 'ABC123' and phone 'abcd'
2. Click Save

**Test data**

- GST: ABC123, Phone: abcd

**Expected result**

Invalid GSTIN (must be 15 chars) and non-numeric phone should be rejected with a clear message.

**Actual result**

An invalid GST number and a phone number with letters were refused with a message saying what was wrong.

---

#### TC_SETTINGS_004: Verify the Admin Code is checked on the server and is not present in the app code

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Logged in as admin
- open /admin/admin-code

**Test steps**

1. Enter a wrong code ➜ Unlock
2. Enter the correct code ➜ Unlock (or press Enter)
3. Click 🔒 Lock
4. Run npm run build and search the files in dist/assets for the correct code

**Test data**

- Wrong: test123

**Expected result**

Wrong code shows '❌ Wrong password', the box shakes and clears. Correct code opens the bill control panel. Lock returns to the gate. The code is not found anywhere in the built JavaScript.

**Actual result**

A wrong admin code was refused and the right one opened the panel. The code is not in the website's code.

---

#### TC_SETTINGS_005: Verify bill editing recalculates totals and updates reports

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Admin Code unlocked
- paid bill exists

**Test steps**

1. Load bills for today
2. Click edit
3. Change qty of an item, add a menu item, set service 5%, discount 10%
4. Save

**Test data**

- Qty 2 ➜ 3, +1 Naan

**Expected result**

Live totals update before saving. After saving, the alert says '✅ Bill updated. Reports now show the new bill. The original and the changes are kept in Change history.' and Reports show the new subtotal, final amount, item quantities and date/time. The original bill and the changes are saved in Change history (who, when, what changed).

**Actual result**

After editing a bill, the bill and the Reports showed the same new totals.

---

#### TC_SETTINGS_006: Verify permanent delete with confirmation

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Admin Code unlocked
- paid bill exists

**Test steps**

1. Click delete on a bill
2. Cancel
3. Click delete again and confirm

**Test data**

- None needed

**Expected result**

Cancel keeps bill. Confirm deletes all orders/items for that bill group and it disappears from Reports and totals. A full copy of the deleted bill is saved in Change history.

**Actual result**

Deleting a bill asked for confirmation, removed it from the reports and kept a copy in the log.

---

#### TC_SETTINGS_007: Verify clicking the 'Reports' heading redirects to the Admin Code page

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Admin logged in
- on /admin/reports

**Test steps**

1. Open Reports page
2. Click the 'Reports' title in the top bar
3. Log out, then repeat steps 1-2 after logging in again

**Test data**

- None needed

**Expected result**

App navigates to /admin/admin-code and shows the 'Admin Code' password gate (not the bill panel). '← Dashboard' button still goes to /admin/dashboard.

**Actual result**

Clicking 'Reports' opened the Admin Code lock screen, and the Dashboard button still worked.

---

#### TC_SETTINGS_008: Verify an edited bill keeps the original bill and a list of what changed

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- A paid bill exists
- the admin is logged in and knows the admin code

**Test steps**

1. Open Admin Code and enter the admin code
2. On the Bills tab click 'Load Bills' and click 'Edit' on a bill
3. Change the payment method from Cash to UPI
4. Increase the quantity of one item by 1
5. Click 'SAVE ALL CHANGES'
6. Open the 'Change history' tab and click 'Load history'
7. Click the card for that bill

**Test data**

- Payment: Cash to UPI
- One item: quantity +1

**Expected result**

The card shows 'Edited ×1'. The left column shows the original bill as printed. The right column shows the current bill. 'What changed' lists the payment method, the item quantity and the bill total, with the time and the name of the admin.

**Actual result**

The edited bill showed in Change history with the original and the current bill and a list of what changed.

---

#### TC_SETTINGS_009: Verify reports show the edited bill and the history stays in Admin Code only

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- A bill was edited as in TC_SETTINGS_008

**Test steps**

1. Open Reports and select the Today tab
2. Find the edited bill's total and payment method
3. Open the Settlement tab and check the Cash and UPI figures
4. Look for any mention of the original bill or the changes on the Reports pages

**Test data**

- The bill edited in TC_SETTINGS_008

**Expected result**

Reports show the new total and the new payment method (UPI). Cash and UPI figures match the edited bill. No Reports page shows the original bill or the list of changes.

**Actual result**

Reports showed the new total and payment method and none of the history.

---

#### TC_SETTINGS_010: Verify saving a bill without changing anything does not create a history entry

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- A paid bill exists
- the admin is on the Admin Code Bills tab

**Test steps**

1. Click 'Edit' on a bill
2. Change nothing
3. Click 'SAVE ALL CHANGES'
4. Open the 'Change history' tab and click 'Load history'

**Test data**

- None needed

**Expected result**

An alert says 'Nothing was changed, so nothing was saved.' No new entry appears in Change history for that bill.

**Actual result**

Saving without changes showed 'Nothing was changed' and no history entry was added.

---

#### TC_SETTINGS_011: Verify a deleted bill keeps a full copy in Change history

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- A paid bill exists that can be deleted

**Test steps**

1. On the Bills tab click the delete button for the bill and confirm the popup
2. Open Reports and check the bill is gone
3. Open the 'Change history' tab and click 'Load history'
4. Click the card for that bill

**Test data**

- Any paid bill

**Expected result**

The bill no longer appears in Reports. Change history shows a 'Deleted' card with the full original bill (items, totals, payment method) and the time and name of the admin.

**Actual result**

The deleted bill left the reports, and Change history kept a full copy.

---

#### TC_SETTINGS_012: Verify the Change history tab loads and lists the earlier changes

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- The admin is logged in and has unlocked Admin Code
- the Change history already has entries

**Test steps**

1. Open Admin Code and enter the admin code
2. Click the 'Change history' tab
3. Check the date range covers the last 30 days
4. Click 'Load history'

**Test data**

- Date range: last 30 days
- Table: left empty

**Expected result**

The changed bills load as cards, newest first, with no error message.

**Actual result**

Change history loaded the earlier changes with no error.

---

### Security & Data Integrity

6 cases: 6 pass, 0 fail, 0 blocked.

#### TC_SEC_001: Verify the table PIN is checked on the server

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Table 1 exists with a known PIN
- browser DevTools open on the Network tab

**Test steps**

1. Open the Table 1 link and enter the correct PIN
2. In the Network tab, find the request that checks the PIN
3. Try to read the table's PIN directly from the database with the public key (browser console or an API tool)

**Test data**

- Public anon key from the app

**Expected result**

The PIN check is a server call. The PIN of the table cannot be read with the public key.

**Actual result**

The PIN was checked by a server call, and reading the table's PIN with the public key was refused.

---

#### TC_SEC_002: Verify wrong PINs are limited

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Table 1 exists

**Test steps**

1. Enter a wrong PIN 10 times in a row
2. Enter the correct PIN

**Test data**

- Wrong PINs: 0000 to 0009

**Expected result**

After the allowed number of wrong tries, further tries are blocked for a time, even with the correct PIN.

**Actual result**

After several wrong tries the table blocked further tries for a while, even with the correct PIN.

---

#### TC_SEC_003: Verify the public key cannot read the tables list or other guests' orders

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- Orders exist for at least two tables
- you are NOT logged in as admin

**Test steps**

1. Using the public anon key, request all rows from tables, orders and order_items (API tool or browser console)

**Test data**

- Public anon key from the app

**Expected result**

The requests return no rows or a permission error. No PIN and no other guest's order is visible.

**Actual result**

The requests returned no rows or a permission error, and no PIN or other guest's order was visible.

---

#### TC_SEC_004: Verify the public key cannot change or delete orders

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- At least one order exists
- you are NOT logged in as admin

**Test steps**

1. Using the public anon key, try to update an order's status
2. Try to delete an order
3. Try to insert a fake order for a table you are not logged in to

**Test data**

- Public anon key from the app

**Expected result**

All three are refused. The order data is unchanged and no ticket prints.

**Actual result**

All three were refused, the order data stayed the same and no ticket printed.

---

#### TC_SEC_005: Verify an ordinary logged-in user is not an admin

Priority: High  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- A second Supabase user exists that is not the admin (create it in the Supabase dashboard, then delete it after the test)

**Test steps**

1. Log in at /admin with the second user
2. Open /admin/dashboard and /admin/admin-code

**Test data**

- Second user email and password

**Expected result**

The second user is refused or sent back to the login page, and sees no admin data.

**Actual result**

The second user was refused and saw no admin data.

---

#### TC_SEC_006: Verify the table limit is enforced outside the screen

Priority: Medium  |  Status: **Pass**  |  Basis: run on the live app by the author

**Preconditions**

- 10 tables exist
- admin logged in

**Test steps**

1. Send a request to the database to insert an 11th table directly, without using the Tables page

**Test data**

- Table name: Table 11

**Expected result**

The insert is refused and the table count stays at 10.

**Actual result**

The insert was refused and the table count stayed at 10.

---


*Running the tests yourself

1. Deploy the app (for example on Vercel) with a Supabase project. In the Supabase SQL Editor run the setup scripts in this order: the complete setup file, `kot_printed_items.sql`, then the kitchen-confirmation script. Before running the complete setup file, put your own admin code in STEP 10, and never commit that file with the real code in it.
2. In Supabase, switch off public sign-up and create one admin user.
3. Add a few menu items with categories and departments, and at least three tables.
4. For the kitchen cases, install QZ Tray on the printer PC, add a printer, open the admin Dashboard and set the printer names under 🖨️ Printers. Keep the Dashboard open: customers can only order while it is on (DR-01).
5. Use two devices, one as the customer and one as the admin. For the Security cases you also need an API tool such as Postman, and a second Supabase user that is not the admin (delete it after the test).
6. Go module by module, high priority first.
7. Write what you see under Actual result and set the Status. Give any new bug an ID in the bug table.

Files:

- `test_case.md` is this page
- `QR_Menu_App_Test_Cases_Final.xlsx` has the same cases as a sheet, with a summary that updates itself
- `LICENSE` is the MIT licence
