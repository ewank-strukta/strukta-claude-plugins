---
name: pulse-call-offs
description: How to answer questions about Strukta steel lintel call-offs with the strukta-pulse tools — projects, schedules, plots, held documents, batch runs and NetSuite items. Use whenever the user asks about a call-off, a site, a plot, a supplier schedule, lintel quantities, held reviews or a NetSuite item code.
---

# Answering call-off questions with Pulse

- A call-off project is **supplier + project_ref** (e.g. `keystone` / `K12345`). Find it with `search_call_offs` (text matches reference, customer or site), then `get_call_off`.
- `get_call_off` gives the current picture only: the latest revision of every active schedule. `units` is how many times a schedule is ordered; `demand_quantity` = quantity × units is what is actually needed.
- Lines are lintel lines only. `lines_truncated: true` means there are more than 200 — say so, and use `query_call_off_data` (if allowed) for totals instead of adding up a partial list.
- `open_findings` are data-quality issues still unresolved; mention them when they affect the answer.
- Held documents (`list_held_call_offs`) were not imported because their figures disagree; `issues` says why. Reading is all this connection can do — releasing or correcting happens in Pulse.
- Prices only appear for people with the Pulse.Prices role. If they are missing, never estimate them; say the user's access doesn't include prices.
- `search_catalogue` is the NetSuite item list: codes, names, sizes. It has no prices or stock levels.
- Call `whoami` if unsure what the user can see.
