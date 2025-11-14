Welcome to the ngSplitsBrowser wiki!

## Results upload


### Event organised upload
Event organisers may upload results for the Splitsbrowser website. 
First register an 

### Upload from thrid-party systems
An API is avaliable for thrid pary systems to upload splits results via HTTP.
This API supports IOF XML versions 2 and 3 formats. 

apiKey: "YOUR_API_KEY",
eventData: JSON object containg informtion on the event document below
resultsData: IOF v2/3 XML text file



## Supported file format

Splitsbrowser supports the following results file formats

* IOF XML version 3  https://orienteering.org/resources/it/data-standard-3-0/
* IOF XML version 2  https://orienteering.org/resources/it/data-standard-2-0/
* OE format
CSV output from OE Results application.
Variations supporting 44, 46 and 60 columns before the controls data are supported. 

* CSV Format
Simple, fixed csv format with the following columns

* Alternate CVS format
Alternative CSV formats, where each row defines a separate competitor, and includes course details such as name, controls and optionally distance and climb.
There is presently one variation supported: one, distinguished by having three columns per control: control codecumulative time and 'points'.  

 * HTML Format
Attempt to parse 
