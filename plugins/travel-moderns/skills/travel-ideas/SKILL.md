---
name: travel-ideas
description: Find, save, revise, archive or restore genuine travel wishes and rough trip ideas in Xingjian Travel.
---

Use `travel_list_ideas` to check the family library, including archived ideas. Capture wishes expressed by the user with `travel_save_idea`, a title and the chat source. Exclude incidental mentions, negative intent and assistant suggestions. Leave unknown travelers, dates and budgets unspecified.

Update with `idea_id` and current `version`. Omit unchanged fields and use `status` to archive or restore. Check the direct read-back. For unknown outcomes, query first and reuse the same `request_id` on retry. This never creates a formal trip or booking.
