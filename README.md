# Grounding Lite Travel Time

A skill for calculating distance and travel time between two locations using Google Maps Grounding Lite MCP.

## Overview

This skill uses the Google Maps Grounding Lite API to compute driving or walking routes between two locations and return distance and time estimates.

## Requirements

- **Grounding Lite MCP server** configured and reachable at:
  - Endpoint: `https://mapstools.googleapis.com/mcp`
  - Header: `X-Goog-Api-Key: $GOOGLE_MAPS_API_KEY`
- The MCP server must be registered under the name `grounding-lite` in your MCP client configuration.

## Usage

Use this skill when the user asks for:
- Travel time or distance between two locations
- Whether a route is faster than another
- Approximate ETA given origin and destination

### Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `origin` | string | Yes | Free-form place or address (e.g., "Marina Bay Sands, Singapore") |
| `destination` | string | Yes | Free-form place or address |
| `travel_mode` | string | No | `"DRIVE"` (default) or `"WALK"` |

### Output

Returns:
- Distance in kilometers
- Travel time in minutes
- Google Maps navigation link

## Example

```
User: How long does it take to drive from Marina Bay Sands to Changi Airport in Singapore?

Skill: ~21 minutes (18.6 km) via E12
[Google Maps Directions](https://www.google.com/maps/dir/Marina+Bay+Sands,+Singapore/Changi+Airport,+Singapore)
```

## Tool

- `grounding-lite.compute_routes` – Computes routes between two locations

## Resources

- [Google Grounding Lite Documentation](https://developers.google.com/maps/ai/grounding-lite)
