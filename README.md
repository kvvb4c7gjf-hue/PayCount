# PayCount

**Your PayCount data stays on your device.** PayCount stores your expense
records and app settings locally and does not upload them to our servers. If you
choose to export your data or use device backup services, those services handle
the exported or backed-up copy under their own privacy policies.

PayCount helps you track income and expenses with manual transactions,
monthly totals, selectable display currency, and an iOS Shortcut action for
logging Wallet transactions.

Transactions with the `split` label are highlighted in transaction lists with
a **Split** marker. Hidden transactions do not display the marker until their
information is shown again.

## Appearance

PayCount follows the device appearance until you change **Settings → Dark
mode**. Your choice is saved on the device, with a circular wipe between modes.
The wipe is skipped when reduced motion is enabled.

## Log Wallet transactions with Shortcuts

On iOS 17.2 or later:

1. Install and open PayCount once so iOS registers its Shortcut action.
2. In Shortcuts, create a Personal Automation using the **Transaction** trigger
   and select the Wallet cards to monitor.
3. Choose **Run Immediately**, then add the **Log Apple Pay Transaction**
   PayCount action.
4. Pass the trigger's **Amount**, **Merchant**, and **Card or Pass** values to
   the corresponding PayCount action parameters.

The action records the transaction in the background. PayCount imports queued
transactions the next time it is opened or returns to the foreground. Entries
are saved as expenses in the currently selected PayCount currency; a negative
amount is recorded as income in the **Refunds** category. No currency
conversion is performed, so the PayCount currency should match the transaction
currency.

Wallet transaction automations are provided by iOS and depend on the card and
transaction being available to that trigger. They do not give PayCount direct
access to Apple Pay or card account data. The card or pass is shown on the
transaction when Shortcuts supplies it; it can also be edited in the transaction.
PayCount cannot determine the card when that information is not supplied.

Enter or edit a shop name in the **Merchant** field of a transaction.

## Spending by card

On the home screen, tap **This month** or its arrow to select the current month
or one of the previous five months. The summary updates to that month, and the
transaction list scrolls to it. Savings goal information and notices continue
to refer to the current month; savings goals are shown only when the current
month is selected.

Tap the card-shaped monthly summary to choose a card from recorded transactions.
The summary shows that card's expenses for the selected calendar month, and the
home transaction list shows only transactions associated with that card. Select
**All transactions** to restore the full list, or **No card information** for
manual transactions and imports without a card. The overall income, expenses,
and balance include all transactions in the selected month, while savings goals
and notices remain based on the current month.

Cards are grouped by the Card or Pass text received from Shortcuts or edited
on a transaction. PayCount cannot identify distinct cards if Shortcuts gives
them the same name, and cards without recorded transactions are not listed.
Monthly card expenses include future-dated and hidden transactions, consistent
with the home monthly totals; refunds are income and are not deducted. Card
names can still appear in the selector even when their transactions are hidden.

## In-app notices

The home screen shows notices based on transactions recorded for the current
month through today, including manual entries and imported Wallet transactions:

- If spending on alcohol or cigarettes exceeds 10% of recorded income, a health
  notice appears. No notice is shown when no income has been recorded. You can
  turn this notice off in **Settings → Notifications about healthy choices**.
- If spending on lottery or gambling exceeds 100 in your selected currency, a
  gambling notice appears. No currency conversion is performed.
- From the 15th of the month, a reminder appears if no income transaction in
  the **Salary** category has been recorded for that month.
- A pop-up appears once per month when expenses reach 85% of recorded income.
  It requires income to be recorded and includes transactions through today.
- Set an optional **Monthly expense limit** in Settings. A separate in-app
  pop-up appears once per calendar month when expenses through today exceed
  the limit, including hidden and imported transactions. Income is not
  deducted. Clear the setting to disable it. The limit uses the selected
  currency, without conversion if the currency changes.

The spending notices match the words `alcohol`, `cigarette`, `cigarettes`,
`lottery`, `lotteries`, and `gambling` (case-insensitive) in transaction
categories, merchants, labels, or notes. Add a matching description when needed:
Wallet imports do not identify purchased items automatically. Notices are
shown in the app, not as device notifications.

## Manage categories

In **Settings → Categories**, touch and hold a category or drag its handle to
reorder it. Use the delete button to remove it from the selection list. Expenses and income have separate
category lists, each of which must retain at least one category. Removed
categories remain on existing transactions and recurring rules.

## Export your data

In **Settings → Export data**, share or save a CSV spreadsheet containing
transactions, recurring rules, savings goals, categories, labels, currency, the
monthly limit, and the health notice setting, including card or pass details and
the visibility status of transactions.
The export is generated on your device and is shared only when you choose a
destination.

## Hide transaction information

Open a transaction and use **Hide information** to hide its merchant, category,
date, label, card, and note in transaction lists while keeping the amount visible and
included in totals. To reveal it again, open the hidden transaction and choose
**Show information**. Opening it displays its details. This setting applies to
that transaction only and is saved on your device.

This is not a security lock: anyone using the app can reveal the details without
authentication. Month headings, search, category and label breakdowns, and CSV
exports may still reveal information about hidden transactions. CSV exports
contain the full transaction details.
