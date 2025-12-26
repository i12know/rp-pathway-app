# RP Pathway Waypoints Data

This JSON file contains all waypoint and track data for the RP Pathway App. The WordPress Image Map Plugin Builder should consume this file to generate the plugin.

## Usage

```javascript
// Load and parse
const data = JSON.parse(fs.readFileSync('rp-pathway-waypoints.json'));

// Access waypoints
data.waypoints.forEach(wp => {
  console.log(wp.waypoint_id, wp.display_name);
  
  // Each waypoint can have multiple hotspots (map regions)
  wp.hotspots.forEach(hs => {
    // Position is percentage-based
    console.log(`${hs.label}: left ${hs.position.x}%, top ${hs.position.y}%`);
  });
  
  // Tracks are the curriculum options within a waypoint
  wp.tracks.forEach(tr => {
    console.log(`  - ${tr.track_id}: ${tr.name} (${tr.format}, ${tr.duration})`);
  });
});
```

## Structure

### Waypoint Object

| Field | Type | Description |
|-------|------|-------------|
| `waypoint_id` | string | Canonical ID (stable, never changes) |
| `my_pathway_label` | string | ChMeetings "My Pathway" checkbox label |
| `display_name` | string | UI display name |
| `stage` | string | upward, inward, or outward |
| `type` | string | cohort-based or milestone |
| `for` | string | Target audience one-liner |
| `summary` | string | Short description (1-2 sentences) |
| `full_description` | string | Full panel text |
| `prerequisites_recommended` | array | Non-blocking waypoint_ids |
| `prerequisites_hard` | array | Blocking waypoint_ids (rare) |
| `next_steps` | array | Suggested next waypoint_ids |
| `hotspots` | array | Clickable regions on map |
| `tracks` | array | Curriculum options |

### Hotspot Object

| Field | Type | Description |
|-------|------|-------------|
| `label` | string | Text shown on map (matches sign) |
| `position.x` | number | Left position (%) |
| `position.y` | number | Top position (%) |
| `position.width` | number | Width (%) |
| `position.height` | number | Height (%) |
| `note` | string | Human reference for positioning |

### Track Object

| Field | Type | Description |
|-------|------|-------------|
| `track_id` | string | Canonical ID (maps to ChMeetings) |
| `name` | string | Display name |
| `format` | string | Trail (1:1), Group, Huddle, Workshop, Self-paced |
| `duration` | string | Time commitment |
| `description` | string | What this track covers |
| `cta_url` | string | ChMeetings form URL (fill in) |
| `is_primary` | boolean | Default/recommended track |

## Generator Output Requirements

The Builder should generate:

1. **data-waypoint-id** on each hotspot element
2. **data-tracks** as JSON array for panel to render track list
3. **Multiple CTAs** if waypoint has multiple tracks
4. **Accessible labels** using waypoint display_name

### Example Hotspot HTML

```html
<a href="#" 
   class="wp-map-rp-pathway-hotspot" 
   style="left: 28.9%; top: 9.5%; width: 8.8%; height: 5.0%;"
   data-waypoint-id="meeting-jesus"
   data-title="Meeting Jesus"
   data-for="The spiritually curious"
   data-desc="We begin with the question: Who is Jesus?..."
   data-tracks='[{"track_id":"life-issues","name":"Gospel of John (Life Issues)","format":"Trail (1:1)","duration":"7-12 sessions","cta_url":"https://...","is_primary":true}]'
>
  <span class="wp-map-rp-pathway-sr-only">Meeting Jesus</span>
</a>
```

## Coordinates

Coordinates are estimates based on the map image. George should:
1. Use the Builder's visual positioning tool to refine
2. Update this JSON with final coordinates
3. Re-generate plugin

## ChMeetings Form URLs

All `cta_url` fields are empty. Before generating final plugin:
1. Create forms in ChMeetings
2. Add URLs to this JSON
3. Re-generate
