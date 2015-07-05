## Schema

#### Agency

```
name: string - required
The full name of the agency.
Ex: "Canada Revenue Agency"

abbr: string - required
The official abbreviation for the agency. Can be found in the url of the agency http://XYZ.gc.ca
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

agency_id: integer
Foreign key linking this contract to an Agency.

quarter: string
The quarter this contract was published.
Ex: "2013q4"

last_scraped_on: timestamp
The datetime for the last time this contract was scraped.

needs_scrubbing: boolean
True if the contract data did not pass validations. We still store contracts that do not pass validations so that we can scrub the data later.
```

![http://disclosed.s3.amazonaws.com/public/20150704_sample_contract_screenshot.png](http://disclosed.s3.amazonaws.com/public/20150704_sample_contract_screenshot.png)

Contract information is published per quarter.

![http://disclosed.s3.amazonaws.com/public/20150704_sample_quarters_screenshot.png](http://disclosed.s3.amazonaws.com/public/20150704_sample_quarters_screenshot.png)

## Scraper Classes

The scraper classes are grouped by agency. Every agency needs its own scraper. `/lib/scrapers/AGENCY_NAME/`

### `Scrapers::XYZAgency::Scraper`

The scraper class must implement two methods:

#### `.contracts_for_quarter`

Takes in a quarter and returns an array of hashes containing contract data for that quarter.

```ruby
Scrapers::Pc::Scraper.contracts_for_quarter(Quarter.parse("2013q4"))
#=> [
  { vendor_name: "KONE INC.",
    reference_number: "45340584",
    effective_date: <#Date>,
    raw_contract_period: "2014/03/31 to 2015/03/31",
    url: "http://www.pc.gc.ca/apps/pdc/index_E.asp?oqYEAR=2013-2014&oqQUARTER=4&oqCONTRACT_ID=43649"
    value: 17687,
    description: "665 Other equipment (specify)",
    comments: "Elevator Maintenance",
    quarter: "2013q4"
  },
  {...}
]

```

#### `.available_quarters`

Return an Array of quarters for which the agency published data.

```ruby
Scrapers::Pc::Scraper.available_quarters
#=> [<#Quarter>, <#Quarter>].
```

References: 

http://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=14676#cha4  The official schema requirements, published by the Treasury Board.