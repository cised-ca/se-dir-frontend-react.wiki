## Main components

* Pagination (for search results, maybe also for enterprise details -- prev/next enterprise. We currently have that on the wordpress prototype)
* Search form
* Org-list (list of search results)
* Org-summary (search result item)
* Org-details (Org. page)

## Main components (expanded)

### Search form
* Advanced options

### Org-details
* logo
* background-image (optional -- similar to homepage)
* title
* description
* products/services
* contact information
* primary purpose
* secondary purpose
* website link

### Org-summary
* logo
* title
* description

## TODOs

* Translations (French) -- SB
* Testing (TDD) (karma)

## Front-end tech.

* React
* SCSS w/ imports
* Webpack
* Karma (testing)
* Jade (templating -- maybe, if worth it)
* CSS frameworks: skeleton (for grids, mostly)
* Autocomplete (suggest-as-you-type)
* lunr.js (client-side search)

## Visitors Funct.

* Search
* Browse
* Application Form

## Admin Funct.

* Add/remove/edit enterprises
* Approve/reject applications (via email link?)
* Authentication (OAuth?)

## Backend

### Tech.

* Node
* Express
* MongoDB

### Design

* Serve data as an API -- return JSON format.

## Endpoints 

* /enterprise/:NAME  http://example.org/enterprise/reCycle
* /directory.json (the entire directory data)