
The `uploadResults` API endpoint may be used to upload event results to splitsbrowser.

### Endpoint

*   **URL:** `https://us-central1-splitsbrowser-b5948.cloudfunctions.net/uploadResults` 
*   **Method:** `POST`
*   **Headers:** `Content-Type: application/json`

### Authentication

The API uses a key-based authentication system. A valid `apiKey` must be included in the JSON body of your `POST` request.  
To request an API Key mail support@splitsbrowser.org.uk .

### Request Body

The request body must be a JSON object with the following properties:

| Field         | Type     | Description                                                                                             | Required |
| :------------ | :------- | :------------------------------------------------------------------------------------------------------ | :------- |
| `apiKey`      | `string` | Your unique API key for authentication.                                                                 | Yes      |
| `userId`      | `string` | User identifier provided when you obtain your API key                                                             | Yes      |
| `eventData`   | `object` | An object containing the details of the event. See the `eventData` section below for more details.      | Yes      |
| `resultsData` | `string` | A string containing the entire content of the results file. The format can be IOF XML, CSV, or HTML. | Yes      |

---

### `eventData` Object

This object contains metadata about the orienteering event.

#### Mandatory Fields

| Field         | Type     | Description                               | Example                 |
| :------------ | :------- | :---------------------------------------- | :---------------------- |
| `name`        | `string` | The name of the event.                    | "My Awesome Event"      |
| `date`        | `string` | The date and time of the event in ISO 8601 format. | "2024-07-29T10:00:00.000Z" |
| `club`        | `string` | Club Abbreviation.                     | "SN"               |
| `nationality` | `string` | The 3-letter IOC country code for the event location. | "GBR"                   |

#### Optional Fields

| Field         | Type     | Description                               | Default                 |
| :------------ | :------- | :---------------------------------------- | :---------------------- |
| `discipline`        | `string` | Discipline of the event                   | "unknown"      |
| `type`        | `string` | Type of the event.    | "Foot" |
| `grade`        | `string` | Grade of the event                     | "unknown"               |
| `webpage` | `string` | Web page of club.  | ""                   |

### Example request 
An example request to upload event data using curl is shown below. 
```
curl -X POST "https://us-central1-splitsbrowser-b5948.cloudfunctions.net/uploadResults" \
-H "Content-Type: application/json" \
-d '{
   "apiKey": "3BE2529C3E537",
   "userId": "f8HlxQcl0AZBPrd4IHvTEGFH4Uv2",
   "eventData": {
      "name": "Forest Challenge",
      "date": "2024-08-15T11:00:00.000Z",
      "club": "FOREST",
      "nationality": "SWE",
      "discipline": "Long"
   },
   "resultsData": "<?xml version=\"1.0\" encoding=\"UTF-8\"?><ResultList xmlns=\"http://www.orienteering.org/datastandard/3.0\" xmlns:xsi=\"http://www.w3.org/2001/XMLSchema-instance\" iofVersion=\"3.0\"><ClassResult><Class><Name>Blue</Name></Class><PersonResult><Person><Name><Family>Smith</Family><Given>John</Given></Name></Person><Result><FinishTime>2024-08-15T11:47:32+02:00</FinishTime><Time>2552.0</Time><Status>OK</Status></Result></PersonResult></ClassResult></ResultList>"
}'
```

### Success Response
If the request is successful, the API will return a 200 OK status with a JSON body.  
The event_key may be used to display a splits graph for the event as below.  
https://www.splitsbrowser.org.uk/results/graph/<event_key>.  
```
{
  "success": true,
  "eventKey": "event_key"
}
```
### Error Responses. 
401 Unauthorized: The provided apiKey is missing or invalid.  
```
{ "error": "A valid API key is required." }
```
400 Bad Request: The eventData or resultsData fields are missing from the request body.
```
{  "error": "The function must be called with "eventData" and "resultsData"." }
```
500 Internal Server Error: An unexpected error occurred, such as a problem parsing the results data or saving the event.
```
{ "error": "Error parsing results file" }
or
{ "error": "An unexpected error occurred." }
```
