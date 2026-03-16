---
name: grounding-lite-travel-time
description: Calculate distance and travel time between two locations using Google Maps Grounding Lite MCP.
homepage: https://developers.google.com/maps/ai/grounding-lite
---

# Google Grounding Lite Travel Time

This skill uses the **Grounding Lite** MCP server to compute driving or walking routes between two locations and return distance and time estimates from Google Maps.[page:0]

## Requirements

- Grounding Lite MCP server is configured and reachable at:
  - Endpoint: `https://mapstools.googleapis.com/mcp`
  - Header: `X-Goog-Api-Key: $GOOGLE_MAPS_API_KEY`[page:0][page:1]
- The MCP server is registered under the name `grounding-lite` in your MCP client configuration.

## Tools used

- `grounding-lite.compute_routes` – Request information about driving or walking routes between two locations and return route distance and duration.[page:0][page:1]

## Skill: calculating-travel-time

### When to use

Use this skill whenever the user asks for:
- Travel time or distance between two locations.
- Whether a route is faster than another.
- Approximate ETA given origin and destination.

### Inputs

- `origin` (string, required): Free-form place or address, for example `"Marina Bay Sands, Singapore"`.
- `destination` (string, required): Free-form place or address.
- `travel_mode` (string, optional, default `"DRIVE"`):
  - Allowed values: `"DRIVE"`, `"WALK"`.[page:0]

### Behavior

1. Call `grounding-lite.compute_routes` with:
   - `origin = { "address": "<origin>" }`
   - `destination = { "address": "<destination>" }`
   - `travelMode = "<travel_mode>"`[page:0][web:11]
2. Read the first route from `routes[0]` in the response:
   - Distance: `routes[0].distanceMeters`
   - Duration: `routes[0].duration.seconds`
   - Navigation URL: `routes[0].localizedValues.navigationUri` if present; otherwise construct a Google Maps directions URL using origin and destination.[web:11]
3. Convert distance to kilometers and duration to minutes for the user-facing answer.
4. Always include a Google Maps link for attribution directly after the answer text.[page:0]

### Example internal call (for reference)

```bash
mcporter call grounding-lite.compute_routes \
  origin='{"address":"Marina Bay Sands, Singapore"}' \
  destination='{"address":"Changi Airport, Singapore"}' \
  travelMode=DRIVE
