# Current Architecture
<img width="871" height="1131" alt="384757884-33882e54-da5f-4e20-aa02-e4de52b5222c" src="https://github.com/user-attachments/assets/6f97f9d1-4e96-48b2-a7c3-7d017fcf007e" />

## Frontend
### Credits calculation
### Pre/Co-requisite verification
### Update/Save timeline
### Download pdf
### Upload transcript
## Backend
### Store transcript data
### Timeline
### Course information
### Scraping course Lists
There are multiple instances of scraping scripts in the codebase. Their locations are [Scraping/Scrapers](https://github.com/iKozay/TrackMyDegree/tree/main/Scraping/Scrapers), [Back-End/course data/Scraping/Scrapers](https://github.com/iKozay/TrackMyDegree/tree/main/Back-End/course-data/Scraping/Scrapers), and [course-data/Scraping/Scrapers](https://github.com/iKozay/TrackMyDegree/tree/main/course%20data/Scraping/Scrapers). Although there are differences between the scripts, they all work in the same way. The first thing to note is that the scrips come in groups with one for each course type (COMP, SOEN, ELEC, etc...). Those scripts are all identical with the only difference being the URL of the page being scraped and the output file. This means that much of the code relating to the scrapers is very redundant.

The script being analyzed here is the one present in [Back-End/course data/Scraping/Scrapers](https://github.com/iKozay/TrackMyDegree/tree/main/Back-End/course-data/Scraping/Scrapers) as it is the most complete one.

The scripts work as follows:
1. Uses a User-Agent header to get the content of the page (This is to mimics a browser and avoids bot detection).
2. Detects the correct HTML encoding
3. Parses the page using `BeautifulSoup`, an imported module
4. Cleans the text result
5. Using the `<div class="course">` tags to parse the page into individual courses
6. Extracts course info (Title, Credits, Description, Prerequisites, Corequisites, Notes)
7. Creates a dictionary with all the data
8. Saves the dictionary to a `.json` file

The `.json` files and the scripts do not appear to be mentioned anywhere else in the code which seems to indicate that they were only used to initially populate the database as that is how the courses are accessed in the rest of the code.
## Database
## Logging
## CI/CD