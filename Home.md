## About the project

Disclosed.ca is a web application that collects and publishes data sets for third party contracts awarded by agencies within the Canadian Government.

On March 23, 2004 the [Proactive Disclosure Policy](http://www.tbs-sct.gc.ca/pd-dp/index-eng.asp) was introduced, requiring every government agency to publish information about third party contracts over $10,000. 

Every agency publishes the contract data on their website in HTML format. Here's an example for the [Canada Border Services Agency contracts](http://www.cbsa-asfc.gc.ca/pd-dp/contracts-contrats/reports-rapports-eng.html).

There are two problems with this:

1. It is difficult for someone with no programming background to extract and work with this data.
2. It is even more difficult to get access to the big picture (contracts and vendors across agencies)

Disclosed.ca uses web scraping to make the contract data available through `csv` files and through a simple search engine on `http://disclosed.ca/`.

Hopefully one day this data will be available through the government's [Open Data website](http://data.gc.ca/data/en/dataset). More on that: http://data.gc.ca/eng/canadas-action-plan-open-government