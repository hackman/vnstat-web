For many years I have been using vnStat for monitoring network traffic on my 
routers. 

This project is aimed at providing you with a modern looking web UI for these
stats. 

The whole thing is built as one self-contained page with both CSS and JS
included. This was intentional desing, to make deploying it as simple as 
possible.

# Setup

Copy the vnstat.html to a directory you can load from the browser.

Add the following cronjob:
`*/5 * * * * vnstat --json a 0 > /var/www/vnstat/vnstat.json`

Then just load the web page and enjoy!

# Screenshots

![vnStat web dashboard — screenshot 1](screenshots/vnstat1.png)

![vnStat web dashboard — screenshot 2](screenshots/vnstat2.png)

![vnStat web dashboard — screenshot 3](screenshots/vnstat3.png)


# Discalamer
This whole page was generated using AI.
It works, but I haven't touched the code. 
