# Agently School Scraper

Automated MySCS portal scraper for centralizing student school information.

## Overview

Pulls school events, assignments, announcements, and teacher notes from MySCS (Blackbaud) portal and organizes by student.

**Students:**
- Truett (6th grade)
- Monroe (4th grade)

**School:** Southside Christian School

## Problem It Solves

Currently, school info is scattered across:
- MySCS portal (events, assignments, grades)
- Email notifications
- Teacher messages
- Manual parent notes

**Solution:** Daily automated pull → centralized dashboard

## Architecture

```
MySCS Portal (Puppeteer)
    ↓
Data Extraction (Events, Assignments, Notes)
    ↓
Organization (by child + type)
    ↓
JSON Storage (timestamped)
    ↓
Dashboard/Notification (future)
```

## Tech Stack

- **Scraper:** Puppeteer (Node.js) - handles iframes better than agent-browser
- **Storage:** JSON files (dates + data types)
- **Automation:** Cron job (daily pull at 6 AM ET)
- **Frontend:** TBD (dashboard or notifications)

## Current Status

**Phase:** POC in Progress
- ✅ MySCS portal identified
- ✅ Puppeteer scraper created (scs-scraper.js)
- ✅ Login flow designed
- 🔄 Testing scraper (iframe handling)
- ⏳ Data organization system
- ⏳ Cron scheduling
- ⏳ Notification system

## Setup

### Credentials
- **MySCS Email:** Jonathanr.scott@yahoo.com
- **MySCS Password:** r1#X2SKWGA0t9cb$
- **Portal:** https://myscs.blackbaud.com

### Running Scraper

```bash
node scs-scraper.js
```

Will output:
```json
{
  "date": "2026-01-29",
  "truett": {
    "events": [...],
    "assignments": [...],
    "announcements": [...]
  },
  "monroe": {
    "events": [...],
    "assignments": [...],
    "announcements": [...]
  }
}
```

## Data Structure

```json
{
  "date": "2026-01-29",
  "children": {
    "truett": {
      "grade": "6th",
      "events": [
        {
          "title": "Math Test",
          "date": "2026-01-30",
          "type": "assessment"
        }
      ],
      "assignments": [
        {
          "subject": "English",
          "title": "Essay on Winter",
          "due": "2026-01-31",
          "status": "pending"
        }
      ],
      "announcements": [
        {
          "from": "Teacher Name",
          "message": "...",
          "date": "2026-01-29"
        }
      ]
    }
  }
}
```

## Next Steps

1. [ ] Fix Puppeteer iframe handling
2. [ ] Test login flow
3. [ ] Verify data extraction accuracy
4. [ ] Build data organization system
5. [ ] Set up cron job (daily 6 AM)
6. [ ] Create notification system
7. [ ] Deploy

## File Structure

```
agently-school-scraper/
├── README.md
├── PROGRESS.md
├── scs-scraper.js       # Main scraper
├── config.js            # Credentials + settings
├── docs/
│   ├── SETUP.md
│   └── DATA_STRUCTURE.md
├── data/
│   └── 2026-01-29.json  # Daily snapshots
└── logs/
    └── scraper.log
```

## Future Enhancements

- [ ] Web dashboard showing all info
- [ ] Slack/Email notifications for new assignments
- [ ] Grade tracking over time
- [ ] Absences/attendance alerts
- [ ] Teacher message aggregation
- [ ] Integration with family calendar

---

**Last Updated:** Jan 29, 2026  
**Status:** Phase 1 - Data Extraction Testing
