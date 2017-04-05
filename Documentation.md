## Install CORS

A Chrome extension that enables cross-origin resource sharing (CORS). 


Download link:
https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi?hl=en

***


## index.html 
used simply to load dependencies, and setup a simple sidebar and page for us to later populate(). 
We just used bootstrap for some quick styling, nothing fancy.

## data.js 
used to display the reports using jQuery without refreshing the page.

## index.js
We use a little bit of Node and Express to do the communication for the POST, it acts as a man in the middle for communication between the heroku server and the WP API.

## package.json
this has a variable that tells the server to start node when the app is launched.  This is vital.

