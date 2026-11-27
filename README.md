# Amazon India Sales Dashboard

**Student:** Mokshil Shah  |  **Tool used:** Power BI

## 1. Project overview
A one-page management dashboard for Manoj to hand to his non-technical manager, Ravi. It shows sales, profit, products, order status, payment, fulfilment and state performance in one place so Ravi can judge business health without reading raw data.

## 2. Dataset
10,000 orders x 13 columns (Order_ID, Order_Date, Category, Product, Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR, Payment_Method, Fulfillment, Order_Status, Ship_State). Orders run from 01 Jan 2024 to 30 Aug 2026. The brief asked for: overall sales and profit with a monthly trend, category and top-10 product performance, order status with return/cancellation rates, and payment, fulfilment and state performance.

## 3. Data preparation
- Checks done: missing values (none), duplicate Order_IDs (none), data types (Order_Date converted from text to Date).
- Fields I created: Month-Year (for the trend), Net Sales (see below).
- How I treated cancelled and returned orders: TODO - state your approach (included in Total Sales vs excluded in Net Sales) and why.

## 4. KPI definitions
- Total Sales = SUM(Total_Sales_INR)
- Total Profit = SUM(Profit_INR)
- Profit Margin % = Total Profit / Total Sales
- Total Orders = DISTINCTCOUNT(Order_ID)
- Total Units Sold = SUM(Quantity)
- Average Order Value = Total Sales / Total Orders
- Return Rate % = Returned orders / Total orders; Cancellation Rate % = Cancelled orders / Total orders

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
(Numbers below are from the full dataset with no filters. Check them against your dashboard and rewrite in your own words.)
1. Total sales are about Rs 15.58 Cr with Rs 3.32 Cr profit, a margin of about 21.3%.
2. Electronics & Mobiles gives about 79% of all sales (Rs 12.36 Cr); Pantry & Groceries gives under 1%.
3. Of 10,000 orders, 8,147 were delivered, 868 are still shipped, 500 were cancelled (5.0%) and 485 returned (4.85%).
4. UPI is the most used payment method (4,972 orders, about 50%); COD is 1,458.
5. Maharashtra, Karnataka and Delhi are the top three states by sales.

## 7. Recommendations
1. TODO - e.g. a recommendation on category dependence, supported by finding 2.
2. TODO - e.g. an action on cancellations/returns, supported by finding 3.

## 8. How to use the dashboard
TODO - list your slicers (e.g. year, category, state) and what each filters.

## 9. Limitations
TODO - e.g. one dataset only, no customer or cost-breakdown data.
