# Finding Where Shoppers Stop Before Paying

An end-to-end product analytics portfolio project analyzing 20.7 million shopping events from a cosmetics e-commerce shop to find where shoppers stop before paying (October 2019 – February 2020).

**Tools Used:** Python (pandas, NumPy, statsmodels), SQL (DuckDB), Google Sheets

**Methods / Metrics:** Data Cleaning, Bot Traffic Detection, Funnel Analysis, Cart Abandonment Rate, Conversion Rate (CVR), A/B Test Design, Product Requirements Document (PRD), Dashboarding

Sheets link:

https://docs.google.com/spreadsheets/d/11c0W-SSLIIAeyNaxCv6TSc8bmin1NmUxo-_UxP88hVE/edit?usp=sharing

---

## 📌 Business Overview

In five months, shoppers filled 932,328 carts in a cosmetics shop, but left 86% of them without buying. We follow each visit from product view to order to answer three questions:

1. At which step does the shop lose the most shoppers?
2. Which carts are left most often?
3. Do shoppers come back, and when should the shop remind them?

The goal is to help the product team decide which change to test first.

---

## 🗂️ Dataset

Access through:
[eCommerce Events History in Cosmetics Shop](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-cosmetics-shop) (Kaggle)

---

## 🧹 Before and After Cleaning

To start, we will have to choose one unit to analyze, because the raw data has one row for every click. We chose the session, which is one visit to the shop, because it:

- shows every step of one visit, from product view to cart to purchase
- lets us see if a cart was left or paid
- can be connected to the same shopper's next visits
- can be summed by day, so it fits in Google Sheets

We remove repeated rows, impossible prices, and visits that do not look human. The most important one is a group of 48,681 automated sessions from 1 to 8 October. They added the same product 2 or 3 times in less than 1 minute and then stopped. With them, the abandonment rate in October would be 89.2% instead of 86.3%.

| | Raw data | Clean data |
|---|---|---|
| **Rows** | 20,692,840 | 7,174 |
| **Columns** | 9 | 17 |
| **Files** | 5 monthly files | 1 file |
| **Sessions** | 4,535,941 | 4,432,846 |
| **Repeated rows** | 1,109,098 | 0 |
| **Period** | October 2019 – February 2020 | October 2019 – February 2020 |
| **One row is** | One click | One day, for one shopper type, cart value and cart size |

---

## 🖼️ Dashboard Preview

Final Dashboard:

<img width="1062" height="597" alt="image" src="https://github.com/user-attachments/assets/cb4b8038-ff2d-410d-b38b-b06cc80e1ef0" />


Access through:
https://docs.google.com/spreadsheets/d/11c0W-SSLIIAeyNaxCv6TSc8bmin1NmUxo-_UxP88hVE/edit?usp=sharing

---

### Key Insights

**From the data**
1. **Some traffic was not human.** 48,681 sessions from 1 to 8 October followed the same pattern, so we removed them.
2. **Checkout steps are not recorded.** We can see that a cart was left, but not if the shopper stopped at delivery or payment.
3. **Some purchases have no cart in the same visit.** This is 19% of orders (29,354 of 155,595). Shoppers can fill a cart in one visit and pay in another.

**Overall performance**

4. **Most visits have no cart.** Only 21% of sessions have a cart, and 3.5% end with an order.
5. **Most carts are left.** Shoppers left 86% of carts in the same session. The average of 50 studies is about 70% ([Baymard Institute](https://baymard.com/lists/cart-abandonment-rate)), but they count carts in different ways.
6. **Most left carts still have products in them.** This is true for 86% of left carts, so a reminder has something to show.

**By cart**

7. **One-product carts are the weakest.** Shoppers left 93% of them, compared with 78% of carts with 10 to 19 products. They are 43% of all left carts.
8. **Cheap carts are left more often.** The rate is 95% for carts under 5 and 77% for carts of 100 or more.

**By shopper**

9. **Returning buyers are worth more.** They made 16% of sessions but 31% of revenue.
10. **Returning buyers buy more often.** 6.4% of their sessions end with an order, compared with 3.0% for other shoppers.

**By time**

11. **Fast shoppers buy, slow shoppers leave.** Half of the people who buy in the same session pay within 15 minutes of the first cart, and 95% pay within 2 hours.
12. **Few shoppers come back.** Only 28% of left carts were followed by a purchase within 7 days. Most of these (60%) happened within 1 day.
13. **November was the best month.** It had the highest revenue and the highest Conversion Rate (CVR), 3.9%. The four days from 21 to 24 November made 22% of its revenue.
14. **February was the weakest month for buying.** The abandonment rate reached 87.4%, the highest of the five months, and the CVR fell to 3.2%, the lowest.

---

### Recommendations

| # | What to do | Why | How to check the result |
|---|---|---|---|
| 1 | **Record every checkout step** (address, delivery, payment) | We cannot see where shoppers stop after the cart | Share of shoppers who reach each step |
| 2 | **Test one reminder 2 hours after a cart is left** | 95% of same-session buyers have already paid by then | Share of shoppers who buy within 7 days |
| 3 | **Suggest one matching product in one-product carts** | 93% of these carts are left | Abandonment rate of one-product carts |
| 4 | **Show the delivery cost before checkout** | Extra cost is the most common reason in other studies | Share of carts that reach payment |
| 5 | **Save delivery details and past orders** | Returning buyers are 16% of sessions but 31% of revenue | CVR of returning buyers |
| 6 | **Prepare early for the end of November** | Four days made 22% of November revenue | Revenue and abandonment rate on these days |
| 7 | **Block or label automated traffic** | It raised the October rate by 3 points | Number of sessions with the same pattern |

---

## 🗂️ Project Structure

```
Finding-Where-Shoppers-Stop-Before-Paying/
├── README.md
├── Data Cleaning_Finding Where Shoppers Stop Before Paying.ipynb   # Data cleaning in Python and SQL
├── Cosmetics_Shop_Sessions_Cleaned.csv                             # Clean data, 7,174 rows
├── cleaning_log.csv                                                # Data issues and actions
├── cosmetics_shop_data_dictionary.xlsx                             # Meaning of each column
├── PRD and AB Test_Cart Reminder                                   # Product idea based on the insights
```

---

## 👤 Author

**Darrel Christofer**
*(www.linkedin.com/in/darrel-christofer / christoferdarrel@gmail.com)*
