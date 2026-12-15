# Project notes

## Linden Table Event Desk

A restaurant coordinator changes a request from 32 guests to 40. The menu stays the same. A useful assistant must remember that choice, update the headcount and recalculate both the quote and the deposit.

I separated handbook retrieval from arithmetic. The assistant looks up the relevant rule, while a calculator handles the numbers. For bilingual questions I check whether the English and German versions retrieve the same policy.

One failure taught me why the source matters. A menu policy can explain how to handle dietary requests without listing a single ingredient. In that case the assistant should ask the kitchen to confirm the dish. A high similarity score cannot establish what is in the food.

## Interview Coach

I built a restaurant manager interview practice tool with a web walkthrough and a Python lab for comparing five prompt designs.

My review question is whether each piece of feedback can be traced to something the candidate actually said. For example, if a candidate describes reorganising a shift but gives no result, a useful follow-up asks what changed. It should leave out any invented time savings.

A next step is to run the same fixed answers through the exact prompt used in the interface and compare the scores with independent human reviews.
