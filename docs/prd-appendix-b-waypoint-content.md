# RP Pathway App â€” Appendix B: Waypoint Content Specification

> Maps the 8 "My Pathway" profile checkboxes to waypoint content based on Draft 5 of the RP Discipleship Roadmap.

---


## Visual Map Regions

| Region | Direction | Waypoints |
|--------|-----------|-----------|
| **Boat / Cross** | Upward | Meeting Jesus, Just for Starters (Starting Foundations) |
| **Pool / Path** | Upward | Faith Decisions (Baptism & Membership) |
| **Left of Triangular City / Park** | Inward | Establishing Rhythms (Rooted, 8 Habits, Purpose Driven Life, Experiencing God, RPMs-TEAMS Growth-Groups) |
| **Right of Triangular City / Metro**| Outward | Living the Gospel (Gospel in Life) |
| **Ski Lift Base / Lodges** | Outward | Changing Lives (40-Day Journey, 4 Chairs), Training Outposts (Discovering Gifts) |
| **Mountain Peaks** | Outward | Advancing God's Movement (SonLife Strategy, Phases) |


## Waypoint Overview

| # | Waypoint ID | My Pathway Label | Waypoint Name | Type | Stage |
|---|-------------|------------------|---------------|------|-------|
| 1 | meeting-jesus | Read through Jesus' Life | Meeting Jesus | Cohort-based | Upward |
| 2 | starting-foundations | Understand Faith Foundations | Starting Foundations | Cohort-based | Upward |
| 3 | baptism-membership | Commit to Jesus + a Church | Baptism & Membership | Milestone | Upward |
| 4 | spiritual-rhythms | Establish Spiritual Rhythms | Establishing Rhythms | Cohort-based | Inward |
| 5 | gospel-in-life | Live the Gospel in Life | Living the Gospel | Cohort-based | Outward |
| 6 | disciplemaking | Become a Disciplemaker | Changing Lives | Cohort-based | Outward |
| 7 | ministry-skills | Develop Ministry Skills | Discovering Gifts & Getting Equipped | Cohort-based | Outward |
| 8 | multiply-community | Multiply Gospel Community | Advancing God's Movement | Cohort-based | Outward |

**Completion rule:**

- Curriculum Completed may be self-attested (including self-paced or historical).
- Verified to Lead is required before someone is matched as a Companion for that track.

No need to add per-track confidence fields; this is the minimal pattern that still keeps you safe.

---

## Curriculum Completed Field Mapping

The "Curriculum Completed" profile field uses these option labels (with ID prefix for ChMeetings):

| Waypoint | Track ID | ChMeetings Label |
|----------|----------|------------------|
| Meeting Jesus | life-issues | life-issues: Gospel of John (Life Issues) |
| Meeting Jesus | brown-booklet | brown-booklet: The Life and Teaching of Jesus |
| Starting Foundations | jfs | jfs: Just for Starters |
| Establishing Rhythms | eight-habits | eight-habits: 8 Habits for Growth |
| Establishing Rhythms | exp-god | exp-god: Experiencing God |
| Establishing Rhythms | pdl | pdl: Purpose Driven Life |
| Establishing Rhythms | rooted | rooted: Rooted |
| Establishing Rhythms | rpms-groups | rpms-groups: RPMs-TEAMS Growth-Groups |
| Living the Gospel | gospel-in-life | gospel-in-life: Gospel in Life |
| Changing Lives | dm-journey | dm-journey: 40-Day Disciple-Making Journey |
| Changing Lives | dm-workshop | dm-workshop: 4 Chairs Discipleship |
| Discovering Gifts | gift-assessment | gift-assessment: Spiritual Gifts Assessment |
| Discovering Gifts | acld-preaching | acld-preaching: Lay Preaching Course |
| Discovering Gifts | fomo | fomo: Evangelism Training |
| Discovering Gifts | stephen-express | stephen-express: Care & Counsel Basics |
| Discovering Gifts | tbd-a | tbd-a: Leadership Essentials |
| Discovering Gifts | tbd-b | tbd-b: Ministry Skills Workshops |
| Advancing God's Movement | strategy | strategy: SonLife Strategy |
| Advancing God's Movement | foundation | foundation: Foundation of Ministry |
| Advancing God's Movement | foundation-cohort | foundation-cohort: Coaching Cohort on Foundation of Ministry |

---

## Waypoint 1: Meeting Jesus

**Visual Map Label:** Gospel of John (Boat Icon)
**My Pathway Label:** Read through Jesus' Life
**For:** The spiritually curious  
**Type:** One-on-one-based  

### Summary
We begin with the question: Who is Jesus? Whether you're a skeptic, seeker, or simply unsure, we invite you into guided conversations through the Gospel of John. Each session explores deep questions like "Why trust the Bible?" and "What must I do to have eternal life?" It's one-on-one, relational, and safe. No pressureâ€”just honest exploration.

### Tracks

| Track ID | Track | Format | Duration | Description |
|----------|-------|--------|----------|-------------|
| life-issues | Gospel of John (Life Issues) | Trail (1:1) | 7-12 sessions | Guided exploration of John's Gospel with discussion questions |
| brown-booklet | The Life and Teaching of Jesus | Group | 6-8 weeks | Survey of Jesus' life for seekers |

### Prerequisites
None

### Next Steps
- Starting Foundations
- Baptism & Membership

---

## Waypoint 2: Starting Foundations

**Visual Map Label:** Just for Starters (Cross Icon)
**My Pathway Label:** Understand Faith Foundations  
**For:** Those ready to follow Jesus and take first steps  
**Type:** One-on-one-based  

### Summary
If you've come to believe in Jesus and want to build your life on Him, we begin with seven key building blocks using Just for Starters. These lessons cover grace, faith, obedience, scripture, prayer, discipleship, and mission. This is also the ideal stage for preparing for baptism and/or joining the RP faith community. Foundations aren't flashyâ€”but they are essential.

### Tracks

| Track ID | Track | Format | Duration | Description |
|----------|-------|--------|----------|-------------|
| jfs | Just for Starters | Trail (1:1) or Group | 7 sessions | Seven building blocks for new believers |

### Prerequisites
Prerequisites (recommended): meeting-jesus
Prerequisites (hard-gated): [waypoint_id list, usually empty]

### Next Steps
- Baptism & Membership
- Establishing Rhythms

---

## Waypoint 3: Baptism & Membership

**Visual Map Label:** Faith Decisions (The Pool/Lake and Traffic Circle Icon)
**My Pathway Label:** Commit to Jesus + a Church  
**For:** Those ready to publicly commit  
**Type:** Milestone  

### Summary
Baptism is your public declaration of faith in Jesus. Church membership is your commitment to walk with a local body of believers. These aren't requirements to be savedâ€”they're responses to being saved.

### Profile Flags
- Baptized (date)
- Membership Date
- Membership Renewal Date

### Prerequisites
Prerequisites (recommended): starting-foundations
Prerequisites (hard-gated): [waypoint_id list, usually empty]

### Next Steps
- Establishing Rhythms

---

## Waypoint 4: Establishing Rhythms

**Visual Map Label:** The road system in the Triagular City (and all associated signs)
**My Pathway Label:** Establish Spiritual Rhythms  
**For:** Growing believers who want to live out their faith  
**Type:** Cohort-based  

### Summary
Now it's time to develop the 3 spiritual rhythms that help your faith take root in daily life: Upward (with God), Inward (with RP), and Outward (with the world). Choose from several paths depending on your context.

### Tracks

| Track ID | Track | Format | Duration | Description |
|----------|-------|--------|----------|-------------|
| eight-habits | 8 Habits for Growth | Group | 8 weeks | Simple, sustainable practices for lasting transformation |
| exp-god | Experiencing God | Group | 12 weeks | Cultivate intimacy with God and learn to recognize His voice |
| pdl | Purpose Driven Life | Group | 6 weeks | Explore meaning and calling in God's purposes |
| rooted | Rooted | Group | 10 weeks | Immerse in community and shared spiritual practices |
| rpms-groups | RPMs-TEAMS Growth-Groups | Huddle or Group | Varied | Holistic health framework: Relational, Physical, Mental/Emotional, Spiritual |

### Prerequisites
Prerequisites (recommended): starting-foundations, baptism-membership
Prerequisites (hard-gated): [waypoint_id list, usually empty]

### Next Steps
- Living the Gospel

---

## Waypoint 5: Living the Gospel

**Visual Map Label:** The Metro Downtown on the bottom right of the Triagular City (and "Gospel In Life" sign)
**My Pathway Label:** Live the Gospel in Life  
**For:** Those eager to live out Gospel-shaped community and theology  
**Type:** Cohort-based  

### Summary
As your walk deepens, we invite you to explore the distinctives that define our community. Using Tim Keller's Gospel in Life, you'll explore how the Gospel reshapes work, justice, relationships, and identity. This isn't just about learningâ€”it's about transformation that spills into all of life.

### Tracks

| Track ID | Track | Format | Duration | Description |
|----------|-------|--------|----------|-------------|
| gospel-in-life | Gospel in Life | Group | 8 weeks | Tim Keller curriculum on Gospel-shaped living |

### Prerequisites
Prerequisites (recommended): starting-foundations, baptism-membership
Prerequisites (hard-gated): [waypoint_id list, usually empty]

### Next Steps
- Changing Lives
- Missional Community

---

## Waypoint 6: Changing Lives

**Visual Map Label:** The 4 ski lifts outside of the Triagular City ("4-Chair Discipleship" and "40-Days Discipleship Journey" signs)
**My Pathway Label:** Become a Disciplemaker  
**For:** Disciples ready to make disciples  
**Type:** Cohort-based  

### Summary
Jesus didn't just call us to follow Himâ€”He called us to make disciples. At this stage, we learn how He did that. Through the Disciple-Making Journey, you'll be trained to follow Jesus' model of investing in others. You don't need to be perfect. You just need to be willing.

### Tracks

| Track ID | Track | Format | Duration | Description |
|----------|-------|--------|----------|-------------|
| dm-journey | 40-Day Disciple-Making Journey | Group | 40 days | Sonlife curriculum following 4 Chairs Discipleship |
| dm-workshop | 4 Chairs Discipleship | Group | 4 hours | Workshop on intentional disciple-making |

### Prerequisites
Prerequisites (recommended): baptism-membership, spiritual-rhythms
Prerequisites (hard-gated): [waypoint_id list, usually empty]

### Next Steps
- Discovering Gifts & Getting Equipped
- Companion eligibility for earlier waypoints

---

## Waypoint 7: Discovering Gifts & Getting Equipped

**Visual Map Label:** The lodges outside of the Triagular City ("Training Outposts" sign)
**My Pathway Label:** Develop Ministry Skills  
**For:** Those ready to discover how God has designed them and gain practical ministry skills  
**Type:** Cohort-based  

### Summary
As you journey deeper with Jesus, a beautiful question emerges: How has God uniquely wired me to serve? This is the stage where we help you discover your spiritual gifts, develop practical ministry skills, and gain confidence for the work God is calling you to. Think of this as your ministry supply outpostâ€”a place to pause, assess, train, and gather tools for the road ahead.

### Tracks

| Track ID | Track | Format | Duration | Description |
|----------|-------|--------|----------|-------------|
| gift-assessment | Spiritual Gifts Assessment | Self-paced | 1 session | Discover how God has uniquely wired you for service |
| acld-preaching | Lay Preaching Course | Online course | 9 months | Learn to study Scripture and communicate God's Word |
| fomo | Evangelism Training | Huddle | 4 weeks | Overcome fear and practice inviting others to Jesus |
| stephen-express | Care & Counsel Basics | Group | 6 hours | Skills for walking alongside others in crisis or struggle |
| tbd-a | Leadership Essentials | Group | 6 weeks | Servant-hearted, mission-focused, people-developing leadership |
| tbd-b | Ministry Skills Workshops | Workshop | Varies | Small group facilitation, prayer ministry, hospitality, worship leading |

### Prerequisites
Prerequisites (recommended): baptism-membership, spiritual-rhythms, disciplemaking
Prerequisites (hard-gated): [waypoint_id list, usually empty]

### Next Steps
- Advancing God's Movement

---

## Waypoint 8: Advancing God's Movement

**Visual Map Label:** The base camp outside of the Triagular City and the ,ountain range ("Strategy Seminar" sign)
**My Pathway Label:** Multiply Gospel Community  
**For:** Those leading and multiplying disciple-making ministries  
**Type:** Cohort-based  

### Summary
In this final stage, you are mentored and equipped to build a disciple-making culture in your ministry area. We walk through the five phases of Jesus' ministryâ€”not just for learning, but for multiplying. This is not the end of the journeyâ€”it's the part where you begin to build God's movement.

### Tracks

| Track ID | Track | Format | Duration | Description |
|----------|-------|--------|----------|-------------|
| strategy | SonLife Strategy | Group | 8 hours | Sonlife Seminar on Five phases of Jesus' ministry for multiplication |
| foundation | Foundation of Ministry | Group | 6 hours | Workshop on Building disciple-making culture in your ministry |
| foundation-cohort | Coaching Cohort on Foundation of Ministry | Group | 8 weeks | Coaching after Building disciple-making culture in your ministry |

### Prerequisites
Prerequisites (recommended): baptism-membership, spiritual-rhythms, disciplemaking
Prerequisites (hard-gated): [waypoint_id list, usually empty]

### Next Steps
- Continue mentoring others through earlier waypoints
- Plant or lead Missional Communities

