---
name: travel-lookup
description: Read saved family trips, daily schedules, reservations, preferences, past trips or card benefits in Xingjian Travel.
---

Use read-only `travel_query` for recorded facts before giving personalized advice. Saved wishes use `travel_list_ideas` and supplier credits use `travel_list_credits`, both of which return directly. General travel knowledge and public price searches do not need the family account.

Poll asynchronous tasks with `travel_get_task`. Check the receipt, `unresolved`, `pending_confirmations` and `continuation` even after a completed turn. Ask only for missing information. Continue in the same `session_id` with a new `request_id`, reusing the old ID only for a retry of the same turn.
