# Splitsbrowser Wiki

Display and analysis of orienteering results split times.

Supports upload of event results by organisers and from other results repositories in a variety of formats. 

## Results upload

### Event organised upload
Event organisers may upload results for the Splitsbrowser website. 
First register an 

### Upload from thrid-party systems
An API is available for third party systems to upload splits results via HTTP.
This API supports IOF XML versions 2 and 3 formats. 

apiKey: "YOUR_API_KEY",
eventData: JSON object containing information on the event document below
resultsData: IOF v2/3 XML text file

See for API detail
