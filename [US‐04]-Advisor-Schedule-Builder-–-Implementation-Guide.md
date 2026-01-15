# Overview
#30

The Advisor Schedule Builder allows advisors to create and visualize sample course schedules in order to detect time conflicts and better guide students during academic planning.

This feature focuses on schedule construction, conflict detection, and clear visualization, without modifying official student records.

# Actors

- Advisor – Builds and reviews sample schedules

- Frontend – UI for selecting courses and displaying schedules

- Backend API – Fetches course/section schedule data and validates conflicts

- External API – Concordia Open Data (course schedules)

# High-Level Flow

- Advisor opens the Schedule Builder page

- Advisor selects courses and sections

- Frontend requests schedule data for selected courses

- Backend fetches schedule information

- Backend detects time conflicts

- Frontend renders the schedule and highlights conflicts

# Frontend Implementation
## Advisor Interface

- Create a dedicated page (e.g. AdvisorScheduleBuilder)

- Provide controls to:

   - Search and select courses

   - Choose sections (if applicable)

   - Add / remove courses from the schedule

- Display schedules using:

   - Weekly grid (Mon–Fri, time slots)

   - Color-coded course blocks

## Conflict Visualization

- Highlight overlapping course blocks

- Display warnings such as:

   - Time conflict detected between COMP 348 and SOEN 341

- Allow advisors to adjust selections in real time

# Backend Implementation
- Schedule Data Retrieval

- Reuse existing schedule-fetching logic:

   - GET /API/v1/course/schedule/filter/*/{subject}/{catalog}

- Normalize schedule data into a consistent format (Day & Time)

# Conflict Detection Logic

- Compare time ranges for courses on the same day

- Detect overlaps using:

   - (startA < endB) && (startB < endA)

- Return:

   - Valid schedules

   - List of detected conflicts


# Edge Cases to Handle

- Course has no available sections

- Incomplete or missing schedule data

- External API failure

- Advisor selects duplicate courses

- Multiple overlapping conflicts

# Non-Functional Considerations

- No data persistence (sample schedules only)

- Fast response for real-time feedback

- Clear visual feedback for conflicts

- Read-only access (no student data modification)

# Acceptance Criteria Mapping

- Advisors can build sample schedules
- Course conflicts are detected accurately
- Conflicts are clearly visualized
- Schedule updates dynamically when courses change