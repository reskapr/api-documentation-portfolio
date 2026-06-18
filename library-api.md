# Open Library Search API

The Search API allows developers to programmatically search the Open Library database for book records using specific keywords.

## Endpoint
`GET https://openlibrary.org/search.json`

## Request Parameters

Include the following parameters in your request URL to filter results:

| Parameter | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
| `q` | String | **Yes** | The search term or topic you want to find books for (e.g., `robotics`). |
| `limit` | Number | No | Restricts the number of book results returned in the response page. |

## Example Request
`GET https://openlibrary.org/search.json?q=robotics&limit=5`

## Response Fields

The server returns a `200 OK` status code along with a JSON body. Key fields include:

* `numFound`: The total number of books matching the search term in the database.
* `title`: The official text name of the book.

### 4. Support
For questions about this documentation, contact the API team at `support@example.com`.
