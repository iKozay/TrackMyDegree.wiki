# Course Schedule Fetching and Design Considerations
## How Schedule Data Is Currently Fetched

We call Concordia’s endpoint:
`GET /API/v1/course/schedule/filter/*/{subject}/{catalog}`

Example:
`GET /API/v1/course/schedule/filter/*/COMP/348`

The request uses Basic Auth with a static username and key provided by Concordia.

Current implementation:

* Builds "Authorization: Basic …" header dynamically from environment variables.

* Sends a direct GET request using Axios.

* Returns the raw API response.

* Logs errors to Sentry.

This works for basic usage but has limitations as traffic grows.

## Limitations of the Current Approach

* Every request hits Concordia’s API, even for repeated course queries.

* No caching layer, leading to slower responses.

* Raw API values like "Y"/"N" and time strings are passed to the frontend.

* If the Concordia API is down or slow, our feature becomes unreliable.

## Recommended Improvements
### Add a Caching Layer

Because schedule data updates daily, caching for 24 hours is safe and improves performance.

Benefits:

* Reduces repeated external API calls.

* Improves response time for users.

* Increases resilience if Concordia API is unavailable.

Cache options:

* In-memory cache — simplest, per instance.

* Redis — shared cache, persistent, better for production.

Suggested cache key:
`schedule:{subject}:{catalog}`

Suggested TTL:
`24 hours`

Introduce a Service Layer

Structure:

`Controller → scheduleService → Cache → (fallback) Concordia API`

Responsibilities:

* Check cache first.

* Fetch from Concordia only if needed.

* Normalize fields (times, booleans, empty values).

* Store results back in cache.

Normalize the API Response

Instead of raw API data:

* `"Y"/"N"` → `true/false`

* `"18.30.00"` → proper time format

* Empty strings → `null`

* Consistent field names and casing

This reduces complexity in the frontend.

## Implemented Solution

To address the limitations of relying on Concordia’s live API, we implemented a local data serving approach.

### Overview

Instead of querying the Concordia API on every request, we download the full course schedule dataset and serve it locally from our backend.

### How It Works

* The Python Utils fetches the complete dataset from the Concordia API.

* The dataset is stored locally as a CSV file and loaded into memory.

* API requests from the frontend are handled entirely by our backend using this local dataset.

* The dataset is refreshed periodically (e.g., once per day) to stay in sync.