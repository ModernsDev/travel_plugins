---
name: travel-credits
description: Look up, record or correct supplier-issued travel credits in Xingjian Travel, including balances, restrictions and deadlines.
---

Search `travel_list_credits` by holder and supplier. Deduplicate against the source. Unverified imports and expected settlements cannot establish an available balance. Never add settlement amounts to credit balances. Distinguish travel-by from book-by deadlines.

Use `travel_save_credit` separately for each original traveler. New records require `owner_id`, `provider`, `code`, `original_amount`, `remaining_amount`, `currency` and `evidence`. Corrections require `credit_id`, current `version` and evidence. Include known restrictions and deadline type. Verify the direct receipt. If the outcome is unknown, check records first and reuse `request_id` for the same request. Redemption and transfer require a separate authorized supplier capability.
