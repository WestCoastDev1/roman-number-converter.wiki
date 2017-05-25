**the roman-number-converter wiki!**
The roman-number-converter is a trivial application developed for a Kata challenge.

The code is in node.js using 'plain vanilla' JavaScript and Express.js using 'plain vanilla' HTML(5).

The only significant issue with the coding process was a difficulty in getting the Express.js POST to
operate normally from HTML.  The source of that issue has now been discovered (port blocking by some
over-exuberant anti-malware software on the developing machine), however for now the working solution
which fell back on forcing a JSON object through an aperture meant for XML (XMLHttpRequest) which for
no particularly obvious reason seemed able to bypass the listening port issue has been left in place
because I'd rather leave a working solution in place than alter it right at this moment in the spirit
of the time limited Kata.  I will update the code at a later date when it has been compared to that
of others.

Testing was done in mocha/chai and was mostly done in a TDD style, although some commits were tested
after the fact behaviourally instead (front end).

There are many improvements that could be made to the code, including refactoring to reduce the code 
(particularly by using jQuery and other such libraries, however I tried to steer clear of these in 
order to add other capabilities to the code in the future within a stateful react and redux front end).

The code includes an (almost) empty contact page because it is intended to make that page part of a 
private path before exposing personal details to internet access.  
