# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

**Install dependencies:**
```bash
pip install -r requirements.txt
```

**Run tests:**
```bash
cd tests
PYTHONPATH=..:$PYTHONPATH python -m unittest test_get_date_range
```

**Get Strava authorization token:**
```bash
python strava_local_client.py get_write_token
```

**Upload activities to Strava:**
```bash
python uploader.py
```

## Project Architecture

This is a Runkeeper-to-Strava data migration tool that uploads activity data using the Strava v3 API.

**Core Components:**

- `uploader.py` - Main upload script that processes CSV activity data and uploads to Strava
- `strava_local_client.py` - OAuth client for obtaining Strava API access tokens
- `runkeeper-data/` - Directory containing exported Runkeeper data (CSV files and GPX tracks)

**Key Functions in uploader.py:**

- `activity_translator()` - Maps Runkeeper activity types to Strava activity types
- `duration_calc()` - Converts HH:MM:SS duration format to seconds
- `miles_to_meters()` / `km_to_meters()` - Distance unit conversions
- `get_date_range()` - Creates date range objects for Strava API queries
- `upload_activity()` - Handles individual activity uploads with rate limiting

**Data Flow:**

1. Reads `runkeeper-data/cardioActivities.csv` for activity metadata
2. Processes each row, converting units and formats for Strava API
3. Uploads GPX files when available, or creates manual activities from CSV data
4. Implements rate limiting (200 requests per 15 minutes, 2000 per day)
5. Archives successful uploads and logs all operations

**Environment Variables (.env file):**

- `STRAVA_CLIENT_ID` - From Strava API application registration
- `STRAVA_CLIENT_SECRET` - From Strava API application registration  
- `STRAVA_UPLOADER_TOKEN` - OAuth access token from strava_local_client.py

**CSV Format Requirements:**

The cardioActivities.csv must contain columns: Activity Id, Date, Type, Distance (mi), Duration
- Date format: `YYYY-MM-DD HH:MM:SS`
- Duration format: `MM:SS` (even for hours > 1, e.g., 65:03 for 1:05:03)
- Distance in decimal miles

**Rate Limiting:**

The uploader automatically handles Strava's API rate limits by pausing when approaching the 200 requests per 15-minute limit.