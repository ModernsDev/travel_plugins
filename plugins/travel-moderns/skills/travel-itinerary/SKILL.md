---
name: travel-itinerary
description: Plan, create or change a formal family trip in Xingjian Travel, including time windows and schedule conflicts.
---

Read the affected days, bookings and versions with `travel_query`. Keep tentative plans in chat. Use `travel_create_trip` only for an explicit request to create a trip.

For a local edit propose a versioned `PATCH /trips/{id}/itinerary` with only affected dates or time windows. Never send empty days or replace the whole plan for a partial edit. Preserve bookings and unspecified content. Call `travel_propose_change` then `travel_execute_change` without another approval.

Poll `travel_get_task` to a terminal state. Check read-back, `changes`, `unresolved`, `pending_confirmations` and `continuation`. Resume the original tool with the same `session_id` and a new `request_id` for a follow-up. Check unknown outcomes before retrying the original request ID. Report all actual changes and gaps.
