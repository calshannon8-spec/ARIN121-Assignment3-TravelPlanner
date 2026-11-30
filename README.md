# ARIN121 Assignment 3 Travel Planner

This repository contains the system prompt for a travel planner that runs in Google AI Studio Playground. The planner can build a day-by-day itinerary or help a traveller choose between destinations. Assignment 3 adds the activity menu, destination comparison and activity switching.

## Get started

1. Open [`system-prompt.md`](system-prompt.md), select **Raw**, and copy the complete prompt.
2. Start a new Google AI Studio Playground chat and paste the prompt into **System instructions**.
3. Send "Can you help me plan a trip?" to see the menu.

## Choose an activity

| Menu option | What it does |
|---|---|
| **1. Build an itinerary** | Creates a day-by-day plan for a destination you have chosen. |
| **2. Compare destinations** | Weighs two or three places and helps you choose one. |

Reply with **1** or **2**, type the activity name, or use your own words. A clear request, such as "Help me choose between Lisbon and Porto", starts the activity without showing the menu.

### Build an itinerary

1. Give a destination, trip length and number of travellers. You can also add dates, interests, transport preferences and a budget.
2. Check the trip summary, then confirm or correct it.
3. Receive morning, afternoon and evening activities. Each day with an outdoor activity includes an indoor rain alternative.

If your budget uses a different currency from the destination, the prompt asks for estimates in both currencies and an assumed exchange rate.

### Compare destinations

1. Name two or three destinations and at least one priority, such as food, museums or limited walking. If you have no priorities, the planner uses default ones and labels them as assumptions.
2. Review the comparison and provisional recommendation, then answer one follow-up question.
3. See how your answer affects the comparison and get a final recommendation. If the result is still tied, the planner explains what each place suits best and leaves the choice to you.

The comparison ends with an offer to build an itinerary. The planner waits for your request before starting one.

## Switch, return to the menu or stop

- **Switch:** Ask in your own words, such as "Could you map out our days in Lisbon instead?" Relevant details for the same trip carry forward. You still confirm the trip summary before getting a first itinerary.
- **Return to the menu:** Say "menu". Choose the same activity to continue where you paused.
- **Stop:** Say "stop" to end the activity without starting another.

## Limits

- If a place name is ambiguous, such as Kingston, the planner asks which one you mean.
- The planner only helps with travel. It cannot make bookings or payments, and it cannot confirm live prices, availability or weather.
- Costs and exchange rates are estimates. Check opening hours, prices and accessibility with the official provider.
- Trip details carry forward only within the same chat. Responses can vary, so check each plan before using it.

## Version history

The original Assignment 2 prompt is saved in the commit **Preserve Assignment 2 starting prompt**. The Assignment 3 changes were developed on the `conversational-features` branch. To compare versions, open `system-prompt.md` and select **History**.
