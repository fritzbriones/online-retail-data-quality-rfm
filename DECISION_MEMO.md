# Decision Memo: Customer Priorities and Peak-Season Planning

**To:** Sales, account-management and operations leads · **Based on:** cleaned UK online retail data, Dec 2010 – Dec 2011, in this repository · **Prepared:** November 2026

## Decision needed
Which customers should the business protect or win back, and when should it prepare stock and cash?

## Recommendation
1. **Protect the 941 "Champions"** with dedicated account management.
2. **Run a win-back campaign for the 657 lapsed regulars ("At risk"),** with a random hold-out group so its real effect can be measured.
3. **Plan stock and cash for September–November** from August.
4. **Add an order-quantity check** at order entry.
5. **Capture a customer ID on every order.**

## Expected impact
| Action | Figure | Basis |
|---|---|---|
| Protect Champions | £5.53M at stake (66.8% of net revenue) | Current revenue from 22% of customers |
| Win back lapsed regulars | about **£47K** if 1 in 10 return at their median spend (£710) | Scenario, a conservative floor, not a forecast |
| Peak planning | Sep–Nov = 38% of the year's net revenue; November = 2.6× the Feb–Apr average | One season of data |
| Customer IDs | 15% of sales currently cannot be used for CRM | 25% of lines have no ID |

## Evidence
Net revenue £9.77M after £0.48M of cancellations; RFM segments built on **net** spend; every cleaning step logged in `cleaning_report.json`.

## Costs and risks
- Campaign and account-management costs are not in the data, and figures are revenue, not profit.
- The seasonal peak is based on one year.
- RFM segments are relative to this customer base.

## Next step
Run the win-back campaign as a randomised test (contact a random 80% of lapsed regulars, hold out 20%), and measure incremental orders and revenue after 60 days.
