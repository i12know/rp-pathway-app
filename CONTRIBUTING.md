# Contributing to RP Pathway

Thank you for helping improve the RP Pathway experience! This document outlines how to make updates to waypoint content, track information, and map coordinates.

## 📝 Content Update Workflow

### Step 1: Edit the JSON Data File

All waypoint content lives in `data/rp-pathway-waypoints.json`. This is the **single source of truth**.

**Common updates:**
- Adding/editing waypoint descriptions
- Adding new curriculum tracks
- Updating ChMeetings form URLs
- Adjusting hotspot coordinates
- Adding prerequisites or next steps

**Example: Adding a ChMeetings form URL**
```json
{
  "track_id": "life-issues",
  "name": "Gospel of John (Life Issues)",
  "cta_url": "https://rpcommunity.churchcenter.com/people/forms/123456"
}
```

### Step 2: Validate Your Changes

Before generating the plugin, ensure:
- ✅ JSON is valid (use [jsonlint.com](https://jsonlint.com))
- ✅ All `waypoint_id` and `track_id` values are lowercase-kebab-case
- ✅ Hotspot coordinates are percentages (0-100)
- ✅ No duplicate IDs
- ✅ All required fields are present

**Quick validation:**
```bash
# Install jq if needed: brew install jq (Mac) or apt-get install jq (Linux)
cat data/rp-pathway-waypoints.json | jq .
```

### Step 3: Update Map Image (if needed)

If the map artwork changes:
1. Replace `assets/pathway-map.png`
2. Ensure dimensions are 1080×1080px
3. Optimize with TinyPNG (<500KB target)
4. Update hotspot coordinates to match new layout

### Step 4: Generate the Plugin

Use the [wp-img-map-plugin-builder](https://github.com/i12know/wp-img-map-plugin-builder):

```bash
# Clone the builder (first time only)
git clone https://github.com/i12know/wp-img-map-plugin-builder.git
cd wp-img-map-plugin-builder

# Run the builder
npm install
npm run build -- \
  --data ../rp-pathway/data/rp-pathway-waypoints.json \
  --image ../rp-pathway/assets/pathway-map.png \
  --output ../wp-image-map-rp-pathway
```

This generates a ready-to-install WordPress plugin in `../wp-image-map-rp-pathway/`.

### Step 5: Test on Staging

1. Zip the generated plugin folder
2. Upload to WordPress staging site
3. Activate plugin
4. Add shortcode `[wp-map-rp-pathway]` to a test page
5. Verify:
   - All waypoints appear correctly
   - Hotspots are clickable and positioned correctly
   - Detail panel shows correct content
   - CTA buttons link to correct forms
   - Mobile responsive layout works

### Step 6: Deploy to Production

1. **Commit your changes:**
   ```bash
   git add data/rp-pathway-waypoints.json
   git commit -m "Update: [brief description]"
   git push origin main
   ```

2. **Deploy plugin to production:**
   - Upload and activate on production WordPress
   - Clear WordPress cache
   - Test the live page

3. **Tag the release:**
   ```bash
   git tag -a v1.0.1 -m "Release: [description]"
   git push origin v1.0.1
   ```

## 🎨 Adjusting Hotspot Coordinates

Hotspots use **percentage-based positioning** relative to the 1080×1080 map image.

### Visual Coordinate Tool (Recommended)

The Builder should include a visual positioning tool. Use it to:
1. Load the map image
2. Click/drag to position hotspots
3. Export updated coordinates to JSON

### Manual Coordinate Calculation

If adjusting manually:

```
x (left) = (pixel_left / 1080) * 100
y (top) = (pixel_top / 1080) * 100
width = (pixel_width / 1080) * 100
height = (pixel_height / 1080) * 100
```

**Example:**
A sign at pixel (312, 103) with size 95×54 becomes:
```json
{
  "x": 28.9,    // 312 / 1080 * 100
  "y": 9.5,     // 103 / 1080 * 100
  "width": 8.8, // 95 / 1080 * 100
  "height": 5.0 // 54 / 1080 * 100
}
```

## 🔄 ChMeetings Integration Updates

### Adding a New Track

When adding a curriculum track:

1. **Update JSON:**
   ```json
   {
     "track_id": "new-track-id",
     "name": "Track Display Name",
     "format": "Group",
     "duration": "8 weeks",
     "description": "What this covers",
     "cta_url": "https://...",
     "is_primary": false
   }
   ```

2. **Create ChMeetings form:**
   - Navigate to ChMeetings Admin > Forms
   - Create new form for this track
   - Copy form URL and add to `cta_url`

3. **Add to ChMeetings custom fields:**
   - Admin > Settings > Custom Fields
   - Add option to "Curriculum Completed": `new-track-id: Track Display Name`
   - Add same option to "Verified to Lead" (staff-only field)

4. **Create ChMeetings group:**
   - Admin > Groups > Add New
   - Name: `new-track-id: Track Display Name`
   - Disable Group Chat

### Updating Form URLs

When ChMeetings form URLs change:
1. Update `cta_url` in JSON
2. Re-generate plugin
3. Deploy

## 🌍 Adding Vietnamese Content (Phase 2)

When bilingual support is implemented:

1. **Add Vietnamese fields to JSON schema:**
   ```json
   {
     "summary_vi": "Vietnamese summary",
     "full_description_vi": "Vietnamese description"
   }
   ```

2. **Enhance Builder to support language toggle**

3. **Create separate ChMeetings forms for Vietnamese**

## 📋 Content Governance

**Who can edit:**
- Product Manager (content strategy)
- Technical Lead (JSON structure, coordinates)
- Pastor/Ministry Director (theological review)

**Review process:**
1. Draft changes in a feature branch
2. Request review from at least one other editor
3. Test on staging
4. Merge to main after approval

## 🐛 Troubleshooting

### Plugin shows blank map
- Check that `assets/pathway-map.png` was included in generation
- Verify WordPress has uploaded the image correctly
- Check browser console for 404 errors

### Hotspots are misaligned
- Verify coordinates are percentages, not pixels
- Check that map image dimensions are 1080×1080
- Use Builder visual tool to re-position

### CTA button does nothing
- Verify `cta_url` is not empty
- Check that URL is valid and accessible
- Ensure form hasn't been deleted in ChMeetings

### Vietnamese content not showing
- Phase 2 feature - not yet implemented
- Check that Builder supports `lang` parameter

## 📞 Need Help?

- **JSON questions:** See [data/rp-pathway-waypoints-README.md](data/rp-pathway-waypoints-README.md)
- **Builder issues:** Open issue at [wp-img-map-plugin-builder](https://github.com/i12know/wp-img-map-plugin-builder)
- **ChMeetings questions:** Contact church tech team

---

**Thank you for contributing to the discipleship journey!** 🙏
