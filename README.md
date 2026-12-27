# Finding Where Shoppers Stop Before Paying
An end-to-end product analytics project analyzing 20.7 million shopping events from a cosmetics e-commerce shop (October 2019 – February 2020)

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
[eCommerce Events History in Cosmetics Shop](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-cosmetics-shop) (Kaggle), collected by [REES46 Marketing Platform](https://rees46.com)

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

