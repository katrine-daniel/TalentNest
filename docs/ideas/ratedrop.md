# RateDrop

> Watches hotel rates after a booking is confirmed. If the same room drops in price before the free-cancellation deadline, it alerts ops to rebook, saving the agency money on every booking.

## Problem

A travel agency books a hotel for ₹8,000. Before check-in, the same room, meal plan and cancellation terms become available for ₹6,500. Nobody re-checks the rate, so the agency loses ₹1,500. Across hundreds of bookings a month, that adds up to lakhs.

## What it does

- Re-checks the rate of every confirmed booking until its free-cancellation deadline.
- Matches like for like: same hotel, room type, meal plan and cancellation terms.
- Alerts ops when the rate drops: "Rebook and save ₹1,500. Free cancellation ends tomorrow."
- Shows a savings dashboard: "₹2.4 lakh saved this month."

## End goal

Higher margin for the agency without new customers, with money saved on every booking.

## Why it is different

- **Not an LLM wrapper:** The core is rate matching, cancellation rules and supplier API polling.
- **Not an email service:** The output is money saved, not a notification.
- **Moat:** Price history builds up over time (for example, "this hotel gets cheaper 5 days before check-in"). That data can't be copied.
- **Easy to prove value:** One number for the owner: how much was saved this month.

## Open questions (validate first)

1. How often do rates drop after booking? Check the last 20–50 bookings.
2. Can the TBO API (and other suppliers) be queried again for the same room and terms? Do their terms allow it?
3. Who rebooks today, and how long does it take?
4. How are cancellation and rebooking costs handled (supplier fees, client invoices)?

## MVP

1. Import confirmed bookings (CSV or a manual form): hotel, dates, room, meal plan, rate, cancellation deadline.
2. A daily re-check of rates for one supplier (TBO).
3. A list of bookings where the rate has dropped, with the saving and the deadline.
4. A total of how much was saved.

## Next step

Ask the ops colleague: "Of last month's 20 bookings, how many dropped in rate afterwards?" If even 3–4 did, the idea is worth building.
