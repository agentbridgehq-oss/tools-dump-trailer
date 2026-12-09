# Dump Trailer Profit Calculator

Work out whether a haul job actually makes money before you commit the truck to it.

Single file: `index.html`. No build step, no dependencies, no backend, no tracking.

## What you enter

| Input | Meaning |
|-------|---------|
| Customer rate for the job | What you charge, in dollars |
| Round-trip distance | Miles driven, loaded and empty |
| Load time | Minutes spent loading |
| Dump time | Minutes spent at the landfill |
| Landfill close time | When the gate shuts |
| Your arrival at landfill | When you expect to get there |

## What you get back

- Gross revenue
- Fuel cost
- Deadhead + tolls
- Driver labour
- **Net profit**, called out separately
- A plain-language verdict on the job
- A warning when your arrival time is too close to the landfill closing time
- A short list of what to change if the job is thin

## Features

- Instant recalculation, no page reload.
- Every field auto-saves to `localStorage`, so a half-finished estimate survives a refresh.
- "Saved to this browser" badge confirms the save.
- **Reset defaults** restores the starting numbers and clears the saved state.
- Results scroll into view smoothly after calculating.
- Mobile-first layout, works down to 390px.

## Run it

Open `index.html`. That is it.

## Honest limits

The fuel, toll and labour rates are editable assumptions built into the page, not quotes from a supplier. Change them to match your own costs before you rely on the net figure. The calculator does not know your insurance, maintenance, or financing costs.
