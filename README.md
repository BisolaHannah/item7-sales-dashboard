
# Item 7 Sales and Profitability Dashboard

An independent Power BI portfolio project analysing sales, costs, commissions and margins for a Nigerian food chain. The data is **synthetic**, and the project is not affiliated with any real company.

## Business question
Which branches, channels and menu items make money, and where is the business losing it?

## Dashboard
![Overview](images/dashboard.PNG)
![Insights](images/Insights&recommendation.PNG)

## Data (5 tables)
orders, order_lines, branches, menu_items, channels

## What I did
1. **Profiled the data.** Found duplicates (60 orders, 80 lines), 3+ date formats, 17 channel spellings, 11 status spellings, money stored as text, impossible quantities and delivery times, orphan lines, unknown items and invalid branch codes.
2. **Cleaned in Power Query.** Standardised text, converted money, mapped categories, set impossible values to null and flagged inconsistent amounts instead of deleting rows.
3. **Modelled.** Star schema: orders and order_lines facts, with branches, menu_items, channels and a Date table.
4. **Built DAX measures.** Revenue, Cost, Commission, Contribution Profit and Margin, plus "known cost" versions.
5. **Designed in Canva** and built the dashboard in Power BI.

## Key findings
- In-store brings about 71% of profit at a margin of about 57%.
- Chowdeck's margin is 37.4% because of its 18% commission.
- Lekki and Ikeja lead on profit. Family Combo Box has the weakest margin (33.6%).

## Limitations
- 2 menu items have no recorded cost, so profit and margin exclude them.
- "Contribution profit" is before rent, staff and utilities.
- December is incomplete, and 10 orders carry impossible 2027 dates.

## Files
`data/` raw CSVs · `powerbi/` report, Power Query code and DAX · `design/` Canva backgrounds
