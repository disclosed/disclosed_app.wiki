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

raw_contract_period: string - required
Every contract has a contract period. This field stores the string containing the contract period as it appears on the site, because parsing this raw contract period into a start_date and end_date may be difficult.
Ex: "2015/03/31 to 2016/03/31" or "June, 2015 to August 2016"

start_date: date
The start date of the contract period. Parsed from raw_contract_period.
Ex: 2015-03-31

end_date: date
The start date of the contract period. Parsed from raw_contract_period.
Ex: 2016-03-31

effective_date: date
A third date published with all contracts. Not sure what this means exactly, but it's worth storing. :)
Ex: 2016-03-31

value: integer
The $ amount of the contract in 10000s of dollars.
Ex: 1   # represents $10,000

description: string
Description of work. Starts with a an 'Economic Object Code'. See: http://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=14676#appC
Ex: "6099 Net increases or decreases in other SPA's"

comments: string
Standardized comment. See guidelines: http://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=14676#appB
Ex: "Connecting Youth with Nature"
```

![http://disclosed.s3.amazonaws.com/public/20150704_sample_contract_screenshot.png](http://disclosed.s3.amazonaws.com/public/20150704_sample_contract_screenshot.png)

References: 

http://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=14676#cha4  The official schema requirements, published by the Treasury Board.
