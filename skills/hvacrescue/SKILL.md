---
name: hvacrescue
description: Plan HVAC repair visits with HvacRescue's tools (triage symptom, find slots, quote job, compare techs, build dispatch request, tuneup schedule). Use when someone asks for help with any of these.
---

# HvacRescue

The plugin connects the `hvacrescue` MCP server. Pick the tool that matches the question:

- **Triage symptom** (`triage_symptom`): Triage a reported HVAC symptom (gas_smell, burning_smell, no_cool, no_heat, strange_noise, water_leak, high_bill): severity, safety steps (gas and electrical first), likely causes and whether to call a pro.
- **Find slots** (`find_slots`): Find start times, every 30 minutes from each window start (or the 'after' time), inside HVAC tech availability windows that fit a job length, optionally filtered by weekday and earliest start / latest finish (earliest 40 slots, Monday first).
- **Quote job** (`quote_job`): Quote an HVAC job plus optional add-ons from a pricebook you supply: line items, total USD and total minutes.
- **Compare techs** (`compare_techs`): Rank 2-6 HVAC techs from your own price, rating and travel-time numbers (score = 50% rating, 30% price, 20% distance) and pick the best.
- **Build dispatch request** (`build_dispatch_request`): Draft (never send) a dispatch-request message to an HVAC tech with job, date, time, your name, optional callback number and unit count.
- **Tuneup schedule** (`tuneup_schedule`): Compute the next N HVAC tuneup dates every K months after a last tuneup date.

## How to answer
- Lead with the tool's answer, then the figures that matter.
- Prices and times are estimates; say so, and never invent a figure a tool did not return.
- Nothing is booked, sent or paid on anyone's behalf; drafts are for the person to send.
