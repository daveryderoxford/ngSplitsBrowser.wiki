### `uploadResults` API

The `uploadResults` API endpoint may be used to upload event results to splitsbrowser.

#### Endpoint

*   **URL:** `www.splitsbrowser.org.uk/uploadResults` 
*   **Method:** `POST`
*   **Headers:** `Content-Type: application/json`

#### Authentication

The API uses a key-based authentication system. A valid `apiKey` must be included in the JSON body of your `POST` request.
To request an API Key

#### Request Body

The request body must be a JSON object with the following properties:

| Field         | Type     | Description                                                                                             | Required |
| :------------ | :------- | :------------------------------------------------------------------------------------------------------ | :------- |
| `apiKey`      | `string` | Your unique API key for authentication.                                                                 | Yes      |
| `UserId`      | `string` | User identifier provided when you obtain your API key                                                             | Yes      |
| `eventData`   | `object` | An object containing the details of the event. See the `eventData` section below for more details.      | Yes      |
| `resultsData` | `string` | A string containing the entire content of the results file. The format can be IOF XML, CSV, or HTML. | Yes      |

---

#### `eventData` Object

This object contains metadata about the orienteering event.

##### Mandatory Fields

| Field         | Type     | Description                               | Example                 |
| :------------ | :------- | :---------------------------------------- | :---------------------- |
| `name`        | `string` | The name of the event.                    | "My Awesome Event"      |
| `date`        | `string` | The date and time of the event in ISO 8601 format. | "2024-07-29T10:00:00.000Z" |
| `club`        | `string` | Club Abbreviation.                     | "SN"               |
| `nationality` | `string` | The 3-letter IOC country code for the event location. | "GBR"                   |

##### Optional Fields

If not provided, these fields will default to an "unknown" or empty state.

| Field         | Type     | Description                               | Example                 |
| :------------ | :------- | :---------------------------------------- | :---------------------- |
| `name`        | `string` | The name of the event.                    | "My Awesome Event"      |
| `date`        | `string` | The date and time of the event in ISO 8601 format. | "2024-07-29T10:00:00.000Z" |
| `club`        | `string` | Club Abbreviation.                     | "SN"               |
| `nationality` | `string` | The 3-letter IOC country code for the event location. | "GBR"                   |


Example request 
```
curl -X POST "YOUR_FUNCTION_URL/uploadResults" \
-H "Content-Type: application/json" \
-d '{
      "apiKey": "YOUR_API_KEY",
      "eventData": {
        "name": "Forest Challenge",
        "date": "2024-08-15T11:00:00.000Z",
        "club": "FOREST",
        "nationality": "SWE",
        "discipline": "Long"
      },
      "resultsData": "<?xml version=\"1.0\" encoding=\"UTF-8\"?><ResultList xmlns=\"http://www.orienteering.org/datastandard/3.0\" iofVersion=\"3.0\" creator=\"MeOS\" status=\"OK\"><ClassResult><Class><Name>Blue</Name></Class><PersonResult><Person><Name><Family>Smith</Family><Given>John</Given></Name></Person><Result><FinishTime>2024-08-15T11:47:32+02:00</FinishTime><Time>2552.0</Time><Status>OK</Status></Result></PersonResult></ClassResult></ResultList>"
    }'

```

##  Success Response
If the request is successful, the API will return a 200 OK status with a JSON body:
The event_key may be used to display a splits graph for the event as below.
https://www.splitsbrowser.org.uk/results/graph/<event_key>

json
{
  "success": true,
  "eventKey": "event_key"
}
## Error Responses
401 Unauthorized: The provided apiKey is missing or invalid.
json
{ "error": "A valid API key is required." }
400 Bad Request: The eventData or resultsData fields are missing from the request body.
json
{ "error": "The function must be called with \"eventData\" and \"resultsData\"." }
500 Internal Server Error: An unexpected error occurred, such as a problem parsing the results data or saving the event.
json
{ "error": "Error parsing results file" }
or
json
{ "error": "An unexpected error occurred." }
