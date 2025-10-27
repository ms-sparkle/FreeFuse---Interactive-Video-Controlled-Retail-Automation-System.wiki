## How to run a search (Mac, not integrated with UI yet) 

* “cd" into api/ 
* Run the command “node index.js” to launch the port 
* In a second terminal, run the query “curl "http://localhost:3000/search?q=moisturizer"  
* * Replace ‘moisturizer’ with the term you want, %20 for spaces 
* To format it in a readable format, run the command: 
* * brew install jq 
* * curl "http://localhost:3000/search?q=moisturizer" | jq 

## New backend structure: 
services/ 

└── api/ 

    ├── index.js     # creates local port 

    ├── routes/ 

    │   └── search.js     # runs the search query 

    └── database/ 

        ├── init.js       # initializes virtual table 

        └── capstone.db.   # database 

## Index.js, init.js, search.js functionality

### **init.js** - prepares the database and FTS5 search table 

* Initializes a virtual table – faster searches 
* Uses FTS5 table with SQLite 
* Creates a connection to the database table 
* Created an object, db, to use to run queries 
* Logs confirmation to console "product_fts initialized from product table" 
* Exports the db object so other files  can use the database connection. 

### **index.js** - starts the Express server and hooks up routes 

* Server entry point 
* Loads your initialized database from init.js 
* Loads the Express routes defined in search.js 
* Creates an Express server 
* Registers the search route so requests to /search go to search.js 
* Listens on port 3000 

### **search.js** - handles search requests and queries the database 

* Creates a new Express router (a mini sub-app) 
* Uses the same db connection from init.js 
* Receives GET requests to /search?q=.... 
* Trims whitespace; if the query is empty, returns an empty array 
* Runs a full-text search on the product_fts table 
* Returns the top 25 results sorted by relevance, then brand and name 
* Sends the results as JSON back to the client 
* Exports the router so index.js can use it 