## Hyperschedule Roadmap

* Split into microservices
  * Move scraper/API to separate repository
  * Make new project for API
    * Add more metadata to the API
  * Make the scraper use the API
    * Add more metadata to scraper
    * Make sure scraper is robust to all possible transient failures
  * Make the frontend use the API
* Make frontend more reactive
  * Use React/JSX
  * Use AJAX to get course data
* Orthogonal features
  * Make the course list and course search in the same column
    * Show which courses you've added to your list in the search column
  * Make the course description box stay at the upper right
  * Add query syntax
  * Show course time on hover
  * Add UI for customizing course data
    * Allow customizing course credits
    * Make educated guesses about course credit conversions
  * Settings panel
    * Add whole-schedule ranking rules?
  * Calendar export
* Mobile support
  * UI design

## Hyperschedule Planned Architecture

The Hyperschedule project will deploy three independent services: the _webserver_, _course API_, and _Portal scraper_.

### Webserver

This service provides the static HTML, CSS, and JavaScript files comprising the Hyperschedule webapp. It will be deployed using Netlify or similar, with the JavaScript being built on Travis CI.

### Course API

This service provides a GraphQL API for retrieving and manipulating data about courses listed on the HMC Portal. Querying the API does not require authentication, so that third-party applications may consume course information. However, updating course data requires authentication. The course API holds a connection to a persistent database in order to retain course data.

### Portal scraper

This service contains two jobs which are run in parallel: scraping a list of all available courses, and basic metadata, from the HMC Portal and scraping individual courses one at a time. This latter job takes about 16 hours to complete over all courses, and repeats automatically. Data retrieved from scraping is posted to the course API over an authenticated connection. The current progress of scraping is stored in a separate database specific to this service, so that it can survive restarts.
