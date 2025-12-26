# Changelog

All notable changes to the RP Pathway project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### To Do
- [ ] Add ChMeetings form URLs to all track CTAs
- [ ] Refine hotspot coordinates using Builder visual tool
- [ ] Configure ChMeetings custom fields
- [ ] Create ChMeetings groups for all tracks
- [ ] Generate and test plugin on staging

## [1.0.0] - 2025-12-25

### Added
- Initial product requirements documentation (PRD Part 1)
- System architecture documentation (PRD Part 2)
- Waypoint content specification (Appendix B)
- Canonical data file: `rp-pathway-waypoints.json` (8 waypoints, 20+ tracks)
- Data schema documentation: `rp-pathway-waypoints-README.md`
- Pathway map image (1080×1080px)
- GitHub repository structure and documentation

### Architecture Decisions
- ChMeetings as system of record (not WordPress)
- Generated frontend via wp-img-map-plugin-builder
- Guest-friendly signup (no WordPress login required)
- JSON file as content source for MVP (migrate to CPT in Phase 2)
- ID prefix convention in ChMeetings labels for naming stability
- Percentage-based hotspot coordinates for responsive design

### Content
- **Meeting Jesus** waypoint (2 tracks: Life Issues, Brown Booklet)
- **Starting Foundations** waypoint (1 track: Just for Starters)
- **Baptism & Membership** milestone waypoint
- **Establishing Rhythms** waypoint (5 tracks: Rooted, 8 Habits, etc.)
- **Living the Gospel** waypoint (1 track: Gospel in Life)
- **Changing Lives** waypoint (2 tracks: 40-Day Journey, 4 Chairs)
- **Discovering Gifts** waypoint (6 tracks: assessments, training)
- **Advancing God's Movement** waypoint (3 tracks: Strategy, Foundation)

---

## Version History

| Version | Date | Description |
|---------|------|-------------|
| 1.0.0 | 2025-12-25 | Initial documentation and data structure |

---

## Future Phases

### Phase 2: Member Progress (TBD)
- WordPress user authentication
- Self-reported progress tracking
- Personalized "My Next Steps" recommendations
- Vietnamese content support
- Migration from JSON to WordPress CPT (if needed)

### Phase 3: Companions (TBD)
- Companion eligibility verification
- Availability toggle and preferences
- Leader-assigned matching workflow
- Email notifications

### Phase 4: Measurement & Scaling (TBD)
- Admin dashboards (signups, completions, bottlenecks)
- Disciple.Tools integration
- Advanced reporting
- Multi-language workflow automation
