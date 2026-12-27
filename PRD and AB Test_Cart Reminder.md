# Cart Reminder: Product Requirements Document (PRD) and A/B Test Plan

A product idea based on the [data analysis](README.md). This is a portfolio draft, so no shop has built or tested it.

---

## 1. Problem

Shoppers left 86% of 932,328 carts without buying in the same session. Only 28% of left carts were followed by a purchase within 7 days.

## 2. Solution

Send **one notification 2 hours after a shopper leaves a cart**. It shows the product and opens the cart directly.

We choose 2 hours because 95% of the people who buy in the same session have already paid by then.

## 3. Target User

Shoppers who left at least one product in the cart and did not buy within 2 hours. From 15 January to 14 February 2020, this was 77,707 shoppers, and 11.7% of them bought within 7 days without a reminder.

## 4. Requirements

| # | Requirement | Priority |
|---|---|---|
| 1 | The cart stays saved for 30 days | Must have |
| 2 | One reminder after 2 hours, only if there was no purchase | Must have |
| 3 | At most one reminder per shopper in 7 days, and none between 21:00 and 08:00 | Must have |
| 4 | Only for shoppers who agreed to get notifications | Must have |
| 5 | The app records when a cart is left, and when a reminder is sent, opened, and followed by a payment | Must have |
| 6 | The cart shows the delivery cost | Should have |

**Not in this version:** discounts and changes to the checkout page.

## 5. A/B Test

An A/B test shows two versions to two random groups at the same time, so we can see if the reminder caused the result.

| | |
|---|---|
| **Group A** | No reminder |
| **Group B** | One reminder after 2 hours |
| **Split** | 50/50, random, by user ID |
| **Main metric** | Share of shoppers who buy within 7 days |
| **Warning metric** | Share of shoppers who turn off notifications |
| **Size** | 16,856 shoppers per group, to see an increase of 1 point (95% confidence, 80% power) |
| **Time** | 21 days: 14 days to collect shoppers and 7 days to wait for purchases |

The test takes longer if many shoppers did not agree to get notifications.

## 6. Decision

| Result | What we do |
|---|---|
| Group B is at least 1 point higher, and the p-value is below 0.05 | Build it for everyone |
| Group B is higher, but by less than 1 point or not significant | Try another time or message |
| Group B is the same or lower, or notifications turned off rise by more than 1 point | Stop |

## 7. Risks

- **Annoying reminders:** we send only one and watch how many shoppers turn off notifications.
- **Wish lists:** some shoppers only save products, so we measure purchases, not opened reminders.
- **Automated traffic:** we remove sessions with the pattern that we found in October.
