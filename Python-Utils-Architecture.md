# Python Utils Wiki

## Purpose
This page documents the Back-End Python utilities used to scrape Concordia data, parse transcripts, and support degree/audit workflows.

Use this as the main onboarding page for contributors working in `Back-End/python_utils`.

---

## Quick Summary
The Python utilities are organized into four main modules:
- `models`: Shared data structures used across parsing and scraping.
- `parser`: Custom transcript parsing logic.
- `scraper`: Degree and course scraping pipeline with OOP architecture.
- `utils`: Reusable helpers (HTML parsing, API access, logging, parsing helpers, web utilities).

This package also includes tests, runtime entrypoints, and local tooling configs.

---

## Folder Structure

```text
python_utils/
├── main.py
├── requirements.txt
├── Dockerfile
├── models/
├── parser/
│   └── transcript_parser.py
├── scraper/
│   ├── abstract_degree_scraper.py
│   ├── degree_data_scraper.py
│   ├── course_data_scraper.py
│   ├── comp_sci_degree_scraper.py
│   ├── ecp_coop_degree_scraper.py
│   └── gina_cody_degree_scraper.py
├── utils/
│   ├── bs4_utils.py
│   ├── concordia_api_utils.py
│   ├── logging_utils.py
│   ├── parsing_utils.py
│   └── web_utils.py
└── tests/
```

---

## Module-by-Module Breakdown

### models
Houses the core domain objects used across the package (degrees, course pools, rules, links, serialization-friendly objects, and enums).

### parser
Contains transcript parsing logic (`transcript_parser.py`).

Why custom parsing exists:
- Concordia unofficial transcript documents are often inconsistent.
- Generic PDF extraction libraries alone are not enough to reliably parse the document.
- Custom parsing logic is required to normalize content and extract fields accurately.

### scraper
Implements the scraping architecture for degrees and courses.

Current design:
- `abstract_degree_scraper.py`: Base class defining the shared scraping contract and common behavior that child scrapers implement/extend.
- `degree_data_scraper.py`: Orchestrator that coordinates degree scraping end-to-end.
- Degree-specific implementations:
  - `comp_sci_degree_scraper.py`: Scraper for Computer Science programs including Joint Major programs
  - `ecp_coop_degree_scraper.py`: Scraper for Extended Credit Programs (ECP) and Co-op programs
  - `gina_cody_degree_scraper.py`: Scraper for Engineering programs. Also contains all common logic used by other scrapers
- `course_data_scraper.py`: Scrapes all undergraduate course offerings from Concordia.

### utils
Shared helper modules used by parser and scraper.

What each utility does:
- `bs4_utils.py`
  - Fetches and parses HTML (`get_soup`) with encoding detection.
  - Extracts links from page sections (`get_all_links_from_div`, `_get_all_links_from_element`) using include/exclude regex filters.
  - Parses degree tables into course pools + credits (`extract_coursepool_and_required_credits`).
  - Extracts course pool courses (`extract_coursepool_courses`) with optional fallback into sub-links.
  - Extracts and parses pool-level rules (`extract_coursepool_rules`) including sibling `defined-group-children` blocks.
- `parsing_utils.py`
  - Normalizes noisy text (`clean_text`) and keeps course names sortable/consistent.
  - Provides regex constants used across scrapers (for course IDs, title parsing, etc.).
  - Converts course descriptions/notes into structured rule objects (`parse_course_rules`).
  - Parses course-pool notes into rule types such as substitutions, removals, max/min constraints, and degree-specific overrides (`parse_coursepool_rules`).
  - Provides stable sorting for course IDs (`get_course_sort_key`).
- `web_utils.py`
  - Central HTTP client based on `requests.Session` with retries, exponential backoff, and jitter.
  - Shared helpers for HTML, JSON, and file downloads.
- `concordia_api_utils.py`
  - Downloads and caches Concordia Open Data CSV datasets locally (`course_schedule`, `course_section`).
  - Provides term inference (`get_term`) used by course scraping.
  - Exposes schedule query/formatting helpers used by API endpoints.
- `logging_utils.py`
  - Provides consistent module-level logger creation and formatting.

### tests
Unit/integration-style tests for parser, scraper, models, and utility modules.

---

## Scraper Deep Dive

### Scraper Responsibilities
- `degree_data_scraper.py`
  - Entry-point orchestrator for degree scraping.
  - Builds configured scrapers from `degree_scraper_config` and discovered catalog links.
  - Exposes: `get_degree_names`, `scrape_degree_by_name`, and `scrape_all_degrees`.
- `abstract_degree_scraper.py`
  - Shared base lifecycle and helper operations for all degree scrapers.
  - Owns `ProgramRequirements` assembly and common pool mutation helpers.
- `gina_cody_degree_scraper.py`
  - Base implementation for most Gina Cody degree pages.
  - Handles program node discovery, course pool extraction, course/rule extraction, and engineering-core fallback logic.
- `comp_sci_degree_scraper.py`
  - Degree-family specializations for BCompSc and joint majors.
  - Adds variant-specific overrides for course pools and special rules.
- `ecp_coop_degree_scraper.py`
  - Specialized implementations for ECP and Co-op programs.
- `course_data_scraper.py`
  - Scrapes and caches all undergraduate courses.
  - Used by degree scrapers when building dynamic elective pools.

### Abstract Base Contract
The `AbstractDegreeScraper` flow is:
1. `_get_program_requirements()`
2. `_handle_special_cases()`
3. `_sort_coursepool_courses()`

Required child methods:
- `_get_program_requirements(self) -> None`
  - Must populate `self.program_requirements` (via `_set_program_requirements`).
- `_handle_special_cases(self) -> None`
  - Must apply degree-specific post-processing (can be no-op).

Shared helpers:
- `_set_program_requirements(...)` builds `Degree` + `ProgramRequirements` with pool IDs.
- `add_courses_to_pool(...)` and `remove_courses_from_pool(...)` mutate pool memberships.

### Orchestration Logic
`DegreeDataScraper` uses a config-driven approach:
- `degree_scraper_config` defines `long_name`, `short_name`, `scraper_class`, `ecp_degree_id`, and optional `marker`.
- `long_name` is just the full name of the program that will be saved in the database. `marker` is used to find the corresponding anchor link on the page. This is especially useful for ECP programs, as shown below:
  - `Extended Credit Program` links to Engineering ECP while `Section 71.70.3 Extended Credit Program` links to Computer Science ECP
<img width="836" height="302" alt="image" src="https://github.com/user-attachments/assets/d0074faf-ec0c-4ed6-b2d9-93f3f2986328" />

- If `marker` is not provided, it defaults to `long_name` (defined in `DegreeScraperConfig`).
- `_init_scrapers()` fetches degree links from the Gina Cody programs page and matches each config by `marker in link.text`. It automatically gets all links from [Section 71.10.1 Programs Offered](https://www.concordia.ca/academics/undergraduate/calendar/current/section-71-gina-cody-school-of-engineering-and-computer-science/section-71-10-gina-cody-school-of-engineering-and-computer-science.html) in the undergraduate calendar.
<img width="811" height="554" alt="image" src="https://github.com/user-attachments/assets/94f48c2a-00cc-42e8-bb39-7bb9e76eae4d" />

- `_add_missing_links()` injects links that are not reliably listed in the source page (for example Co-op and Health/Life Sciences ECP entries).
- If a link is missing, a warning is logged and that scraper is not initialized.

---

## Adding a New Degree

### Structure of the page
All programs have a `program-node` that defines the program requirements, as shown below:

<img width="535" height="314" alt="image" src="https://github.com/user-attachments/assets/b6ff3323-8095-4567-ba48-0d8801957c98" />

We first parse this `program-node` to extract:
- the program's total number of credits
- course pools and their corresponding number of credits

Then, we try to find each course pool within the same page. This works in most cases, except for engineering programs that use [Section 71.20.5 Degree Requirements](https://www.concordia.ca/academics/undergraduate/calendar/current/section-71-gina-cody-school-of-engineering-and-computer-science/section-71-20-beng/section-71-20-5-degree-requirements.html#12215) as the source for Engineering Core.

With the exception of Aerospace, each page outputs one program. Aerospace is more like three degrees on one page due to its three available options.

When parsing each course pool, we also parse notes that can be directly translated into rules. For example this course pool:

<img width="936" height="853" alt="image" src="https://github.com/user-attachments/assets/23c03005-c87c-4aea-88af-e60b480db279" />

would translate to:
```
{
  "_id": "AERO_Option A – Aerodynamics and Propulsion Electives",
  "__v": 0,
  "baseAcademicYear": "2025-2026",
  "courses": [
    "AERO 431",
    "AERO 446",
    "AERO 471",
    "AERO 472",
    "AERO 480",
    "AERO 482",
    "AERO 485",
    "AERO 486",
    "ENGR 411",
    "ENGR 412",
    "INDU 372",
    "INDU 412",
    "MECH 368",
    "MECH 373",
    "MECH 375",
    "MECH 426",
    "MECH 451",
    "MECH 452",
    "MECH 453",
    "MECH 460",
    "MECH 498"
  ],
  "creditsRequired": 4,
  "name": "Option A – Aerodynamics and Propulsion Electives",
  "rules": [
    {
      "type": "max_courses_from_set",
      "level": "warning",
      "message": "Students may take no more than one of the following courses: AERO 486, MECH 375, MECH 426, MECH 460.",
      "params": {
        "courseList": [
          "AERO 486",
          "MECH 375",
          "MECH 426",
          "MECH 460"
        ],
        "maxCourses": 1
      }
    }
  ]
}
```

### Checklist when adding a Degree
1. Check the page HTML source code to ensure it matches the structure described above.
  - A degree that follow this structure and do not have any unhandled special cases does not need a custom scraper.
  - A degree that follows the same structure but has a unique unhandled special case should use a custom scraper. In most cases, extend `GinaCodyDegreeScraper` to reuse existing methods:
```python
# override `_handle_special_cases` to define any special cases
class CyberScDegreeScraper(GinaCodyDegreeScraper):
    def _handle_special_cases(self):
        for pool in self.program_requirements.coursePools:
            if "General Electives: BSc Cybersecurity" in pool.name:
                self._handle_general_elective_exclusion_list(pool)
```
  - A degree that has a different structure will need a custom scraper, for example:
```python
# override `_get_program_requirements` to define algorithm to parse the new page structure
# override `_handle_special_cases` to define any special cases
# feel free to add helper methods
class EngrEcpDegreeScraper(EcpDegreeScraper):
    def _get_program_requirements(self) -> None:
        program_name, total_credits = self.degree_name, 30.0

        # Extract ECP Core
        ecp_core_pool = self.get_ecp_core(credits_required=18.0)
        # Extract Natural Science Electives
        natural_science_electives_courses = get_all_links_from_div(self.requirements_url, ["defined-group"], "Natural Science Electives", include_regex=COURSE_REGEX)
        natural_science_electives_pool = CoursePool(
            _id=f"{self.degree_short_name}_Natural Science Electives",
            name="ECP Natural Science Electives",
            creditsRequired=6.0,
            courses=[course.text for course in natural_science_electives_courses]
        )

        gen_education_electives_pool = self._get_general_education_pool(credits_required=6.0)

        course_pool_objects = [ecp_core_pool, natural_science_electives_pool, gen_education_electives_pool]

        self._set_program_requirements(program_name, total_credits, DegreeType.ECP, course_pool_objects)

    def _handle_special_cases(self):
        # No special cases for Engr ECP
        pass

```
2. Register the new degree in `degree_data_scraper.py`.
  - Add a new `DegreeScraperConfig(...)` entry in `degree_scraper_config`.
  - Set `marker` when hyperlink text differs from `long_name`.
  - Set `ecp_degree_id` if the degree has an ECP program.
  - set `scraper_class` to the correct scraper
```python
DegreeScraperConfig(long_name="BEng in Cybersecurity Engineering", short_name="CYBER_ENG", ecp_degree_id=ECPDegreeIDs.ENGR_ECP_ID, scraper_class=GinaCodyDegreeScraper),
```
3. Ensure the degree link is discoverable.
  - If the programs page does not expose a reliable link, add a fallback in `_add_missing_links`.
4. Validate course-pool extraction and IDs.
  - Confirm each course pool gets a non-conflicting `_id` and appears in `degree.coursePools`.
  - Verify pool names align with title matching logic used by `bs4_utils` extraction.
