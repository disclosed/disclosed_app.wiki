## Writing a Scraper

Here is a [list of all scrapers that need to be written](https://github.com/disclosed/disclosed_app/milestones/Kickstart%20Ruby%20scrapers).

Pick one that interests you and comment on the github issue so others know you are working on it.

Go to https://github.com/disclosed/disclosed_app and fork the repo. Follow these [instructions to set up the development environment](https://github.com/disclosed/disclosed_app/wiki/Development-Setup).

Generate a new scraper class and test case for the agency you picked.

    bin/rails g scraper agency rcmp

This will create the scraper class in `lib/scrapers/rcmp/scraper.rb`. You can now implement the `#contract_urls`, `.reports` and `#scrape_contract(url)` methods. You can use Nokogiri to write the scraper. Please focus on writing maintainable code. Read below for more info on these methods and the schema.

To test your scraper use `test/lib/scrapers/rcmp/scraper_test.rb`. You can run the tests through minitest directly or you can use guard.

    bundle exec guard

Once your test passes you can run the scraper to see if it works for all contracts.

    bin/rake contracts:scrape


![http://disclosed.s3.amazonaws.com/public/20150704_sample_contract_screenshot.png](http://disclosed.s3.amazonaws.com/public/20150704_sample_contract_screenshot.png)

Contract information is published every quarter in a report.

![http://disclosed.s3.amazonaws.com/public/20150704_sample_quarters_screenshot.png](http://disclosed.s3.amazonaws.com/public/20150704_sample_quarters_screenshot.png)

## Scraper Methods

The scraper classes are grouped by agency. Every agency needs its own scraper. `/lib/scrapers/AGENCY_NAME/`

### `Scrapers::XYZAgency::Scraper`

The scraper class must implement two methods:

#### `#scrape_contract`

Takes in a quarter and returns an array of hashes containing contract data for that contract.

```ruby
Scrapers::Pc::Scraper.new(notifier, Scrapers::Report.new("pc", "http://www.pc.gc.ca/apps/pdc/index_E.asp?oqYEAR=2013-2014&oqQUARTER=4")).contracts
#=>
  { vendor_name: "KONE INC.",
    reference_number: "45340584",
    effective_date: <#Date>,
    raw_contract_period: "2014/03/31 to 2015/03/31",
    url: "http://www.pc.gc.ca/apps/pdc/index_E.asp?oqYEAR=2013-2014&oqQUARTER=4&oqCONTRACT_ID=43649"
    value: 17687,
    description: "665 Other equipment (specify)",
    comments: "Elevator Maintenance"
  }

```

The method takes in a Range as a parameter to specify which contracts to scrape from the report. For example, to scrape all contracts from the 11th contract onward:

```
Scrapers::Pc::Scraper.new(notifier, Scrapers::Report.new("pc", "http://www.pc.gc.ca/reports/1232).contracts(10..-1)
```

#### `#contract_urls`

Returns the urls for the contract pages available in the #report.

```ruby
Scrapers::Xyz::Scraper.new(report).contract_urls
#=> ["http://www.pc.gc.ca/disclosure/contracts/123", ...]
```


#### `.reports`

Return an Array of quarters for which the agency published data.

```ruby
Scrapers::Pc::Scraper.reports
#=> [<#Scrapers::Report>, <#Scrapers::Report>].
```

## Tips

### Nokogiri tutorial

This is a great tutorial / reference for how to use Nokogiri.

http://ruby.bastardsbook.com/chapters/html-parsing/

### Use jQuery in the chrome console to find selectors

When you are writing the scraper it may be useful to try out different selectors in the Chrome Dev Tools console using jQuery. The problem is some of the sites do not load jQuery. To work around this you can dynamically load jQuery into the site by pasting this into the dev tools console:

```js
//Load jQuery library using plain JavaScript
(function(){
  var newscript = document.createElement('script');
     newscript.type = 'text/javascript';
     newscript.async = true;
     newscript.src = 'https://ajax.googleapis.com/ajax/libs/jquery/1.6.1/jquery.min.js';
  (document.getElementsByTagName('head')[0]||document.getElementsByTagName('body')[0]).appendChild(newscript);
})();
```

![Using jQuery in the chrome dev tools](https://s3.amazonaws.com/disclosed/public/20150725_jquery_chrome_dev_tools.png)

## Schema

#### Agency

```
name: string - required
The full name of the agency.
Ex: "Canada Revenue Agency"

abbr: string - required
The official abbreviation for the agency. Can be found in the url of the agency http://XYZ.gc.ca.
Ex: "CRA"

url: string - required
The url for the official site of the agency.
Ex: "http://cra.gc.ca"
```

#### Contract

```
url: string - required
The url with details about a particular contract.
Ex: "http://www.pc.gc.ca/apps/pdc/index_E.asp?oqYEAR=2014-2015&oqQUARTER=4&oqCONTRACT_ID=46340"

vendor_name: string - required
The name of the company providing the services / products.
Ex: "Microsoft Inc."

reference_number: string
The contract's reference number.
Ex: "45355700"

raw_contract_period: string
Contract period or delivery date. For a goods contract, the delivery date is the date the goods are delivered. For a services contract it is the period of time over which the services are provided. For example, from April 1 to August 31, 2008.
Ex: "2015/03/31 to 2016/03/31" or "June, 2015 to August 2016"

effective_date: date
The contract date. 
Ex: 2016-03-31

value: integer
The $ amount of the contract in 1000s of dollars.
Ex: 10   # represents $10,000

description: string
Description of work. Starts with a an 'Economic Object Code'. See: http://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=14676#appC
Ex: "6099 Net increases or decreases in other SPA's"

comments: string
Standardized comment. See guidelines: http://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=14676#appB
Ex: "Connecting Youth with Nature"

--- the attributes below are set by the SaveContractFromScraper interactor. no need to return them from the scraper. ---

agency_id: integer
Foreign key linking this contract to an Agency.

last_scraped_on: timestamp
The datetime for the last time this contract was scraped.

needs_scrubbing: boolean
This is set by the Contract model automatically if the model does not pass validations. We still store contracts that do not pass validations so that we can scrub the data later.
```

References: 

http://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=14676#cha4  The official schema requirements, published by the Treasury Board.